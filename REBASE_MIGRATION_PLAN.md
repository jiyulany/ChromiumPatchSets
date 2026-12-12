# Chromium 统一补丁仓库与 Git Rebase 升级方案

> 状态：方案草案，仅用于评审。本文中的命令均未执行。
>
> 目标：从当前 Chromium 154 自定义版本迁移到 159，并形成以后可重复用于 160、161 以及同一大版本内官方更新的工作流。

## 1. 核心结论

建议采用下面这套模型：

**功能提交是事实源，Patch 仓库是版本化交付物，官方提交是固定基线，Git Rebase 负责迁移提交。**

不要长期只靠 `git apply` 把一批固定 diff 打进源码工作区。那样源码里没有对应的自定义提交历史，后续升级时 Git 没有可 rebase 的对象，只能反复修 hunk。

正确分工如下：

- `downstream/stable-*`：保存按功能拆分的自定义 Git 提交。
- `patchsets`：保存从提交导出的 `.patch`、应用顺序、基线清单、品牌资源和构建配置。
- `upstream/stable-*`：只跟踪官方源码，不包含自定义提交。
- 升级：使用 `git rebase --onto <新官方基线> <旧官方基线>` 重放自定义提交。
- 三平台同步：在各自干净官方基线上用 `git am` 重建提交，而不是只修改工作区文件。
- 自动化的边界：无冲突提交可自动迁移；冲突、API 变化和功能是否已被上游吸收必须由人工审核。

## 2. 当前实际情况

### 2.1 已确认的状态

| 项目 | 当前状态 | 对迁移的影响 |
|---|---|---|
| `chromium154/src` | `clearcote-154` 分支，版本文件为 `154.0.8033.0` | 是旧版实际源码输入 |
| 旧版官方父提交 | `bbbfd22b56d9df22e578e9faf55b286714b7303c` | 应作为 154 rebase 的旧基线 |
| 旧版自定义提交 | `325cea974198c8a6ecd931598856c0a63ec8c230` | 其父提交正是上述官方基线 |
| 旧版工作区 | 另有 30 个 tracked/untracked 状态项 | 直接 rebase 已提交的 `325cea...` 会漏掉这些内容 |
| `chromium154/src/v8` | detached HEAD，官方提交 `98474c49f47...`，另有 3 个未提交修改 | V8 必须单独建分支、提交和 rebase |
| `patchsets/154` | 已有 `cross / windows / mac / linux` 分层 | 可以继承分类思想，但不能直接视为完整 Git 历史 |
| `chromium-latest/src` | `downstream/stable-159` 与 `upstream/stable-159` 均指向 `6bec2fcab7cb...` | 当前新版分支还没有自定义提交，适合接收首次迁移 |
| 新版版本文件 | `159.0.8154.105` | 可用于记录版本，但基线仍以精确 commit 为准 |
| `chromium-latest/src/v8` | detached HEAD，提交 `ac27cdef9f6...`，工作区干净 | 应作为当前新版 V8 基线，并再次用 DEPS 核对 |
| 新版 `src` 未跟踪目录 | `third_party/dav2d/`、`third_party/emoji-segmenter/upstream/`、`third_party/jsoncpp/src/` | 先确认是 gclient 依赖还是本地文件，不能默认提交或删除 |

### 2.2 当前元数据需要纠正的地方

`patchsets/154/UPSTREAM_REVISION` 当前记录的是自定义提交 `325cea...`，不是官方父提交 `bbbfd22...`。长期清单必须把二者拆开：

- `UPSTREAM_BASE`：官方提交，rebase 的起点。
- `DOWNSTREAM_TIP`：应用全部自定义提交后的分支头。

否则以后无法可靠计算 `旧基线..自定义分支头` 的提交范围。

另外：

- `154/000-clearcote-154-all.patch` 的 README 已明确说明它不是完整增量集合，不能作为迁移唯一输入。
- `chromium154/patches/` 和 `chromium154/PATCHES.md` 描述的是更早的 149/ungoogled 体系，只能作历史参考，不能与 `patchsets/154` 混合同步。
- 本次应以“旧版实际可工作的源码 + 已拆分的 154 patchset”互相核对，最终形成唯一的规范化提交序列。

### 2.3 官方分支快照不等于发布 tag

当前两个本地源码 HEAD 都没有对应的 `154.0.8033.0` 或 `159.0.8154.105` tag 指向。因而当前 `upstream/stable-159` 只能准确称为“官方 stable 分支的本地快照”，不能直接声称它是某个可复现的发布 tag。

每次迁移必须在 manifest 中记录精确 commit。若以后选择官方发布 tag，也应同时记录 tag 和它解析出的 commit。

## 3. 目标目录与职责

建议逐步演进为下面的结构；首次迁移前不要急着大规模移动现有目录：

```text
f:\chromium\
├─ patchsets\                     # 唯一的自定义补丁与配置仓库
│  ├─ patches\                    # 从功能提交生成的交付物，按仓库隔离
│  │  ├─ src\
│  │  │  ├─ common\               # src 通用提交
│  │  │  ├─ windows\              # src 的 Windows 专属提交
│  │  │  ├─ linux\                # src 的 Linux 专属提交
│  │  │  └─ macos\                # src 的 macOS 专属提交
│  │  └─ v8\                      # V8 独立导出，不与 src patch 混用
│  │     └─ common\
│  ├─ series\                     # 唯一权威应用顺序，不靠文件名猜测
│  │  ├─ src\
│  │  │  ├─ common.series
│  │  │  ├─ windows.series
│  │  │  ├─ linux.series
│  │  │  └─ macos.series
│  │  └─ v8\
│  │     └─ common.series
│  ├─ manifests\                  # 每个已验证基线的不可变记录
│  │  ├─ 154.json
│  │  └─ 159.json
│  ├─ registry\
│  │  └─ features.json            # 功能、Patch-Key、依赖与测试映射
│  ├─ repositories.json           # src 及有自定义修改的 DEPS 子仓库清单
│  ├─ features\                   # 可选：复杂功能的详细设计/迁移文档
│  ├─ branding\                   # 图片、图标及生成脚本
│  ├─ configs\                    # 三平台 args.gn 模板
│  ├─ scripts\                    # backup/export/update/apply/build/verify
│  ├─ legacy\154\                 # 后续归档现有 154 专用实现
│  └─ FRONTEND_INTEGRATION.md
│
└─ sources\                       # 目标布局，可稍后迁移，不影响本轮方案
   ├─ chromium-windows\src\
   ├─ chromium-linux\src\
   └─ chromium-macos\src\
```

关键原则：

1. 不再为每个版本完整复制一套 `patchsets/160`、`patchsets/161` 并分别维护。
2. 当前 patch 序列只有一套；每个版本的差异由 `manifests/<major>.json` 和对应下游分支记录。
3. 历史版本需要重建时，通过“官方基线 commit + manifest + patchsets 仓库 commit”复原。
4. 功能分类与 Patch 分类分离：注册表回答“维护哪些功能”，`patches/` 回答“交付哪些提交”，`series/` 回答“按什么顺序应用”，manifest 回答“基于哪个版本”。
5. `features/` 只保存可选的功能详细文档，不再复制一套 patch 或状态，避免与注册表形成第二事实源。
6. 二进制品牌资源不塞入普通文本 diff；若需要进入 Git patch，必须使用 `git format-patch --binary --full-index`。
7. 各平台的本地路径、SDK 路径和密钥不得写进公共配置。

## 4. 分支模型

`src` 和 `v8` 都使用同样的逻辑，但分支存在于各自仓库中。

| 分支/引用 | 用途 | 规则 |
|---|---|---|
| `origin/*` | 官方远端 | 只 fetch，不提交自定义代码 |
| `upstream/stable-159` | 159 官方基线引用 | 只能 fast-forward 或重新指向明确官方快照；不能合并下游 |
| `downstream/stable-159` | 159 自定义提交序列 | 线性历史，不合并官方分支产生 merge commit |
| `downstream/stable-160` | 160 自定义提交序列 | 从已验证 159 派生后 rebase 到 160 官方基线 |
| `migrate/*` | 临时迁移分支 | 冲突处理、构建和验证完成后再更新正式下游分支 |
| `archive/*` 或 Git tag | 迁移前备份 | 保留旧分支头和旧基线，便于审计与回退 |

不要在 `downstream/*` 上直接 `git pull` 官方分支。那会产生合并提交，使后续提交范围、patch 导出和再次 rebase 都变复杂。

## 5. 首次迁移：154 → 159

这一阶段的重点不是马上解决冲突，而是先把旧版真实状态变成完整、可重放的提交历史。

### 阶段 A：冻结并整理 154

1. 保留当前 `clearcote-154` 原分支，不在原分支上做任何破坏性操作。
2. 创建 `prepare/clearcote-154` 或等价临时分支，整理当前 tracked 修改和 untracked 新文件。
3. 将 `325cea...` 与未提交改动一起按“可独立理解和迁移的功能边界”拆分，例如：
   - 公共核心与配置基础设施；
   - 可独立验证的子功能；
   - 网络、Blink 等边界明确的模块；
   - Windows 专属实现；
   - 资源与品牌改动。
4. 提交粒度以功能完整性和依赖关系为准，不以文件数或行数机械切割。一个提交可以跨 `chrome/`、`content/`、Blink 等多个目录，只要它们共同构成一个完整功能；不得为了“小”而留下单独无法构建或语义不完整的提交。
5. 每个提交写清稳定 `Patch-Key`、平台归属、依赖和测试方式。不要长期保留一个几千行且混合多个无关功能的 `all-in-one` 提交。
6. 将整理后的提交与 `patchsets/154/cross`、`windows` 等目录逐项核对，确认没有漏收，也没有把 149 历史补丁混入。
7. 建立初版功能注册表，给每项功能分配稳定 ID，并关联提交 `Patch-Key`、依赖、支持平台和回归测试。
8. 在 V8 仓库单独创建归档/整理分支，提交当前 3 个修改文件。V8 提交不能混在 `src` 提交里。
9. 再检查 DEPS 管理的其他子仓库是否有自定义修改，不能只检查 `src` 顶层状态；把实际有自定义提交的仓库登记到 `repositories.json`。
10. 整理完成后固定为 `archive/clearcote-154`，记录最终 commit；不要只用 stash 作为长期备份。

验收条件：旧版所有需要保留的自定义行为都能由 `旧官方基线..archive/clearcote-154` 和 V8 对应提交范围解释，工作区不再有来源不明的修改。

### 阶段 B：固定 159 官方基线

1. 确认当前已编译成功的官方 Chrome 所对应的 `src` 精确 commit。
2. 当前候选 `src` 基线为 `6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e`。
3. 当前候选 V8 基线为 `ac27cdef9f6...`，实施时必须从当前 DEPS/gclient 状态再次确认完整 SHA。
4. 把基线、版本号、获取日期和 DEPS 依赖版本写入 manifest。
5. 对 3 个未跟踪 `third_party` 目录逐项确认来源。自动化脚本可支持“已确认的 gclient 依赖 allowlist”，但不能为了通过干净检查而全局忽略 untracked 文件。
6. 保留“纯官方 159 已成功编译”这一对照组，后续编译失败时先判断是上游环境还是下游提交导致。

### 阶段 C：Rebase 前做官方功能吸收审计

逐功能、逐 `Patch-Key` 判断旧定制在 159 中是否仍然需要，不能等 Git 冲突来发现重复实现。重点检查：

- 官方是否新增等价配置、开关、接口或实现；
- 官方是否修改了同一调用链，导致旧补丁重复执行；
- 旧功能依赖的内部 API 是否改名、移动或改变语义；
- 官方实现是否只覆盖部分需求，下游仍需保留差异部分。

可使用下列命令辅助审计。命令要求旧基线、新基线和旧自定义归档在同一个仓库中可见；若在 `chromium-latest/src` 审计，先按阶段 D 的 fetch 模板引入旧归档，引用名为 `legacy/clearcote-154`：

```powershell
# 查看两个官方基线之间相关路径/符号的变化。
git log --oneline $OldSrcBase..$NewSrcBase -- <相关路径>
git log -S'<关键符号>' --oneline $OldSrcBase..$NewSrcBase -- <相关路径>
git log -G'<关键表达式>' --oneline $OldSrcBase..$NewSrcBase -- <相关路径>

# patch-id 相同或高度相似的提交可作线索，但不能证明语义等价。
git cherry $NewSrcBase legacy/clearcote-154 $OldSrcBase
```

每个功能必须形成明确结论：`保留原功能`、`适配新 API`、`仅保留上游未覆盖部分`、`由上游替代并移除`。结论和证据写入迁移记录；`git cherry` 的等价标记、Rebase 无冲突或 Patch 能应用成功都不能替代人工语义判断。

### 阶段 D：迁移 `src` 提交

以下是命令模板，执行前必须完成阶段 A，并确认 `archive/clearcote-154` 已包含全部旧版改动：

```powershell
$OldSrcBase = 'bbbfd22b56d9df22e578e9faf55b286714b7303c'
$NewSrcBase = '6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e'

# 在 chromium-latest/src 中执行；从旧仓库只读取归档分支。
git fetch "f:/chromium/chromium154/src" "archive/clearcote-154:refs/remotes/legacy/clearcote-154"

# 不动现有 downstream/stable-159，先建立临时迁移分支。
git switch -c migrate/src-154-to-159 legacy/clearcote-154
git rebase --onto $NewSrcBase $OldSrcBase
```

成功后，临时分支应是：

```text
159 官方基线 → 自定义提交 1 → 自定义提交 2 → ... → 自定义提交 N
```

当前 `downstream/stable-159` 仍在同一个 159 官方基线上，因此验证通过后可以用 fast-forward 接收结果：

```powershell
git switch downstream/stable-159
git merge --ff-only migrate/src-154-to-159
```

如果正式下游分支已经偏离该基线，就不能盲目执行上述 merge；应先停下来核对分支图。

### 阶段 E：单独迁移 V8

V8 使用相同方法，但旧、新基线都来自 V8 仓库，不能使用 `src` 的 commit：

```powershell
$OldV8Base = '<旧 V8 官方完整 SHA：当前为 98474c49f47...>'
$NewV8Base = '<159 DEPS 对应的 V8 完整 SHA：当前为 ac27cdef9f6...>'

# 在新版 src/v8 中执行，前提是旧 V8 已整理为 archive/clearcote-154。
git fetch "f:/chromium/chromium154/src/v8" "archive/clearcote-154:refs/remotes/legacy/clearcote-154-v8"
git switch -c migrate/v8-154-to-159 legacy/clearcote-154-v8
git rebase --onto $NewV8Base $OldV8Base
```

验证后，再让 V8 自己的 `downstream/stable-159` 接收迁移结果。`gclient sync` 前后都要核对 V8 HEAD；禁止在自定义工作区使用会重置修改的 `--reset`、`--force` 类选项。

### 阶段 F：按提交顺序处理冲突

每遇到一个冲突，只处理当前提交：

```powershell
git status
git diff --cc
git show --stat --oneline REBASE_HEAD
```

处理原则：

1. 对比“154 官方代码”“该提交原改动”“159 官方代码”三处，理解变化原因。
2. 文件移动、函数改名、参数变化属于语义移植，不是简单接受 `ours` 或 `theirs`。
3. 解决后只暂存本提交相关文件，再执行 `git rebase --continue`。
4. 只有确认官方已经实现等价功能时才 `git rebase --skip`，并在迁移记录中写明理由。
5. 不在迁移提交里顺便增加新功能；新需求等 159 基线稳定后再单独提交。
6. 冲突无法解释时暂停，不用大面积复制旧文件覆盖新文件。

### 阶段 G：编译、范围复核与导出

建议按功能组做增量编译，尽早定位问题：

1. `src` 基础提交能编译。
2. V8 提交能编译。
3. 公共功能组逐组编译并做回归。
4. Windows 专属提交最后接入并完整构建。
5. 使用 `git range-diff` 对比迁移前后的自定义提交序列，逐条解释冲突修复和有意适配造成的差异：

   ```powershell
   git range-diff $OldSrcBase..legacy/clearcote-154 $NewSrcBase..migrate/src-154-to-159
   ```

6. 按功能注册表逐项执行回归，特别检查“Rebase 成功但官方实现与旧实现重复执行”的情况。
7. 全部通过后，再从 `downstream/stable-159` 导出 patch、series 和 manifest。

Patch 是迁移成功后的输出，不是这次 rebase 的输入。`range-diff` 用于审计自定义补丁序列如何变化，不要求适配前后的文本完全相同。

## 6. 三个平台如何共享同一套 Patch

### 6.1 推荐流程

1. 在主开发平台的 `downstream/stable-159` 上形成线性提交。
2. 将通用提交排在平台提交之前，或按明确依赖顺序组织。
3. 每个定制仓库分别用 `git format-patch --binary --full-index` 导出到 `patches/<repo>/common` 和对应平台目录。
4. 导出时生成 `series/<repo>/common.series` 和对应平台 series，显式记录有序文件列表。
5. 在另外两端 checkout 到 manifest 指定的同一官方基线。
6. 应用脚本按 manifest 遍历定制仓库，在各仓库根目录逐行读取 common series，再读取当前平台 series，对每个条目执行 `git am`。
7. 三平台分别编译、测试，并把结果写回同一 manifest。

目标命令接口如下（脚本尚未实现）：

```bash
# 在干净且精确的官方基线上创建下游分支。
git switch -c downstream/stable-159 <manifest 中的官方 commit>

# 脚本读取 series，不展开目录通配符，也不自行猜测顺序。
/path/to/patchsets/scripts/apply-patches.sh --manifest /path/to/patchsets/manifests/159.json --platform linux
```

Windows 的后续 `apply.ps1` 使用同样的 series 规则，并支持失败后的 `git am --abort`。现有脚本只使用 `git apply`，适合生成临时 diff 工作区，不适合作为长期 rebase 工作流的最终应用方式。

### 6.2 平台基线不一致时

优先让三平台使用同一个 `src` 官方 commit。若产品必须使用不同的平台发布版本，则 manifest 要分别记录 `windows_base`、`linux_base`、`macos_base`，并把无法共用的改动拆到平台目录，不能强行宣称同一 hunk 三端通用。

## 7. 后续官方更新如何同步

无论同 major 小版本更新还是跨 major 升级，都必须先重复第 5 章阶段 C 的功能吸收审计，再 Rebase。按功能注册表记录每个功能在新基线上的处理结论，不能因为上次迁移成功就跳过本次语义检查。

### 7.1 159 大版本内更新

例如从一个已验证 159 快照迁移到新的 159 快照：

```powershell
$OldBase = '<159 manifest 当前记录的 base_commit>'
$NewBase = '<本次审核并固定的新官方 commit>'

git fetch origin
# upstream/stable-159 的更新只允许来自官方，并先核对 commit。
git tag archive/159-before-<日期或新版本> downstream/stable-159
git switch downstream/stable-159
git rebase --onto $NewBase $OldBase
```

完成后：

1. 编译并运行回归。
2. 更新 `downstream/stable-159` 的自定义 tip。
3. 重新导出当前 patch 序列。
4. 更新 159 manifest 的 `base_commit`、V8/DEPS 版本和验证记录。
5. 其他平台不合并旧的 rebase 前分支，而是按新 manifest 从干净基线重建。

rebase 会重写自定义提交 SHA，因此其他平台不能靠普通 pull 来“合并新旧两条下游历史”。归档 tag 用于回退，当前 patch 序列用于跨平台重建。

### 7.2 159 → 160 / 161 大版本升级

先固定 160 官方基线，再从已经验证的 159 分支创建新分支：

```powershell
$OldBase = '<159 manifest 的 base_commit>'
$NewBase = '<160 manifest 待验证的官方 base_commit>'

git switch -c downstream/stable-160 downstream/stable-159
git rebase --onto $NewBase $OldBase
```

V8 和其他存在自定义提交的 DEPS 子仓库重复同样流程，但分别使用各自基线。

159 验证分支保持可用，直到 160 完成全部验收。不要在原 159 分支上直接跨 major 迁移后再靠记忆恢复。

161 以此类推。每次只从“最近一个已验证版本”迁移，不建议长期从 154 原始提交直接跳到最新版本。

## 8. Patch 仓库规范

### 8.1 提交和文件组织

- 一个提交表示一个完整功能或边界清楚的子功能，提交标题在 rebase 前后保持稳定。
- 提交消息必须包含稳定标识，格式为 `Patch-Key: <repo>/<scope>/<feature-name>`，例如 `Patch-Key: src/common/<feature-name>`，避免把会变化的 Git SHA 当功能 ID。
- 提交按功能完整性拆分，不按文件数机械拆分；相互依赖、单独不完整的改动应留在同一提交或明确排序。
- 公共提交不得包含某个平台专属的源文件或构建分支；确属平台差异的改动独立提交。
- 文件名序号只用于阅读，应用顺序以对应 `series/<repo>/*.series` 为唯一权威。
- 不手工编辑已导出的 patch 作为主要开发方式；修改源码提交后重新导出。
- 删除不再需要的 patch 前先确认对应提交已移除，避免“文件删了但下游仍携带功能”。
- `000-all.patch` 这类聚合快照不再作为正式输入，防止与分层 patch 重复应用。

### 8.2 导出与显式 series

```powershell
git format-patch --binary --full-index -o <目标目录> <该序列的起点>..<该序列的终点>
```

每个定制仓库分别导出并生成对应 series。每个非空、非注释行记录一个 patch 文件名，例如：

```text
# series/src/common.series；文件位于 patches/src/common/
0001-feature-core.patch
0002-feature-canvas.patch
0003-feature-network.patch
```

应用和验证规则：

- 严格按照 series 行顺序逐个 `git am`，不通过目录枚举或 `*.patch` 通配符猜测顺序。
- series 中文件缺失、重复、指向目录外，或目录中存在未登记的 `.patch`，都应使脚本失败。
- 导出先写入空 staging 目录，验证成功后再替换当前序列，避免新旧 patch 残留混合。
- 导出后必须在干净基线上实际执行 `git am` 验证。仅执行 `git apply --check` 不能证明提交序列可完整重建，也不能验证多提交之间的依赖。

### 8.3 manifest 至少记录

```json
{
  "major": 159,
  "chromium_version": "159.0.8154.105",
  "repositories": {
    "src": {
      "path": "src",
      "upstream_ref": "upstream/stable-159",
      "base_commit": "6bec2fcab7cb578de320a1c7a64f02ed7cb6b20e",
      "downstream_branch": "downstream/stable-159",
      "downstream_tip": "<验证后的完整 SHA>",
      "custom_commit_count": 0
    },
    "v8": {
      "path": "src/v8",
      "deps_revision": "<159 DEPS 锁定的完整 SHA>",
      "base_commit": "<应与 deps_revision 一致>",
      "downstream_branch": "downstream/stable-159",
      "downstream_tip": "<验证后的完整 SHA>",
      "custom_commit_count": 0
    }
  },
  "patchsets_base_commit": "<本次 manifest 所基于的 Patch 仓库 commit>",
  "series": {
    "src": {
      "common": "series/src/common.series",
      "windows": "series/src/windows.series",
      "linux": "series/src/linux.series",
      "macos": "series/src/macos.series"
    },
    "v8": {
      "common": "series/v8/common.series"
    }
  },
  "validation": {
    "windows": {
      "patch_rebuild": "pending",
      "build": "pending",
      "features": "pending",
      "verified_at": null
    },
    "linux": {
      "patch_rebuild": "pending",
      "build": "pending",
      "features": "pending",
      "verified_at": null
    },
    "macos": {
      "patch_rebuild": "pending",
      "build": "pending",
      "features": "pending",
      "verified_at": null
    }
  }
}
```

`custom_commit_count` 在示例中以 0 占位，实施时填写实际数量。每个有自定义提交的子仓库都按 V8 的方式加入 `repositories`。对于 DEPS 子仓库，`base_commit` 必须与该 Chromium 基线 DEPS 锁定的 revision 一致；下游分支只能是在此官方基线上重放自定义提交的结果，不能跟踪子仓库自己的最新 stable/main。

`patchsets_base_commit` 记录生成 manifest 时所基于的 Patch 仓库父提交，不记录包含 manifest 自身的提交 SHA；Git 提交无法在内容中引用自身哈希。需要精确定位本次元数据版本时，使用包含该 manifest 的 Patch 仓库提交或 tag。

旧版 manifest 应把 `base_commit=bbbfd22...` 与当时的自定义 tip 分开记录，不再沿用当前 `UPSTREAM_REVISION=325cea...` 的混合语义。

### 8.4 功能注册表与 Patch-Key 映射

`registry/features.json` 用于回答“当前维护哪些功能、功能之间有什么依赖、如何验证”，不替代 Git 提交，也不复制 Patch 内容。示例：

```json
{
  "schema_version": 1,
  "features": [
    {
      "id": "fingerprint-canvas",
      "status": "active",
      "platforms": ["windows", "linux", "macos"],
      "patch_keys": ["src/common/fingerprint-canvas"],
      "dependencies": ["fingerprint-core"],
      "validation": ["canvas-regression"]
    }
  ]
}
```

规则如下：

- `id` 永久稳定；`patch_keys` 使用 `<repo>/<scope>/<feature>` 格式，例如 `src/common/...`、`v8/common/...`、`src/windows/...`。
- 对整理前已经存在、无法提供 `Patch-Key` 的历史大提交，可临时使用 `legacy_commits` 显式记录 `repository + commit`，并将功能状态标为 `legacy`。该字段只用于兼容旧资产，新提交不得使用；后续重写该历史时应补回稳定 `Patch-Key`。
- 一个功能可以关联多个提交，一个提交原则上只归属一个主要功能，避免迁移报告重复计数。
- `dependencies` 引用其他功能 ID，依赖图不得成环，并必须与 series 顺序一致。
- `validation` 指向真实可执行的测试或明确的人工检查项，不能只写无法验证的占位名称。
- `status` 表示功能生命周期，不是运行时开关。只有存在对应 GN/配置实现时，才能另设 `enabled` 并用于构建控制；从注册表写 `enabled=false` 不会自动移除已应用代码。
- 每次升级按功能输出 `保留 / 适配 / 部分保留 / 上游替代 / 验证通过` 报告，版本相关结论放迁移记录，不污染稳定注册表。

### 8.5 多仓库 DEPS/gclient 一致性

把整个 Chromium 源码树视为多仓库工程。`repositories.json` 只登记 `src` 和实际有自定义修改的子仓库，不手工复制数百个无定制依赖的 DEPS 数据：

```json
{
  "schema_version": 1,
  "repositories": {
    "src": {
      "path": "src",
      "customized": true
    },
    "v8": {
      "path": "src/v8",
      "deps_variable": "v8_revision",
      "customized": true
    }
  }
}
```

版本相关的 `base_commit`、`deps_revision`、`downstream_tip` 和提交数量记录在各版本 manifest；实际 HEAD、dirty 状态和检查结果属于运行时报告，不写回静态注册表。

同步约束：

1. 先固定 `src` 官方基线，再解析该提交的 DEPS，得到 V8 及其他定制子仓库的官方基线。
2. 子仓库不得跟随自身最新分支替代 DEPS revision。
3. `gclient sync` 前所有自定义仓库都必须有已提交分支和归档；优先在官方基线工作区完成依赖同步，再重建下游提交。
4. sync 后逐仓库核对路径、官方基线、实际 HEAD、下游分支和工作区状态，不能只检查 `src`。
5. 如果 sync 将子仓库切回 detached 官方 revision，自定义提交必须仍能从下游分支恢复；不得靠未提交工作区保存功能。
6. 不使用 `--reset`、`--force` 等方式掩盖状态；发现预期外修改时先停止并分类。
7. Patch 与 series 必须带仓库维度：`patches/<repo>/<scope>/` 和 `series/<repo>/<scope>.series`，在对应仓库根目录分别 `git am`。

## 9. 自动化脚本的职责边界

后续实现 `scripts/` 时建议拆成：

| 脚本 | 应自动化 | 不应自动化 |
|---|---|---|
| `backup` | 保存所有定制仓库分支头、manifest、必要 bundle/归档 | 只依赖 stash，或覆盖旧备份 |
| `update-source` | fetch、校验官方来源、解析 DEPS、固定多仓库基线、检查状态 | 在下游分支 pull/merge 官方代码，或强制 reset |
| `audit-features` | 按注册表生成检查清单、汇总上游路径/符号变化和审计结论 | 根据无冲突或 patch-id 自动判定语义等价 |
| `rebase` | 逐仓库校验旧基线是祖先、创建迁移分支、执行 rebase | 自动选择冲突一侧、无条件 skip |
| `export-patches` | 在 staging 按仓库 format-patch、生成 series、检查残留 | 混合旧残留 patch 与新导出 |
| `apply-patches` | 校验各仓库精确基线、读取 series 按序 git am、失败给出去向 | 枚举通配符猜顺序，或忽略错误继续 |
| `build` | 读取平台配置、执行增量/完整构建、保存日志 | 静默清理用户 out 目录 |
| `verify` | 多仓库版本、分支、基线、注册表功能回归和结果汇总 | 将“编译成功”等同“全部功能正确” |

自动化前置检查至少包括：

- 所有定制仓库当前分支正确；
- 工作区干净或只含明确 allowlist 的 gclient 文件；
- 每个旧基线都是对应自定义历史的祖先；
- 新基线确实来自官方远端/tag，DEPS 子仓库基线等于锁定 revision；
- 当前 `src`、`v8` 和其他定制子仓库基线与 manifest 一致；
- 功能注册表中的 `Patch-Key` 唯一，依赖无环，且能映射到实际提交；
- series 文件完整、无重复/缺失/未登记 patch，顺序满足功能依赖；
- 目标分支不存在或明确可重用；
- patchsets 自身已提交，能够追溯本次使用的精确版本。

可启用 `git rerere` 辅助复用已确认的冲突解决方案，但跨 major 后仍必须审查结果，不能把 rerere 当作无语义判断的自动修复。

## 10. 验证与验收

### 10.1 首次 159 迁移的最低验收

- [ ] 154 所有自定义修改已进入明确的 `src`/V8/其他子仓库提交。
- [ ] 159 官方纯基线仍能作为对照构建。
- [ ] 功能注册表中的每项功能都有吸收审计结论和对应证据。
- [ ] 每个定制仓库的 `git log <new-base>..<downstream-tip>` 都只包含预期自定义提交。
- [ ] 自定义历史中无意外官方 merge commit。
- [ ] V8 及其他 DEPS 子仓库基线与 DEPS 锁定 revision、manifest 一致。
- [ ] 迁移前后 `git range-diff` 的所有实质差异均已审核。
- [ ] Windows 完整编译成功。
- [ ] 功能注册表中的每项测试均执行并记录结果，不只检查“能启动”。
- [ ] 从 patchsets 按 series 在另一份干净 159 基线上逐仓库 `git am`，可重建等价源码树。
- [ ] patchsets、manifest 和各仓库构建结果对应同一组自定义 tip。

### 10.2 后续版本的持续验收

| 平台 | Patch 重建 | 编译 | 核心回归 | 备注 |
|---|---|---|---|---|
| Windows | 必须通过 | 必须通过 | 必须通过 | 当前主迁移端 |
| Linux | 必须通过 | 必须通过 | 必须通过 | 平台 patch 单独验证 |
| macOS | 必须通过 | 必须通过 | 必须通过 | 平台 patch 单独验证 |

不同 rebase 产生的新 SHA 不要求跨平台完全相同，但源码内容、提交顺序和功能 Patch-Key 应一致；可用 diff 和 patch-id 辅助核对。

## 11. 明确避免的做法

- 不要把 `patchsets/154/*.patch` 按数字顺序直接全部打进 159，再把手工修复留在工作区。
- 不要只迁移 `325cea...`，忽略旧版 30 个工作区状态项。
- 不要忽略 V8 的独立仓库身份。
- 不要把 `chromium154/patches` 的 149/ungoogled 序列与当前 154 序列叠加。
- 不要把 stable 分支名当作可复现基线；必须记录 SHA。
- 不要在下游分支合并官方分支来“同步更新”。
- 不要用 `git checkout -- .`、`git reset --hard`、`git clean -fd` 或 gclient 强制重置来制造“干净环境”，除非已明确备份并审核目标。
- 不要在首次迁移时同时重构目录、增加功能和修改构建参数；这些会显著增加故障定位难度。
- 不要把“所有 hunk apply 成功”当成迁移完成，语义冲突和运行回归仍需验证。

## 12. 推荐实施顺序

第一次 154 → 159 不追求自动化率，优先保证结果可追溯、可回滚、可重建。等 159 稳定后，再用一次官方小版本更新检验体系。

### 第一阶段：154 版本资产整理

1. 为 154 的 `src`、V8 和其他实际定制子仓库建归档分支。
2. 收编未提交改动，按完整功能边界和依赖拆提交。
3. 校准 154 基线元数据，核对现有 patchset 是否完整。
4. 建立初版 `registry/features.json` 和 `repositories.json`，输出功能、Patch-Key、提交与测试映射。

### 第二阶段：154 → 159 迁移

1. 固定当前已编译成功的 159 官方 commit，并解析所有定制子仓库的 DEPS 基线。
2. 逐功能完成官方吸收审计，决定保留、适配、部分保留或移除。
3. rebase `src`、V8 和其他定制子仓库，分别使用各自基线。
4. 逐提交处理冲突，用 `range-diff` 审核迁移差异，分组增量编译并按注册表回归。
5. 通过后更新各仓库的 `downstream/stable-159`。

### 第三阶段：完善 Patch 管理

1. 从 159 提交按仓库导出统一 patch 序列和显式 series。
2. 改造 export/apply/verify 脚本与 manifest，完成状态漂移检查。
3. 在另一份干净源码树中按 series 逐仓库 `git am`，验证可重建性。
4. 归档旧 154 专用目录，不再同时维护两份事实源。

### 第四阶段：三平台与自动化

1. Windows 作为主迁移平台，Linux 和 macOS 按同一 manifest 重建。
2. 三平台分别编译并执行功能注册表中的验证项。
3. 最后实现完整的 update/audit/rebase/export/apply/build/verify 自动化。
4. 用一次 159 官方小版本更新演练完整流程，验证通过后再开始 160。

## 13. 最终工作流一句话

日常改功能时在 `downstream` 分支提交边界完整的功能修改；官方更新时先做吸收审计并固定多仓库基线，再逐仓库 `rebase --onto`；验证通过后按仓库和 series 重新导出统一 Patch；其他平台按 manifest 在干净基线上 `git am` 重建；旧版本用分支、归档 tag 和 manifest 保留，而不是复制并长期维护新的版本补丁目录。
