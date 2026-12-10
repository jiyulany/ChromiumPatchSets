# patchsets/154 — chromium 154 跨端 fingerprint patchset

## 状态

- **上游 HEAD**：`325cea974198c8a6ecd931598856c0a63ec8c230`
- **fingerprint commit**：`<见 commit history>`
- **当前实测 apply OK**：Windows / macOS（正式实现）/ Linux（正式实现）

## 结构

```
patchsets/154/
├── UPSTREAM_REVISION
├── README.md                                  ← 你正在看
├── apply.sh                                   ← Linux/macOS 一键 apply
├── apply.ps1                                  ← Windows 一键 apply
├── 000-clearcote-154-all.patch                ← 完整 snapshot (历史保留，
│                                              ⚠️ 不含 02~09 增量补丁的内容，
│                                              新端请用 apply.ps1/apply.sh)
│
├── cross/                                     ★ 三端都 apply
│   ├── 01-clearcote-base.patch                ← 11 文件 / 86581 bytes
│   │       (chromium 源码 + BUILD.gn + r0_license 6 个跨平台文件 +
│   │        chrome_browser_main.cc + browser_main_loop.cc,
│   │        删除 jwt_license/)
│   ├── 02-r0-license-start-hardening.patch    ← 1 文件 (2026-09-19)
│   │       r0_license_monitor.cc：
│   │       * 修复 api_key_ 在 StartLease() 前被清空的 bug
│   │         (服务端 400 被误报为 "temporarily unavailable")
│   │       * SetAllowHttpErrorResults(false→true)，4xx/5xx 可拿到 body
│   │       * OnStartResponse 按 net_error/http_status 分流：
│   │         网络错误/408/429/5xx → 退避重试；其他 4xx → 立即 fatal
│   │       * 非成功路径打印 start diagnostics 日志
│   │         (成功不打印 body，防 lease secret 泄漏)
│   ├── 03-fingerprint-license-gate.patch      ← 7 文件 (2026-09-20)
│   │       指纹授权门闩：r0 lease 验签成功前，--fingerprint-config 全部
│   │       被忽略（hook 退出逻辑只能得到原生指纹的 Chromium，无利用价值）
│   │       ※ render_process_host_impl.cc 的 hunk 已移至 cross/10
│   │         （该文件的完整功能块在 10 中携带，见下）
│   │       * 新增 content::IsFingerprintAuthorized() 门闩
│   │         (content/public/browser/fingerprint_authorization.h)
│   │       * r0_license_monitor.cc：验签成功后 SetFingerprintAuthorized()；
│   │         kInitStartDelay 3s→100ms、poll 2s→250ms，压缩未授权窗口
│   │       * 门控 4 处：renderer fingerprint-json 透传、User-Agent、
│   │         Accept-Language、DNT (RendererPreferences)
│   │       * 有意不门控（一次性早期消费者，门了会误伤正常用户）：
│   │         TLS persona (network service 随租约请求一次性启动)、
│   │         窗口尺寸钳制 (主窗口创建早于验签)
│   ├── 04-fatal-exit-delay-testing-aid.patch  ← 1 文件 (2026-09-21 重生成)
│   │       授权失败处理增强 + 测试辅助：
│   │       * HandleFatal 延迟 10 秒退出（kFatalExitDelay），可用
│   │         --r0-fatal-exit-delay-ms / R0_FATAL_EXIT_DELAY_MS 覆盖
│   │         (0..600000)，测试时无需重编译即可拉长观察窗口
│   │       * 新增 fatal_ 标志 + HasFatalError() 访问器（05 的首窗
│   │         失败释放依赖它）
│   │       * 验签成功补日志 "lease established ... gate is OPEN"
│   │       ⚠️ 发布前把 kFatalExitDelay 改为 0（心跳中途吊销也会多
│   │       存活这个时长，且此时门闩已开）。注意 05 依赖本补丁的
│   │       HasFatalError，不要直接删除本补丁。
│   ├── 05-startup-window-license-gate.patch   ← 1 文件 (2026-09-21)
│   │       首窗授权挂起（chrome_browser_main.cc）：
│   │       * 修复启动竞态：租约异步，首屏 renderer 此前抢在验签前
│   │         出生并终身原生指纹（实测 browserscan 首屏改机失效）
│   │       * 有 --fingerprint-config 且门闩未开时，挂起
│   │         browser_creator_->Start()，主 RunLoop 照常创建，
│   │         50ms 轮询直到门闩打开才建首窗 → 所有 renderer 必然
│   │         出生在授权后；hook 退出者在挂起期间连窗口都看不到
│   │       * HandleFatal（彻底失败）也释放挂起：门闩仍关闭，窗口
│   │         显示原生指纹浏览器，便于测试观察失败状态
│   ├── 06-remove-no-sandbox-banner.patch      ← 1 文件 (2026-09-29)
│   │       bad_flags_prompt.cc：从 kBadFlags 警告列表移除 kNoSandbox
│   │       （产品固定带 --no-sandbox 启动，"不受支持的命令行标记"
│   │       横幅是常驻噪声；其余危险标记警告保留）
│   ├── 07-remove-google-api-keys-banner.patch ← 1 文件 (2026-09-29)
│   │       infobar_utils.cc：移除 "缺少 Google API 密钥" infobar
│   │       触发块（本构建不配置 Google API key，横幅是常驻噪声）
│   ├── 08-silent-logs-and-platform-fp.patch   ← 8 文件 (2026-09-29)
│   │       授权日志编译期静默 + navigator.platform 指纹：
│           * 新增 r0_license/r0_log.h：R0_LOG/R0_PLOG 宏，gn 参数
│             r0_license_silent_logs=true（生产）时展开为
│             EAT_STREAM_PARAMETERS，日志字符串编译期从二进制移除，
│             逆向无法以日志文本定位授权逻辑；默认 false 测试不受影响
│           * r0_license 模块全部 LOG/PLOG 换成 R0_LOG/R0_PLOG
│             （monitor.cc 5 处 ERROR + 2 处 INFO，含 startup-hold 在
│             chrome_browser_main.cc 的 1 处 INFO）
│           * BUILD.gn：declare_args r0_license_silent_logs +
│             R0_LICENSE_SILENT define + sources 挂 r0_log.h
│           * 补收编：r0_license_monitor.h 的 HasFatalError() 声明
│             （04 重生成时漏收 .h）
│           * fingerprint_manager.{h,cc}：新增 PlatformConfig 与
│             platform_fp JSON 解析；navigator_base.cc：platform()
│             接入覆盖（配置 enabled 且非空时返回自定义值）
│           * 补收编 (2026-11-19)：start 阶段网络容错——代理/网络瞬断
│             时 start 可重试错误不再 3 次即退出，改为 60 秒容错窗口
│             （1s→2s→4s→8s 退避，封顶 10s），窗口内任意一次成功即
│             继续；整窗口无成功才 HandleFatal。服务端明确拒绝
│             （其他 4xx、valid=false）不放宽，仍立即退出
│           * 补收编 (2026-11-19)：r0 租约流量直连——专用 NetworkContext
│             （无 initial_proxy_config/proxy_config_client，mojom 语义
│             为永不走代理）+ 专用 URLLoaderFactory 替代系统
│             shared_url_loader_factory，--proxy-server / 系统代理 /
│             PAC 均不影响鉴权请求
│           * 补收编 (2026-11-19)：心跳阶段容错——网络失败/超时/408/429/5xx
│             连续 10 次才 HandleFatal（退避 1s→2s→4s→8s 封顶 10s，±20%
│             jitter），任意一次成功即清零；重试可跨越签名租约过期，不再
│             按 lease_deadline_tick_ 判死。吊销类（valid=false、其他 4xx、
│             JSON/验签异常）仍立即退出；alive 请求补 SetAllowHttpErrorResults
│             并读取 http_status 区分吊销与瞬断
│           * 补收编 (2026-12-07)：start 容错窗口由 60 秒放宽为 3 分钟；
│             心跳由连续 10 次失败退出改为连续瞬断满 5 分钟才退出，
│             任意一次成功清零 outage 时间戳。start/alive 的 HTTP 200
│             损坏 JSON 均按网关/网络瞬断重试；start 仅在验签成功后
│             清理 API Key 并复位窗口，避免损坏响应后用空 Key 重试
│           * 分层修正 (2026-11-19)：fingerprint_manager.cc 的全部改动
│             （platform_fp + 原 09 的 GetDeviceMemoryConfig lazy-init）
│             统一收编在本补丁，08/09 不再共享文件，保证按 01→09
│             数字顺序 apply 不发生上下文依赖
│   └── 09-canvas-roundtrip-and-device-memory-ch.patch ← 8 文件 (2026-11-12)
│           LeakDig Canvas 往返一致性 + Device Memory CH 同源：
│           * BaseRenderingContext2D 跟踪 image-only 画布：纯 drawImage
│             画布在 getImageData/toDataURL/convertToBlob 中免噪，
│             base64 白名单命中 #0、输出 11426B
│           * 噪声仅作用于 getImageData 返回副本，不再 putImageData 写回；
│             toDataURL/convertToBlob 直接编码同一读回像素，避免预乘 Alpha
│             舍入导致 Canvas 与 PNG 两条管线不一致
│           * 仅扰动 Alpha=255 的不透明像素，透明/半透明像素保持原值；
│             保护左上角 (0,0) 像素
│           * HTMLCanvasElement 与 OffscreenCanvas 共用噪声 readback，
│             保持普通 Canvas 与 OffscreenCanvas 输出一致
│           * navigator.deviceMemory、browser 导航 Client Hints、renderer
│             子资源 Client Hints 统一读取 device_memory_fp；旧/新
│             device-memory 与 sec-ch-device-memory 请求头均为同一值
│           * 补收编 (2026-11-19)：纯色画布免噪——getImageDataInternal
│             读回像素 RGBA 全部一致时跳过噪声注入（CleanIP 纯色
│             rgb(37,99,235) 探针 tampered=false），非纯色真实绘制的
│             确定性幂等噪声、稳定 hash、往返一致性均不受影响；
│             fingerprint_manager.cc 的 device-memory lazy-init 已移至 08
│           * 补收编 (2026-12-05)：修复 canvas-png-test 检测——原实现对
│             Alpha=0 像素注入 RGB 噪声并写回画布，getImageData 读到 1，
│             PNG 编解码归零为 0（28 字节差异）。改为仅不透明像素读回
│             噪声 + 同一像素源编码后，检测 diffs=0；纯色免噪、非纯色
│             噪声、重复读取幂等及 OffscreenCanvas Blob 回归均通过
│   └── 10-cdp-detection-evasion.patch         ← 4 文件 (2026-11-22 补收编)
│           CDP 检测规避（cdp_fp）+ fingerprint-json 传递块补收编：
│           * render_process_host_impl.cc：完整携带 fingerprint-json
│             传递块（含授权门闩 IsFingerprintAuthorized）与 cdp_fp 解析，
│             enabled=true 时向渲染进程追加
│             --js-flags=--console_output_disabled,--debugger_keyword_disabled
│           * v8/src/flags/flag-definitions.h：新增两个 V8 flag
│           * v8/src/inspector/v8-console.cc：console.* 不上报 DevTools/CDP
│           * v8/src/parsing/parser-base.h：debugger 语句解析为
│             EmptyStatement（反"无限 debugger"）
│           ※ 这些改动原先只在本机 base 提交 / v8 嵌套仓库的未提交
│             脏改动中，split 补丁与 000-all 均未包含；其他平台必须
│              apply 本补丁才有 cdp_fp 与 fingerprint-json 传递。
│             注意 v8 是独立 git 仓库，本补丁按 src 根相对路径打包
│           ※ 配置用法见 patchsets/FRONTEND_INTEGRATION.md 第 21 节；
│             当前 fingerprint_config.json 中 cdp_fp.enabled=false
│
├── windows/                                   ★ 只 Windows apply
│   ├── 01-clearcote-base.patch                ← 2 文件 / 4935 bytes
│   │       (r0_license/install_identity_win.cc +
│   │        BUILD.gn 加 crypt32.lib)
│   ├── 02-install-identity-shared-v2-container.patch  ← 1 文件 (2026-09-19)
│   │       install_identity_win.cc：
│   │       * 身份文件改为与 r0browser-auth-shell demo 字节级一致的
│   │         v2 容器 (8 字节魔数 R0ID\x02\0\0\0 + entropy DPAPI)
│   │       * 兼容读取旧 Chromium 裸 DPAPI 格式并自动迁移重写
│   │       * 两工具从此共用 install-id-v2.dat，不再互相报 corrupt
│   ├── 03-silent-logs-install-identity.patch  ← 1 文件 (2026-09-29)
│   │       install_identity_win.cc：include r0_log.h，
│   │       PLOG(ERROR) 换成 R0_PLOG(ERROR)，配合 cross/08 的
│   │       r0_license_silent_logs 在生产构建中静默
│   └── 04-r0-branding-worker-icon.patch      ← 2 文件 / 纯文本 (2026-11-14)
│           R0 Worker 数字角标（图片已移至 branding/ 独立资源）：
│           * BrowserDesktopWindowTreeHostWin 为每个 Browser 窗口生成
│             独立 HICON，右上角黑底白字显示 --worker-id=1~999
│           * 1 位圆形、2~3 位自适应加宽胶囊，三位数保持可读
│           * 覆盖标题栏、任务栏、Alt-Tab；无参数时保持原行为
│           * 多 Profile 头像角标保留；Profile 图标版本 10→11 自动重建
│           * 换图说明见 branding/README.md
│
├── mac/                                       ★ 只 macOS apply (正式实现)
│   └── 01-install-identity-mac.patch          ← 3 文件 (2026-09-29, apply 通过)
│           * 新增 install_identity_mac.cc:
│             语义对齐 install_identity_win.cc（canonical UUID v4 严格校验、
│             身份不可读 fail-closed 拒绝静默重建）；存储用 Keychain
│             generic-password (service "R0Browser", account "install-id-v2")，
│             ThisDeviceOnly 防 iCloud 漫游（= DPAPI 本机绑定语义）；
│             纯 C++ + Keychain C API（26.8.5，非 .mm）；日志走 R0_LOG
│           * BUILD.gn 26.8.3 平台分流:
│             is_mac→install_identity_mac.cc + Security/CoreFoundation
│             framework, is_win→install_identity_win.cc（mac 树上保留但不编译）
│           * auth_build_config.h 26.8.4:
│             R0_AUTH_PLATFORM 改 BUILDFLAG(IS_*) 切换 (macos-arm64 等)
│             （与 linux/03 同一份 hunk；替代已删除的 mac/STUB-install-identity.cc）
│
├── linux/                                     ★ 只 Linux apply (正式实现)
│   └── 03-install-identity-linux.patch         ← 3 文件 (2026-09-19, 编译通过)
│           * 新增 install_identity_linux.cc:
│             身份文件 ${XDG_DATA_HOME:-$HOME/.local/share}/
│             r0browser/install-id-v2.dat，mode 0600，
│             LooksLikeCanonicalUuid 严格校验（同 Windows 语义）
│           * BUILD.gn 26.8.3 平台分流:
│             is_linux→install_identity_linux.cc,
│             is_win→install_identity_win.cc（linux 树上保留但不编译）
│           * auth_build_config.h 26.8.4:
│             R0_AUTH_PLATFORM 改 BUILDFLAG(IS_*) 切换 (linux-x64 等)
│           （替代已删除的 linux/STUB-install-identity.cc）
│
├── branding/                                  ★ 三端独立品牌资源（非 patch）
│   ├── app_icon.png                           透明母图，换图只改这里
│   ├── generate_icons.ps1                     Windows ICO + 透明背景处理
│   ├── generate_icons_macos.sh                macOS ICNS / Assets.car
│   ├── generate_icons_linux.sh                Linux PNG / XPM
│   ├── win/*.ico                              已生成的 Windows 图标资源
│   └── README.md                              三端换图与依赖说明
│       （apply.ps1/apply.sh 在文本补丁后自动调用对应脚本）
│
└── docs/
    ├── PATCH_SYNC_WORKFLOW.md                 ← 后续修改代码如何同步
    └── LINUX_MIGRATION_FROM_ALLINONE.md       ← Linux 从旧 all-in-one 迁移到分层 patch 的操作清单
```

## 一键 apply

### Windows

```powershell
cd f:\chromium\chromium154\patchsets\154
.\apply.ps1
# 或显式指定 src 根：
.\apply.ps1 -ChromiumSrc f:\chromium\chromium154\src
```

### macOS / Linux

```bash
cd /path/to/patchsets/154
./apply.sh
# 或显式指定 src 根：
./apply.sh /path/to/chromium154/src
```

apply 脚本会：
1. 检查 src 工作区干净
2. 按 `cross/*` → 当前平台分支顺序 apply
3. 每个 patch 先 `git apply --check` 再 `--apply`，出错就退出
4. macOS / Linux 端各自的 `01/03-install-identity-*.patch` 已做 BUILD.gn 平台分流（26.8.3），无需 stub；`install_identity_win.cc` 仅在 `is_win` 分支编译

## 后续修改代码怎么同步

见 [`docs/PATCH_SYNC_WORKFLOW.md`](docs/PATCH_SYNC_WORKFLOW.md)。

## 已经用旧的 000-clearcote-154-all.patch 打过的端如何切换到分层结构

见 [`docs/LINUX_MIGRATION_FROM_ALLINONE.md`](docs/LINUX_MIGRATION_FROM_ALLINONE.md)（以 Linux 为例；macOS 同理，且 `mac/01-install-identity-mac.patch` 已落地正式实现，无需 stub）。注意：若工作区仍停留在「旧 jwt 版授权补丁」状态，`cross/*` 正是以该状态为基线生成的，直接按序 `git apply` 即可（macOS 端 2026-09-29 实测路径）。

简短结论：
1. 在最快编译的端（建议 macOS/Linux）改源码、commit
2. 评估改动平台相关性（cross 还是 platform-only）
3. `git format-patch -1 <sha>` 导出
4. 把 patch 放到 `cross/` 或对应 `platform/` 目录
5. 三端都跑 `apply.sh` / `apply.ps1` 验证
6. `git push` 到私有仓库

## 重要约束

⚠️ **cross/01-clearcote-base.patch 的 BUILD.gn 公共 sources 仍引用 install_identity_win.cc**。macOS / Linux 端分别由 `mac/01` / `linux/03` 把它从公共 sources 移除并做平台分流（`is_mac` / `is_linux` / `is_win`），因此平台 patch 必须 apply，不能跳过。

macOS 端（2026-09-29 起）：`mac/01-install-identity-mac.patch` 落地正式 Keychain 实现 + `is_mac` 分流，stub 已删除。

后续待办：把分流逻辑上移到 cross/ 层（需同步调整 `windows/01` 的 BUILD.gn hunk 并在 Windows 重验；注意 mac/01 与 linux/03 携带相同的 BUILD.gn 分流 + auth_build_config.h hunk，上移时需一并去重）。

## 三端实测验证结果

| 端 | apply 结果 | 编译结果 |
|----|-----------|---------|
| Windows 325cea9741 | ✓ 通过 | ✓ (待 build 验证) |
| macOS 16cfddee | ✓ 通过 (旧 jwt patch 基线 + cross 01~08 + mac/01，2026-09-29) | 待 build 验证 |
| Linux 16cfddee | ✓ (旧 patch 基线 + cross 01/02 + linux/03) | ✓ `autoninja -C out/Default chrome -j8` 通过 (2026-09-19)；二进制含 `linux-x64` 平台标识，`install_identity_linux.o` 已产出 |

> 注：Windows 端实测是基于原 `000-clearcote-154-all.patch` apply 成功；新 split 后的两份 patch apply 后 src 工作区与原 patch 完全等价（验证已做，见 commit history）。