# Multi-Agent 系统架构规划方案

> 基于 `robot-wxt` / `robot-client` 现有代码库，参考 Relay-Claw 多 Agent 模式设计。

## 一、现状分析

### 当前架构关键模块

| 模块 | 路径 | 职责 |
| --- | --- | --- |
| `useChat.ts` | `robot-client/src/composables/` | 单例 chat 引擎，管理对话生命周期、插件链、tool call |
| `response-provider.ts` | `robot-client/src/services/` | 模型请求/响应/鉴权/SSE 流处理 |
| `conversation-repository.ts` | `robot-client/src/services/` | IndexedDB 会话持久化 |
| `useMcp.ts` | `robot-client/src/composables/` | MCP Server 管理、工具发现与调用 |
| `ws-bridge` | `robot-wxt/src/plugins/built-in/` | WebSocket JSON-RPC 2.0 桥接本地 CLI |
| `sub-agent` | `robot-wxt/src/plugins/core/` | 后台子 Agent（ToolLoopPageAgent） |
| `plugin-runtime.ts` | `robot-wxt/src/plugins/` | 插件系统：Host + Service Bus |

### 当前痛点

1. **对话引擎是单体** —— `useChat` 只有一个全局 `engine`，所有消息共享同一套 tools / model / system prompt
2. **Agent 概念未抽象** —— 现有 `sub-agent` 是面向页面操作的 ToolLoop，不是通用 Agent
3. **无 Agent 路由** —— 没有 @mention → Agent 分发机制
4. **对话与 Agent 耦合** —— 一个 conversation 只对应一个模型配置，无法在同一线程内切换 Agent

---

## 二、目标架构

### 核心概念模型

```
┌─────────────────────────────────────────────────────────┐
│                    Thread (线程)                         │
│  对应 UI 上一个「对话窗口」，有唯一 threadId             │
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  Turn (轮次) │  │  Turn       │  │  Turn       │     │
│  │  @default   │  │  @coder     │  │  @designer  │     │
│  │  agentId    │  │  agentId    │  │  agentId    │     │
│  │  turnId     │  │  turnId     │  │  turnId     │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                         │
│  每个 Turn 绑定一个 Agent，@mention 时切换               │
│  Thread 维护完整消息历史，Agent 只看到自己相关的上下文     │
└─────────────────────────────────────────────────────────┘
```

### 层次架构（自底向上）

```
┌─────────────────────────────────────────────────────────────────┐
│  Layer 4: UI 对接层 (robot-client)                              │
│  RobotChat.vue / RobotChatInput.vue                             │
│  职责: @mention 解析、消息渲染、Agent 头像/标签、输入路由         │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: 适配器层 (robot-wxt / future node-agent)              │
│  ChatAgentAdapter / WsAgentAdapter / NodeAgentAdapter           │
│  职责: 将 AgentRuntime 协议适配到不同宿主环境                    │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: Agent Runtime (独立模块 @webagent/agent-runtime)      │
│  AgentRegistry / AgentRouter / AgentExecutor / ThreadManager    │
│  职责: Agent 生命周期、路由、执行、上下文隔离                    │
├─────────────────────────────────────────────────────────────────┤
│  Layer 1: Agent 协议层                                          │
│  AgentDefinition / AgentMessage / AgentEvent                    │
│  职责: 类型定义、序列化协议、WebSocket 消息格式                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 三、模块划分

### 3.1 `packages/agent-runtime`（新增独立包）

> **核心原则：零 UI 依赖、零浏览器 API 依赖，纯 TypeScript。**

这是整个多 Agent 系统的核心，可以跑在浏览器扩展、Node.js、Deno、甚至 Worker 里。

```
packages/agent-runtime/
├── src/
│   ├── index.ts                     # 公共导出
│   ├── types/
│   │   ├── agent.ts                 # AgentDefinition, AgentConfig
│   │   ├── thread.ts                # Thread, Turn, Message
│   │   ├── events.ts                # AgentEvent 联合类型
│   │   └── protocol.ts             # WebSocket 消息协议
│   ├── core/
│   │   ├── agent-registry.ts        # Agent 注册中心（CRUD）
│   │   ├── agent-router.ts          # @mention 解析 → Agent 路由
│   │   ├── agent-executor.ts        # Agent 执行引擎（tool loop）
│   │   ├── thread-manager.ts        # Thread/Turn 生命周期管理
│   │   └── context-builder.ts       # 按 Agent 裁剪上下文消息
│   ├── tools/
│   │   ├── tool-registry.ts         # 按 Agent 的 Tool 注册与隔离
│   │   └── tool-executor.ts         # Tool 调用执行器
│   ├── skills/
│   │   └── skill-resolver.ts        # 按 Agent 的 Skill 解析
│   ├── transport/
│   │   ├── transport.ts             # Transport 抽象接口
│   │   ├── direct-transport.ts      # 进程内直连（浏览器扩展用）
│   │   └── ws-transport.ts          # WebSocket Transport
│   └── storage/
│       ├── storage.ts               # 存储抽象接口
│       ├── memory-storage.ts        # 内存存储（测试 / 临时）
│       └── idb-storage.ts           # IndexedDB 存储（浏览器端）
├── package.json
├── tsconfig.json
└── vitest.config.ts
```

#### 3.1.1 核心类型定义

```typescript
// types/agent.ts

/** Agent 定义：用户可配置的完整 Agent 描述 */
export interface AgentDefinition {
  /** 唯一标识，如 'coder', 'designer', 'pet-cat' */
  id: string
  /** 显示名称 */
  name: string
  /** Agent 描述 */
  description: string
  /** 头像 URL 或 emoji */
  avatar: string
  /** 系统提示词 */
  systemPrompt: string
  /** 绑定的大模型配置 ID */
  modelId: string
  /** 可用 MCP Tool ID 列表（白名单，空=全部可用） */
  toolIds: string[]
  /** 可用 Skill 名称列表 */
  skillNames: string[]
  /** 是否为内置 Agent（不可删除） */
  builtin?: boolean
  /** Agent 行为标签，用于路由推荐 */
  tags?: string[]
  /** 扩展元数据 */
  metadata?: Record<string, unknown>
}

/** Agent 运行时配置（完全解析后） */
export interface ResolvedAgent {
  definition: AgentDefinition
  /** 解析后的模型配置 */
  model: ResolvedModelConfig
  /** 解析后的工具列表 */
  tools: AgentTool[]
  /** 解析后的 Skill 指令 */
  skills: AgentSkill[]
}

export interface ResolvedModelConfig {
  id: string
  baseURL: string
  apiKey?: string
  requestModel?: string
  /** 透传给 response-provider 的其他参数 */
  extra?: Record<string, unknown>
}

export interface AgentTool {
  name: string
  description: string
  inputSchema: Record<string, unknown>
  /** 工具来源（MCP server ID / built-in） */
  source: string
}

export interface AgentSkill {
  name: string
  description: string
  instructions: string[]
}
```

```typescript
// types/thread.ts

/** 对话线程：对应 UI 上一个完整的对话窗口 */
export interface Thread {
  id: string
  title: string
  /** 线程中所有消息（按时间排序） */
  messages: AgentMessage[]
  /** 线程中的 Turn 列表 */
  turns: Turn[]
  createdAt: number
  updatedAt: number
  metadata?: Record<string, unknown>
}

/** 
 * Turn（轮次）：用户一次 @mention 到 Agent 回复完成的完整交互单元。
 * 一个 Thread 内可以有多个 Turn，每个 Turn 绑定不同的 Agent。
 */
export interface Turn {
  id: string
  threadId: string
  /** 本轮关联的 Agent ID */
  agentId: string
  /** 本轮的消息 ID 范围 [startMessageIndex, endMessageIndex) */
  messageRange: [number, number]
  /** Turn 状态 */
  status: 'pending' | 'streaming' | 'tool_calling' | 'completed' | 'error' | 'cancelled'
  createdAt: number
  completedAt?: number
}

/** 统一消息格式 */
export interface AgentMessage {
  id: string
  threadId: string
  /** 关联的 Turn ID */
  turnId: string
  /** 消息来源的 Agent ID（system 消息为 'system'，用户消息为 'user'） */
  agentId: string
  role: 'system' | 'user' | 'assistant' | 'tool'
  content: string
  /** tool_calls 等扩展字段 */
  toolCalls?: ToolCallInfo[]
  /** tool 消息的工具调用 ID */
  toolCallId?: string
  /** 消息级元数据 */
  metadata?: Record<string, unknown>
  createdAt: number
}

export interface ToolCallInfo {
  id: string
  type: 'function'
  function: {
    name: string
    arguments: string
  }
}
```

```typescript
// types/protocol.ts — WebSocket 传输协议

/** 
 * 基于 JSON-RPC 2.0 扩展，与现有 ws-bridge 协议风格对齐。
 * 复用 ws-bridge 已有的握手/鉴权流程。
 */

/** Client → Runtime: 发送用户消息 */
export interface AgentSendMessage {
  jsonrpc: '2.0'
  id: string
  method: 'agent/send'
  params: {
    threadId: string
    /** @mention 的 Agent ID，未指定时用默认 Agent */
    agentId?: string
    content: string
    /** 附件（图片等） */
    attachments?: Attachment[]
  }
}

/** Runtime → Client: 流式 Agent 响应 */
export interface AgentStreamChunk {
  jsonrpc: '2.0'
  method: 'agent/stream'
  params: {
    threadId: string
    turnId: string
    agentId: string
    /** chunk 类型 */
    type: 'text_delta' | 'tool_call_start' | 'tool_call_delta' | 'tool_result' | 'turn_complete' | 'error'
    data: unknown
  }
}

/** Client → Runtime: Agent CRUD */
export interface AgentManage {
  jsonrpc: '2.0'
  id: string
  method: 'agent/create' | 'agent/update' | 'agent/delete' | 'agent/list'
  params: Partial<AgentDefinition>
}

/** Client → Runtime: Thread 管理 */
export interface ThreadManage {
  jsonrpc: '2.0'
  id: string
  method: 'thread/create' | 'thread/delete' | 'thread/list' | 'thread/get'
  params: {
    threadId?: string
  }
}

/** Client → Runtime: 中断当前 Turn */
export interface TurnCancel {
  jsonrpc: '2.0'
  id: string
  method: 'turn/cancel'
  params: {
    threadId: string
    turnId: string
  }
}
```

#### 3.1.2 核心模块职责

##### AgentRegistry — Agent 注册中心

```typescript
// core/agent-registry.ts

/**
 * Agent 注册中心：管理所有已注册的 Agent 定义。
 * 
 * 职责:
 * - CRUD AgentDefinition
 * - 提供默认 Agent（用户未 @mention 时的兜底）
 * - Agent 定义变更事件通知
 * - 持久化到 Storage
 * 
 * 内置 Agent:
 * - 'default': 通用助手，继承用户当前选择的模型和全部工具
 */
```

##### AgentRouter — @mention 路由

```typescript
// core/agent-router.ts

/**
 * 从用户输入解析 @mention，路由到目标 Agent。
 * 
 * 解析规则:
 * 1. `@coder 帮我写个函数` → agentId='coder', content='帮我写个函数'
 * 2. `帮我写个函数` → agentId='default' (无 @mention)
 * 3. `@coder @designer 协作完成` → agentId='coder' (首个命中，后续作为上下文)
 * 
 * 路由策略:
 * - exactMatch: @id 精确匹配
 * - fuzzyMatch: @显示名称 模糊匹配
 * - autoRoute: 根据消息内容自动选择最佳 Agent（可选，需 LLM 辅助）
 */
```

##### AgentExecutor — Agent 执行引擎

```typescript
// core/agent-executor.ts

/**
 * Agent 执行引擎：接收路由结果，驱动 Agent 完成一个 Turn。
 * 
 * 执行流程:
 * 1. 创建新 Turn（绑定 agentId）
 * 2. 通过 ContextBuilder 裁剪历史消息上下文
 * 3. 注入 Agent 的 systemPrompt
 * 4. 装载 Agent 的 tools 和 skills
 * 5. 调用 ResponseProvider 发起 LLM 请求
 * 6. 处理 tool_calls → tool loop
 * 7. 通过 Transport 推送流式响应
 * 8. 完成 Turn，持久化消息
 * 
 * 关键设计:
 * - 每个 Turn 独立运行，互不阻塞
 * - Tool call 需经过 Agent 的 toolIds 白名单过滤
 * - 支持 AbortController 取消
 */
```

##### ThreadManager — 线程管理器

```typescript
// core/thread-manager.ts

/**
 * Thread 生命周期管理。
 * 
 * 职责:
 * - 创建/删除/列举 Thread
 * - 管理 Thread 内的 Turn 序列
 * - 提供 Thread 级别的消息存取
 * - 与 Storage 适配器交互完成持久化
 * 
 * 与现有 conversation-repository 的关系:
 * - Thread ≈ Conversation，复用现有 IndexedDB schema
 * - Turn 信息存储在 Thread.metadata 中
 * - 消息格式兼容现有 ChatMessage（增加 agentId/turnId 字段）
 */
```

##### ContextBuilder — 上下文裁剪

```typescript
// core/context-builder.ts

/**
 * 按 Agent 身份裁剪 Thread 消息历史，构建发送给 LLM 的 messages 数组。
 * 
 * 策略:
 * 1. 全量上下文: Agent 看到 Thread 内所有消息（默认）
 * 2. 隔离上下文: Agent 只看到属于自己 Turn 的消息 + 用户消息摘要
 * 3. 滑动窗口: 最近 N 条 + 首条系统提示
 * 
 * 每个 AgentDefinition 可配置 contextStrategy:
 * - 'full': 看全部历史
 * - 'isolated': 只看自己的 Turn
 * - 'summary': 其他 Agent 的 Turn 被压缩成摘要
 */
```

### 3.2 Transport 层（解耦通信）

> **这是你说的「方便后续 Node.js / 服务器无缝对接」的关键。**

```typescript
// transport/transport.ts

/**
 * Transport 抽象接口：AgentRuntime 不关心消息怎么传输。
 * 
 * 实现:
 * - DirectTransport: 进程内直连（浏览器扩展 Sidepanel 直接 import）
 * - WsTransport: WebSocket 传输（Node.js CLI / 远程服务器）
 * - MessagePortTransport: Chrome Extension Background ↔ Sidepanel
 */
export interface AgentTransport {
  /** 发送消息到对端 */
  send(message: AgentProtocolMessage): void
  /** 注册消息处理器 */
  onMessage(handler: (message: AgentProtocolMessage) => void): () => void
  /** 连接状态 */
  readonly connected: boolean
  /** 连接/断开 */
  connect(): Promise<void>
  disconnect(): void
}
```

```
场景 1: 浏览器扩展（当前主场景）
┌─────────────┐  DirectTransport  ┌──────────────┐
│ RobotChat UI │ ◄──────────────► │ AgentRuntime │
│ (Sidepanel)  │   (进程内调用)    │ (Sidepanel)  │
└─────────────┘                   └──────────────┘

场景 2: 本地 Node.js Agent（ws-bridge 扩展）
┌─────────────┐   WsTransport    ┌──────────────┐
│ RobotChat UI │ ◄──────────────► │ AgentRuntime │
│ (Sidepanel)  │  (ws://127.0.0.1)│ (Node.js)    │
└─────────────┘                   └──────────────┘

场景 3: 远程服务器
┌─────────────┐   WsTransport    ┌──────────────┐
│ RobotChat UI │ ◄──────────────► │ AgentRuntime │
│ (Web/Ext)    │  (wss://server)  │ (Server)     │
└─────────────┘                   └──────────────┘
```

### 3.3 UI 对接层改造（robot-client）

> **UI 层只负责渲染和交互，不直接驱动 LLM。**

#### 3.3.1 `useAgentChat.ts` — 替代/包装 `useChat.ts`

```typescript
// composables/useAgentChat.ts

/**
 * 多 Agent 对话 composable，包装 AgentRuntime 供 Vue 组件消费。
 * 
 * 与现有 useChat 的关系:
 * - 渐进式替换：先作为 useChat 的上层封装
 * - useChat 降级为「单 Agent 模式」的快捷方式
 * - 新对话默认走 useAgentChat
 * 
 * 暴露:
 * - agents: Ref<AgentDefinition[]>         // 已注册的 Agent 列表
 * - activeThread: Ref<Thread>              // 当前活跃线程
 * - activeTurn: Ref<Turn | null>           // 当前正在执行的 Turn
 * - sendMessage(content, agentId?): void   // 发送消息（可选 @agent）
 * - cancelTurn(turnId): void               // 取消执行
 * - switchThread(threadId): void           // 切换线程
 */
```

#### 3.3.2 `RobotChatInput.vue` — @mention 输入增强

```
现有 RobotChatInput.vue 改造点:
1. 输入框增加 @mention 触发器（输入 @ 后弹出 Agent 列表）
2. Agent 选择后在输入框中渲染为 tag/chip
3. 提交时解析 @mention → 调用 useAgentChat.sendMessage(content, agentId)
4. 输入框顶部显示当前 Turn 的 Agent 头像和名称
```

#### 3.3.3 `RobotChat.vue` — 消息渲染增强

```
现有 RobotChat.vue 改造点:
1. 消息气泡增加 Agent 头像/名称标签
2. Turn 之间增加分隔线（显示 Agent 切换）
3. 不同 Agent 的消息用不同颜色/主题区分
4. 工具调用显示来源 Agent
```

### 3.4 Agent 管理 UI（robot-wxt Options 页）

```
src/options/ 新增:
├── agents/
│   ├── AgentListPage.vue          # Agent 列表管理页
│   ├── AgentEditorDialog.vue      # Agent 编辑弹窗
│   ├── AgentToolSelector.vue      # 工具选择器（从 MCP 工具池选）
│   ├── AgentSkillSelector.vue     # Skill 选择器
│   ├── AgentModelSelector.vue     # 模型选择器
│   └── AgentPromptEditor.vue      # 系统提示词编辑器
```

---

## 四、与现有模块的集成关系

### 4.1 与 `useChat` / `useConversation` 的关系

```
现有路径 (保留，单 Agent 模式):
  RobotChatInput → useChat → responseProvider → LLM
                           → toolPlugin → MCP tools
                           → skillPlugin → Skills

新路径 (多 Agent 模式):
  RobotChatInput → useAgentChat → AgentRouter → AgentExecutor
                                                    ├→ responseProvider (复用!)
                                                    ├→ Agent 专属 tools
                                                    ├→ Agent 专属 skills  
                                                    └→ Agent 专属 systemPrompt

两条路径并存，通过 Thread.metadata.mode 区分:
  mode='classic' → useChat 原有逻辑
  mode='multi-agent' → useAgentChat 新逻辑
```

### 4.2 与 `useMcp` 的关系

```
useMcp (不变):
  ↓ 管理全局 MCP Server 连接池
  ↓ 维护全局 tools 列表

AgentRuntime.ToolRegistry:
  ↓ 从 useMcp.tools 按 Agent.toolIds 过滤
  ↓ 每个 Agent 看到的 tools 是全局工具池的子集
  ↓ Agent 也可以注册自己独有的 custom tools (非 MCP)
```

### 4.3 与 `ws-bridge` 的关系

```
现有 ws-bridge:
  CLI ←→ Background ←→ Sidepanel (JSON-RPC 2.0)
  ↓ 提供 tool/call, sub_agent/run 等方法

多 Agent 扩展:
  ws-bridge 新增 method:
    - agent/send        → 转发给 AgentRuntime
    - agent/stream      ← AgentRuntime 流式推送
    - agent/list        → 列出可用 Agent
    - thread/create     → 创建线程
    
  Node.js 端跑 AgentRuntime:
    CLI 进程启动 AgentRuntime + WsTransport
    浏览器扩展通过 ws-bridge 连接
    Agent 的 tool call 通过 ws-bridge 回调浏览器执行 WebMCP
```

### 4.4 与 `conversation-repository` 的关系

```
ThreadManager.IdbStorage:
  复用现有 IndexedDB 数据库 'tiny-robot-client-conversations'
  Thread → Conversation store (增加 metadata.agentThreadInfo)
  AgentMessage → Message store (增加 agentId, turnId 字段)
  
  迁移策略:
  - 老数据: agentId = 'default', turnId = 自动生成
  - 新数据: 完整的 agent/turn 信息
  - 向后兼容: 读取时缺失字段自动补默认值
```

### 4.5 与 `sub-agent` 核心插件的关系

```
现有 sub-agent:
  ToolLoopPageAgent → 页面操作子 Agent
  createPluginAgent() → Background 插件子 Agent

多 Agent 融合:
  AgentExecutor 可以调用 ToolLoopPageAgent 作为工具之一
  即: 用户自定义 Agent 的 tool 列表可以包含 'web_page_operator'
  Agent → tool_call('web_page_operator', instruction) → ToolLoopPageAgent
```

---

## 五、实施路线（分阶段）

### Phase 1: 基础框架（2-3 周）

> 目标：Agent 定义与注册可用，单 Agent 通过新路径工作

| 任务 | 产出 |
| --- | --- |
| 创建 `packages/agent-runtime` 包 | 骨架 + tsconfig + vitest |
| 实现 `types/` 全部类型定义 | agent.ts, thread.ts, events.ts, protocol.ts |
| 实现 `AgentRegistry` | CRUD + 内置 default Agent + 持久化 |
| 实现 `ThreadManager` | Thread CRUD + 消息存取 |
| 实现 `DirectTransport` | 进程内直连 |
| 实现 `MemoryStorage` | 测试用内存存储 |
| 单元测试全覆盖 | vitest |

### Phase 2: Agent 执行引擎（2-3 周）

> 目标：Agent 能独立完成 tool loop

| 任务 | 产出 |
| --- | --- |
| 实现 `AgentRouter` | @mention 解析 + 路由 |
| 实现 `ContextBuilder` | 3 种上下文策略 |
| 实现 `AgentExecutor` | 完整 tool loop，复用 response-provider |
| 实现 `ToolRegistry` | 按 Agent 过滤 MCP 工具 |
| 实现 `SkillResolver` | 按 Agent 加载 Skill |
| 集成测试 | 模拟多 Agent 对话 |

### Phase 3: UI 集成（2-3 周）

> 目标：用户可以在对话框里 @agent 并看到效果

| 任务 | 产出 |
| --- | --- |
| `useAgentChat.ts` composable | 替代 useChat 的上层封装 |
| `RobotChatInput.vue` @mention | 输入框增强 |
| `RobotChat.vue` 消息渲染 | Agent 头像/标签/分隔线 |
| Agent 管理 Options 页 | AgentListPage + AgentEditorDialog |
| `IdbStorage` 实现 | 复用/扩展现有 IndexedDB |

### Phase 4: WebSocket Transport（1-2 周）

> 目标：Node.js 端可以跑 AgentRuntime

| 任务 | 产出 |
| --- | --- |
| `WsTransport` 实现 | WebSocket 传输层 |
| ws-bridge 协议扩展 | 新增 agent/* 和 thread/* methods |
| Node.js 启动脚本 | `npx @webagent/agent-runtime serve` |
| 端到端联调 | 浏览器 ↔ Node.js AgentRuntime |

### Phase 5: 高级功能（持续迭代）

| 任务 | 说明 |
| --- | --- |
| Agent 间协作 | Agent A 的 tool call 可以 @Agent B |
| Auto-route | LLM 自动选择最佳 Agent |
| Agent 模板市场 | 预设 Agent 模板导入导出 |
| Agent 记忆 | 长期记忆存储与检索 |
| 权限隔离 | Agent 工具调用的细粒度权限控制 |

---

## 六、关键设计决策

### 6.1 为什么独立成 `packages/agent-runtime` 而不是放在 robot-client 里？

1. **可移植性**: 纯 TS 无 Vue/浏览器依赖，可直接跑在 Node.js
2. **测试友好**: 不需要浏览器环境，vitest 直接跑
3. **清晰边界**: UI 层只管渲染，runtime 只管执行
4. **复用性**: agent-server 未来也可以 import 这个包在服务端跑 Agent

### 6.2 为什么用 Thread + Turn 而不是每个 Agent 独立 Conversation？

1. **上下文共享**: 用户在同一对话里 @不同 Agent，Agent 之间可以看到对方的输出作为上下文
2. **体验一致**: 用户感知上是一个连续对话，不是在多个窗口切换
3. **参考 Claude 的 Artifacts**: 类似于 Claude 的 tool use，不同工具的输出都在同一个对话流里

### 6.3 为什么复用 response-provider 而不是 Agent 自己发请求？

1. **复用鉴权**: 现有的 token/fingerprint/inner-auth 体系完整，不要重写
2. **复用流处理**: SSE 解析、错误处理、网关 meta 提取都是稳定逻辑
3. **复用配额**: quota store 的限流/刷新机制不变

### 6.4 WebSocket 协议为什么基于 JSON-RPC 2.0 而不是自定义？

1. **与 ws-bridge 一致**: 现有 ws-bridge 已经用 JSON-RPC 2.0，复用握手和鉴权
2. **行业标准**: MCP 也用 JSON-RPC 2.0，生态兼容
3. **双向通信**: request/response + notification 两种模式天然支持流式推送

---

## 七、风险与约束

| 风险 | 缓解措施 |
| --- | --- |
| 与 `@opentiny/tiny-robot-kit` 的 `useConversation` 耦合太深 | Phase 1-2 先不碰 useChat，useAgentChat 作为独立路径并存 |
| 现有测试基线被破坏 | 严格的向后兼容：老 Conversation 自动识别为 classic 模式 |
| IndexedDB schema 升级 | 仅在 metadata 字段扩展，不改 store 结构 |
| ws-bridge 协议变更影响 CLI | 新增 method 不影响旧 method，CLI 端平滑升级 |
| Agent 工具权限泄漏 | ToolRegistry 严格白名单，denied tools 继续走现有 useToolSettings |

---

## 八、目录结构总览

```
packages/
├── agent-runtime/                    # 🆕 独立多 Agent 运行时
│   ├── src/
│   │   ├── types/                    # 协议 + 类型定义
│   │   ├── core/                     # 核心引擎
│   │   ├── tools/                    # 工具注册与执行
│   │   ├── skills/                   # Skill 解析
│   │   ├── transport/                # 传输层抽象
│   │   └── storage/                  # 存储层抽象
│   ├── package.json
│   └── vitest.config.ts
│
├── robot-client/src/
│   ├── composables/
│   │   ├── useChat.ts                # 保留，classic 模式
│   │   ├── useAgentChat.ts           # 🆕 多 Agent 模式入口
│   │   └── useAgentMention.ts        # 🆕 @mention 输入交互
│   ├── components/
│   │   ├── RobotChatInput.vue        # 改造: 增加 @mention 选择器
│   │   ├── RobotChat.vue             # 改造: 增加 Agent 消息标签
│   │   ├── AgentMentionPopover.vue   # 🆕 @mention 弹出选择面板
│   │   └── AgentBadge.vue            # 🆕 Agent 头像标签组件
│   └── services/
│       └── response-provider.ts      # 不变，被 AgentExecutor 复用
│
├── robot-wxt/src/
│   ├── options/
│   │   └── agents/                   # 🆕 Agent 管理配置页
│   ├── plugins/built-in/
│   │   └── ws-bridge/
│   │       └── types.ts              # 扩展: 新增 agent/* method
│   └── sidepanel/
│       └── agent-runtime-boot.ts     # 🆕 Sidepanel 启动 AgentRuntime
```
