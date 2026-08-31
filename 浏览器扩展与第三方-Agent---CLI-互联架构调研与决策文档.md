# 浏览器扩展与第三方 Agent / CLI 互联架构调研与决策文档

> **文档标识**：`docs/robot-extension/third-party-agent-integration-research.md`  
> **适用范围**：`tiny-robot-wxt` (Chrome 扩展) / `@webagent/robot-cli` (规划中 CLI) / 第三方 Agent 接入 (Antigravity, Claude, Cursor, Codex 等)  
> **参考来源**：MCP 官方规范 (modelcontextprotocol.io)、AgentDeskAI browser-tools-mcp、Chrome 扩展官方文档、Playwright MCP、browser-use v0.6.0 架构变更说明

---

## 1. 背景与核心问题审视

### 1.1 现状与痛点

当前 `tiny-robot-wxt` 作为 Manifest V3 浏览器扩展，拥有以下核心资产与运行时能力：

- **深层页面交互**：通过 `MAIN world` 注入与 Content Script 提取高精度的结构化 DOM、页面快照及交互句柄。
- **WebMCP 动态能力**：支持宿主网页主动向扩展注册专属的 WebMCP Tools（例如业务系统内置的 `export_table_data`、`submit_approval_flow` 等）。
- **内置 Skills 与 Prompts 库**：扩展沉淀了丰富的领域 Prompt 模板、操作流程与工作流规则。

然而，由于浏览器沙箱与扩展生命周期的限制，面临两个核心障碍：

1. **外部无法直接连通**：终端中的 CLI 工具、本地运行的 Coding Agent（如 Google Antigravity、Cursor、Claude Desktop、Windsurf）无法直接向浏览器扩展发起 HTTP/RPC 请求。
2. **算力与配置成本重**：若将扩展视为独立 Agent，每个用户都必须在扩展的 Settings 界面配置个人的 `API_KEY`、`BaseURL` 和模型型号（BYOK 模式），无法直接复用第三方 Agent（如 Antigravity / Claude Desktop / Cursor Pro）现成的会员套餐与模型上下文。

### 1.2 两种模式与架构分歧

```mermaid
graph LR
    subgraph ModeA["模式 A：工具/能力透出型 (Tool / MCP Provider)"]
        direction LR
        A_Agent["第三方 Agent<br/>(持有 LLM 套餐/Key)"] -->|"1. 获取 Tools/Skills"| A_CLI["robot-wxt-cli<br/>(MCP Server)"]
        A_Agent -->|"2. 决策并发送 ToolCall"| A_CLI
        A_CLI -->|"3. 执行 DOM/WebMCP 操作"| A_Ext["浏览器扩展<br/>(无状态执行器)"]
        A_Ext -->|"4. 返回结果"| A_CLI
        A_CLI -->|"5. 返回 ToolResult"| A_Agent
    end

    subgraph ModeB["模式 B：子 Agent 派发型 (Autonomous Sub-Agent)"]
        direction LR
        B_Agent["第三方 Agent"] -->|"1. 派发自然语言目标"| B_Ext["浏览器扩展<br/>(独立 Agent Loop)"]
        B_Ext -->|"2. 消耗自身 API Key<br/>多轮推理"| B_LLM["LLM API<br/>(需用户自费)"]
        B_Ext -->|"3. 内部多步闭环"| B_Page["目标网页"]
        B_Ext -->|"4. 返回最终摘要"| B_Agent
    end
```

---

## 2. 业界典型方案深度调研与实证

### 2.1 AgentDeskAI / browser-tools-mcp（最直接的工程范式）

**开源参考**：[github.com/AgentDeskAI/browser-tools-mcp](https://github.com/AgentDeskAI/browser-tools-mcp)

这是目前与 `tiny-robot-wxt` 需求最吻合、已被 Cursor、Claude Desktop、Windsurf 广泛验证的标准开源实现。

**三层核心组件结构**：

| 组件 | 职责定位 | 核心逻辑 |
| :--- | :--- | :--- |
| **Chrome 扩展** | 「眼和手」执行器 | 访问 DOM 树、监听网络流量、捕获 Console 日志、截取屏幕，执行原子点击与输入 |
| **本地 MCP Server** (Node.js) | 协议转换与中枢 | 翻译 MCP 请求为浏览器命令；v2.0 将 connector 逻辑内嵌，通过 `npx` 一键无缝启动 |
| **WebSocket 中继通道** | 本地全双工通信 | 扩展与 MCP Server 间建立长连接传输指令与结果 |

**v2.0 带来的关键工程教训（安全与脱敏）**：
- **Per-run Bearer Token 机制**：早期无鉴权的本地 WebSocket 服务容易被恶意本地脚本或跨站网页利用（端口扫描 + 本地 CSRF）。v2.0 在 MCP Server 启动时动态生成高熵随机 Token，写入 `chrome.storage.local`，扩展握手时验证 Token，杜绝未经授权的连接。
- **敏感数据脱敏**：在将页面 DOM 或网络包传输给外部 Agent 之前，对敏感表单（如密码框、Token 字段）进行客户端侧脱敏过滤。

**相比 Playwright 等无头浏览器方案的决定性优势**：
> 扩展直接附着在用户**当前已登录、已完成企业 SSO / MFA** 的活跃浏览器窗口中。而 Playwright / Puppeteer 独立拉起的无头实例属于干净 Profile，极难直接访问需要复杂认证的企业内网系统。

---

### 2.2 Google Antigravity (AGY) & Browser Subagent

**架构机制**：采用 **分层多 Agent 模型（Hierarchical Multi-Agent）** 与集中式推理。

- **主 Agent 统揽全局**：负责代码、架构设计与总体任务规划，持有完整的工作区与对话上下文。
- **Browser Subagent 独立沙箱**：通过 `/browser` 指令激活，运行在隔离沙箱环境中，**不继承父 Agent 庞大的历史上下文**（避免海量 DOM 数据污染主对话 Context Window），专注于网页交互与验证。
- **Token 与算力权属**：**完全消费宿主 Agent 的模型配额**。浏览器扩展端不配置任何 LLM API Key；浏览器仅负责收集 DOM 树、计算交互坐标、执行点击/输入并录制操作轨迹（WebP 动图与 DOM 变化流）。所有的视觉识别、规划、CoT（思维链）推理均由主模型完成。
- **能力暴露形式**：
  - **原子工具**：`browser_click`, `browser_type`, `browser_navigate`, `read_browser_page`, `screenshot`。
  - **复合任务工具**：`browser_subagent`。主 Agent 可以直接派发 `"在当前页面完成登录并导出报表"` 的目标，由本地运行时负责管理子会话状态循环并向主上下文回传结果。
- **WebMCP 原生对接**：支持网页通过 WebMCP 规范直接暴露语义化 API（如 `search_flights`），Agent 优先直接调用函数，而非脆弱的像素点击。

---

### 2.3 Playwright MCP vs. browser-use —— 两种操控哲学

| 评估维度 | Playwright MCP（微软体系） | browser-use（v0.6.0+） |
| :--- | :--- | :--- |
| **核心理念** | **确定性自动化（Deterministic）** | **自主推理驱动（Autonomous）** |
| **底层协议** | 封装 Playwright 高层 API | **直连 CDP（Chrome DevTools Protocol）** |
| **上下文策略** | 结构化可访问性树（Accessibility Tree）→ Token 极度高效 | DOM + 视口截图多模态，强依赖视觉推理 |
| **适用场景** | 稳定 UI、CI/CD 门禁验证、确定性流程 | 复杂未知的任意外部网站、探索性调研 |
| **失败模式** | 「响亮报错」（明确的 Exception 堆栈） | 「静默幻觉」（可能生成看似正确但实际未完成的执行路径） |
| **会话继承** | 通常新建隔离临时会话 | 依靠 CDP 直连现有会话 |

> **关键技术演进证据**：`browser-use` 在 v0.6.0 中全面去除了对 Playwright 的依赖，改为直接通过 CDP 与 Chromium 通信。官方变更说明指明：高层 Playwright 抽象层对于自主 Agent 的多模态细粒度交互构成了阻碍。而在企业级已登录系统的场景下，**基于 Chrome 扩展的 MCP 桥接方案在复用用户身份凭据上完胜无头 CDP 独立实例**。

---

### 2.4 Claude Desktop / Cursor / Windsurf —— 标准 MCP 生态

**接入方式（零配置体验）**：

用户只需在其客户端配置文件（如 `claude_desktop_config.json`）中添加：

```json
{
  "mcpServers": {
    "tiny-robot": {
      "command": "npx",
      "args": ["-y", "@webagent/robot-cli", "mcp"]
    }
  }
}
```

**算力与商业模式**：完全消费用户已有的 Claude Pro / Team 订阅或 Cursor 配额，用户在扩展端**完全无需配置任何 API Key**。

---

### 2.5 OpenAI Operator / Computer-Using Agent (CUA) / Codex

- **环境-动作范式（Environment-Action Paradigm）**：大模型厂商将浏览器视作纯粹的「外部环境」。模型接收观察（截屏 + 标注 DOM），输出离散动作序列。
- **端侧无脑化**：执行端保持绝对的无状态与无模型化，所有的计费、推理、风控均在云端平台侧闭环。

---

## 3. 核心维度深度对比

| 评估维度 | 模式 A：工具/能力透出 (Tool / MCP Provider) | 模式 B：子 Agent 派发 (Autonomous Sub-Agent) | 模式 C：双模融合架构 (Hybrid - 推荐) |
| :--- | :--- | :--- | :--- |
| **系统定位** | 浏览器是「手和眼」（执行外设） | 浏览器是「独立专家」（下级同事） | 基础层暴露原子 Tools，组合层提供 Task 接口 |
| **Token / 计费** | **用户零成本**，复用第三方会员套餐 | **需自配 API Key**，存在双重扣费 | 默认 Tool 模式（免 Key），可选开启独立 Agent 模式 |
| **多标签路由** | CLI 维护 `tabId` 路由表与聚焦状态 | 扩展内部自行判断当前激活 Tab | 统一在 CLI 层管理 `activeTabId` 路由 |
| **上下文利用** | 第三方掌握全局（代码仓库 + 网页信息） | 浏览器内部只看得到当前 DOM，看不到全局代码 | 第三方掌握全局，局部复杂逻辑通过 WebMCP 封装下沉 |
| **标准化程度** | **极高**（天然符合 Anthropic MCP 标准） | **较低**（需自定义任务派发与状态回调协议） | **完全兼容标准 MCP（Tools + Prompts + Resources）** |
| **WebMCP / Skill 支持** | 扩展将页面 WebMCP 动态映射为 MCP Tools 暴露 | 扩展内部消费 WebMCP 工具完成闭环 | 动态发现并注册为标准 MCP Tools，按需透出 |
| **安全可控性** | 每步操作对主 Agent 透明，可随时中断 | 内部自循环，过程较黑盒 | 基础模式全程透明，高级模式受步数上限控制 |

---

## 4. 关键技术风险与针对性方案

### 4.1 ⚠️ Chrome MV3 Service Worker 30s 生命周期中断

**风险剖析**：  
Chrome Manifest V3 废弃了常驻 Background Page，采用基于事件驱动的 Service Worker（SW）。SW 在闲置约 30 秒后会被浏览器内核强制销毁。如果直接在 SW 中维护与本地 CLI 的 WebSocket 长连接，连接会频繁断开，导致外部 Agent 调用超时失败。

**业界标准解决方案（Chrome 官方 API）**：  
采用 **`chrome.offscreen` API** 创建一个无 UI 的隐藏 Offscreen Document，由该文档维持 WebSocket 长连接，并通过心跳保活 SW。

```jsonc
// manifest.json
{
  "permissions": ["offscreen"]
}
```

```typescript
// service-worker.ts (Background SW 启动或收到事件时)
async function ensureOffscreenConnection() {
  if (await chrome.offscreen.hasDocument()) return;
  await chrome.offscreen.createDocument({
    url: 'offscreen.html',
    reasons: [chrome.offscreen.Reason.WORKERS || 'WORKERS'],
    justification: 'Maintain WebSocket connection to local robot-cli MCP bridge'
  });
}

chrome.runtime.onStartup.addListener(ensureOffscreenConnection);
chrome.runtime.onInstalled.addListener(ensureOffscreenConnection);

// 接收来自 Offscreen 的定时心跳，自动重置 SW 闲置计时器
chrome.runtime.onMessage.addListener((message) => {
  if (message.type === 'ROBOT_KEEP_ALIVE') {
    return true;
  }
});
```

```typescript
// offscreen.ts (运行在 Offscreen 页面中，持有实际 WebSocket 实例)
const ws = new WebSocket('ws://127.0.0.1:18999?token=' + sessionToken);

// 每 25 秒向 Background SW 触发一次消息，防止 SW 休眠
setInterval(() => {
  chrome.runtime.sendMessage({ type: 'ROBOT_KEEP_ALIVE' }).catch(() => {});
}, 25_000);
```

> **补充机制**：在 `tiny-robot-wxt` 中，用户展开 Sidepanel 时，Sidepanel 视图本身也是常驻 DOM 环境，亦可作为长连接的辅助宿主。双重保证确保连接稳固。

---

### 4.2 ⚠️ 本地 WebSocket 安全防护机制

**风险剖析**：  
本地监听端口（如 `127.0.0.1:18999`）若无鉴权，任何网页内的 JavaScript 均可通过 `new WebSocket('ws://127.0.0.1:18999')` 建立连接，发起恶意提权调用。

**分层防护架构**：
1. **严格绑定环回地址**：仅监听 `127.0.0.1` / `::1`，严禁绑定 `0.0.0.0`。
2. **Per-Session 随机高熵 Token**：
   - CLI 每次启动时，通过 `crypto.randomUUID()` 生成一次性 会话 Token。
   - 方式 A（生产推荐）：通过 Chrome 官方 **Native Messaging** 启动 CLI 进程，Token 由 CLI 通过受操作系统白名单保护的 `stdio` 管道安全交付给扩展。
   - 方式 B（极简开发模式）：Token 写入扩展专有的安全配置目录或由用户在配置页一次性完成配对。
3. **握手鉴权**：WebSocket 建立连接时，必须在 Query 参数或 `Sec-WebSocket-Protocol` 头中提供有效 Token，否则立即 RST 断开连接。

---

### 4.3 ⚠️ 多标签页（Multi-Tab）并发与上下文路由

**风险剖析**：  
用户通常同时打开数十个标签页。外部 Agent 调用 `browser_interact` 时，若未明确目标，极易误操作非预期网页。

**解决方案**：
- **主动焦点追踪**：扩展监听 `chrome.tabs.onActivated` 与 `chrome.tabs.onUpdated`，向 CLI 实时广播 `tab_focus_changed` 事件。
- **CLI 维护路由表**：CLI 维护当前 `activeTabId`。所有 MCP Tools 参数均包含可选的 `tabId` 字段：
  - 未指定 `tabId`：默认作用于用户当前视觉聚焦的活跃标签页。
  - 指定 `tabId`：后台静默路由到指定标签页执行（无需前台切换，保护用户浏览体验）。
- **配套状态感知工具**：提供 `browser_list_tabs` 工具，供 Agent 识别并切换目标。

---

### 4.4 为什么不直接采用纯 CDP 方案？

1. **依赖环境苛刻**：Chrome 默认不会开启 `--remote-debugging-port`，要求用户修改快捷方式或命令行启动，企业受控电脑上无法落地。
2. **核心资产完全旁路**：`tiny-robot-wxt` 内部已经具备成熟的 `MAIN world` WebMCP 工具代理、内置 Prompt 模板库与业务插件系统。纯 CDP 绕过了扩展，导致已有资产无法复用。

---

## 5. 全局架构设计

推荐采用 **「本地 CLI 作为中继与标准 MCP Server，扩展作为浏览器执行器」** 的全局方案。

### 5.1 架构拓扑图

```mermaid
flowchart TB
    subgraph ThirdParty["第三方 Agent 宿主环境"]
        AGY["Google Antigravity"]
        Claude["Claude Desktop"]
        Cursor["Cursor / Windsurf"]
        CustomAgent["用户自定义 Agent / CLI"]
    end

    subgraph CLILayer["@webagent/robot-cli (本地进程)"]
        MCPEngine["MCP Server Engine<br/>(stdio 传输模式)<br/>内嵌 ToolRegistry / PromptRegistry"]
        TabRouter["Tab Router<br/>(activeTabId 状态与路由维护)"]
        WSServer["Localhost WebSocket Server<br/>(127.0.0.1:18999)<br/>+ Per-Session Token 鉴权"]
    end

    subgraph ExtLayer["tiny-robot-wxt (Chrome 扩展)"]
        Offscreen["Offscreen Document<br/>(WebSocket Client + 25s 心跳保活)"]
        Background["Background Service Worker<br/>(内部消息路由)"]
        SidepanelHost["Sidepanel / PluginHost"]
        WebMCPProxy["WebMCP Proxy Bridge"]
    end

    subgraph PageLayer["目标网页 (MAIN World)"]
        DOMTree["结构化 DOM / 视口状态"]
        InjectedTools["页面注入的 WebMCP 业务工具"]
    end

    ThirdParty <-->|"MCP 协议 (stdio / JSON-RPC 2.0)"| MCPEngine
    MCPEngine <--> TabRouter
    TabRouter <--> WSServer
    WSServer <-->|"ws://127.0.0.1:18999 (Bearer Token)"| Offscreen
    Offscreen <-->|"chrome.runtime.sendMessage"| Background
    Background <--> SidepanelHost
    SidepanelHost <--> WebMCPProxy
    WebMCPProxy <-->|"window.postMessage"| InjectedTools
    InjectedTools <--> DOMTree
```

### 5.2 MCP 传输层选型（依据官方规范）

| 传输模式 | 适用场景 | 官方规范状态 | 本项目决策 |
| :--- | :--- | :--- | :--- |
| **`stdio`** | 本地桌面客户端（Claude Desktop, Cursor, Antigravity）直接派生子进程 | **推荐基准**（零网络暴露，最安全） | ✅ **核心默认模式** |
| **`Streamable HTTP`** | 远程服务器部署、多租户共享访问 | **最新标准**（取代旧 HTTP+SSE） | 🔄 未来扩展支持 |
| **`HTTP + SSE`** | 旧版 Web 传输 | ❌ **已废弃（Deprecated）** | 🚫 坚决不采用 |

---

## 6. MCP 接口规范定义

遵循 MCP 官方标准规范，所有工具均采用符合 **JSON-RPC 2.0** 的 **JSON Schema** 描述：

### 6.1 MCP Tools（工具定义）

#### 1. 基础页面读取与交互

```json
{
  "name": "browser_get_dom",
  "description": "获取当前标签页的可交互 DOM 结构树（带数字标注索引）及可见文本内容",
  "inputSchema": {
    "type": "object",
    "properties": {
      "mode": {
        "type": "string",
        "enum": ["interactive_only", "full_text", "semantic_markdown"],
        "default": "interactive_only",
        "description": "DOM 输出模式：仅可交互控件 / 完整页面文本 / 语义化 Markdown"
      },
      "tabId": {
        "type": "number",
        "description": "目标标签页 ID，缺省时使用当前激活标签页"
      }
    }
  }
}
```

```json
{
  "name": "browser_interact",
  "description": "在网页上执行模拟点击、输入、键盘按键、滚动等交互操作",
  "inputSchema": {
    "type": "object",
    "properties": {
      "action": {
        "type": "string",
        "enum": ["click", "type", "scroll", "hover", "press_key", "clear"],
        "description": "要执行的动作类型"
      },
      "selector": {
        "type": "string",
        "description": "TinyRobot 元素标注数字 ID 或 CSS 选择器"
      },
      "text": {
        "type": "string",
        "description": "type 动作时填入的文本内容"
      },
      "key": {
        "type": "string",
        "description": "press_key 动作时的按键标识（如 Enter, Escape, ArrowDown）"
      },
      "tabId": {
        "type": "number",
        "description": "目标标签页 ID"
      }
    },
    "required": ["action"]
  }
}
```

```json
{
  "name": "browser_screenshot",
  "description": "获取指定标签页的可视区域或完整长页面截图（返回 Base64 编码）",
  "inputSchema": {
    "type": "object",
    "properties": {
      "fullPage": {
        "type": "boolean",
        "default": false,
        "description": "是否截取整页滚动长图"
      },
      "tabId": {
        "type": "number"
      }
    }
  }
}
```

```json
{
  "name": "browser_list_tabs",
  "description": "查询当前浏览器窗口中打开的所有标签页清单（包含 tabId, url, title, active 状态）",
  "inputSchema": {
    "type": "object",
    "properties": {}
  }
}
```

#### 2. 动态 WebMCP 业务工具透出

当网页通过 WebMCP 向扩展注入业务工具后，CLI 动态注册为标准 MCP Tool，工具名前缀为 `webmcp_`：

```json
{
  "name": "webmcp_erp_submit_approval",
  "description": "【页面业务工具】提交当前 ERP 单据的审批流",
  "inputSchema": {
    "type": "object",
    "properties": {
      "comment": { "type": "string", "description": "审批意见" },
      "action": { "type": "string", "enum": ["APPROVE", "REJECT"] }
    },
    "required": ["action"]
  }
}
```

> **动态刷新通知**：当检测到页面加载完成或切换标签页时，CLI 向外部 Agent 主动推送 `notifications/tools/list_changed` JSON-RPC 通知，主 Agent 自动重新获取最新可用工具集。

#### 3. 可选：复合子任务委托（模式 C 高阶功能）

```json
{
  "name": "browser_execute_subtask",
  "description": "将高层操作目标直接派发给浏览器内部的 PageAgent 子 Agent 自主执行。需扩展已配置 LLM API Key。若未配置，请外部主 Agent 直接调用原子工具协同执行。",
  "inputSchema": {
    "type": "object",
    "properties": {
      "taskPrompt": {
        "type": "string",
        "description": "高层自然语言目标，例如：'核对当前页面表格数据并勾选所有异常行'"
      },
      "maxSteps": {
        "type": "number",
        "default": 15,
        "description": "允许子 Agent 尝试的最大动作步数"
      },
      "tabId": {
        "type": "number"
      }
    },
    "required": ["taskPrompt"]
  }
}
```

---

### 6.2 MCP Prompts 与 Resources 规范

#### MCP Prompts（提示词模版）
- `prompt://browser/page-analysis`：注入当前页面的技术框架（Vue/React）、表单分布与页面操作指引。
- `prompt://skills/{skillName}`：将扩展 `skills/` 目录沉淀的 SOP 转化为标准 Prompt 模板。

#### MCP Resources（只读上下文）
- `browser://tabs/active/markdown`：当前焦点标签页的实时 Markdown 纯文本视图。
- `browser://skills/catalog`：当前扩展已启用的业务 Skill 清单。
- `browser://webmcp/registry`：当前页面挂载的 WebMCP 元数据。

---

## 7. 架构决策与「不做」清单

| 备选路径 / 风险点 | 决策结论 | 决策依据与理由 |
| :--- | :--- | :--- |
| **纯 CDP 直连方案** | ❌ **坚决不做** | 生产 Chrome 默认未开调试端口；直接丢弃了扩展内深耕的 WebMCP 代理与已登录态环境 |
| **先行做模式 B（纯子 Agent）** | ⚠️ **暂缓实施** | 要求用户二次配置 API Key，阻断了「借用第三方 Agent 算力」的核心价值；待模式 A 完善后作为增量功能 |
| **无鉴权本地 WebSocket** | ❌ **坚决不做** | 存在本地跨站攻击（CSRF）漏洞，必须要求 Per-Session Bearer Token 验证 |
| **旧版 HTTP + SSE 传输** | ❌ **坚决不做** | 已被 MCP 官方规范弃用，本地连接全面采用标准 `stdio` 管道 |
| **直接由 Background SW 维护 WS** | ❌ **坚决不做** | MV3 SW 存在 30s 闲置休眠机制，必须通过 Offscreen Document 保活或 Sidepanel 承载 |

---

## 8. 实施演进路线图

### 8.1 模块目录结构规划

```text
packages/
├── robot-wxt/                     # Chrome 扩展源码
│   ├── entrypoints/
│   │   └── offscreen/             # [新增] Offscreen Document 保活与连接宿主
│   │       ├── index.html
│   │       └── index.ts           # WebSocket Client 实例 + 25s 心跳保持
│   └── src/plugins/system/
│       └── external-bridge.ts     # [新增] 外部控制中继插件（消息派发与 WebMCP 桥接）
├── robot-cli/                     # [新增包] @webagent/robot-cli
│   ├── src/
│   │   ├── mcp/                   # MCP 协议引擎 (@modelcontextprotocol/sdk)
│   │   │   ├── server.ts          # stdio Server 实例
│   │   │   ├── tools.ts           # 基础操作 Tools
│   │   │   └── dynamic-tools.ts   # WebMCP 动态工具映射器
│   │   ├── ws/                    # 本地中继核心
│   │   │   ├── server.ts          # WebSocket 服务端 (127.0.0.1:18999)
│   │   │   ├── token.ts           # Per-Session Token 生成与鉴权
│   │   │   └── tab-router.ts      # 活跃标签页管理与路由
│   │   └── registry/              # Prompts / Resources 注册中枢
│   └── bin/
│       └── index.ts               # CLI 启动入口 (支持 `robot-cli mcp` / `robot-cli daemon`)
```

### 8.2 分阶段落地里程碑

- **Phase 1：基础设施与安全通道（1-2 周）**
  - 新建 `packages/robot-cli` 包，搭建基于 `ws` 的本地 WebSocket 服务端并实现 Token 鉴权。
  - 在 `robot-wxt` 中实现 Offscreen Document 宿主与保活心跳机制，打通双向 JSON-RPC 通信。
  - 门禁指标：SW 在经历 60s 闲置后长连接不中断；恶意无 Token WS 连接被立即拒绝。

- **Phase 2：标准 MCP Server 与零 Key 工具透出（2 周）**
  - 基于官方 `@modelcontextprotocol/sdk` 实现 stdio 协议接入。
  - 接入 `browser_get_dom`、`browser_interact`、`browser_screenshot`、`browser_list_tabs`。
  - 实现 WebMCP 动态工具发现与 `notifications/tools/list_changed` 推送。
  - 门禁指标：在 Claude Desktop、Cursor、Google Antigravity 中完成无 Key 操控测试。

- **Phase 3：Skills 沉淀与生产加固（1 周）**
  - 转换扩展内置 Skills 为标准 MCP Prompts 与 Resources。
  - 打包分发 `@webagent/robot-cli`，提供快捷安装与配置指令。
  - 可选挂载 `browser_execute_subtask` 复合工具。

---

## 9. 参考文献与官方来源

1. **Model Context Protocol Specification**: [modelcontextprotocol.io](https://modelcontextprotocol.io)
2. **BrowserTools MCP Architecture & Security**: [github.com/AgentDeskAI/browser-tools-mcp](https://github.com/AgentDeskAI/browser-tools-mcp)
3. **Chrome Extension Offscreen Documents API**: [developer.chrome.com/docs/extensions/reference/api/offscreen](https://developer.chrome.com/docs/extensions/reference/api/offscreen)
4. **Chrome Native Messaging Architecture**: [developer.chrome.com/docs/extensions/develop/concepts/native-messaging](https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging)
5. **Playwright MCP Implementation**: [playwright.dev/mcp](https://playwright.dev/mcp)
6. **browser-use CDP Transition (v0.6.0)**: [github.com/browser-use/browser-use](https://github.com/browser-use/browser-use)

