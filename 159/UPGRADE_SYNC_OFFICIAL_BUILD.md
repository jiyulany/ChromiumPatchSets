# Chromium 大版本增量升级与官方基线编译（不重新克隆）

> 实测路径：154.0.8033.0 → 159.0.8154.105（macOS arm64、Linux x64）。
> 目标：160 / 161 换参数复用同一流程。只升级官方源码与依赖环境，
> 自定义 patch 在官方基线编译通过后再单独应用（见文末「后续步骤」）。
>
> 实测完成（2026-12-16）：官方 159 无 patch 构建成功，最终一轮耗时
> 1h26m56s，`Build Succeeded: 22741 steps`。产物 `Chromium.app` 约 383 MiB，
> `Info.plist` 版本为 `159.0.8154.105`；未做运行测试。
>
> Linux x64 实测完成（2026-12-18）：官方 159 无 patch 构建成功，耗时
> 1h19m46.78s，`Build Succeeded: 58101 steps`，`BUILD_EXIT=0`；产物
> `out/Official159/chrome --version` 为 `159.0.8154.105`。随后 17 个通用
> src 补丁和 1 个 V8 补丁重建、定制版增量续跑及 zip 打包均通过，详见
> `MIGRATION_154_TO_159.md` 第 10 节；功能测试未执行。

## 0. 约定

| 项 | 值 |
|---|---|
| 工作根目录 | `/Volumes/HIK/chromium/chromium-latest/` |
| 主仓库 | `src/`（gclient 管理，origin = chromium.googlesource.com） |
| 159 精确基线 | `6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e` |
| 159 v8 DEPS 基线 | `ac27cdef9f6b34eb0df0842974001cc4fcca4dbc` |
| 代理 | `http://127.0.0.1:7897`（本机；不可用时先 `curl -x ... -I` 验证） |
| 官方构建输出 | `src/out/Official<major>/`（**不覆盖**历史 `out/Default`、`out/x64`） |
| patch 维护分支 | `custom-<major>` |

## 1. 一次性归档旧版本工作区（只留引用，不再维护旧版）

```bash
cd src
git switch -c archive/154-working-tree
git add -A && git commit -m "archive: 154 working tree before 159 upgrade"
git switch -            # 回到原分支，工作区已干净
```

v8 是独立仓库，如有改动先 `git -C src/v8 diff > /tmp/v8-backup.diff`。

## 2. 获取新基线（两种策略，按网络稳定性选择）

**A. 完整分支（网络好时）**

```bash
git fetch --progress origin \
  refs/branch-heads/8154:refs/remotes/origin/branch-heads/8154
```

**B. 浅抓取精确基线（推荐，数据量约 1/4，断点风险低）**

```bash
git fetch --depth=1 --progress origin 6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e
```

> 154→159 实测：完整分支 1.29 GiB 在收尾被截断（`offset beyond end of
> packfile` / `SHA1 mismatch`），残留 `tmp_pack_*` 无法抢救，直接删除换
> 浅抓取成功。后续维护需要完整历史时可 `git fetch --unshallow` 回补。

## 3. 建分支并同步依赖

```bash
cd src
git switch -c custom-159 6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e
cd ..
gclient sync --revision src@6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e --nohooks
gclient runhooks
```

**本次实测踩过的坑**：

1. **gclient rebase 陷阱**：如果当前分支不是已经位于目标基线，`gclient
   sync` 会尝试把本地分支 rebase 过去并可能冲突。务必先 `git switch -c
   custom-<major> <base>` 再 sync；已冲突则 `git rebase --abort`。若日志为
   `already a rebase-merge directory`，同样先确认 `HEAD` 和未提交改动，再
   abort 残留 rebase，不要盲目反复 sync。
2. **代理**：git 走 `http.proxy` 配置；gclient 的 cipd/vpython 走环境变量。
   两者都要给：
   ```bash
   git config http.proxy  http://127.0.0.1:7897
   git config https.proxy http://127.0.0.1:7897
   export HTTPS_PROXY=http://127.0.0.1:7897 HTTP_PROXY=http://127.0.0.1:7897
   export https_proxy=$HTTPS_PROXY http_proxy=$HTTP_PROXY
   export NO_PROXY=127.0.0.1,localhost no_proxy=$NO_PROXY
   export DEPOT_TOOLS_UPDATE=0   # 跳过 depot_tools 自更新，减少干扰
   ```
   首次运行 cipd/vpython 自举可能 10~30 分钟无输出，属正常下载，不要并发
   跑多个 gclient（会抢同一把 cipd 锁）。
3. **沙箱 EISDIR 与残缺克隆**：新增依赖克隆后清理空 `_gclient_*` 临时目录时，
   沙箱 broker 可能报 `IsADirectoryError`。每轮失败后可仅对
   `find src -name '_gclient_*' -type d -empty` 找出的目录执行 `rmdir`，再重新
   sync。**不能只依赖重试**：本次 sync 最终虽返回成功，但四个曾中断的依赖中
   有三个仍只有 `.git`，处于 `No commits yet` / 无 `HEAD` 状态，导致后续构建
   缺文件。先从对应 `DEPS` 找到精确提交，再恢复检出，例如：
   ```bash
   git -C src/third_party/safeint/src rev-parse --verify HEAD
   git -C src/third_party/safeint/src checkout --detach \
     72f0745e26091af6d1186fd91426377f16688ba7
   test -f src/third_party/safeint/src/SafeInt.hpp
   ```
   159 实测还需同样恢复 `ml_drift/src`（`7483ad8a5181b220a19bcc20ec02dbe9c040c100`）
   和 `openscreen/src/third_party/simple_dns/src`
   （`5c7ec98798d7c9f7d76df7aa3bbe754913ff5159`）；`openh264rs/src` 最终应位于
   `2449f95940a399df7dc6369b71341b7588dfda8c`。这些提交只对当前 159 基线有效，
   160/161 必须重新读取各自 `DEPS`，不要照抄。
4. **v8 本地修改会阻止 sync**：旧 CDP 改动先 `git -C src/v8 diff --binary`
   备份，再用 `git -C src/v8 stash push` 归档；官方基线验证阶段不要带入这些
   修改。本次旧差异与 `/tmp/v8-cdp-154-backup.diff` 完全一致，并另存于 v8
   `stash@{0}`。
5. **沙箱 broker 中途不可用**：若大量步骤同时 `exit=13` 且日志为
   `Brokered program policy check unavailable`，不是 C/C++ 编译错误。关闭
   CodeBuddy/WorkBuddy 的「IDE 设置 → 安全中心 → 沙箱安全」后，从同一输出目录
   增量续跑即可；本次采用此方法后构建成功。

## 4. 官方基线编译（无 patch，独立输出目录）

```bash
cd src
mkdir -p out/Official159
cat > out/Official159/args.gn <<'EOF'
is_debug = false
is_official_build = true
is_component_build = false
symbol_level = 0
ffmpeg_branding = "Chrome"
is_component_ffmpeg = false
chrome_pgo_phase = 0
proprietary_codecs = true
EOF
gn gen out/Official159
autoninja -C out/Official159 chrome
```

- 参数沿用旧版 `out/Default/args.gn`，**去掉** `r0_license_silent_logs`
  （该 arg 由 patch 引入，官方源码未声明）。
- 必须从 `src/` 源码根目录运行 `gn gen out/Official159`；从上一级运行会报
  `Can't find source root`。macOS 本次生成 37406 个 targets；Linux 为 37360 个。
- 不覆盖历史 `out/Default`、`out/x64` 产物。
- 中断后直接重复 `autoninja` 命令即可增量续跑，不要清理输出目录。
- macOS 不启动应用即可核验版本：
  ```bash
  test -x out/Official159/Chromium.app/Contents/MacOS/Chromium
  /usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' \
    out/Official159/Chromium.app/Contents/Info.plist
  ```
- Linux 使用：
  ```bash
  test -x out/Official159/chrome
  out/Official159/chrome --version
  ```
  两端实测均输出 `159.0.8154.105`；构建日志同时应包含 `build finished` 和
  `Build Succeeded`，且没有 `FAILED:`。

## 5. 160 / 161 复用

替换三处即可：目标 `refs/branch-heads/<id>`、精确基线 commit、
输出目录 `out/Official<major>`。自定义 patch 侧建议沿用
`git rebase --onto <new-base> <old-base> custom-<old-major>`，或按
`ChromiumPatchSets/<major>/series/` 用 `git am --3way` 重建（Windows 端
159 已验证 22 补丁无冲突）。

## 6. 后续步骤（官方基线通过后）

1. 在 `custom-159` 上按 `series/src/common.series` 顺序 `git am --3way`
   17 个通用补丁。Windows 再应用 `windows.series`，macOS 再应用 `mac.series`；
   Linux 不需要额外平台补丁。
2. 在 V8 `ac27cdef` 基线上按 `series/v8/common.series` 应用已导出的 159
   CDP 补丁，不要直接套用 154 diff，也不要把 src 的 V8 gitlink 纳入提交。
3. 154 的 Linux install identity 与 macOS install identity 均已包含在通用补丁
   `r0-license-complete-159-platform-support` 中，不得重复应用旧平台补丁。
4. macOS 品牌图标：`154/branding/generate_icons_macos.sh` 需确认 159
   资源路径后重新生成。
