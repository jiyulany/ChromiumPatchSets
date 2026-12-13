# Chromium 自定义提交 Rebase 升级操作手册

> 本文根据 Chromium 154 → 159 的实际迁移经验改写，不再是“仅用于评审、命令未执行”的草案。
>
> 本次详细记录和已验证补丁见 `159/MIGRATION_154_TO_159.md` 与 `159/`。后续迁移到 160、161 或其他官方快照时，按本文流程执行。

## 1. 核心原则

**当前自定义 Git 提交是事实源，官方精确 commit 是基线，`git rebase --onto` 负责迁移，版本目录中的 patch/series/manifest 是可重建交付物。**

不要直接把一批旧 `.patch` 文件 `git apply` 到新版本，再把修复留在工作区。那样没有线性提交历史，下次升级仍要重新拆补丁和排查来源。

当前职责：

- 唯一持续开发目录：`f:\chromium\chromium-latest\src`。
- 补丁归档仓库：`f:\chromium\patchsets`。
- 当前 159 分支：`custom-159`。
- 后续版本：从最近一个已验证分支创建 `custom-160`、`custom-161`。
- 旧版本源码目录仅作归档和只读核对，不继续开发、编译或整树复制。
- 每个 major 的 `patchsets/<major>/` 是该版本的归档交付物，不是另一套独立维护的事实源。

## 2. 159 已验证的检查点

| 项目 | 值 |
|---|---|
| 159 官方基线 | `6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e` |
| `custom-159` tip | `16d9dd64501515cbe4187d4ae35567265b2e5587` |
| 自定义提交数 | 21 |
| tracked 源码 tree | `f052b3bbd057a76ef5aa711c6ee8fb497031e0a3` |
| Chromium 版本 | `159.0.8154.105` |
| Release 构建 | 成功，Canvas 修复增量构建为 48 steps |
| 补丁干净重建 | 21 个补丁全部应用成功，tree 与 `custom-159` 一致 |
| 未授权对照测试 | 11 项通过 |
| Canvas 验证 | 默认 GPU、CPU、OffscreenCanvas 重复读回和编码均稳定 |

Canvas 已知问题已修复并完成运行时回归；完整功能注册表仍不是全量验收状态。后续 160 应从当前已修复的 159 tip 迁移，不再从 154 原始提交开始。

## 3. 版本归档结构

以 159 为例：

```text
f:\chromium\patchsets\
├─ REBASE_MIGRATION_PLAN.md
├─ registry\features.json
├─ repositories.json
├─ 154\                         # 旧版历史资产
└─ 159\
   ├─ patches\src\common\       # 16 个通用提交
   ├─ patches\src\windows\      # 5 个 Windows 专属提交
   ├─ series\src\common.series
   ├─ series\src\windows.series
   ├─ manifest.json
   └─ MIGRATION_154_TO_159.md
```

160/161 使用相同结构。规则：

1. patch 必须从已验证 Git 提交重新导出，不以手工编辑 patch 作为开发方式。
2. series 是唯一应用顺序，不能靠目录枚举或 `*.patch` 猜顺序。
3. manifest 必须记录官方 base、自定义 tip/tree、提交数、DEPS 子仓库版本和真实验证状态。
4. 二进制资源必须使用 `git format-patch --binary --full-index`。
5. 不提交 API Key、本机 Profile、测试日志或其他凭据。
6. 不把 V8 gitlink 或已确认的 gclient 依赖目录混入 `src` 补丁。

## 4. 本次 154 → 159 的实际路径

### 4.1 先整理旧版，而不是直接应用旧 patch

154 的实际状态包括：

- 官方基线：`bbbfd22b56d9df22e578e9faf55b286714b7303c`。
- 原始大提交：`325cea974198c8a6ecd931598856c0a63ec8c230`。
- 工作区快照：`bf6849b8c30f95fedbe908becac86bf643e7d8c9`。
- 规范化分支：`prepare/clearcote-154`。
- 规范化 tip：`1502d71bda09e202c18429b35fd4e82488d3e3d6`。

先在旧分支保存工作区快照，再对照 `154/cross`、`154/windows` 和旧工作区整理成 16 个线性提交。这个步骤保证 Rebase 输入完整，避免只迁移原始大提交而漏掉工作区功能。

### 4.2 将规范化提交引入新主仓库并 Rebase

```powershell
$OldBase = 'bbbfd22b56d9df22e578e9faf55b286714b7303c'
$NewBase = '6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e'

git fetch "f:/chromium/chromium154/src" "prepare/clearcote-154:refs/remotes/legacy/prepare-clearcote-154"
git switch -c migrate/src-154-to-159 refs/remotes/legacy/prepare-clearcote-154
git rebase --onto $NewBase $OldBase
```

16 个提交重放到 159 后，再增加 1 个平台支持提交和 3 个 Chromium 159 编译适配提交，最初形成 20 个提交。随后通过 `16d9dd64501515cbe4187d4ae35567265b2e5587` 修复 Canvas 读回后端切换导致的不稳定，当前共 21 个自定义提交。

### 4.3 本次必须做的语义适配

- Content GN：删除失效的 `first_party_sets` 条目，将 `fingerprint_authorization.h` 放到正确的 public browser 构建目标。
- ICU：使用 `GetLanguageTagFromString()`、`GetKnownLanguageTag("en-US")` 和 `SetDefaultIcuLocale()`，保留受控 setter-key 调用。
- Accept-Language：删除 159 已移除且不再需要的 `reduce_accept_language_utils.h` include。
- 授权行为：R0 是唯一授权路径；无授权时指纹和 HTTP `Accept-Language` 必须保持官方行为。

这些修改说明“Rebase 无冲突”并不等于“能够编译”或“功能正确”。

## 5. 后续 159 → 160 / 161 的复现流程

以下用 160 举例，161 只需替换版本和精确 SHA。

### 阶段 A：确认旧版本已经可迁移

先从 `159/manifest.json` 读取旧基线和已验证 tip，不使用记忆或分支名猜测：

```powershell
$OldBase = '<159 manifest 的 repositories.src.base_commit>'
$OldTip = '<完成 Canvas 修复并重新验证后的 159 downstream_tip>'
$NewMajor = '160'

git status --short
git merge-base --is-ancestor $OldBase $OldTip
if ($LASTEXITCODE -ne 0) { throw '旧官方基线不是旧自定义 tip 的祖先' }
git tag "archive/custom-159-before-160" $OldTip
```

检查 `git log --oneline $OldBase..$OldTip`：只能包含预期自定义提交，不应有意外官方 merge commit。

已知功能问题应先修复。工作区存在来源不明修改时先分类，不能用 `reset --hard`、`clean -fd` 或 gclient 强制选项掩盖。

### 阶段 B：固定新官方基线

```powershell
git fetch origin
$NewBase = '<审核后选定的新官方完整 SHA>'
git cat-file -e "$NewBase^{commit}"
```

要求：

1. 记录新基线对应的 Chromium 版本。
2. 从新基线的 `DEPS` 读取 V8 等子仓库 revision。
3. 检查官方是否新增等价功能、修改同一调用链或移除内部 API。
4. 使用 `git log -S`、`git log -G` 和路径日志辅助审计，但不能用 patch-id 或无冲突代替语义判断。

### 阶段 C：在同一主目录增量同步依赖

先保证所有自定义修改都有提交和归档。推荐在审核后的官方基线上同步依赖：

```powershell
git switch --detach $NewBase
gclient sync --nohooks --no-history
```

这是增量同步，不重新下载完整源码树。执行后核对：

- `src HEAD` 是否为目标基线；
- V8 等子仓库实际 HEAD 与 DEPS revision；
- 各定制子仓库的分支和工作区状态；
- 未跟踪内容是否属于已确认依赖。

如果定制子仓库被 sync 切回 detached 官方 revision，必须能从它自己的自定义分支恢复。V8 使用独立仓库、独立基线和独立 Rebase，不能把 `src` commit 当作 V8 commit，也不要把 V8 gitlink 混入 src patch。

### 阶段 D：创建新分支并重放自定义提交

```powershell
git switch -c custom-160 $OldTip
git rebase --onto $NewBase $OldBase
```

不要在新下游分支 `git pull` 或 merge 官方分支。Rebase 产生线性历史：

```text
160 官方基线 → 原自定义提交 1 → ... → 原自定义提交 N → 160 必要适配提交
```

冲突处理：

```powershell
git status
git diff --cc
git show --stat --oneline REBASE_HEAD
```

每次只处理当前提交，对照旧官方代码、原自定义改动和新官方代码。函数改名、文件移动和参数变化需要语义移植，不能机械选择 `ours`/`theirs`。只有确认上游已完整覆盖功能时才 `skip`，并记录证据。

### 阶段 E：审计迁移差异

```powershell
git range-diff "$OldBase..$OldTip" "$NewBase..HEAD"
git log --oneline "$NewBase..HEAD"
git diff --check "$NewBase..HEAD"
```

`range-diff` 中每个实质变化都应能解释为冲突修复、上游 API 适配或功能调整。历史大提交可能已有 trailing whitespace；应区分历史问题和本次新增问题，不要为了格式检查通过而混入无关重写。

### 阶段 F：编译和运行回归

通过 BAT 构建：

```bat
f:\chromium\chromium-latest\build_chrome.bat
```

当前脚本并发为 `-j 28`。编译内存不足时降低并发，不把 OOM 误判为源码错误；159 首次完整构建由 `-j 16` 完成，Canvas 修复的 48-step 增量构建也已由 `-j 28` 验证成功。

至少验证：

1. Headless 启动和正常页面加载。
2. 无 R0 授权时，配置存在也保持官方行为。
3. 有效 R0 授权后配置生效。
4. 普通及 OTR Profile 的网络上下文在成功租约后刷新。
5. 主线程与 Worker 的语言和 locale。
6. 导航及子资源 `Accept-Language`。
7. Canvas `toDataURL()`、`getImageData()` 和重复读取一致性。
8. WebGL、Audio、Screen、UA、Client Hints、DNT 等配置功能。
9. 配置启动与不指定指纹启动的对照结果。

任何未完成项在 manifest 写 `pending`、`partial` 或 `not_run`，不能写 `passed`。

### 阶段 G：导出 160 版本交付物

在空 staging 中导出：

```powershell
$NewTip = git rev-parse HEAD
git format-patch --binary --full-index -o <空 staging 目录> "$NewBase..$NewTip"
```

按 `Patch-Key` 和实际文件范围将提交归入 common/Windows 等目录，生成显式 series，并创建：

```text
160/patches/src/...
160/series/src/...
160/manifest.json
160/MIGRATION_159_TO_160.md
```

如果 common 与平台提交分组后改变应用顺序，必须实际验证最终 tree；不能假定换序没有依赖影响。

### 阶段 H：在干净基线上验证 patch 重建

创建独立临时 worktree，不污染主工作树：

```powershell
git worktree add -b verify/patch-rebuild-160 <临时目录> $NewBase
```

在临时 worktree 的 `src` 根目录中，严格按 common series、平台 series 的每一行逐个执行：

```powershell
git am --3way <对应 patch 完整路径>
```

然后检查：

```powershell
git rev-list --count "$NewBase..HEAD"
git diff --exit-code $NewTip HEAD
git status --short
```

要求提交数正确、`git diff` 无输出、工作区干净。分组重排后 commit SHA 可以不同，但最终 tracked tree 必须一致。验证完成后保留验证分支和结果，安全移除临时 worktree。

只有完成这一步，才能把 manifest 的 `patch_rebuild` 标为 `passed`。`git apply --check` 不能替代 `git am` 序列重建。

## 6. 本次故障速查

| 现象 | 已确认处理方式 |
|---|---|
| `LLVM ERROR: out of memory` | 159 在 32 并发编译官方 `quota_manager_host.cc` 时发生；降低并发后成功，不要先改官方源码。 |
| RC `FileNotFoundError: [WinError 2]` | 沙箱阻止 `reg.exe` 导致 SDK 环境不完整；在允许的环境重新生成 `out/Release`。 |
| 缺少 `reduce_accept_language_utils.h` | 159 已删除该上游头文件；删除无用 include，不回拷旧文件。 |
| Content GN 的 `first_party_sets` 依赖失效 | 按 159 模块布局调整 BUILD.gn，不保留旧依赖凑构建。 |
| ICU 旧接口编译失败 | 按 159 的 language tag 和默认 ICU locale API 适配，并保留无效语言 `en-US` 回退。 |
| 测试脚本 CommonJS/语法错误 | 先修测试工具；最终 `.cjs` 测试通过，不误改产品源码。 |
| Rebase/GN 成功但功能异常 | 继续做编译和运行时语义验证，检查官方是否改变或重复实现调用链。 |

## 7. 永久避免的做法

- 不维护多个 `src` 主开发目录，不从旧目录整树复制源码。
- 不重新完整下载 Chromium；使用固定基线和增量 `gclient sync`。
- 不仅迁移旧大提交而忽略未提交工作区。
- 不在自定义分支合并官方分支制造 merge commit。
- 不用强制 reset/clean/sync 掩盖不明修改。
- 不将 V8 gitlink、依赖目录、凭据或本机测试文件混入 src 补丁。
- 不把 Rebase、GN、编译或启动中的任何单项成功当作全部功能验收。
- 不在 Canvas 等已知问题尚未记录时宣称迁移完全通过。

## 8. 一句话流程

**固定旧 base/tip 并归档 → 审核并固定新官方 base → 增量同步 DEPS → `rebase --onto` 重放当前自定义提交 → 语义适配、编译和授权/未授权回归 → 导出 patch/series/manifest → 在干净基线上 `git am` 重建并比较 tree。**
