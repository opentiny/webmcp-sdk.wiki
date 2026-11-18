# 主/子 Agent 多轮上下文压缩与页面快照折叠架构设计

## 1. 文档定位

本文定义 `tiny-robot-client`（Web / SidePanel 主对话 Agent）与 `tiny-robot-wxt`（SidePanel `web_page_operator` 子 Agent 及 Background `ContentAgent`）共享的**分层上下文压缩与自愈架构**，涵盖：

- 分层压缩策略（L0 预算解析 → L1 页面快照语义折叠 → L2 工具输出微压缩 → L3 滚动增量摘要 / 步骤账本归档 → L4 HTTP 400/413 超长自愈重试）
- 跨模块分层结构与跨包边界契约
- 主 Agent 与子 Agent 各自的请求投影数据流向
- 重型 SPA 页面（全量锚点、整页重排巨型 Diff、多层 MCP JSON 包装）的工程不变量
- 改动模块索引与参数矩阵

相关规格文档：

- Phase 1 Spec：`packages/robot-wxt/specs/REQ-20261118-context-compression/`
- Phase 2 Spec：`packages/robot-wxt/specs/REQ-20261118-context-compression-phase2/`
- 子 Agent 步数预算：`packages/robot-wxt/specs/REQ-20261020-sub-agent-step-budget/`

---

## 2. 核心设计目标与四条铁律

针对本工程中主/子 Agent 频繁调用 `page-agent-tool` 产生数十 KB 级 ARIA YAML 页面树与重排 Diff、导致多轮或多步后上下文迅速溢出的问题，整体架构遵循四条核心不变量：

1. **纯后台出站投影（Non-Destructive Projection）**：所有折叠、截断与摘要替换**仅作用于发往 LLM 的出站请求副本**，不原地篡改前端 `messages`、IndexedDB 持久化记录、UI 消息气泡或 `sub-agent-run` 任务回放日志。
2. **页面状态语义等价（Anchor + Active Deltas）**：`page-agent-tool` 并非每次都返回全量树（`@opentiny/next-sdk` 同页后续操作默认输出增量 `diffText`）。不能简单“只留最后 1 条输出”，必须保留**当前目标 URL 最新一次 `FULL_SNAPSHOT` 全量锚点 + 其后未被覆盖的活跃 `DIFF_SNAPSHOT` + 最新 1 条 `SEARCH_SNAPSHOT`**，同时完整保留外层 `url`、`title`、`scrollResult`、`warning`、`error`、`dialogs`、`validationErrors`、`tooltips` 元数据。
3. **协议与网关契约零破坏**：
   - 主 Agent 投影必须在 `useChat.ts` 首插件注入 `id` / `temp_id` **之后**执行，保留每条消息的 `id` / `temp_id` 以满足 `agent-server` `id_mapping` 落库契约；
   - 任何整条消息级裁剪必须以 `assistant(tool_calls) + 紧随的全部 tool(tool_call_id)` 为**不可分割原子组**同留同删，严禁产生孤立 `tool` 消息；
   - DeepSeek 思考模型清理历史思考文本时只置空为 `reasoning_content: ""`，保留属性键名。
4. **KV Cache 前缀友好**：
   - 子 Agent 历史消息采用**水位线批量折叠**（过期快照累计可省 `>= 12,000 tokens` 或总输入 `>= 45%` 预算时一次性折叠），避免每步改写刚发过的倒数第 2 条消息导致前缀缓存每步失效；
   - 队尾刚追加的最新重排大 Diff 在**首次入栈当刻**即剥离废弃 `- ` 删除行，零历史前缀破坏。

---

## 3. 整体模块分层架构图

共享纯函数核心下沉在 `packages/robot-client/src/utils/context-compression/`（零 DOM / `window` / `localStorage` / Vue 依赖），经 `wxt-bridge` 暴露给扩展 SidePanel 与 Background Service Worker 复用。

```mermaid
flowchart TB
  subgraph entryLayer["运行时调用入口层"]
    direction LR
    mainChat["主 Agent: useChat.ts\n(Web & SidePanel 对话)"]
    sideSub["SidePanel 子 Agent: local-tools.ts\n(web_page_operator)"]
    bgSub["Background 子 Agent: background-agent-runner.ts\n(ContentAgent 插件流式会话)"]
  end

  subgraph adapterLayer["端侧编排与拦截适配层"]
    direction LR
    chatPlugin["chat-context-compression.ts\n主对话 onBeforeRequest 插件\n(检查点回放 + L1 + L2 + L3 增量摘要)"]
    mainProvider["response-provider.ts\n主对话 SSE 流式 Fetch\n(首包前 L4 400/413 自愈重试)"]
    subPruner["sub-agent-context-pruner.ts\n子 Agent prepareStep 裁剪器\n(水位线 L1 + L2 + L3 动作账本归档)"]
    subFetch["chat-completions-fetch.ts\n子 Agent 出站 Fetch 守卫\n(L4 400/413 自愈重试)"]
    wxtBridge["extension/wxt-bridge/context-compression.ts\n跨包稳定导出桥"]
  end

  subgraph coreLayer["共享纯函数核心层 (robot-client/src/utils/context-compression/)"]
    direction LR
    estimator["L0: token-estimator.ts\n模型窗口解析 (128k 兜底 + 运行期学习上限)\nCJK/ASCII 双权重估算"]
    snapshotPruner["L1: page-snapshot-pruner.ts\n多层 MCP JSON 递归解包/回包\nAnchor + Active Deltas 折叠\n重排大 Diff 去重 & 删除行剥离"]
    masker["L2 & 保底 L3: observation-masker.ts\n单条 32k 硬封顶\n60% 软水位滑窗遮蔽\n85% 原子配对块裁剪"]
    compactor["L3 (主对话): rolling-compaction.ts\n75% 增量摘要检查点构建与回放"]
    recovery["L4: overflow-recovery.ts\n400/413 溢出识别与窗口上限提取\n跨模块全局窗口缓存 & 紧急收缩"]
  end

  mainChat --> chatPlugin
  mainChat --> mainProvider
  sideSub --> subPruner
  sideSub --> subFetch
  bgSub --> subPruner
  bgSub --> subFetch

  chatPlugin --> estimator
  chatPlugin --> snapshotPruner
  chatPlugin --> masker
  chatPlugin --> compactor
  mainProvider --> recovery

  subPruner --> wxtBridge
  subFetch --> wxtBridge
  wxtBridge --> estimator
  wxtBridge --> snapshotPruner
  wxtBridge --> masker
  wxtBridge --> recovery
```

---

## 4. 五级分层压缩策略（L0 – L4）

记模型的有效输入预算为：

$$B = \max\bigl(8192,\ \min(\text{configuredWindow}, \text{learnedWindow}) - \text{maxOutputTokens} - 4096 - \text{estimatedToolsTokens}\bigr)$$

| 层级 | 模块 | 触发条件 | 核心处理策略 |
| --- | --- | --- | --- |
| **L0 预算解析** | `token-estimator.ts` | 每次请求前 | 显式 `contextWindow` 优先 → 模型名后缀匹配（`-32k` / `-64k` / `claude-*` 200k）→ 默认兜底 **`128_000`** tokens；再叠加上游 400 报错动态学习到的真实上限 `learnedWindow` 取最小值。 |
| **L1 页面快照语义折叠** | `page-snapshot-pruner.ts` | 主 Agent：每轮立即投影<br>子 Agent：队尾大 Diff 立即瘦身；历史快照满 `12k tokens` 或总输入 `>= 0.45 B` 批量折叠 | 1. **多层解包**：`unwrapNestedMcpText` 递归穿透 WebMCP 2~3 层 JSON 外壳并逆序无损回包。<br>2. **豁免保护**：`executeJavascript` 与 `clipboard` 原样保留。<br>3. **跨轮清理**：主 Agent 最后一条真实 `user` 消息之前的历史轮次快照全部折叠为 `[Page snapshot omitted ...]`。<br>4. **Anchor + Active Deltas**：活跃区间仅保留最新目标 URL 的最后一条 `FULL_SNAPSHOT` 锚点、最新一条 `SEARCH_SNAPSHOT` 及未被覆盖的同 URL `DIFF_SNAPSHOT`。<br>5. **重排大 Diff 治理**：淘汰早于最新重排大 Diff（`>= 12k chars` 或新增行占锚点 `>= 45%`）的历史重排大 Diff；对保留的大 Diff（`>= 8k chars`）剥离 `- ` 废弃旧节点行，浓缩为 `[- N stale lines removed]`，完整保留 `+ ` 存活节点。 |
| **L2 通用重型工具微压缩** | `observation-masker.ts` | 单条 `> 32,000 chars` 或总估算 `> 0.60 B` | 1. **单条硬封顶**：非活跃结构化页面快照的单条 `tool` 文本超过 `32,000` 字符时保留首尾各 45% 并截断中间。<br>2. **60% 软水位滑窗遮蔽**：保护尾窗（主 Agent 最近 2 个完整用户轮次；子 Agent 最近 8 条消息 / 约 4 步）之外的历史思考内容置空（兼容 OpenAI `reasoning_content: ""` 与 ai-sdk `{ type: 'reasoning' }` 块），并将超过 `2,000` 字符的历史 `tool` 输出缩减为首尾各 `300` 字符摘要。 |
| **L3 语义归档与原子裁剪** | 主：`rolling-compaction.ts` + `observation-masker.ts`<br>子：`sub-agent-context-pruner.ts` | 主：`> 0.75 B` 摘要，`> 0.85 B` 保底裁剪<br>子：`> 0.75 B` 账本归档 | - **主 Agent（75% 滚动增量摘要）**：保留最近 2 个完整轮次，将更早历史连同上一版摘要静默调用同模型生成结构化 `<conversation_memory_summary>`，连同锚点 `compactedUntilAnchorId` 存入 `conversation.metadata.compaction`；后续轮次在 `onBeforeRequest` 开头直接回放检查点跳过已归档前缀。若摘要失败或单轮极端超大仍 `> 0.85 B`，按原子工具调用组裁剪最早历史。<br>- **子 Agent（75% 动作账本归档）**：保留首条任务指令、`stepBudget` 提醒与最近完整步骤，将早期步骤对折叠为 `<system-reminder>[已完成早期步骤摘要]...`（仅含步骤序号、工具名、动作/元素编号与成功状态，不拼入不可信网页正文）。 |
| **L4 溢出自愈与窗口学习** | `overflow-recovery.ts` | 上游返回 HTTP `400` / `413` 且命中上下文超长特征（流未吐出可见增量前） | 解析上游报错中的真实窗口上限写入全局 `Symbol.for('com.opentiny.robot.learnedModelContextWindows')`（无数字时按当前估算总量的 75% 推断），执行 `emergencyShrinkMessages` 强制收缩至安全水位并自动透明重发 **1 次**。 |

---

## 5. 核心数据流向图

### 5.1 WebMCP 页面快照三层序列化与无损解包流向

真实运行时中，`page-agent-tool` 从页面 MAIN World 到主/子 Agent 请求体会经历多层 JSON 包装，`unwrapNestedMcpText` 对其执行栈式剥离与逆序回包：

```mermaid
sequenceDiagram
  participant Page as 页面 MAIN World (@opentiny/next-sdk)
  participant Bridge as page-tool-bridge.ts (toMcpToolResult)
  participant Caller as useChat.ts (主) / build-tools.ts (子)
  participant Pruner as page-snapshot-pruner.ts (unwrapNestedMcpText)
  participant LLM as 出站请求体 (messages)

  Page->>Bridge: JSON.stringify({ content: [{ type: "text", text: JSON.stringify({ url, title, content }) }] })
  Bridge->>Caller: 识别为 string，外包一层 { content: [{ type: "text", text: sdkString }] }
  Note over Caller: 主 Agent 再 JSON.stringify(content) 形成第 3 层数组壳<br/>子 Agent textFromMcpResult 提取后保留 2 层壳
  Caller->>Pruner: 传入原始 tool 文本 rawText
  Pruner->>Pruner: 循环解包 (maxDepth=4) 直达最内层 { url, title, content, scrollResult, ... }
  Pruner->>Pruner: 仅替换或瘦身内层 stateObj.content，保留全部外层业务元数据
  Pruner->>LLM: 按 wrappers 栈逆序逐层 JSON.stringify 原样回包发出
```

### 5.2 主 Agent（`useChat`）单次请求出站数据流向

```mermaid
flowchart TD
  uiStore["前端响应式 messages & IndexedDB\n(始终保持完整原始快照，永不篡改)"]
  step1["1. useChat 首插件: 注入已有 id 与新消息 temp_id"]
  step2["2. skillPlugin & element-context: 展开技能指令与元素引用文本"]
  step3["3. chat-context-compression 插件 (onBeforeRequest)"]

  subgraph compressionPipeline["主对话压缩流水线"]
    direction TB
    c0["Step 0: 读取 conversation.metadata.compaction\n若命中锚点则直接裁去已归档历史并注入摘要"]
    c1["Step 1 (L1): foldPageSnapshots(foldPastTurns: true)\n历史轮次快照全折叠 + 当轮保留 Anchor & 最新重排瘦身 Diff"]
    c2["Step 2 (L2): compressMessagesForBudget(skipHardDrop: true)\n单条 32k 硬封顶 + 超 60% 软水位保护近 2 轮清理旧思考与长输出"]
    c3{"总估算 > 75% 预算?"}
    c3Yes["Step 3 (L3a): 静默生成增量摘要\n持久化更新 metadata.compaction 检查点"]
    c4["Step 4 (L3b): 超 85% 硬水位保底原子组裁剪"]
    c0 --> c1 --> c2 --> c3
    c3 -->|"是"| c3Yes --> c4
    c3 -->|"否"| c4
  end

  step4["4. requestContextLogPlugin: 记录压缩后消息数与折叠统计"]
  step5["5. response-provider.ts 发起流式请求"]
  step6{"首包前收到 400/413 超长报错?"}
  step6Yes["L4: 学习真实窗口上限 + emergencyShrinkMessages\n透明收缩重发 1 次"]
  sseOut["正常消费 SSE 流并写回 UI"]

  uiStore --> step1 --> step2 --> step3 --> compressionPipeline --> step4 --> step5 --> step6
  step6 -->|"是"| step6Yes --> sseOut
  step6 -->|"否"| sseOut
```

### 5.3 子 Agent（`ToolLoopPageAgent`）多步循环数据流向

```mermaid
flowchart TD
  toolExec["步骤 N: 执行 page-agent-tool / 自定义工具\n原始完整输出记入 task-log history 供 UI 卡片回看"]
  prep["进入下一步 wrappedPrepareStep(stepNumber, messages)"]

  subgraph subPipeline["sub-agent-context-pruner.prune()"]
    direction TB
    s1{"过期快照 >= 12k tokens\n或总输入 >= 45% 预算?"}
    s1Batch["全量执行 L1: 一次性批量折叠全部历史过期快照\n+ 剥离队尾最新大 Diff 的 - 删除行"]
    s1Tail["KV Cache 保护模式: 前序历史消息逐字不动\n仅对队尾刚入栈的最新大 Diff 即时剥离 - 删除行"]
    s2["L2: 单条 32k 硬封顶 + 超 60% 软水位保护近 4 步清理早期 reasoning/tool"]
    s3{"仍 > 75% 硬水位?"}
    s3Yes["L3: 将早期步骤原子块归档为\n<system-reminder>[已完成早期步骤摘要]..."]
    s1 -->|"是"| s1Batch --> s2
    s1 -->|"否"| s1Tail --> s2
    s2 --> s3
    s3 -->|"是"| s3Yes
  end

  budgetStep["叠加 stepBudget.plan()\n(75% 步数预算提醒 / 末步移除 tools 强制收尾)"]
  fetchGuard["chat-completions-fetch.ts 出站\n(若遇 400/413 超长则 L4 学习窗口并紧急收缩重发 1 次)"]
  returnMain["任务结束: local-tools.ts 拆分结果\n精简总结入主对话 tool.content，完整轨迹入 _meta 旁路"]

  toolExec --> prep --> subPipeline --> budgetStep --> fetchGuard --> returnMain
```

---

## 6. 改动文件职责清单

| 所属包 | 文件路径 | 职责说明 |
| --- | --- | --- |
| `tiny-robot-client` | `src/utils/context-compression/token-estimator.ts` | L0 模型窗口解析（128k 兜底 + 运行期学习窗口约束）与零依赖字符启发式 Token 估算 |
| `tiny-robot-client` | `src/utils/context-compression/page-snapshot-pruner.ts` | L1 多层 MCP JSON 递归解包/回包、`FULL`/`DIFF`/`SEARCH` 识别、重排大 Diff 去重与 `- ` 删除行剥离 |
| `tiny-robot-client` | `src/utils/context-compression/observation-masker.ts` | L2 单条 32k 硬封顶、60% 软水位滑窗遮蔽、85% 原子工具配对组裁剪 |
| `tiny-robot-client` | `src/utils/context-compression/rolling-compaction.ts` | L3 主对话增量摘要提示词构造、锚点切分、安全转义注入与检查点读写 |
| `tiny-robot-client` | `src/utils/context-compression/overflow-recovery.ts` | L4 上下文溢出 400/413 特征识别、窗口上限提取、全局窗口学习缓存与紧急消息收缩 |
| `tiny-robot-client` | `src/extension/wxt-bridge/context-compression.ts` | 面向 `tiny-robot-wxt`（含 Background SW）的跨包稳定公共出口 |
| `tiny-robot-client` | `src/composables/chat-context-compression.ts` | 主 Agent `onBeforeRequest` 上下文压缩与增量摘要检查点插件 |
| `tiny-robot-client` | `src/composables/useChat.ts` | 在 `id`/`temp_id` 与 `element-context` 之后、`requestContextLogPlugin` 之前挂载压缩插件 |
| `tiny-robot-client` | `src/services/response-provider.ts` | 主 Agent 流式请求首包前捕获 HTTP 400/413 上下文超长错误并透明收缩重试 1 次 |
| `tiny-robot-client` | `src/types/model-config.ts`、`model-types.ts`、`useModelLoader.ts` | 扩展可选 `contextWindow` 与 `maxOutputTokens` 模型配置字段透传 |
| `tiny-robot-wxt` | `src/plugins/core/sub-agent/sub-agent-context-pruner.ts` | 子 Agent 每步水位线快照折叠、L2 微压缩与 75% 早期步骤账本归档编排 |
| `tiny-robot-wxt` | `src/plugins/core/sub-agent/tool-loop-page-agent.ts` | 在 `wrappedPrepareStep` 串联 `contextPruner` 与 `stepBudget`，记录已完成步骤账本 |
| `tiny-robot-wxt` | `src/plugins/core/sub-agent/chat-completions-fetch.ts` | 子 Agent 出站 Fetch 层捕获 HTTP 400/413 上下文超长错误并透明收缩重试 1 次 |
| `tiny-robot-wxt` | `src/plugins/core/sub-agent/llm-endpoint*.ts`、`create-plugin-agent.ts` | SidePanel 与 Background 子 Agent LLM 接入点透传 `contextWindow` / `maxOutputTokens` |

---

## 7. 实测收益基线（华为云 ECS 自定义购买页复杂场景）

| 场景 | 压缩前 | 压缩后 | 缩减幅度 |
| --- | ---: | ---: | ---: |
| 主 Agent 跨多站点调研会话（70 条消息，`tool` 消息体积） | 111.6 KB | 17.6 KB | **-84.2%** |
| 主 Agent 华为云 ECS 购买页连续重排（24 条消息 → 60 条消息长程操作） | 24 条即达 562.2 KB (`114.4k tokens`) | 跑满 60 条仅 **152.6 KB (`32.9k tokens`)** | **步数 ×2.5，体积 -72.9%** |
| 子 Agent 华为云 ECS 购买页 11 步规格与计费核验（24 条消息） | 单步重排 Diff 即达 35KB+ | 全程稳定 **172.6 KB (`44.5k tokens`)** 且 100% 保持前序 KV Cache 命中 | **零溢出、零前缀抖动** |
