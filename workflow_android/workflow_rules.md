# Workflow Rules

## 环境自适应规则

所有核心文件统一存放在 `workflow_android/` 目录下。当流程启动时，AI 必须：

1. 检测当前运行环境（Kiro / Claude Code CLI / Cursor / Windsurf / 其他）
2. 读取 `workflow_android/entry_point_template.md`，将其内容写入对应工具的入口文件位置：
   - Claude Code CLI → 项目根目录 `CLAUDE.md`
   - Kiro → `.kiro/steering/init.md`
   - Cursor → 项目根目录 `.cursorrules`
   - Windsurf → 项目根目录 `.windsurfrules`
   - GitHub Copilot → `.github/copilot-instructions.md`
3. 在 Checkpoint 0 中汇报创建结果
4. 入口文件一旦创建，后续新对话将自动加载，无需重复操作

## 项目配置检查规则

Phase 0 启动时，AI 必须读取 `workflow_android/project_config.md` 并检查以下必填项：

| 字段 | 是否必填 |
|------|----------|
| App 名称 | 必填 |
| 包名 | 必填 |
| Minimum SDK | 必填 |
| Target SDK | 必填 |
| 需求文档 | 必填 |
| Figma 链接 | 必填 |

- 对于 App 名称、包名、Minimum SDK、Target SDK：AI 必须先从现有项目中自动读取（`build.gradle.kts` 的 namespace/applicationId/minSdk/targetSdk、`strings.xml` 的 app_name），自动回填到 `project_config.md`，无需询问用户
- 如果项目中无法读取到某项（如项目文件损坏或字段缺失），才询问用户
- 对于需求文档和 Figma 链接：如果为空，必须询问用户，不得猜测
- 用户回答后，AI 将信息回填到 `project_config.md` 中保存
- 所有必填项确认完毕后，才能进入 Checkpoint 0 汇报

## 项目验证规则

Phase 0 中，AI 必须验证当前目录是已有的 Android 项目：

**验证依据（必须满足至少两项）：**
- 存在 `build.gradle.kts` 或 `build.gradle`
- 存在 `settings.gradle.kts` 或 `settings.gradle`
- 存在 `app/` 目录
- 存在 `AndroidManifest.xml`

**验证通过：** 读取现有项目的包名、SDK 版本等配置，与 `project_config.md` 对比，以用户配置为准。

**验证失败：** AI 必须停止流程，告知用户"当前目录不是 Android 项目，请在已有 Android 项目目录下执行"。

## 分阶段执行规则

当用户要求按照 `start_workflow.md` 执行时，必须严格遵守以下规则：

1. **严格按 Phase 顺序执行**，不得跳步或合并阶段
2. **每个 Phase 完成后必须停下来**，向用户汇报该阶段的执行结果
3. **等待用户明确确认**（如"确认，继续"）后，才能进入下一个 Phase
4. **用户未确认前，不得执行任何下一阶段的操作**
5. 如果用户提出调整意见，先完成调整，再次汇报，再等确认

## 汇报格式要求

每个 Checkpoint 汇报时需包含：
- 当前完成的阶段名称
- 该阶段的具体产出（文件清单、配置摘要等）
- 是否有问题或疑问需要用户决策
- 下一阶段的简要预告

## 模块开发规则（Phase 3）

- 每次只开发一个功能模块
- 每个模块完成后单独汇报，等待确认
- 汇报中需包含当前进度（已完成 X / 共 Y 个模块）

## 导航增量接入规则（Phase 3）

- 每个模块开发完成后，必须将其页面注册到 Navigation Graph
- 必须将新页面与已完成模块的页面串联（按钮跳转、返回逻辑）
- 确保从 App 入口能走通到当前已完成的所有页面
- 第一个模块开发时，需创建 Navigation Graph 基础结构（NavHost、NavController）
- Checkpoint 汇报中必须包含当前可走通的导航路径
- Phase 4 不再负责基础导航搭建，只做全局状态、数据传递、边界场景等联调工作

## 编译验证规则

- Phase 2 至 Phase 5 的每个 Checkpoint 前，必须尝试执行 `./gradlew assembleDebug` 验证编译
- 如果编译失败，AI 必须先修复编译错误，修复后再汇报
- Checkpoint 汇报中必须包含编译状态（通过 / 失败及原因）

## Git 提交规则

- Phase 2 完成后：提交一次，message 为 `chore: project foundation setup`
- Phase 3 每个模块完成后：提交一次，message 为 `feat(模块名): add 模块描述`
- Phase 4 完成后：提交一次，message 为 `feat(navigation): integrate all modules`
- Phase 5 完成后：提交一次，message 为 `chore: final polish and edge cases`
- 提交前先向用户确认，用户同意后再执行 git commit

## 错误恢复规则

- 编译失败：AI 分析错误日志，定位问题，修复后重新验证，不得跳过
- 运行时崩溃：用户提供错误信息或截图，AI 排查并修复
- 如果同一问题修复 3 次仍未解决，AI 必须停下来向用户说明情况，讨论替代方案
- 禁止通过注释代码、删除功能等方式绕过错误

## 跨会话续接规则

- 每个 Checkpoint 汇报时，AI 同时更新项目根目录的 `PROGRESS.md` 文件
- `PROGRESS.md` 记录内容：
  - 当前所处 Phase
  - 已完成的模块列表
  - 未完成的模块列表
  - 最后一次操作的简要说明
- 新会话启动时，AI 必须先读取 `PROGRESS.md`，从上次中断的位置继续
- 用户可通过 "继续" 或 "从上次中断处继续" 触发续接

## Figma MCP 使用规则

### Phase 2 全局 Design Token 提取

AI 必须从 Figma 整体结构中逐项提取以下 Token，不得遗漏：

- 颜色系统：Primary、Secondary、Background、Surface、Error、OnPrimary 等全部颜色值（含透明度）
- 字体系统：字体族、字重、字号、行高（lineHeight）、字间距（letterSpacing）
- 圆角：全局圆角规范（小圆角、中圆角、大圆角的具体 dp 值）
- 间距系统：常用 padding / margin 值（如 4dp、8dp、12dp、16dp、24dp）
- 阴影/Elevation：卡片、弹窗、按钮等组件的阴影参数（elevation 值或 shadow 的 x/y/blur/spread/color）
- 分割线：颜色、粗细
- 图标规范：默认尺寸、颜色

提取后统一配置到 `Color.kt` / `Type.kt` / `Theme.kt` / `Dimens.kt`，后续开发中必须引用这些 Token，禁止硬编码。

### Phase 3 逐模块 UI 提取

AI 在开发每个模块时，必须从 Figma 逐组件提取以下属性：

**布局结构：**
- 父子层级关系（对应 Row / Column / Box）
- Auto Layout 方向、间距（gap）、padding（上下左右分别取值）
- 对齐方式（主轴、交叉轴）
- 填充模式（Fixed / Hug / Fill）

**尺寸与间距：**
- 组件宽高（固定值或比例）
- 内边距（padding，四个方向分别取值）
- 外边距（margin / 与相邻组件的间距）
- 最小/最大宽高约束

**视觉样式：**
- 背景色（含渐变：起止颜色、方向、角度）
- 边框（颜色、粗细、样式）
- 圆角（四个角分别取值，如左上 12dp 右上 0dp）
- 阴影（x偏移、y偏移、模糊半径、扩展、颜色）
- 透明度（opacity）

**文字样式：**
- 字号、字重、行高、字间距
- 颜色
- 对齐方式（左对齐、居中、右对齐）
- 最大行数 / 溢出处理

**交互状态：**
- 默认态、按下态、禁用态、选中态、悬停态
- 每种状态的颜色、透明度、缩放等变化

**图片/图标资源：**
- 通过 Figma MCP 导出所需的图片资源到 `res/drawable`（含多分辨率）
- 图标尺寸、颜色（是否跟随主题色）
- 图片圆角、裁剪方式（Crop / Fit）

### Phase 3 设计走查（每个模块必做）

UI 代码编写完成后、编译验证前，AI 必须执行设计走查：

1. 重新通过 Figma MCP 查看该模块的设计稿
2. 逐项对比以下关键属性是否与设计稿一致：
   - 间距和尺寸（误差不超过 1dp）
   - 颜色值（必须完全一致，不得用近似色）
   - 字体样式（字号、字重、行高）
   - 圆角和阴影
   - 组件对齐方式
3. 如发现不一致，立即修正后再进入编译验证
4. Checkpoint 汇报中需包含"设计走查：已通过"或列出已修正的差异项

### Figma 资源导出失败处理

- 如果 Figma MCP 导出图片失败，AI 应告知用户手动从 Figma 导出并提供文件名和所需分辨率

## API Mock 策略

- 开发阶段所有接口使用 Mock 数据，不依赖真实后端
- 在 `data/remote/` 中定义 API 接口（Retrofit Interface），保持接口规范
- 在 `data/repository/` 中创建 Mock 实现，返回假数据
- Mock 数据应覆盖正常和异常场景（空列表、错误状态等）
- 后续对接真实 API 时，只需替换 Repository 实现，UI 层无需改动

## 大模块拆分规则

- 如果单个模块包含超过 3 个页面，AI 必须将其拆分为子模块
- 每个子模块单独开发、单独汇报
- 拆分时向用户说明拆分方案，确认后再执行
