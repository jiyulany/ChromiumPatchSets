# Chromium 154 → 159 实际迁移记录

> 记录日期：2026-12-15
>
> 状态：源码迁移、Release 编译、未授权基线回归、Canvas 修复、v2 租约端点切换和 22 个补丁的干净重建均已验证。v2 完整续期未自动验收，由用户自行运行测试；完整功能注册表尚未全量验收，Linux/macOS 也未构建验证。

## 1. 固定版本和提交

| 项目 | 值 |
|---|---|
| 旧 Chromium | `154.0.8033.0` |
| 旧 `src` 官方基线 | `bbbfd22b56d9df22e578e9faf55b286714b7303c` |
| 154 原始自定义提交 | `325cea974198c8a6ecd931598856c0a63ec8c230` |
| 154 工作区快照 | `bf6849b8c30f95fedbe908becac86bf643e7d8c9` |
| 154 规范化分支 | `prepare/clearcote-154` |
| 154 规范化 tip | `1502d71bda09e202c18429b35fd4e82488d3e3d6` |
| 154 规范化提交数 | 16：1 个原始大提交 + 15 个整理提交 |
| 新 Chromium | `159.0.8154.105` |
| 新 `src` 官方基线 | `6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e` |
| 当前开发分支 | `custom-159` |
| 当前自定义 tip | `8b2b25c9c3a3c99a203a334de16c125906b4541d` |
| 当前自定义提交数 | 22 |
| 当前 tracked 源码 tree | `e2fb7f9d887ad0b39be523c0d455bf9126685830` |
| 159 DEPS 的 V8 基线 | `ac27cdef9f6b34eb0df0842974001cc4fcca4dbc` |

以上 SHA 是复现依据。分支名和 Chromium major 版本号不能代替精确 commit。

## 2. 154 先整理成可重放历史

迁移不是把 `154/*.patch` 直接覆盖到 159，而是先收编旧版真实状态：

1. 保留 `clearcote-154` 原始分支。
2. 从原始提交 `325cea...` 创建 `prepare/clearcote-154`。
3. 先将旧工作区剩余修改保存为快照 `bf6849b8c30f9`，避免遗漏 tracked/untracked 内容。
4. 对照 `patchsets/154/cross`、`windows` 和旧工作区，把需要保留的功能整理成线性提交。
5. 最终规范化 tip 为 `1502d71bda09e`，共 16 个自定义提交。
6. 每个整理提交尽量带稳定 `Patch-Key`，公共功能和 Windows 专属功能分开。
7. V8 单独整理，不把 V8 文件或 gitlink 混入 `src` 提交。

154 的整理结果已经与实际工作区做过 tree 对照。后续 160/161 不应再从 154 原始大提交重新开始，而应使用最近一个已验证版本的自定义分支。

## 3. 将 154 提交 Rebase 到 159

实际迁移输入是 `prepare/clearcote-154`，不是仅有原始大提交的 `legacy/clearcote-154`。

在 `f:\chromium\chromium-latest\src` 中，核心操作等价于：

```powershell
$OldBase = 'bbbfd22b56d9df22e578e9faf55b286714b7303c'
$NewBase = '6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e'
$OldTip = '1502d71bda09e202c18429b35fd4e82488d3e3d6'

# 将旧仓库的规范化分支引入新主仓库，使用独立引用。
git fetch "f:/chromium/chromium154/src" "prepare/clearcote-154:refs/remotes/legacy/prepare-clearcote-154"

# 确认输入引用正是已整理的 154 tip。
git rev-parse refs/remotes/legacy/prepare-clearcote-154
# 应等于 1502d71bda09e202c18429b35fd4e82488d3e3d6。

git switch -c migrate/src-154-to-159 refs/remotes/legacy/prepare-clearcote-154
git rebase --onto $NewBase $OldBase
```

Rebase 完成后，16 个提交被重放到 159 基线，迁移分支 tip 为 `09ea303b5f0835d3c9465b85b6db95f759b7eea4`。随后增加：

- `43431d5b4bd1c60f7762b80381b2e0d8768700ed`：补齐 159 的 Windows/Linux/macOS 平台支持。
- `4df960f3e16859817fee6b72267a0e6309fa689c`：适配 Content GN。
- `8a7805671a0efaea51736628a2ab02c06601a079`：适配 ICU locale API。
- `b701a02438076c15622a1bba13b21feedab73feb`：删除已失效头文件引用。

最初从 `43431d5...` 建立 `custom-159` 并提交后三项适配，形成 20 个自定义提交。之后增加 `16d9dd64501515cbe4187d4ae35567265b2e5587` 修复 Canvas 读回稳定性，再增加 `8b2b25c9c3a3c99a203a334de16c125906b4541d` 切换 v2 租约端点，当前共 22 个自定义提交。

## 4. 159 的语义和编译适配

### 4.1 Content 构建文件

Chromium 159 已改变相关模块依赖和公开头文件布局，旧补丁不能原样保留：

- 删除 `content/browser/BUILD.gn` 中已失效的 `first_party_sets` 相关条目。
- 将 `fingerprint_authorization.h` 的构建归属调整到 `content/public/browser/BUILD.gn`。
- 不能只为了让 GN 通过而随意删除授权接口；需保持 Browser/Renderer 的授权门控调用链完整。

### 4.2 ICU locale 覆盖

旧 ICU 接口在 159 已不适用，改为：

- `GetLanguageTagFromString()` 解析配置语言。
- 无效输入使用 `GetKnownLanguageTag("en-US")` 回退。
- 通过 `SetDefaultIcuLocale()` 更新 ICU 默认 locale。
- `FingerprintManager` 作为受控 setter-key 调用方接入 `base/i18n/icubridge/default_icu_locale.h`。

语言覆盖使用配置中的第一种语言，同时更新主线程和 Worker V8 isolate；没有成功 R0 授权时必须保持官方行为。

### 4.3 已删除的上游头文件

`chrome/browser/renderer_preferences_util.cc` 中旧 include：

```text
content/public/browser/reduce_accept_language_utils.h
```

在 159 已不存在且该 include 不再需要，删除后编译和链接通过。不能用旧版本头文件复制回新版源码的方式修复。

## 5. 编译过程和故障处理

构建入口：

```bat
f:\chromium\chromium-latest\build_chrome.bat
```

首次完整 Release 构建使用 `-j 16`，当时最后一次增量结果：

```text
15m37.42s Build Succeeded: 2422 steps - 2.58/s
```

Canvas 修复后使用 `-j 28` 再次构建，增量结果为 `1m30.01s Build Succeeded: 48 steps`。v2 租约端点切换后继续通过同一 BAT 构建，结果为 `1m46.23s Build Succeeded: 6 steps`。最新产物：

- `src/out/Release/chrome.exe`
- 版本：`159.0.8154.105`
- 时间：`2026/12/14 00:03:58`

实际遇到的问题：

| 问题 | 原因和处理 |
|---|---|
| 32 并发触发 `LLVM ERROR: out of memory` | 出现在官方 `quota_manager_host.cc` 编译，先降到 16 后成功。后续 28 并发的 Canvas 增量构建已成功。 |
| RC 报 `FileNotFoundError: [WinError 2]` | 沙箱阻止 `reg.exe`，导致 SDK 环境生成不完整；在沙箱外重新生成 `out/Release` 后 RC 和完整构建通过。 |
| 缺少 `reduce_accept_language_utils.h` | 159 已移除该头文件；删除无用 include，而不是恢复旧文件。 |
| 浏览器未关闭时生成 V8 snapshot 失败 | `WriteFile of 714024 snapshot has failed` 是运行文件被占用；关闭测试浏览器后重新执行同一 BAT，48 steps 构建成功。 |
| Node 测试脚本最初有语法/模块问题 | 属于测试脚本问题，最终使用 `.cjs` 完成测试，没有因此修改 Chromium 源码。 |

## 6. 运行时验证状态和限制

### 已自动验证

使用明显的测试配置但不提供有效 R0 授权，配置运行与基线运行的 11 项对照全部一致：

- 导航和子资源 `Accept-Language`。
- 主线程与 Worker 的语言、Intl locale。
- `navigator.hardwareConcurrency` 和 Device Memory。
- Canvas hash。
- DNT。
- V8 console 探针。

这证明未授权路径没有提前应用配置，并保持官方 Chromium 行为。

### Canvas 授权验证和修复

用户提供的 `browserscan_canvas_unstable_rebuild.html` 在旧二进制中稳定复现：第一次 `toDataURL()` 长度为 `12362`，第二、第三次为 `12358`。直接连续 `getImageData()` 也有 150 个字节差异，而 `willReadFrequently: true` 下差异为 0。

根因是第二次读回触发 GPU→CPU 回退，透明文字像素的反预乘舍入发生变化。修复是在 Canvas 指纹启用时保持原读回后端；未授权或未启用 Canvas 指纹时仍执行官方回退逻辑。源码提交为 `16d9dd64501515cbe4187d4ae35567265b2e5587`。

修复后验证结果：

- 还原页显示 `stable`，默认 GPU 路径连续 5 组均为 `12362 → 12362 → 12362`。
- 默认 GPU 路径连续 `getImageData()` 的像素差异均为 0。
- `willReadFrequently: true` 的 CPU 路径重复编码一致。
- OffscreenCanvas 连续 `getImageData()` 差异为 0，两次 `convertToBlob()` 的大小和 SHA-256 完全一致。
- 无配置页面为 `12342 → 12342` 且显示 `stable`；授权配置为 `12362 → 12362`，说明噪声仍生效且输出稳定。
- 修复后的未授权 11 项对照全部通过，Canvas hash 仍与官方基线一致。

完整功能注册表和 Linux/macOS 仍未全量验证。R0 是唯一授权路径，不恢复 JWT。测试 BAT 和配置不得提交真实 API Key 到公共补丁仓库。

### R0 v2 租约端点

提交 `8b2b25c9c3a3c99a203a334de16c125906b4541d` 将启动和续期入口分别切换为 `start-v2` 与 `alive-v2`，`end` 继续共用原地址。v2 默认心跳为 300 秒，客户端加入 ±15% 抖动，实际约为 255–345 秒；成功续约后的租约最长有效 900 秒。服务端响应值和通过 Ed25519 验签的 token 到期时间仍是调度依据。

本次没有修改心跳算法、失败重试、alive 幂等请求体、拒绝后的 fatal 行为或授权门控；159 特有的普通/OTR Profile `Accept-Language` 授权后刷新逻辑完整保留。真实请求的 NetLog 冒烟检查观察到了 `start-v2` 和正常退出时的 `end`，但测试窗口在首次 `alive-v2` 前结束，因此完整续期未自动验收，后续由用户自行运行测试。

## 7. 本目录补丁内容和重建证据

```text
159/
├─ patches/src/common/       # 17 个通用 src 提交
├─ patches/src/windows/      # 5 个 Windows 专属提交，含二进制图标
├─ series/src/common.series
├─ series/src/windows.series
├─ manifest.json
└─ MIGRATION_154_TO_159.md
```

补丁由 Git 提交使用 `git format-patch --binary --full-index` 导出。不包含：

- `src/v8` gitlink 变化；
- `third_party/dav2d/`；
- `third_party/emoji-segmenter/upstream/`；
- `third_party/jsoncpp/src/`；
- 测试 BAT 中的凭据和本机 Profile。

验证时在独立 worktree 的精确官方基线 `6bec2fc...` 上，先逐行读取 `common.series`，再读取 `windows.series`，对每个条目执行 `git am --3way`。22 个补丁全部无冲突应用。

验证结果：

| 项目 | 值 |
|---|---|
| 验证分支 | `verify/patch-rebuild-159-v2` |
| 重建 tip | `6f2da5c02dcd98ae171a54657d1d937d47e83566` |
| 重建提交数 | 22 |
| 重建 tree | `e2fb7f9d887ad0b39be523c0d455bf9126685830` |
| 与 `custom-159` tree 比较 | 完全一致 |

common/Windows 分组应用会改变不同平台提交的相对顺序，因此重建 commit SHA 与 `custom-159` 不同；最终 tracked tree 相同才是本次等价性判断依据。

## 8. 后续版本迁移要求

Canvas 修复和 v2 租约端点切换均已作为独立源码提交导出，并完成编译和完整补丁重建。后续 160/161 应从 `8b2b25c9c3a3c99a203a334de16c125906b4541d` 或更新的已验证 159 tip 迁移，不再使用旧的 20/21 提交检查点，也不从 154 原始大提交重新开始。

迁移后必须重复 Canvas 默认 GPU、CPU、OffscreenCanvas 和未授权基线测试，确认新版没有重新引入读回后端切换导致的不稳定；同时验证 `start-v2`、`alive-v2`、`end` 请求及服务端 300 秒心跳的抖动调度。

## 9. macOS 159 补丁适配与构建（2026-12-17）

在 macOS arm64 的精确官方基线 `6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e`
上，按 `common.series` 逐个执行 `git am --3way`，17 个通用补丁全部无冲突应用。
154 的 `mac/01-install-identity-mac.patch` 已包含在通用补丁
`r0-license-complete-159-platform-support` 中，不得重复应用。

额外完成并导出：

- `patches/src/mac/0001-macos-add-worker-id-dock-badge.patch`：将 154 的 Dock
  工号角标适配到 159 当前 `dock_icon.mm` 方法布局，src 提交为
  `4ed9ab17a2d7de9e0d55936f901cf0baba9111b0`；对应清单位为
  `series/src/mac.series`。
- `patches/v8/common/0001-fingerprint-adapt-CDP-overrides-to-Chromium-159.patch`：
  在 v8 `ac27cdef9f6b34eb0df0842974001cc4fcca4dbc` 上无冲突恢复三段 CDP
  修改，v8 提交为 `39aa04afc4d6827cadee76804fff75632a74fd8e`；对应清单为
  `series/v8/common.series`。src 的 v8 gitlink 仍不提交。

按用户要求直接在 `src/out/Official159` 覆盖构建补丁版本，参数沿用官方构建并
恢复 `r0_license_silent_logs = false`，未改动 `out/Default` 或 `out/x64`。
首次增量构建因对话中断而收到 signal（917 done、0 failed），随后从同一目录
续跑，最终结果为：

```text
17m19.49s Build Succeeded: 723 steps - 0.70/s
```

产物为 `src/out/Official159/Chromium.app`，`Info.plist` 版本为
`159.0.8154.105`，实际 Chromium Framework 于 2026-12-17 01:35:04 +08:00
重新链接。此次只验证补丁应用、编译、链接和版本，未启动浏览器，未执行 Keychain、
Dock 角标、CDP、授权、Canvas 或续期功能测试。

## 10. Linux x64 159 补丁重建、构建与打包（2026-12-18）

### 10.1 官方基线与补丁完整性

Linux/WSL 工作区使用与 Windows/macOS 相同的精确官方基线
`6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e`，V8 为
`ac27cdef9f6b34eb0df0842974001cc4fcca4dbc`。依赖同步和 hooks 完成后，
先在无自定义 patch 的 `out/Official159` 构建官方基线：

```text
1h19m46.78s Build Succeeded: 58101 steps - 12.14/s
BUILD_EXIT=0
Chromium 159.0.8154.105
```

随后按 `series/src/common.series` 顺序以 `git am --3way` 应用 17 个通用补丁，
全部无冲突；按 `series/v8/common.series` 应用 1 个 V8 CDP 补丁。重建结果为：

| 项目 | 值 |
|---|---|
| src HEAD | `04aeff3dd9f0f2223efd9849b28c8ff2fdb2e17d` |
| src tracked tree | `092da1f4d209154d991f18c2b795ca1696c81823` |
| src 通用提交数 | 17 |
| V8 HEAD | `2819a07eb7743cac18dfbe49d0b30420eaf26e5f` |
| V8 自定义提交数 | 1 |

Linux 只应用通用补丁，不与包含 Windows/macOS 专属提交的完整快照 tree 比较。
审计时 src 除预期的 V8 gitlink 外没有 tracked 工作区改动，V8 工作区干净，
因此本次没有需要新增导出的 Linux 源码 patch。

154 的 `linux/03-install-identity-linux.patch` 已并入通用补丁
`0001-r0-license-complete-159-platform-support.patch`，包含 Linux 身份文件、
`BUILD.gn` 平台分流和 `linux-x64`/`linux-arm64` 标识。154 与 159 的
`install_identity_linux.cc` 仅有格式差异，不得重复应用旧 Linux 补丁。

### 10.2 定制版构建

应用补丁后恢复 `r0_license_silent_logs = true`，重新执行 `gn gen` 成功。
首次定制版构建因电脑意外关机中断；确认原进程消失后从同一输出目录增量续跑，
没有清理输出或重新克隆：

```text
3m33.84s Build Succeeded: 85 steps - 0.40/s
CUSTOM_BUILD_EXIT=0
Chromium 159.0.8154.105
```

最终产物为 `src/out/Official159/chrome`，大小 `556358880 bytes`，于
2026-12-18 20:17:06 +0800 重新链接。历史 `out/Default` 未覆盖。

### 10.3 Linux 运行与打包工具验证

工作区辅助脚本 `run.sh`、`package.sh`、`test.sh` 默认输出目录已切换为
`out/Official159`；新增 `run_no_fingerprint.sh`，通过 `run.sh
--no-fingerprint` 完全省略 `--fingerprint-config`，并使用独立 profile。
这些脚本属于 `chromium-latest` 工作区工具，不进入 Chromium src patch series。

`package.sh` 默认同时构建 `chrome` 和 `chrome_sandbox`。sandbox 增量构建为
`Build Succeeded: 3 steps`；zip 的 CRC、关键运行时文件、可执行权限、包内
安装脚本语法、VERSION 和 159 命名均通过。产物为：

```text
dist/chromium159-159.0.8154.105-linux64-unstable.zip
sha256: a7b361f0c9e784c5b09f3760f8bd1169c715d2e2e88ef17255c8d52527ae363e
```

打包仍明确告警并跳过未生成的 `chrome_management_service`、
`PrivacySandboxAttestationsPreloaded/` 和 `extensions/`。本次未执行需要 root
的安装测试，也未启动浏览器执行授权、未授权基线、Canvas、CDP 或 v2 完整续期
功能测试；这些项目不能由编译和打包成功推定为通过。
