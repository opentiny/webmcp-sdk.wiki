# WXT 扩展合并架构重构设计

| 项 | 值 |
| --- | --- |
| 状态 | 设计稿（待实施） |
| 设计日期 | 2026-08-05 |
| 目标工程 | `web-agent-enterprise/packages/robot-extension` + `robot-client` |
| 对照工程 | 同级目录 `next-sdk/packages/next-wxt`（与 `webmcp-sdk` 同源架构） |
| 上游参考 | [next-wxt 扩展插件技术架构文档](https://github.com/opentiny/webmcp-sdk/wiki/next%E2%80%90wxt-%E6%89%A9%E5%B1%95%E6%8F%92%E4%BB%B6%E6%8A%80%E6%9C%AF%E6%9E%B6%E6%9E%84%E6%96%87%E6%A1%A3)、AI SDK v7 `ToolLoopAgent`、[A2A Protocol](https://a2a-protocol.org/latest/specification/) |
| 核心决定 | 合并两边优点：保留本工程主/子 Agent 产品形态；WebMCP 与页面工具路径全面采用 next-wxt；薄 Background；同进程内存 A2A；页面操作全部下沉 MAIN；插件化扩展 |

本文汇总合并重构的目标架构、分层原则、能力平替结论、A2A 协作模型、Skills 策略、插件化边界与迁移阶段。相关现状文档见：

- [多页面 PageAgent 运行架构](./console-assistant/multi-page-runtime-design.md)
- [Tab Workspace 设计](./robot-extension-tab-workspace-design.md)
- [Main World 通信机制设计](./robot-extension-main-world-bridge-design.md)
- [Task Log 设计](./console-assistant-task-log-design.md)

---

## 1. 一句话总览

**主 Agent 与子 Agent 同驻 Sidepanel**：主↔子用 **A2A 语义 + 内存 Transport** 协作；子 Agent 基于最新 **ai-sdk `ToolLoopAgent`** 编排，**只调用工具**；所有页面 WebMCP 的定义与执行下沉到 **页面 MAIN world** 的 `document.modelContext`；Sidepanel 用 `browser.scripting.executeScript` 发现与执行；Background 极薄且 **不做** 工具消息中转，也 **不提供** 远程 WebAgent 连接入口；Skills 保留现有能力并补齐 next-wxt 在线编辑；大功能一律插件化接入。

---

## 2. 合并动机与取舍

### 2.1 两边现状对照

| 维度 | 当前 `robot-extension` | `next-wxt`（next-sdk / webmcp-sdk） |
| --- | --- | --- |
| 产品形态 | 主 Agent（robot-client）+ 子 Agent（PageAgentCore），多 Tab Workspace | 侧栏 TinyRemoter 本地对话为主；可选远程 WebAgent |
| 页面工具路径 | 六层消息桥：Sidepanel → BG Port/Message → content → MAIN `PageController` | content 注入 MAIN；Sidepanel `executeScript` 直连 `modelContext` |
| Background | 胖：MCP Server、Workspace 状态机、page-tool-router、Host 注册表 | 薄：少量原生 API /（其实现有远程 WebAgent，本合并方案 **不采纳**） |
| 子 Agent | 阿里 `page-agent` + 固定 `page_controller.*` 白名单 | 无独立子 Agent；页面能力以 WebMCP 工具暴露给 Remoter |
| Skills | IndexedDB + 内置 Skill + GitHub/本地导入（robot-client） | 内置 + `skills-overrides` + Options 树编辑 / zip |
| 扩展方式 | 分层 + 依赖注入，无统一插件壳 | Vite 插件 + Remoter builtin 挂载，无企业级主/子 Agent |

### 2.2 保留 / 抛弃 / 新增

**保留（来自当前工程）**

- 主 Agent + 子 Agent 分工（主负责对话与任务拆解，子负责页面执行）
- 主、子均运行在 Sidepanel（不绑业务页生命周期）
- Workspace / Tab Group / selected-tab lease / 多 operation 并行规则
- Task Log、取消/停摆/心跳、LLM 跟随主模型等运行时能力（换协议承载，不丢功能）
- Skills：内置打包、IndexedDB 用户 Skill、GitHub/本地导入、AutoSkill 等现有体验

**抛弃**

- Background 中的工具/Agent 消息中转（Port MCP、`page_controller` 路由、Host 注册表作为运行前提）
- `main-world-bridge` + 固定 `PAGE_CONTROLLER_METHODS` 白名单作为页面能力面
- Sidepanel 持有 / 桥接 `PageController` / `RemotePageController` / `WorkspaceRemotePageController`
- 阿里 `PageAgentCore` 作为子 Agent 编排内核
- 远程 WebAgent 连接插件（`useWebAgentServer` / BG 连远端 MCP）：为精简架构明确不做

**采纳（来自 next-wxt）**

- WebMCP：`document.modelContext` 注册/发现/执行
- content 注入 `runtime` + `register-page-agent-tool`（或等价 MAIN 工具包）+ 域名 `mcp-servers` IIFE
- Sidepanel `setupLocalTools` + `executeScript(world: 'MAIN')` 代理页面工具
- Options Skills 在线树编辑、`skills-overrides`、zip 导入导出

**新增（合并方案）**

- 同进程 **InMemory A2A Transport**（A2A 管 Agent 协作）
- 子 Agent = **ai-sdk v7 `ToolLoopAgent`**
- 统一 **ExtensionPlugin** 插件壳

---

## 3. 设计原则（硬约束）

1. **Background 极薄**：禁止在 Background 写业务消息传递与工具 RPC；仅保留必须在 Service Worker 的能力（如 `sidePanel.setPanelBehavior`）。
2. **主/子同 Sidepanel**：子 Agent 调用页面 WebMCP；主→子不经 Background。
3. **页面操作全部下沉 MAIN**：唯一页面能力契约是 WebMCP Tool；子 Agent 只负责选工具并调用。
4. **禁止跨层 PageController**：扩展 Sidepanel / Background / Isolated Content **不得**依赖 `PageController` 类型或方法白名单。MAIN 内工具实现若暂时复用 `@page-agent/page-controller`，仅为私有实现细节，不得泄漏；长期可在 MAIN 内替换为自研 a11y/DOM，而不改 Agent 层。
5. **通信分域**：
   - **A2A**：主 Agent ↔ 子 Agent（同进程内存）
   - **WebMCP**：子 Agent / 本地工具 ↔ 页面 MAIN（`executeScript`）
6. **不做远程 WebAgent 连接入口**。
7. **插件化**：大功能以插件插入核心壳，避免再次堆出胖 Background / 巨石 Sidepanel。

---

## 4. 目标总架构

```mermaid
flowchart TB
  subgraph User["用户"]
    ChatUI["侧边栏对话 UI"]
  end

  subgraph SP["Sidepanel 同进程"]
    MainAgent["主 Agent robot-client"]
    A2AMem["InMemory A2A Transport"]
    SubAgent["子 Agent ToolLoopAgent"]
    PluginHost["Plugin Host"]
    WebmcpProxy["webmcp-proxy 插件"]
    Workspace["workspace 插件"]
    SkillsPlugin["skills 插件"]
  end

  subgraph ThinBG["Background 极薄"]
    SidePanelAPI["sidePanel 行为等"]
  end

  subgraph CS["Content Isolated"]
    Inject["注入 vendor / mcp-servers"]
    Ping["就绪 ping / PageUI"]
  end

  subgraph MAIN["页面 MAIN"]
    MC["document.modelContext"]
    GenericTools["通用页面 WebMCP 工具"]
    DomainTools["域名 mcp-servers 工具"]
    PageOwn["页面自注册工具"]
  end

  ChatUI --> MainAgent
  MainAgent -->|"A2A Message / Task"| A2AMem
  A2AMem --> SubAgent
  SubAgent -->|"tools/call"| WebmcpProxy
  Workspace --> WebmcpProxy
  PluginHost --> WebmcpProxy
  PluginHost --> Workspace
  PluginHost --> SkillsPlugin
  WebmcpProxy -->|"scripting.executeScript world MAIN"| MC
  Inject --> MAIN
  MC --> GenericTools
  MC --> DomainTools
  MC --> PageOwn
  ThinBG -.->|"仅生命周期"| SP
```

### 4.1 各上下文职责

| 入口 | 环境 | 职责 | 明确不做 |
| --- | --- | --- | --- |
| Background | Service Worker | SidePanel 行为；极少量必须在 SW 的 Chrome API | 工具中转、MCP Server、Workspace 状态机、远程 WebAgent、子 Agent Host Port |
| Content | Isolated | 注入 MAIN 脚本；ping；PageUI | 执行 WebMCP 工具 |
| MAIN | 页面 JS | `modelContext` 上注册/执行全部页面工具 | — |
| Sidepanel | 扩展页 | 主/子 Agent、A2A 内存总线、插件宿主、WebMCP 代理、Workspace、Skills 消费 | 直接操作业务页 DOM / 持有 PageController |
| Options | 扩展页 | 模型/Token；Skills 在线编辑与覆盖存储 | — |

---

## 5. 分层原则：页面能力只在 MAIN

### 5.1 三层含义

```text
编排层（Sidepanel）
  主 Agent / 子 Agent / A2A / Workspace 策略
        │ 只见 Tool Schema + 调用结果
        ▼
代理层（Sidepanel webmcp-proxy）
  executeScript → getTools / executeTool
        │ 不解析 DOM、不持有 PageController
        ▼
执行层（页面 MAIN）
  document.modelContext.registerTool / execute
  a11y 树、点击填充、遮罩、域名业务 API、页面自有工具
```

### 5.2 与旧架构的本质差异

旧路径（抛弃）：

```text
子 Agent → RemotePageController → BG → content → MAIN PageController.method()
```

新路径：

```text
子 Agent → ToolLoopAgent.tools → webmcp-proxy.executeScript
        → MAIN modelContext.executeTool(name, args)
```

旧「11 个白名单方法」不再是扩展契约；页面能力随 WebMCP 工具列表动态发现（通用工具 + 域名工具 + 页面自注册）。

### 5.3 MAIN 侧页面特殊适配（全部留在 MAIN）

下列能力从「扩展桥接适配」改为「MAIN WebMCP 工具实现职责」，子 Agent 无感知：

| 适配点 | 说明 | 落点 |
| --- | --- | --- |
| a11y 树 / ref 映射 | 语义化观察与元素定位 | MAIN 通用页面工具 |
| 点击 / 填充 / 选择 / 滚动 / JS 执行 | 真实用户路径操作 | 同上 |
| SimulatorMask / 高亮动效 | 操作中视觉反馈；chat-end 收起 | MAIN + content PageUI 事件 |
| a11y 配置特化（如 `cf-uba`、`data-qa-id`） | 控制台等站点 | MAIN 工具 options / 域名 mcp-servers |
| 页面状态 diff / 缓存 | 减少重复观察噪声 | MAIN 工具内部 |
| 域名业务工具 | 站点专属 API | `mcp-servers/<hostname>` |
| 页面自注册工具 | 业务站直接 `registerTool` | MAIN `modelContext` |

**上层禁止**：在 Sidepanel 再实现一套「PageController 适配器」或「方法白名单转发」。

---

## 6. 主 Agent 与子 Agent（同进程 + A2A）

### 6.1 产品角色不变

| 角色 | 位置 | 职责 |
| --- | --- | --- |
| 主 Agent | Sidepanel（robot-client） | 用户对话、任务规划、Skills、调用子 Agent 完成页面类子任务 |
| 子 Agent | Sidepanel（同进程） | 接收页面操作 Task；用 WebMCP + Workspace 本地工具多步执行；回报进度与结果 |

### 6.2 为何用 A2A，而非「子 Agent = 一个 MCP Tool」

当前工程用 builtin MCP 工具（如 `web_page_operator`）经 Background Port 调起子 Agent，存在：

- 协作语义被压扁成单次 CallTool
- 进度/取消/终态靠自定义 `_meta` 与 Port 旁路
- Background 被迫成为中枢

合并后：

- **A2A 管 Agent↔Agent**：Message / Task / 状态 / artifact 语义标准、可演进
- **WebMCP 管 Agent↔页面**：工具发现与执行
- 主、子同进程：**InMemoryA2ATransport**，不走 HTTP、不走扩展消息接口

对外产品仍可保留「发起页面操作」入口；对内实现是「向子 Agent 提交 A2A Task」，而不是 Background MCP CallTool。

### 6.3 InMemory A2A 模型

对齐 [A2A Spec](https://a2a-protocol.org/latest/specification/) 与 `@a2a-js/sdk` 类型，但 Transport 自研：

```text
MainAgent
  → a2aClient.sendMessage / createTask({ instruction, maxSteps, tabContext, ... })
  → InMemoryA2ATransport.dispatch(task)
  → SubAgentRuntime.handle(task)
       → ToolLoopAgent.generate/stream({ stopWhen: isStepCount(maxSteps), ... })
       → 工具执行（WebMCP 代理 + Workspace 本地工具）
  → transport.emit(status / artifact / completed | failed | cancelled)
  → MainAgent / UI 更新 Task Log
```

约束：

- **禁止**为本场景引入 `a2a-ai-provider('https://...')` 或本地 HTTP Server
- 同进程可直接传 JS 对象；序列化仅用于持久化、导出、UI 展示
- 日后若拆进程，可替换 Transport 为 HTTP/SSE binding，业务层协议不变

### 6.4 子 Agent 运行时：ai-sdk ToolLoopAgent

采用最新 **AI SDK v7** 的 `ToolLoopAgent` 替代 `PageAgentCore`：

- `instructions`：多页面 Workspace 规则（由现有 `multi-page-system-prompt.md` 迁入）
- `tools`：当前 Tab 代理后的页面 WebMCP 工具 + Workspace 本地工具（`switch_to_tab` / `close_tab` / list 等）
- `stopWhen: isStepCount(maxSteps)` 对应原 maxSteps
- `abortSignal` 对应用户/主 Agent 取消
- `prepareStep` / 工具结果：注入 Tab Group 摘要与 lease 状态（原 observation 前缀）
- `onStep*` 回调：映射为 A2A Task 进度事件（替代 MCP progress 心跳的跨 Port 方案；同进程可直接推送）

模型配置：默认跟随主 Agent 当前选中模型与鉴权；网关若只支持 SSE，适配层留在 Sidepanel LLM 接入（原 `llm-stream-response` 能力迁移到此层，不进 MAIN）。

---

## 7. 确认结论：ai-sdk 能否平替 page-agent

### 7.1 结论

**可以平替编排层（PageAgentCore）**，前提是把原 page-agent 的「观察—行动」闭环拆成：

1. MAIN 侧完整的页面 WebMCP 工具集（含特殊站点适配）
2. Sidepanel 侧 `ToolLoopAgent` 的 instructions / stop 条件 / 取消与进度
3. Workspace 本地工具提供多 Tab 能力

**不能**指望「只换一个 Agent 类、仍走 PageController 桥」——那与本架构分层冲突。

### 7.2 能力对照表（必须不丢）

| 原 page-agent / 多页面运行时能力 | 新落点 | 是否可平替 |
| --- | --- | --- |
| 自然语言多步页面操作 | `ToolLoopAgent` + MAIN WebMCP 工具 | 是 |
| maxSteps（默认约 40，上限可配） | `stopWhen: isStepCount(n)` | 是 |
| a11y 观察与元素操作 | MAIN 页面 WebMCP 工具 | 是（实现下沉） |
| mask / 高亮 | MAIN 工具 + PageUI | 是 |
| 控制台等特殊 a11y 属性 | MAIN 工具配置 / 域名工具 | 是 |
| `switch_to_tab` / `close_tab` | workspace 插件本地工具 | 是 |
| Tab Group 摘要 + lease | workspace + `prepareStep`/工具上下文 | 是 |
| 多 operation 并行、同 Tab 互斥 lease | workspace 插件（迁出 BG） | 是 |
| LLM 跟随主模型 | 子 Agent 模型解析复用主 Agent | 是 |
| SSE→JSON 网关兼容 | Sidepanel LLM 适配层 | 是 |
| 终态：completed / step_limit / cancelled / stalled / failed | A2A Task 状态映射 | 是 |
| 取消来源：user / parent / disconnect | A2A cancel + abortSignal | 是 |
| 停摆看门狗 + 进度心跳 | Task 进度事件 + 空闲检测（同进程） | 是 |
| Task Log 旁路展示 | A2A artifact/history → UI（替代跨 Port `_meta`） | 是 |
| PageController 跨层桥 | **删除** | 不适用（有意抛弃） |

### 7.3 风险与补齐项

| 风险 | 应对 |
| --- | --- |
| ToolLoopAgent 默认无「每步强制附带 a11y observation」 | 用工具约定（操作后返回新状态）或 `prepareStep` 注入 Workspace + 当前页摘要 |
| 原 PageAgent 工具粒度与 WebMCP 工具粒度不一致 | 以 WebMCP Schema 为准重建 system 提示；验收用例对齐现网控制台场景 |
| MAIN 工具内部仍依赖 PageController 包 | 允许作为过渡；契约层不暴露；排期在 MAIN 内去耦 |
| 主 Agent 生态仍大量使用 MCP | 主 Agent 对其它 MCP Server 可继续；**仅主↔子**改为 A2A |

---

## 8. WebMCP：生命周期完全采用 next-wxt

参考 wiki 与 `next-wxt/entrypoints/sidepanel/mcpServer.ts`。

### 8.1 注册（页面侧）

Content（Isolated）在页面可见且具备 tabId 后：

1. 注入 `vendor/runtime.js`（WebMCP polyfill / runtime API）
2. 注入通用页面工具注册脚本（等价于现 `register-page-agent-tool.js`，能力以 WebMCP 工具暴露）
3. 若存在 `mcp-servers/<hostname>/`，再注入对应 IIFE
4. 通知 Sidepanel 刷新工具列表（轻量事件即可；**工具执行不再经 content 中转**）

构建侧沿用 `vite-plugin-mcp-servers`：域名工具打成 IIFE，列入 `web_accessible_resources`，用 `<script src="chrome-extension://...">` 注入以兼容严格 CSP。

### 8.2 发现与执行（Sidepanel）

```text
syncPageProxy(tabId):
  executeScript({ world: 'MAIN', func: () => document.modelContext.getTools() })
  → 在 Sidepanel modelContext 注册同名代理工具

代理 execute(args):
  executeScript({ world: 'MAIN', func: () => ctx.executeTool(tool, argsJSON) })
  → 返回 MCP content 结果
```

要点：

- 使用 `refreshSeq` / `currentSyncTabId` 丢弃过期同步，避免快速切 Tab 竞态
- 页面工具变化后刷新代理列表；子 Agent 下一轮拿新工具集
- Workspace 的 `waitForPageToolsReady`：ping content 注入完成 + 等待代理同步完成，再允许子 Agent 开跑

### 8.3 工具来源

| 来源 | 注册位置 | 谁调用 |
| --- | --- | --- |
| 通用页面 WebMCP 工具 | MAIN `modelContext` | 子 Agent（经代理） |
| 域名 mcp-servers | MAIN | 子 Agent（经代理） |
| 页面自注册 | MAIN | 子 Agent（经代理） |
| tabs / workspace 类 | Sidepanel 本地 modelContext | 子 Agent（本地，不进页面） |

---

## 9. 插件化架构

### 9.1 插件接口（示意）

```ts
interface ExtensionPlugin {
  id: string
  activate(ctx: PluginContext): void | Promise<void>
  deactivate?(ctx: PluginContext): void | Promise<void>
  /** 向本地 modelContext / 工具注册表贡献工具 */
  registerTools?(ctx: PluginContext): void | Promise<void>
  onPageToolsUpdated?(tabId: number): void
}
```

`PluginContext` 提供：本地 `modelContext`、A2A 总线句柄、storage、日志、当前 workspace API 等。**不提供** PageController、不提供 BG 工具路由。

### 9.2 首批插件

| 插件 ID | 职责 |
| --- | --- |
| `webmcp-proxy` | `setupLocalTools` / `syncPageProxy` / `executeScript` 代理 |
| `workspace` | Tab Group、lease、可见 Tab、本地 tab 工具；从现 `TabWorkspaceManager` **迁出 Background** |
| `sub-agent` | `ToolLoopAgent` 运行时 + InMemory A2A Server 端 |
| `skills` | 统一 Skill 加载/合并；对接 Options 覆盖与现有 IndexedDB |

明确 **不包含**：`remote-webagent`。

### 9.3 后续扩展方式

新大型能力（例如录制回放、企业策略、审计）→ 新插件 + 必要时 MAIN 侧新 WebMCP 工具或 Options 页 Tab；避免改核心壳与 Background。

---

## 10. Skills

### 10.1 策略

- **保留**现有 robot-client 实现：内置 Skill、`SkillRepository`、IndexedDB 用户 Skill、本地/GitHub 导入、AutoSkill、指令快照等
- **新增** next-wxt 能力：Options `SkillsTab` 树编辑、重命名/增删、`local:skills-overrides`、zip 导入导出、保存后通知 Sidepanel 重载 Skills

### 10.2 统一数据源

```text
getUnifiedSkills() =
  built-in（打包）
  ⊕ IndexedDB 用户 Skill
  ⊕ skills-overrides（Options 在线编辑覆盖，同路径覆盖优先）
```

优先级建议（写入实现时固化）：**overrides > IndexedDB 用户路径 > built-in**。内置包内文件仍不可物理删除，仅能被覆盖层遮蔽。

### 10.3 消费方式

主 Agent 继续走现有 Skills 渐进披露（大纲进 system + 按需读正文）。子 Agent 默认不直接编辑 Skills；若未来子 Agent 需读 Skill，经同一 `getUnifiedSkills()`，不另建通道。

---

## 11. Background 瘦身清单

### 11.1 允许保留

- `sidePanel.setPanelBehavior` 等必须在 SW 的生命周期
- 极少量「无 UI 时也需要」的浏览器事件（若 Workspace 全迁 Sidepanel 后仍有缺口，再逐项评估；默认优先 Sidepanel）

### 11.2 必须迁出或删除

| 现状模块 | 处置 |
| --- | --- |
| `background/mcp/server.ts` + Port transport | 删除作为主↔子中枢；主↔子改 A2A 内存 |
| `background/mcp/tools.ts`（`web_page_operator` 等） | 产品能力改由 A2A Task 触发；实现迁 `sub-agent` 插件 |
| `tab-workspace-manager.ts` | 迁 `workspace` 插件（Sidepanel） |
| `page-agent-runtime/*`（host-registry、page-tool-router） | 删除 |
| `main-world-bridge` 执行路径 | 删除（注入可保留精简版 ping/UI） |
| `useWebAgentServer` / 远程 WebAgent | **不做** |

目标：Background 源码体量显著下降，不再出现「改工具必改 BG」的耦合。

---

## 12. 目标模块划分（建议）

```text
packages/robot-extension/
├── entrypoints/
│   ├── background.ts              # 极薄
│   ├── content.ts                 # 注入 + ping + PageUI
│   ├── sidepanel/                 # 主壳：挂载 robot-client + PluginHost
│   └── options/                   # 模型 / Skills 在线编辑
├── src/
│   ├── plugins/
│   │   ├── webmcp-proxy/
│   │   ├── workspace/
│   │   ├── sub-agent/             # ToolLoopAgent + InMemory A2A
│   │   └── skills/
│   ├── a2a/
│   │   ├── in-memory-transport.ts
│   │   └── types.ts               # 基于 A2A / @a2a-js/sdk 的本地类型
│   ├── content/                   # 注入与 UI（无工具执行 RPC）
│   └── shared/                    # 跨入口纯类型与常量
├── mcp-servers/                   # 域名 WebMCP（对齐 next-wxt）
├── public/vendor/                 # runtime + 页面工具注册脚本
└── skills/                        # 内置 Skill（或继续 alias 到现有 builtin-skills）

packages/robot-client/             # 主 Agent UI / Skills 消费（尽量少感知扩展内部桥）
```

MAIN 侧通用页面工具实现优先复用 / 迁入 `@opentiny/next-sdk` 的 page-tools；**扩展仓库不再维护跨层 PageController 适配器**。

---

## 13. 关键时序

### 13.1 打开网页到工具就绪

```mermaid
sequenceDiagram
  participant Tab as 业务Tab
  participant CS as Content
  participant MAIN as MAIN_modelContext
  participant SP as Sidepanel_webmcp_proxy
  participant Sub as 子Agent

  Tab->>CS: document_idle且可见
  CS->>MAIN: 注入runtime与页面工具与可选域名工具
  CS-->>SP: 工具已注入通知
  SP->>MAIN: executeScript getTools
  MAIN-->>SP: 工具元数据
  SP->>SP: 注册代理工具
  Note over Sub: 此时才允许开始页面类 Task
```

### 13.2 主 Agent 发起页面子任务

```mermaid
sequenceDiagram
  participant User as 用户
  participant Main as 主Agent
  participant A2A as InMemoryA2A
  participant Sub as ToolLoopAgent
  participant Proxy as webmcp_proxy
  participant MAIN as MAIN_modelContext

  User->>Main: 自然语言任务
  Main->>A2A: 创建 Task(instruction,maxSteps,...)
  A2A->>Sub: dispatch
  loop 直到完成或 stopWhen
    Sub->>Proxy: 调用某 WebMCP 或 Workspace 工具
    Proxy->>MAIN: executeScript executeTool
    MAIN-->>Proxy: content 结果
    Proxy-->>Sub: 工具结果
    Sub-->>A2A: 进度/artifact
    A2A-->>Main: Task 更新（UI Task Log）
  end
  Sub-->>A2A: completed/failed/cancelled
  A2A-->>Main: 终态
  Main-->>User: 汇总回复
```

---

## 14. 迁移阶段建议

| 阶段 | 目标 | 退出标准 |
| --- | --- | --- |
| P0 | 引入 PluginHost + webmcp-proxy；content 注入 MAIN WebMCP；Sidepanel `executeScript` 可 list/call | 手工页可发现并执行至少一个 MAIN 工具 |
| P1 | 去掉 page-tool-router / main-world-bridge 执行路径；删除跨层 PageController 依赖 | 页面操作 100% 走 WebMCP 代理 |
| P2 | `sub-agent` 插件：`ToolLoopAgent` + InMemory A2A；主 Agent 改走 A2A Task | 原 `web_page_operator` 场景端到端通过；Task Log 可用 |
| P3 | `workspace` 迁出 Background；lease / Tab Group / 并行 operation 回归 | 多页面用例通过；BG 不再持有 Workspace 状态机 |
| P4 | Skills Options 在线编辑 + overrides 合并；Background 清空残留中转代码 | Skills 编辑可热更新；BG 仅剩薄入口 |
| P5 | MAIN 内页面工具去 PageController 依赖（可选加固） | 上层契约不变；包依赖收敛 |

每阶段保持可回滚：旧路径以特性开关关闭，避免一次性大爆炸。

---

## 15. 明确不做（防范围蔓延）

1. 在 Background 重建消息中转总线  
2. 远程 WebAgent / Cursor 连接入口  
3. 为同进程 A2A 再搭 HTTP 服务  
4. Sidepanel 继续依赖 `PageController` / 方法白名单  
5. 用「再包一层 MCP Tool」假装完成主↔子协议升级（产品入口可保留，协议层必须是 A2A）  
6. 牺牲多 Tab / lease / Task Log / 取消与终态分类等现网能力换「架构好看」

---

## 16. 设计要点（排障）

1. **工具失败先查 MAIN**：是否有 `document.modelContext`、注入是否成功、CSP/WAR 是否拦截。  
2. **代理竞态**：切 Tab 时丢弃过期 `refreshSeq`。  
3. **子 Agent 无工具**：先查代理是否同步完，再查 Workspace lease 是否选中可用 Tab。  
4. **A2A 只在同进程**：调试主↔子时看内存总线事件，不要去 BG Port。  
5. **Skills 覆盖层**：清存储会丢 overrides；用 zip 备份。  
6. **平替验收**：以控制台多步骤场景 + 多 Tab 切换为主路径回归，而不是只测「能 click 一下」。

---

## 17. 相关文件速查（现状 → 目标）

| 主题 | 现状（将弱化/删除） | 目标参考 |
| --- | --- | --- |
| 胖 BG / MCP | `robot-extension/src/background/mcp/*` | 删除中枢角色 |
| PageController 桥 | `content/main-world-bridge/*`、`page-agent-runtime/*` | 删除执行路径 |
| 子 Agent Host | `sidepanel/page-agent-host/*` | `plugins/sub-agent` + A2A |
| Workspace | `background/tab-workspace-manager.ts` | `plugins/workspace` |
| WebMCP 代理 | （缺失，仅有 next-sdk 备选适配） | 对齐 `next-wxt/.../mcpServer.ts` |
| 注入与域名工具 | 部分双 world content | 对齐 next-wxt content + `mcp-servers/` |
| Skills | `robot-client` SkillRepository | + Options SkillsTab / overrides |
| 页面工具实现 | `@page-agent/page-controller` 跨层 | MAIN WebMCP（next-sdk page-tools 等） |

---

## 18. 需求追溯（对话结论清单）

| # | 需求 | 文档落点 |
| --- | --- | --- |
| 1 | Background 不写消息传递，代码量少 | §3、§4.1、§11 |
| 2 | 保留主/子 Agent，且都在 Sidepanel；子负责调页面 WebMCP | §6 |
| 3 | WebMCP 生命与调用采用 webmcp-sdk/next-wxt | §8 |
| 4 | 抛弃消息中转，改用 `executeScript` | §5、§8 |
| 5 | 模块清晰、大功能插件化 | §9、§12 |
| 6 | 评估 page-agent 不适配 → ai-sdk 代理，功能不缺 | §7 |
| 7 | Skills 保留现有 + 在线编辑 | §10 |
| 8 | WebMCP/在线编辑结构对齐 webmcp-sdk | §8、§10 |
| 9 | 去掉远程 WebAgent 连接以精简架构 | §2.2、§11、§15 |
| 10 | 不保留跨层 PageController；操作下沉 MAIN；子 Agent 只调工具 | §3、§5 |
| 11 | 主↔子改 A2A，基于最新 ai-sdk；同进程走内存不走接口 | §6.2–§6.4 |

---

## 19. 总结

合并后的扩展是一条清晰管道：

```text
用户 → 主 Agent（Sidepanel）
     → A2A 内存 Task → 子 Agent（ToolLoopAgent）
     → WebMCP 代理（executeScript）
     → 页面 MAIN modelContext 工具执行
```

Background 退出业务中枢；PageController 退出扩展契约；远程 WebAgent 连接不做；Skills 与 WebMCP 在线能力对齐 next-wxt；后续能力通过插件插入。实施以 §14 阶段推进，并以 §7.2 能力表作为验收基线。
