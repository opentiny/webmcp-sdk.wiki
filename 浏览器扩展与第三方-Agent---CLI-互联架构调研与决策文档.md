# 浏览器扩展与第三方 Agent / CLI 互联架构调研与决策文档

> **文档标识**：`docs/robot-extension/third-party-agent-integration-research.md`  
> **适用范围**：`tiny-robot-wxt` (Chrome 扩展) / `@webagent/robot-cli` (规划中 CLI) / 第三方 Agent 接入 (Antigravity, Claude, Cursor, Codex 等)

---

## 1. 背景与核心问题审视

### 1.1 现状与痛点

当前 `tiny-robot-wxt` 作为 Manifest V3 浏览器扩展，拥有以下核心资产与运行时能力：

- **深层页面交互**：通过 `MAIN world` 注入与 Content Script 提取高精度的结构化 DOM、页面快照及交互句柄。
- **WebMCP 动态能力**：支持宿主网页主动向扩展注册专属的 WebMCP Tools（例如业务系统内置的 `export_table_data`、`submit_approval_flow` 等）。
- **内置 Skills 与 Prompts 库**：扩展沉淀了丰富的领域 Prompt 模板、操作流程与工作流规则。

然而，由于浏览器沙箱与扩展生命周期的限制：

1. **外部无法直接连通**：终端中的 CLI 工具、本地运行的 Coding Agent（如 Google Antigravity、Cursor、Claude Desktop、Windsurf）无法直接向浏览器扩展发起 HTTP/RPC 请求。
2. **算力与配置成本重**：若将扩展视为独立 Agent，每个用户都必须在扩展的 Settings 界面配置个人的 `API_KEY`、`BaseURL` 和模型型号（BYOK 模式），无法直接复用第三方 Agent（如 Antigravity / Claude Desktop / Cursor Pro）现成的会员套餐与模型上下文。

### 1.2 两种模式与架构分歧

```mermaid
graph LR
    subgraph ModeA["模式 A：工具/能力透出型 (Tool / MCP Provider)"]
        A_Agent["第三方 Agent (持有 LLM 套餐/Key)"] -->|1. 获取 Tools/Skills| A_CLI["robot-wxt-cli (MCP Server)"]
        A_Agent -->|2. 决策并发送 ToolCall| A_CLI
        A_CLI -->|3. 执行 DOM/WebMCP 操作| A_Ext["浏览器扩展 (无脑执行器)"]
    end

    subgraph ModeB["模式 B：子 Agent 派发型 (Autonomous Sub-Agent)"]
        B_Agent["第三方 Agent"] -->|1. 派发自然语言目标| B_Ext["浏览器扩展 (独立大脑)"]
        B_Ext -->|2. 消耗自身 API Key 多轮推理| B_LLM["LLM API (需用户单独付费)"]
        B_Ext -->|3. 内部多步闭环| B_Page["目标网页"]
    end
```

---

## 2. 业界典型方案深度调研

### 2.1 Google Antigravity (AGY) & Browser Subagent

- **架构机制**：采用 **「本地 IDE/CLI 宿主 + Chrome 扩展/CDP 通道 + 集中式推理」** 架构。
- **通信协议**：Antigravity Agent 在 Node/Go 本地进程运行，通过 Chrome DevTools Protocol (CDP) 以及专用扩展桥接与浏览器建立双向通信。
- **Token 与算力权属**：**完全消费 Antigravity 宿主的大模型配额**。浏览器扩展端不配置任何 LLM API Key；浏览器只负责收集 DOM 树、计算交互坐标、执行点击/输入并录制操作轨迹（WebP 动图与 DOM 变化流）。所有的 Vision 识别、规划、CoT（思维链）推理均在 Antigravity 核心模型中完成。
- **能力暴露形式**：
  - **原子工具**：`browser_click`, `browser_type`, `browser_navigate`, `read_browser_page`, `screenshot`。
  - **复合任务工具**：`browser_subagent`。主 Agent 可以直接派发 `"在当前页面完成登录并导出报表"` 的指令，由本地运行时负责管理子会话状态循环并向主上下文回传结果。

### 2.2 Claude Desktop & MCP 生态（Chrome Extension / Puppeteer）

- **架构机制**：基于 **Model Context Protocol (MCP)** 标准协议。
- **通信链路**：
  $$\text{Claude Desktop} \xrightarrow[\text{stdio / JSON-RPC}]{\text{MCP Standard}} \text{Local Bridge CLI (Node.js)} \xrightarrow[\text{WebSocket / Native Messaging}]{\text{JSON-RPC}} \text{Chrome Extension}$$
- **设计哲学**：扩展或本地无头浏览器完全作为 **MCP Tool Provider**。向 Claude 暴露诸如 `puppeteer_navigate`, `puppeteer_click`, `get_page_content` 等工具以及预设的 `Prompts`。
- **优势**：
  - 用户体验极佳：在 Claude Desktop 的 `claude_desktop_config.json` 中配置一行命令（如 `npx -y robot-wxt-cli mcp`）即可使用。
  - 零配置 Key：直接使用 Claude Pro / Team 订阅套餐。

### 2.3 OpenAI Operator / Computer-Using Agent (CUA) / Codex

- **架构机制**：**环境-动作空间模型（Environment-Action Paradigm）**。
- **核心思想**：大模型厂商将浏览器视为纯粹的 **「环境（Environment）」**。模型接收观察（截屏 + 可交互 DOM 标注），输出结构化动作（Click, Type, KeyDown, Scroll）。
- **算力计费**：由发起调用的主平台（OpenAI Platform / Codex 客户端）统一计费结算，执行端保持无状态与轻量化。

### 2.4 Cline / Roo Code / Browser-Use (VS Code / Python 生态)

- **架构机制**：通过本地 CLI 或 VS Code 宿主进程直接接管 Chrome 实例。
- **特点**：统一由本地 Coding Agent 编排，把浏览器操作与本地代码编辑、终端命令放在同一个上下文回路中，形成统一的 CoT。

---

## 3. 核心维度深度对比

| 评估维度 | 模式 A：工具/能力透出 (Tool / MCP Provider) | 模式 B：子 Agent 派发 (Autonomous Sub-Agent) | 模式 C：双模融合架构 (Hybrid - 推荐) |
| :--- | :--- | :--- | :--- |
| **系统定位** | 浏览器是「手和眼」（执行外设） | 浏览器是「独立专家」（下级同事） | 基础层暴露细粒度 Tools，组合层提供 Task 接口 |
| **Token / 计费** | **用户零成本**，复用第三方会员套餐 | **需自配 API Key**，存在双重扣费 | 默认 Tool 模式（免 Key），可选开启独立 Agent 模式 |
| **通信开销** | 步进式往返通信（ToolCall $\leftrightarrow$ Result） | 一次性任务派发 $\to$ 异步等待最终结果 | 由第三方 Agent 自行决定以哪种粒度调度 |
| **上下文利用** | 第三方掌握完整上下文（代码仓库 + 网页信息） | 浏览器内部只看得到当前 DOM，看不到全局代码 | 第三方掌握全局，局部复杂逻辑通过 WebMCP 封装下沉 |
| **标准化程度** | **极高**（天然符合 Anthropic MCP 标准） | **较低**（需自定义任务派发与状态回调协议） | **完全兼容标准 MCP（Tools + Prompts + Resources）** |
| **WebMCP / Skill 支持** | 扩展将页面 WebMCP 动态映射为 MCP Tools 暴露 | 扩展内部消费 WebMCP 工具完成闭环 | 动态发现并注册为标准 MCP Tools，按需透出 |

---

## 4. 全局架构设计

推荐采用 **「本地 CLI 充当中继与标准 MCP Server，扩展作为浏览器执行器」** 的全局方案。

### 4.1 架构拓扑图

```mermaid
flowchart TB
    subgraph ThirdParty["第三方 Agent 宿主环境"]
        AGY["Google Antigravity"]
        Claude["Claude Desktop"]
        Cursor["Cursor / Windsurf"]
        CustomAgent["用户自定义 Agent / CLI"]
    end

    subgraph CLILayer["@webagent/robot-cli (本地桥梁 & MCP Server)"]
        MCPEngine["MCP Server Engine (stdio / SSE)"]
        WSServer["Localhost WebSocket Server (:18999)"]
        NativeBridge["Chrome Native Messaging Host (可选)"]
        ToolManager["Dynamic Tool / Skill / Prompt Registry"]
    end

    subgraph ExtLayer["tiny-robot-wxt (Chrome 扩展)"]
        Background["Background Service Worker"]
        SidepanelHost["Sidepanel / PluginHost"]
        BridgePlugin["ExternalBridgePlugin (WS Client)"]
        WebMCPProxy["WebMCP Proxy Bridge"]
    end

    subgraph PageLayer["目标网页 (MAIN World)"]
        DOMTree["结构化 DOM / 视口状态"]
        InjectedTools["页面注入的 WebMCP 业务工具"]
    end

    ThirdParty <-->|MCP 协议 (stdio / JSON-RPC)| MCPEngine
    MCPEngine <--> ToolManager
    ToolManager <--> WSServer
    WSServer <-->|ws://127.0.0.1:18999| BridgePlugin
    BridgePlugin <--> SidepanelHost
    SidepanelHost <--> WebMCPProxy
    WebMCPProxy <-->|window.postMessage| InjectedTools
    InjectedTools <--> DOMTree
```

### 4.2 为什么必须引入 `robot-wxt-cli`？

1. **跨越浏览器沙箱边界**：Chrome 扩展无法监听操作系统的 TCP 端口或 stdio 输入。CLI 作为本地 Node.js 进程，向上对接第三方 Agent 的 stdio/SSE，向下通过 `ws://127.0.0.1` 连接扩展。
2. **标准 MCP 协议转换器**：第三方 Agent（Cursor, Claude, Antigravity）通过配置命令启动 MCP Server（`npx @webagent/robot-cli mcp`）。CLI 将扩展内部的 DOM 提取、点击、页面 WebMCP 工具无缝包装成标准 JSON Schema。
3. **动态能力同步（Dynamic Capability Discovery）**：
   - 用户在浏览器中切换标签页或打开特定企业系统时，扩展检测到当前页面挂载了专属 WebMCP 工具（如 `customer_crm_query`）。
   - 扩展通过 WebSocket 将新工具定义同步给 CLI。
   - CLI 向第三方 Agent 发送 `notifications/tools/list_changed`，第三方 Agent 即刻感知并可调用当前页面的专属工具。

---

## 5. 通信层与接口暴露规范

### 5.1 通信链路实现方案对比

1. **Localhost WebSocket 中继（阶段一首选，推荐）**
   - **机制**：CLI 启动时监听 `127.0.0.1:18999`（带 Token 握手鉴权）。扩展启动后或开启「开发者连接」开关后自动连接该端口。
   - **优点**：开发调试极其轻量，跨平台（macOS / Windows / Linux）行为高度一致。
2. **Chrome Native Messaging（阶段二增强）**
   - **机制**：在操作系统中写入 Native Messaging 描述文件，扩展可免手动启服务自动拉起 CLI。
   - **优点**：即开即用，无需用户手动在终端执行 `robot-cli start`。

---

### 5.2 暴露的 MCP 接口规范定义

通过 `robot-cli` 暴露三大类 MCP 标准原语：

#### 1. MCP Tools（工具调用）

```typescript
// 1. 基础页面读取与操作
interface BrowserGetActiveTabDOMTool {
  name: 'browser_get_dom'
  description: '获取当前活动标签页的可交互 DOM 结构树及可见元素坐标'
  parameters: {
    cleanMode?: 'interactive_only' | 'full_text' | 'semantic_markdown'
  }
}

interface BrowserInteractElementTool {
  name: 'browser_interact'
  description: '在当前网页上执行点击、输入、滚动等交互动作'
  parameters: {
    action: 'click' | 'type' | 'scroll' | 'hover' | 'press_key'
    selector?: string // CSS 选择器或 TinyRobot 元素数字 ID
    text?: string // 输入文本
    coordinates?: { x: number; y: number }
  }
}

// 2. 动态 WebMCP 页面工具透出
interface DynamicWebMCPTool {
  name: `webmcp_${string}` // 例如: webmcp_erp_submit_approval
  description: string // 由页面开发者通过 WebMCP 注册时提供的描述
  inputSchema: object // 页面工具参数 JSON Schema
}

// 3. 复合子任务代理 (模式 B / 模式 C 高级功能)
interface BrowserExecuteSubtaskTool {
  name: 'browser_execute_subtask'
  description: '将一段复杂的页面操作任务委托给浏览器扩展内部的 PageAgent 执行（需扩展端配置 LLM）'
  parameters: {
    taskPrompt: string
    maxSteps?: number
  }
}
```

#### 2. MCP Prompts（预置提示词与专家模板）

- `prompt://browser/page-analysis`：指导外部 Agent 如何理解当前页面的组件结构与业务语义。
- `prompt://skills/{skillName}`：将扩展 `skills/` 目录中沉淀的最佳实践（如自动化填单、数据抓取 SOP）作为 Prompt 模板提供给外部 Agent。

#### 3. MCP Resources（只读上下文）

- `resource://browser/tabs/active/markdown`：当前活动标签页的实时 Markdown 纯文本。
- `resource://browser/skills/catalog`：当前扩展内置的所有可用 Skill 清单。

---

## 6. 实施演进路线图

```text
packages/
├── robot-wxt/                     # Chrome 扩展源码
│   └── src/plugins/system/
│       └── external-bridge.ts     # 新增：与本地 CLI 建立双向 WebSocket 通信的桥接插件
├── robot-cli/                     # 新增：@webagent/robot-cli 包
│   ├── src/
│   │   ├── mcp-server.ts          # 标准 MCP 协议处理器 (stdio / SSE)
│   │   ├── ws-relay.ts            # 本地 WebSocket 服务端
│   │   └── registry/              # 动态 Tools / Skills / Prompts 注册与转换中心
│   └── bin/
│       └── index.ts               # CLI 启动入口 (支持 `robot-cli mcp` / `robot-cli daemon`)
```

### 阶段规划：

1. **阶段一（基础设施与通道打通）**：
   - 创建 `packages/robot-cli`。
   - 实现 CLI 本地 WebSocket Server 与扩展端 `external-bridge.ts` 的握手与双向 JSON-RPC 通信。
2. **阶段二（MCP Server 与基础能力透出 - 零 Key 模式）**：
   - CLI 实现标准 MCP Server（stdio 模式）。
   - 透出 `browser_get_dom`、`browser_interact`、`browser_screenshot`。
   - 透出页面挂载的动态 WebMCP 工具。
   - 在 Google Antigravity、Claude Desktop、Cursor 中完成集成联调验证。
3. **阶段三（Skills & 复合任务与发布）**：
   - 将扩展内的 Skills 库转化为 MCP Prompts / Resources。
   - 支持模式 B（可选的 `browser_execute_subtask` 子 Agent 任务委托）。
   - 完善 CLI 打包与 Native Messaging 自动装配脚本。
