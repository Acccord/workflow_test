# App Development Workflow (AI-Assisted)

在已有 Android 项目上，配合 AI + Figma MCP 完成完整 App 开发。

> **前提条件：必须在已有 Android 项目目录下执行，且必须提供 Figma 设计稿链接。**
>
> **核心规则：每个 Phase 完成后，AI 必须停下来向用户汇报结果，等待用户确认后才能进入下一个 Phase。绝不跳步。**

---

## Phase 0: 准备工作

### 用户准备：

- [ ] （可选）提前填写 `workflow_android/project_config.md`

> 用户可以什么都不填，直接启动流程。AI 会自动检查并询问缺失的必填信息（含 Figma 链接）。

### AI 自动执行：

AI 在流程启动时自动完成以下操作：

1. 读取 `workflow_android/` 目录下的核心文件
2. 验证当前目录是否为 Android 项目（检查 `build.gradle.kts`、`app/` 等）。如果不是，停止流程并告知用户
3. 读取现有项目的 `build.gradle.kts`（namespace/applicationId/minSdk/targetSdk）和 `strings.xml`（app_name），获取项目已有配置
4. 读取 `workflow_android/project_config.md`，对于 App 名称、包名、Minimum SDK、Target SDK：如果为空，自动用步骤 3 读取到的值回填，无需询问用户
5. 对于需求文档和 Figma 链接：如果为空，AI 必须停下来询问用户
6. 将所有信息回填到 `project_config.md` 中保存
7. 如果用户在 `project_config.md` 中已手动填写了值，以用户填写的为准（覆盖项目读取值）
8. 检测当前运行环境，根据 `workflow_android/entry_point_template.md` 创建对应的入口文件：

| 环境 | 创建的入口文件 |
|------|----------------|
| Claude Code CLI | 项目根目录 `CLAUDE.md` |
| Kiro | `.kiro/steering/init.md` |
| Cursor | 项目根目录 `.cursorrules` |
| Windsurf | 项目根目录 `.windsurfrules` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| 其他 | 跳过 |

> 入口文件创建后，后续新对话 AI 将自动加载，无需用户重复指定。

### 首次启动指令：

> "读取 workflow_android/start_workflow.md，按流程执行"

（无需附带任何其他信息，AI 会自动检查并询问缺失内容）

### 后续启动指令（入口文件已创建后）：

> "按照 start_workflow.md 执行" 或 "继续"

### ⛳ Checkpoint 0

AI 汇报内容：
- 项目配置确认：App 名称、包名、SDK 版本
- 检测到的运行环境：[工具名称]
- 已创建的入口文件：[文件路径]
- 需求文档：已获取 / Figma：已获取
- 准备就绪，等待确认进入 Phase 1

**→ 等待用户确认："确认，继续"**

---

## Phase 1: 需求拆解

**AI 执行内容：**
- 分析需求文档，拆分成独立的功能模块
- 列出每个模块包含的页面
- 确定模块间依赖关系
- 排出推荐的开发顺序

**产出格式：**

| 顺序 | 模块 | 页面 | 依赖 |
|------|------|------|------|
| 1 | 基础搭建 | - | 无 |
| 2 | 登录注册 | 登录页、注册页 | 基础搭建 |
| 3 | 首页 | 首页、搜索 | 登录注册 |

### ⛳ Checkpoint 1

AI 汇报内容：
- 共拆分出 X 个功能模块
- 开发顺序建议：模块A → 模块B → 模块C → ...
- 预计涉及 X 个页面
- 是否有需求不明确的地方，列出疑问

**→ 等待用户确认："确认，继续" 或 提出调整意见**

---

## Phase 2: 项目基础搭建

**AI 执行内容：**
- 读取现有项目的依赖和配置，避免重复添加
- 补充缺失的依赖到 `libs.versions.toml` 和 `build.gradle.kts`
- 在现有目录结构上补充缺失的目录（data / domain / di / util）
- 创建网络层基础（Retrofit 配置、拦截器）
- 创建 Room 数据库基础
- 创建公共类（`Resource<T>` sealed class 等）
- 浏览 Figma 整体结构，逐项提取全局 Design Token（颜色系统、字体系统、圆角、间距、阴影、分割线、图标规范，详见 `workflow_rules.md`）
- 配置 `Color.kt` / `Type.kt` / `Theme.kt` / `Dimens.kt`，后续开发必须引用 Token，禁止硬编码

### ⛳ Checkpoint 2

AI 执行：
1. 运行 `./gradlew assembleDebug` 验证编译
2. 编译通过后，更新 `PROGRESS.md`

AI 汇报内容：
- 已添加的依赖清单
- 已创建的目录和文件清单
- Theme 配置摘要（主色、字体等）
- 编译状态：✅ 通过 / ❌ 失败（附原因）

用户确认后，AI 执行 Git 提交：`chore: project foundation setup`

**→ 等待用户确认："确认，继续" 或 提出调整意见**

---

## Phase 3: 逐模块开发（循环执行）

按 Phase 1 确定的顺序，每次开发一个模块。

**AI 每个模块的执行步骤：**

1. 通过 Figma MCP 逐组件提取该模块对应页面的详细属性（布局层级、间距、颜色、字体、圆角、阴影、交互状态等，详见 `workflow_rules.md`）
2. 创建 Data 层（API 接口、DTO、Repository 实现）
3. 创建 Domain 层（Model、Repository 接口）
4. 创建 UI 层（ViewModel → Composable Screen → Preview）
5. **导航接入（增量式）：** 将该模块的页面注册到 Navigation Graph，并与已完成模块的页面串联（按钮跳转、返回逻辑等），确保从 App 入口可以走通到当前模块
6. 设计走查：重新对照 Figma 设计稿，逐项检查间距、颜色、字体、圆角、对齐等是否一致，发现差异立即修正
7. 运行 `./gradlew assembleDebug` 验证编译

### ⛳ Checkpoint 3-N（每个模块一个 Checkpoint）

AI 执行：
1. 编译验证通过后，更新 `PROGRESS.md`

AI 汇报内容：
- 当前完成的模块名称
- 创建/修改的文件清单
- 该模块的关键实现说明（API 接口、页面交互逻辑等）
- 导航接入：已串联的页面路径（如：启动页 → 登录页 → 首页 → 当前模块页面）
- 设计走查：✅ 已通过 / 已修正 X 处差异（列出修正项）
- 编译状态：✅ 通过 / ❌ 失败（附原因）
- 已完成模块数 / 总模块数（进度）
- 下一个待开发的模块

用户确认后，AI 执行 Git 提交：`feat(模块名): add 模块描述`

**→ 等待用户确认："确认，继续下一个模块" 或 提出调整意见**

---

## Phase 4: 整合与联调

**AI 执行内容：**
- 检查完整导航流程：从 App 启动到每个页面的路径是否都能走通
- 处理模块间数据传递（如登录态传递、ID 传参等）
- 配置全局状态管理（登录态、Token 等）
- 检查并修复页面衔接问题（转场动画、返回栈、深链接等）
- 处理边界场景下的导航（未登录拦截、Token 过期跳转等）

### ⛳ Checkpoint 4

AI 执行：
1. 运行 `./gradlew assembleDebug` 验证编译
2. 更新 `PROGRESS.md`

AI 汇报内容：
- Navigation 路由结构
- 全局状态管理方案
- 已知的衔接问题及修复情况
- 编译状态：✅ 通过 / ❌ 失败（附原因）

用户确认后，AI 执行 Git 提交：`feat(navigation): integrate all modules`

**→ 等待用户确认："确认，继续" 或 提出调整意见**

---

## Phase 5: 收尾

**AI 执行内容：**
- 添加启动页 / 引导页（如需要）
- 处理边界情况（无网络、空数据、错误提示）
- 代码清理和优化

### ⛳ Checkpoint 5（最终汇报）

AI 执行：
1. 运行 `./gradlew assembleDebug` 最终编译验证
2. 更新 `PROGRESS.md`，标记项目完成

AI 汇报内容：
- 项目整体完成情况
- 全部文件清单
- 编译状态：✅ 通过 / ❌ 失败（附原因）
- 待用户手动验证的事项
- 打包命令：`./gradlew assembleRelease`

用户确认后，AI 执行 Git 提交：`chore: final polish and edge cases`

**→ 项目完成**

---

## 常用 AI 指令模板

| 场景 | 指令 |
|------|------|
| 启动流程 | "读取 workflow_android/start_workflow.md，按流程执行" |
| 确认继续 | "确认，继续" |
| 调整后继续 | "XX 地方改一下：[说明]，改完继续" |
| 改样式 | "这个页面的 XX 和设计稿不一致，[截图]，帮我调整" |
| 修 Bug | "运行时报错：[错误信息]，帮我排查" |
| 跳过模块 | "这个模块先跳过，做下一个" |
| 续接进度 | "继续" 或 "从上次中断处继续"（AI 自动读取 PROGRESS.md） |

---

## 跨会话续接机制

一个完整 App 不可能在一次对话中完成。为保证换了新对话后能无缝衔接：

- AI 在每个 Checkpoint 自动更新项目根目录的 `PROGRESS.md`
- `PROGRESS.md` 内容示例：

```markdown
# Project Progress

## 当前阶段
Phase 3: 逐模块开发

## 已完成
- [x] Phase 0: 准备工作
- [x] Phase 1: 需求拆解（共 6 个模块）
- [x] Phase 2: 项目基础搭建
- [x] 模块 1: 登录注册
- [x] 模块 2: 首页

## 进行中
- [ ] 模块 3: 商品详情

## 待完成
- [ ] 模块 4: 购物车
- [ ] 模块 5: 订单
- [ ] 模块 6: 个人中心
- [ ] Phase 4: 整合与联调
- [ ] Phase 5: 收尾

## 最后更新
完成登录注册和首页模块，下一步开发商品详情页。
```

- 新对话中只需说 **"继续"**，AI 会自动读取 `PROGRESS.md` 并从中断处接着做
