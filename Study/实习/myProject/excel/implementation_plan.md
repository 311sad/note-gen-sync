# 添加自定义计算策略引擎

该计划旨在引入一个灵活的“数量计算策略”引擎，允许用户根据特定的列条件自定义数量的计算公式（多个乘数相乘），并将其持久化到本地 JSON 文件中以便复用。

## User Review Required

> [!IMPORTANT]
> 根据您的反馈，已将前端交互修改为“分两阶段独立弹窗”，并着重说明了进度条、提示信息及国际化的调整。请您再次确认以下计划。

### 1. 两阶段弹窗交互流程
为保持清晰的用户体验，不在原弹窗中揉捏太多功能，采用分步向导模式：
*   **阶段 1：获取与选择 Material Type**
    *   用户上传文件，后端解析出 `Material Type` 列表以及**所有可用列名**（Export 原表头 + `UOM` 列）。
    *   弹出原有的【选择 Material Type】弹窗。用户勾选需要处理的类型后，点击“下一步”（原“确认”按钮文案将被修改）。
*   **阶段 2：策略配置向导**
    *   关闭第一阶段弹窗，弹出全新的【计算策略配置】弹窗。
    *   前端调用 `GET /api/strategies` 获取上次保存的策略（若有）并进行渲染回显。
    *   用户可在此动态添加、修改或删除计算策略。
    *   确认无误后，点击“开始处理并保存”，前端先发送 `POST /api/strategies` 保存配置，随后触发 `POST /api/process` 进行核心计算。

### 2. 进度条、提示语与国际化 (i18n) 调整
*   **进度条与轮播提示**：
    *   由于流程变为两步，将把“正在匹配数据...”的假进度条动画进行阶段切分。
    *   增加进入策略配置界面前/后的专属进度条卡点。
*   **国际化文案**：
    *   在 `i18n.ts` 中新增所有策略配置界面的中英文双语字典。
    *   新增字段如：`strategyConfigTitle` (计算策略配置), `addStrategy` (添加策略), `addCondition` (添加条件), `addMultiplier` (添加乘数), `column` (表列), `fixedNumber` (固定数值), `defaultStrategy` (默认兜底策略) 等等。

### 3. 条件配置（支持多条件 AND）
*   每个自定义策略可以有一个或多个条件。
*   条件格式为：`[列名下拉框] 等于 [用户输入的文本值]`。
*   用户可以点击条件旁边的“+”按钮添加多个条件（多条件之间是“且”的关系，即必须同时满足）。

### 4. “类型与数值”乘法公式设计
*   **乘数项**由两个下拉框/输入框组成：**[数据源类型]** 和 **[具体值]**。
*   **数据源类型**下拉框有两个固定选项：
    1.  `表列 (Column)`：如果选择此项，后面的**[具体值]**就是一个下拉框，列出所有的可用列（如 `Inventqty`, `UOM` 等）。
    2.  `固定数值 (Fixed Number)`：如果选择此项，后面的**[具体值]**就是一个输入框，允许用户手动输入一个数字（如 `2`、`0.5` 等）。
*   用户点击公式的“+”号可以添加下一个乘数项（它们之间默认相乘）。
*   **防重复限制**：如果用户已经选择了一次 `UOM` 列，再次添加乘数项时，不能再次选择 `UOM` 列（下拉框中会置灰或隐藏该选项）。

### 5. 默认兜底策略
*   策略列表的最下方会固定显示一条“默认兜底策略”。
*   当某行数据**不满足任何**上方自定义策略的条件时，将执行此兜底策略。
*   默认兜底策略没有条件，只有一个可编辑的乘法公式。初始状态下，它的公式只有一个乘数项：`表列 (Column)` -> `Inventqty`。用户也可以自行修改这个兜底公式。

### 6. JSON 本地持久化
*   后端将在系统的运行目录下自动生成一个 `config/strategies.json` 文件。
*   新增 `GET /api/strategies` 和 `POST /api/strategies` 接口，使用 Jackson 解析，持久化引擎彻底脱离 MySQL。

---

## Proposed Changes

### [Backend Controllers & Services]
*   **`ReconciliationController.java`**
    *   新增 `/api/strategies` 的 GET 和 POST 端点。
    *   更新 `/api/material-types` 的响应结构，改为返回包含 `materialTypes` 和 `availableColumns`（表头名列表）的对象。
*   **`ExcelReconciliationService.java`**
    *   在 `readAvailableMaterialTypes` 方法中，顺便提取 Export 的表头。
    *   在 `buildResult` 逐行扫描时，增加策略评估引擎：
        1. 获取当前行的列名 -> 值的 Map。
        2. 按顺序遍历策略列表。
        3. 如果匹配条件，则解析其公式（提取指定列的值或固定数字进行连乘）。
        4. 算出最终的 Qty。

### [Backend Models & File System]
*   **`model/CalculationStrategy.java` (NEW)**
    *   定义策略的数据结构（包含 ID, 条件列表, 乘法项列表, 优先级）。
*   **`service/StrategyStorageService.java` (NEW)**
    *   处理 JSON 文件的读写。使用 Jackson `ObjectMapper` 将策略列表序列化/反序列化到 `config/strategies.json`。

### [Frontend Vue & Components]
*   **`i18n.ts`**
    *   新增两阶段弹窗与策略相关的大量翻译键值对。
*   **`api.ts` & `types.ts`**
    *   更新请求响应类型定义，新增 Strategy 相关接口。
*   **`components/StrategyConfigDialog.vue` (NEW)**
    *   新增一个独立的第二阶段弹窗组件。
    *   包含下拉框选型、条件动态增删、防重复列校验。
*   **`AppNew.vue` & `components/Dialogs.vue`**
    *   拆分逻辑，修改弹窗流转。Material Type 弹窗确认后不直接发 process，而是拉起 StrategyConfigDialog。
    *   在两阶段交接时适当切分进度条状态和提示语。

## Verification Plan
*   **阶段流转验证**：确保“确认 Material Type” -> “加载并展示策略弹窗” -> “保存并提交计算”的过程顺畅，且进度条过渡自然。
*   **持久化验证**：重启 Java 进程，刷新前端页面，确保存储在 JSON 中的配置依旧能被读取。
*   **算法验证**：制造测试数据，包含触发条件 1、触发条件 2 和都不触发的行，检查生成的 Excel `Qty` 字段是否严格遵循配置的多乘数连乘公式。
