# Chromium 版本升级维护工作流（可复现手册）

> 用途：把自定义 patch 从旧版本（154）迁移到官方新版本（159），并支持后续 160 / 161 … 的长期维护。
> 本手册只描述**跨版本升级**；同一版本内三端同步见 `154/docs/PATCH_SYNC_WORKFLOW.md`。

---

## 0. 基线快照（2026-12-12 记录，升级前状态）

| 项 | 值 |
|----|----|
| 源码仓库 | `~/chromium/chromium-latest/src`（完整 git 仓库，非浅克隆，origin = `https://chromium.googlesource.com/chromium/src.git`） |
| 当前分支 | `my_v154` |
| 当前 HEAD | `06c2ad9ccf73ffba9b538229b0c08c8aa2a616e9` |
| 官方 base | `16cfddeee38f7`（对应 `154.0.8033.0`） |
| 自定义 commit | 5 个 `clearcote-154` commit（叠在 base 之上） |
| 改动规模 | 82 文件，+7218 / −181 行 |
| patch 集仓库 | `~/chromium/chromium-patches`（git 仓库，HEAD `9c8efe9`，分层 `cross/` + `linux/mac/windows/`） |
| `.gclient` | 仅 `src` 一个 solution，**未指定 revision** |
| depot_tools | `/home/jiyulan/depot_tools`（gclient 可用） |
| 备份 tag | `backup/my_v154-20261212-172743`（指向上述 HEAD） |

> 注意：`154/UPSTREAM_REVISION` 里旧值 `325cea97…` 已失效（本地两仓库均无此对象），
> 真实 base 以 `16cfddeee38f7` 为准，升级时统一用 git tag 记录上游点。

---

## 1. 核心原则（每次升级都遵循）

1. **patch 集（chromium-patches）是唯一真源**，`src` 只是“官方代码 + 已应用 patch”的产物。
   每次升级都是从 patch 集**重新 apply**，而不是让 `src` 分支无限演进。
2. **跨大版本用 patch 文件重新 apply，不要 cherry-pick 旧 commit。**
   旧 commit 粒度太粗、混了大量改动，cherry-pick 会大面积冲突；分层 patch 粒度细、冲突定位清晰。
3. **每次升级必须重新生成 patch 文件**（旧版本 patch 的 context 对新版本已不匹配）。
4. **新增文件不漂移**（如 `fingerprint_manager.cc/.h`、`network_persona.cc`、`proxy_credentials_store.cc`）；
   **修改现有文件才会漂移**（canvas、navigator、RTC、WebGL、`font_cache.cc`、`navigator_language.cc`、
   `BUILD.gn`、`chrome_browser_main.cc`、`browser_main_loop.cc` 等），升级时重点盯这些。

---

## 2. 关键路径与环境

```bash
SRC=~/chromium/chromium-latest/src          # Chromium 源码仓库
PATCHSET=~/chromium/chromium-patches    # patch 集私有仓库
```

- `apply.sh` 的默认 src 路径推导是基于“patch 集放在 src 同级”的假设，本机目录结构不符，
  **必须显式传参**：`./apply.sh "$SRC"`（或 `CHROMIUM_SRC="$SRC" ./apply.sh`）。
- `gclient sync` 必须在 `.gclient` 所在目录（`~/chromium/chromium-latest`）运行。

---

## 3. 一次性升级流程（以 154 → 159 为例）

### 3.1 备份当前状态（必做，安全网）

```bash
cd "$SRC"
git status --short                      # 必须干净，否则先处理
STAMP=$(date +%Y%m%d-%H%M%S)
git tag -a "backup/my_v154-$STAMP" "$(git rev-parse HEAD)" -m "backup before upgrade"
git tag -l 'backup/*'                   # 确认 tag 已打
```

### 3.2 同步 src 到新版本 tag（gclient 负责 fetch + 更新依赖）

```bash
# 先确认新版本 tag 存在（只读，不动工作区）
git ls-remote --tags origin 'refs/tags/159.0.8154.*' | tail -5

cd ~/chromium/chromium-latest
# 关键：必须用 --revision 固定 src，否则裸 gclient sync 会把 src 拉回 origin/main
gclient sync --revision src@159.0.8154.104 --with_branch_heads
#   - 会下载 159 对应的新 third_party 依赖，首次可能几十 GB、耗时很长
#   - 想先只同步代码不跑 hook（下载 clang 等），加 --nohooks，之后再 gclient runhooks
```

> 版本 tag 命名：`MAJOR.MINOR.BUILD.PATCH`（如 `159.0.8154.104`）。
> 里程碑最新 tag 含全部安全修复；若要严格对齐某 stable 发布，先确认对应 patch 号再指定。

### 3.3 建自己的分支

```bash
cd "$SRC"
git checkout -b my_v159 159.0.8154.104   # 此时 src 已在 159（detached），据此建分支
```

### 3.4 准备新版本的 patch 集目录并试 apply

```bash
cd "$PATCHSET"
cp -r 154 159                            # 以旧版本为基线复制一份

cd 159
./apply.sh "$SRC"                        # 逐个 --check 再 apply，失败会报文件+行号
```

### 3.5 修复漂移并回写 patch 集

对每个 `--check` 失败的 patch：

1. 手动改 `src` 代码解决冲突（对照 159 的新代码）；
2. 全部改完、`git status` 确认改动后，重新导出该 patch 覆盖旧文件：
   ```bash
   cd "$SRC"
   git diff -- <该 patch 涉及的文件> > "$PATCHSET/159/<原 patch 文件名>"
   ```
3. 更新 `159/UPSTREAM_REVISION` 为 159 的 tag sha；
4. 提交 patch 集：
   ```bash
   cd "$PATCHSET"
   git add 159/ UPGRADE_WORKFLOW.md
   git commit -m "patchset/159: rebase onto 159.0.8154.104"
   ```

### 3.6 全量重编译验证

跨版本必须干净重编（增量不可靠）：

```bash
cd ~/chromium/chromium-latest
./build.sh        # 或按你现有的构建入口
./test.sh         # 指纹相关冒烟测试
```

---

## 4. 长期维护流程（160 / 161 …）

每次官方发新里程碑，重复以下步骤（即第 3 节的模板化）：

```bash
# 1. 拉新版本 tag（只读）
cd "$SRC" && git fetch origin "refs/tags/160.0.*:refs/tags/160.0.*"

# 2. 备份当前分支
STAMP=$(date +%Y%m%d-%H%M%S)
git tag -a "backup/my_v159-$STAMP" "$(git rev-parse HEAD)" -m "backup"

# 3. 同步到新版本
cd ~/chromium/chromium-latest
gclient sync --revision src@160.0.<BUILD>.<PATCH> --with_branch_heads

# 4. 建新分支
cd "$SRC" && git checkout -b my_v160 160.0.<BUILD>.<PATCH>

# 5. 复制 patch 集 + 重新 apply + 修复漂移
cd "$PATCHSET" && cp -r 159 160
cd 160 && ./apply.sh "$SRC"   # → 逐个修冲突 → 重新导出覆盖 → 更新 UPSTREAM_REVISION

# 6. 提交 patch 集 + 全量重编译验证
```

**维护要点**：
- 每个版本保留独立目录（`154/`、`159/`、`160/` …），历史可追溯、可回退。
- `UPSTREAM_REVISION` 与 `README.md` 每次升级同步更新，记录“从哪个 tag 升到哪个 tag、哪些 patch 漂移了”。
- 跨版本后，`cross/` 里“修改现有文件”的 patch 几乎必然需要重生成，优先处理。

---

## 5. patch 漂移修复指南

**典型漂移位置（Chromium 高频更新区）**：

| 文件 | 漂移原因 |
|------|---------|
| `chrome/browser/BUILD.gn` | 增减 source 文件 |
| `chrome/browser/chrome_browser_main.cc` | 新增 service / 重排 init |
| `content/browser/browser_main_loop.cc` | 早期 init 流程改动 |
| `third_party/blink/renderer/core/html/canvas/*` | canvas 相关重构 |
| `third_party/blink/renderer/modules/{peerconnection,webgl,webgpu,webaudio}/*` | 各模块 API 变动 |

**常用排查命令**：

```bash
grep '^diff --git' "$PATCHSET"/159/cross/*.patch       # 看 patch 涉及文件
git apply --stat "$PATCHSET"/159/cross/01-*.patch      # 看 patch 统计
git apply --check "$PATCHSET"/159/cross/01-*.patch     # dry-run 只检查不落地
git apply --3way "$PATCHSET"/159/cross/01-*.patch      # 三路合并，冲突标进文件
git status                                              # apply 后应只有 patch 涉及的文件被改
```

---

## 6. 回溯 / 回滚方法

```bash
# 回到升级前的 my_v154
cd "$SRC"
git checkout my_v154                          # 分支仍在，未被删除
git checkout backup/my_v154-20261212-172743   # 或直接回到备份 tag 的精确状态

# patch 集回滚到旧提交
cd "$PATCHSET"
git checkout 9c8efe9                          # 回到升级前的 patch 集 HEAD
```

> `git checkout` 某 tag 会进入 detached HEAD；要基于它继续开发，`git checkout -b <新分支> <tag>`。

---

## 7. 常见坑

1. **裸 `gclient sync` 会重置 src 到 origin/main** —— 务必用 `--revision src@<tag>`。
2. **不备份就 sync 有丢改动风险** —— 每次先打 `backup/*` tag。
3. **`apply.sh` 不传 src 路径会失败** —— 本机目录结构下默认推导路径不存在。
4. **跨版本增量编译不可靠** —— 必须全量重编。
5. **旧 patch 直接复用会大面积 `--check` 失败** —— 属正常现象，逐个修漂移即可。

---

## 附录 A. 154 → 159 首次探索结果（2026-12-12）

> 基于 `159.0.8154.104`（sha `816c8d944e272002cdb14c394cb489b19f8f1e13`），
> 用隔离 worktree `~/chromium/chromium-latest/worktree-159` 做 `git apply --check`（dry-run）评估。

### 结论速览

| patch | 状态 | 说明 |
|-------|------|------|
| `cross/05-startup-window-license-gate.patch` | ✅ 干净 | 直接可用 |
| `cross/06-remove-no-sandbox-banner.patch` | ✅ 干净 | 直接可用 |
| `cross/07-remove-google-api-keys-banner.patch` | ✅ 干净 | 直接可用 |
| `cross/01-clearcote-base.patch` | ❌ 漂移 | `BUILD.gn:850`、`chrome_browser_main.cc:36`、`browser_main_loop.cc` |
| `cross/02-r0-license-start-hardening.patch` | ⚠️ 假阳性 | 依赖 01 引入 `r0_license_monitor.cc`，按序 apply 后存在 |
| `cross/03-fingerprint-license-gate.patch` | ❌ 漂移 | `chrome_content_browser_client.cc:1528`（另有 02 同款假阳性） |
| `cross/04-fatal-exit-delay-testing-aid.patch` | ⚠️ 假阳性 | 依赖 01 引入 `r0_license_monitor.cc` |
| `cross/08-silent-logs-and-platform-fp.patch` | ❌ 漂移 | `BUILD.gn:858`、`chrome_browser_main.cc:37` |
| `cross/09-canvas-roundtrip-and-device-memory-ch.patch` | ❌ 漂移 | `client_hints.cc:238`、`html_canvas_element.cc:1468` 等 8 个 canvas 文件 |
| `cross/10-cdp-detection-evasion.patch` | ❌ 漂移 | `render_process_host_impl.cc:32`、`v8/.../flag-definitions.h`（v8 属 DEPS 依赖，见下） |

### 关键结论

1. **3 个 patch 零漂移**（05/06/07），其余需修漂移，漂移点集中在
   `BUILD.gn`、`chrome_browser_main.cc`、`chrome_content_browser_client.cc`、
   `client_hints.cc`、canvas 系列文件——与第 5 节"高频漂移区"预测一致。
2. **`v8` 不在 chromium/src 仓库里**（是 DEPS 独立依赖，gclient 拉取）。
   因此 worktree 里的 dry-run **无法评估 10 补丁对 v8 的改动**，
   该 hunk 必须等 `gclient sync` 拉到完整依赖后再验证。
3. **02/04 的 `No such file` 是假阳性**：它们改的是 01 引入的新文件
   `r0_license_monitor.cc`，独立 `--check` 时文件尚未创建；按序 apply 即可。
4. **`UPSTREAM_REVISION` 旧值 `325cea97…` 已失效**（两仓库均无该对象），
   真实 base 是 `16cfddeee38f7`（154.0.8033.0）。

### 目录结构（2026-12-12 已重构）

探索用的 worktree 已删除；目录已重构为三目录结构：

```
~/chromium/
├── chromium-latest/     # 原 chromium154，承载 154→159 及后续版本同步
├── chromium-patches/    # 原 ChromiumPatchSets，patch 集私有仓库
└── leakdig/
```

> 正式升级请回到第 3 节流程：`gclient sync --revision src@159.0.8154.104` 会拉到完整依赖
> （含 v8），届时对每个漂移 patch 逐个修冲突并重新导出。
