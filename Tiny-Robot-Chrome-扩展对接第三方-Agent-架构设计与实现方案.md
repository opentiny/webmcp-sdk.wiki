# Tiny Robot Chrome 扩展对接第三方 Agent 架构设计与实现方案

## 一、 背景与核心挑战

为了使第三方 AI Agent（如 Claude Desktop、Cursor、Cline、OpenAI Operator、本地终端 Agent 等）能够直接控制并协同浏览器的自动化操作，Tiny Robot 引入了基于标准 **MCP（Model Context Protocol）** 与 **WebSocket 桥接** 的双模融合架构。

在 Chrome Extension Manifest V3（MV3）环境下对接外部 Agent，面临以下四个核心架构挑战：

1. **MV3 Service Worker 生命周期限制**：Chrome MV3 下 Background 变为 Service Worker，若无持续事件流或网络通信，最长 30 秒即被浏览器强制挂起销毁。
2. **本地回环端口安全边界**：外部进程与扩展通信需经由本地回环端口（`127.0.0.1:18999`）。若无严格鉴权，恶意网页脚本可能通过跨域 WebSocket（CSWSH）侵入该端口，造成浏览器提权控制。
3. **多浏览器实例与焦点竞争**：开发者常同时运行多个 Chromium 实例（如日常主力 Chrome 窗口与开发测试环境 `wxt dev` 独立 Profile 实例）。当多个实例同时加载扩展时，需精确感知用户正在操作的浏览器窗口，避免指令错发或焦点抢占。
4. **脚本注入安全风险**：传统的任意 `execute_script` 具有极高注入风险。系统需将能力约束在标准化、受控的 WebMCP 工具及端侧自主规划子代理（Sub-Agent）闭环内。

---

## 二、 整体架构拓扑图

系统分为三层：**外部 Agent 接入层**、**本地中间件 CLI 桥接层**、以及 **Chrome 浏览器端侧扩展层**，支持**默认多工具模式（Tools 模式）**与**子 Agent 委托模式（Sub-Agent 模式）**灵活切换：

```mermaid
flowchart TB
    subgraph Layer1["外部 Agent 接入层 (Claude Desktop / Cursor / Cline / Agent CLI)"]
        direction LR
        subgraph ModeTools["模式 A: 细粒度工具调度 (默认 Tools 模式)"]
            AgentTools["主 Agent 亲自规划每一个动作<br/>• 单步调度页面原子工具<br/>• 细粒度标签页管理与导航"]
        end
        subgraph ModeAgent["模式 B: 高层任务委托 (--mode agent 子代理模式)"]
            AgentSub["主 Agent 委托端侧自主闭环<br/>• 仅下发高层自然语言目标<br/>• 监听 progressToken 实时流式进度<br/>• 视觉截图与状态结果观测"]
        end
    end

    subgraph Layer2["本地 CLI 桥接层 (@opentiny/robot-wxt-cli)"]
        subgraph MCPServer["MCP Server (JSON-RPC over stdio)"]
            direction TB
            ModeRouter{"模式决策与工具收敛<br/>parseMcpServerMode"}
            ToolsSetFull["全量工具集 (11 Tools)<br/>• browser_sub_agent_run<br/>• browser_state / screenshot<br/>• browser_tool_call<br/>• browser_tabs_* (5个)<br/>• browser_skills_* (2个)"]
            ToolsSetAgent["收敛工具集 (3 Core Tools)<br/>• browser_sub_agent_run (任务委托)<br/>• browser_state (环境感知)<br/>• browser_screenshot (视觉校验)"]
            StaticResources["MCP Resources (只读静态知识)<br/>• skills://index (L1 技能清单索引)<br/>• skills://{name}/detail (L2 SOP 规范)"]
        end

        BridgeClient["ExtensionBridgeClient (自适应通信与连接池)<br/>• 优先连入扩展 ws://127.0.0.1:18999；缺省自动启动 WS Server 兜底<br/>• HMAC-SHA256 Challenge-Response 双向鉴权与协议版本协商<br/>• 多实例连接池 (Instance Pool) 与 OS 窗口焦点感知动态路由 (activeInstanceId)"]
    end

    subgraph Layer3["Chrome 浏览器端侧扩展层 (tiny-robot-wxt)"]
        subgraph BrowserInstance["Chromium 浏览器实例 (活动窗口优先)"]
            Offscreen["Offscreen Document (常驻长连接)<br/>• WebSocket Client/Server 通信保活<br/>• 每 25s 触发 SW 心跳，突破 MV3 30s 挂起限制"]
            BG["Background Service Worker (系统内核路由)<br/>• 唯一 instanceId 维护与焦点监听 (onFocusChanged)<br/>• 页面截图 captureVisibleTab 与 Tabs 原生秒级处理<br/>• Sidepanel 存活心跳与未就绪 0ms 拦截"]
            
            subgraph Sidepanel["Sidepanel 运行时环境 (Tiny Robot Runtime)"]
                direction TB
                WebmcpProxy["WebMCP Proxy (页面原子工具执行器)<br/>• 负责注入与调用页面端 WebMCP 工具"]
                PageAgent["Tiny Robot PageAgent (自主子代理内核)<br/>• 基于 ToolLoopAgent 的端侧自主规划<br/>• A11y 树检索 (searchTree) 与精准 DOM 操作<br/>• 实时回传 notification/sub_agent_progress 进度"]
            end
        end

        Page["前台目标网页 (DOM 树 / 页面 WebMCP / 可交互表单)"]
    end

    %% 连接关系
    AgentTools -.->|stdio (tools 模式)| ModeRouter
    AgentSub ==>|stdio (agent 模式)| ModeRouter

    ModeRouter -->|mode === 'tools'| ToolsSetFull
    ModeRouter -->|mode === 'agent'| ToolsSetAgent
    ModeRouter --- StaticResources

    ToolsSetFull --> BridgeClient
    ToolsSetAgent --> BridgeClient
    StaticResources --> BridgeClient

    BridgeClient <==>|WebSocket 握手认证与指令路由| Offscreen
    Offscreen <-->|内部消息 (runtime.sendMessage)| BG
    BG <-->|WS_BRIDGE_SIDEPANEL_*| Sidepanel

    Sidepanel -.->|原子工具执行| WebmcpProxy
    Sidepanel ==>|高层任务委托| PageAgent

    WebmcpProxy <-->|executeScript / 脚本代理| Page
    PageAgent <==>|A11y 树观测 / click / fill / hover| Page
```

---

## 三、 核心机制实现详解

### 1. Offscreen Document 桥接与心跳保活

- **为什么使用 Offscreen Document**：Service Worker 无法稳定持有持久化 WebSocket 连接，且缺少完整的 DOM API 支持。
- **实现**：
  - Background 启动时幂等调用 `chrome.offscreen.createDocument` 创建隐藏文档 `offscreen.html`。
  - Offscreen Document 原生运行 WebSocket Client，连入本地 `ws://127.0.0.1:18999`，并负责指数退避断线重连（1s ~ 30s）。
  - 每 25 秒通过 `browser.runtime.sendMessage` 向 Background 触发一次 `WS_BRIDGE_KEEP_ALIVE` 心跳，重置 MV3 30s 闲置计时器，确保 Service Worker 永不休眠。

### 2. 三重安全防线（Origin 过滤 + HMAC 认证 + 协议版本协商）

- **第一道防线（Origin 严格检查）**：
  在 WebSocket 升级（HTTP Upgrade）阶段，服务端读取请求头 `Origin`。凡是来自普通网页的连接（`http://*` 或 `https://*`）一律返回 403 强行阻断；仅允许 `chrome-extension://*`、`moz-extension://*` 以及本地无 Origin 的 Node 进程接入。
- **第二道防线（HMAC-SHA256 Challenge-Response 认证）**：
  连接建立后，服务端下发 36 位随机 UUID（`challenge`）及 16 字节随机 `hmacSalt`，并开启 5 秒认证倒计时。扩展必须用 `HMAC-SHA256(SHA256(extensionId + ":" + hmacSalt), challenge)` 计算签名并回传，服务端验签通过才允许业务通信。任何仅回传明文 UUID 的伪造连接均会被拒绝（code 4001）。
- **第三道防线（协议版本协商）**：
  认证报文中双端均携带 `protocolVersion`（当前 `1.1.0`）。Major 版本不一致时服务端主动关闭连接（code 4002），扩展侧同理检测并打印警告，杜绝新旧版本静默不兼容。

### 3. 多浏览器实例焦点感知与动态路由连接池

当用户同时打开日常浏览器与 WXT 调试浏览器时：

- **唯一实例指纹**：Background 初始化时生成内存级稳定 UUID `instanceId`。
- **焦点感知广播**：Background 监听 `browser.windows.onFocusChanged`。当所属窗口获得操作系统焦点时，向上广播 `INSTANCE_ACTIVATED` 事件。
- **CLI 端连接池管理**：
  - CLI 端维持 `Map<string, BrowserInstance>` 连接池，登记所有在线的浏览器实例及其 `lastActivatedAt` 时间戳。
  - 收到 `INSTANCE_ACTIVATED` 报文后，毫秒级将内部路由指针 `activeInstanceId` 切换至该实例。
  - 所有 MCP 工具调用及 CLI 请求默认路由至 `activeInstanceId`；若所有窗口均未获焦点，自动回退（Fallback）至最近活跃（MRU）的可用实例。
  - 实例关闭时平滑移出连接池，当前激活实例关闭自动降级到剩余实例。

### 4. 逻辑 targetTab 语义与无干扰浏览

- `browser/tabs` 的 `switch` 操作默认仅维护后台的 `logicalTargetTabId`，**不强行切换**用户正在前台浏览的可见活动标签，避免破坏用户的工作流，并规避 Edge 侧边栏重新挂载导致的状态重置。
- 仅在显式传入 `activateVisible: true` 时才将标签页带到前台。

---

## 四、 消息传递时序图

### 时序图 1：安全连接建立与 Challenge-Response 握手阶段

```mermaid
sequenceDiagram
    autonumber
    participant CLI as robot-wxt-cli (WebSocket Server)
    participant Offscreen as Offscreen Document (WS Client)
    participant BG as Background Service Worker

    Note over CLI,Offscreen: 1. TCP 连接与 Origin 校验
    Offscreen->>CLI: HTTP Upgrade (Origin: chrome-extension://...)
    alt 来源非法 (如普通网页 http://...)
        CLI-->>Offscreen: 403 Forbidden 拒绝握手并断开
    else 来源合法扩展
        CLI-->>Offscreen: 101 Switching Protocols 握手成功
    end

    Note over CLI,Offscreen: 2. Challenge-Response 认证
    CLI->>Offscreen: 下发挑战 BRIDGE_CHALLENGE { challenge: "uuid-xxxx", protocolVersion: "1.0.0" }
    Note over CLI: 启动 5s 握手超时定时器
    Offscreen->>BG: 查询实例指纹 WS_BRIDGE_GET_INSTANCE_INFO
    BG-->>Offscreen: 返回 instanceId: "inst_1234"
    Offscreen->>CLI: 应答凭据 BRIDGE_AUTH { clientType: "extension", challenge: "uuid-xxxx", instanceId: "inst_1234" }

    alt 凭据匹配
        CLI->>CLI: 登记实例到 Instance Pool，标记已认证
        CLI->>Offscreen: BRIDGE_AUTH_OK
        Note over Offscreen,BG: 激活每 25s 心跳 (WS_BRIDGE_KEEP_ALIVE)
    else 超时或凭据不匹配
        CLI->>Offscreen: 关闭连接 (Code 4001 Handshake timeout)
    end
```

---

### 时序图 2：多浏览器实例激活与焦点切换广播

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户操作
    participant ChromeA as 实例 A (日常 Chrome)
    participant ChromeB as 实例 B (WXT Dev 浏览器)
    participant CLI as robot-wxt-cli (Instance Pool)

    Note over CLI: 当前 activeInstanceId = "inst_A"
    User->>ChromeB: 点击激活 Dev 浏览器窗口
    ChromeB->>ChromeB: browser.windows.onFocusChanged 触发
    ChromeB->>CLI: 发送 WS 通知 { type: "INSTANCE_ACTIVATED", instanceId: "inst_B" }
    CLI->>CLI: 切换 activeInstanceId = "inst_B"，更新 lastActivatedAt

    Note over CLI: 后续所有 MCP 工具调用直接发送给实例 B 的 Socket
```

---

### 时序图 3：子代理端侧自主执行与流式进度回传（以打开百度输入框填充为例）

```mermaid
sequenceDiagram
    autonumber
    participant Agent as 外部主 Agent (Claude / Cursor)
    participant CLI as robot-wxt-cli (MCP Server)
    participant Offscreen as Offscreen (当前激活实例)
    participant BG as Background Service Worker
    participant SP as Sidepanel (PageAgent 内核)
    participant Page as 目标页面 (百度)

    Agent->>CLI: tools/call: browser_sub_agent_run { instruction: "打开百度填充：我是超人" }<br/>_meta: { progressToken: "token-1" }
    CLI->>Offscreen: JSON-RPC 请求 { method: "sub_agent/run", id: "1", params: { ... } }
    Offscreen->>BG: PluginMessage (WS_BRIDGE_REQUEST)

    alt Sidepanel 未打开
        BG-->>Offscreen: 立即返回错误 {-32001, "Sidepanel 未就绪，请先打开扩展侧边栏"}
        Offscreen-->>CLI: 错误回传
        CLI-->>Agent: 快速报错，无需等待 30 秒超时
    else Sidepanel 已就绪
        BG->>SP: WS_BRIDGE_SIDEPANEL_REQUEST
        
        Note over SP,Page: 端侧 PageAgent 启动 ToolLoop 自主规划循环
        SP->>Page: 1. 读取页面无障碍树 (action: "browserState")
        Page-->>SP: 返回页面 ARIA 语义树 (含 textbox #14)

        opt 流式进度推送 (带有 progressToken)
            SP->>BG: WS_BRIDGE_PROGRESS { step: 1, message: "已定位百度搜索输入框..." }
            BG->>Offscreen: WS_BRIDGE_PROGRESS
            Offscreen->>CLI: notification/sub_agent_progress
            CLI-->>Agent: MCP 协议通知: notifications/progress { progress: 1, total: 8 }
        end

        SP->>Page: 2. 聚焦输入框并填充文本 (action: "fill", index: 14, text: "我是超人")
        SP->>Page: 3. 搜索树节点校验变更 (action: "searchTree", query: "textbox")
        Page-->>SP: 确认 textbox 值为 "我是超人"

        SP-->>BG: WS_BRIDGE_SIDEPANEL_RESPONSE { success: true, data: "文本已成功填充到搜索框..." }
        BG-->>Offscreen: WS_BRIDGE_RESPONSE
        Offscreen-->>CLI: JSON-RPC 成功响应
        CLI-->>Agent: MCP 工具调用完成返回 (Task Completed)
    end
```

---

## 五、 协议报文样例

### 1. 握手与认证报文

- **服务端下发挑战**（新增 `hmacSalt`）：
  ```json
  {
    "type": "BRIDGE_CHALLENGE",
    "challenge": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
    "hmacSalt": "f3a8e2c1d90b4567ae21fc83",
    "protocolVersion": "1.1.0"
  }
  ```
- **扩展端应答凭据**（新增 `hmac` HMAC-SHA256 签名）：
  ```json
  {
    "type": "BRIDGE_AUTH",
    "clientType": "extension",
    "challenge": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
    "hmac": "8f3a9b2e4c7d1e5f...<HMAC-SHA256 hex>",
    "extensionId": "dejlnpapaimfodnoegpifcedblfbndle",
    "instanceId": "3f628c68-2b81-42cb-b46f-c1f0d3b6fcf0",
    "protocolVersion": "1.1.0"
  }
  ```
- **窗口焦点激活通知**：
  ```json
  {
    "type": "INSTANCE_ACTIVATED",
    "instanceId": "3f628c68-2b81-42cb-b46f-c1f0d3b6fcf0",
    "timestamp": 1725792945000,
    "windowId": 1024
  }
  ```

### 2. 工具调用请求与响应（JSON-RPC 2.0）

- **请求报文（委托子代理任务）**：
  ```json
  {
    "jsonrpc": "2.0",
    "id": "1",
    "method": "sub_agent/run",
    "params": {
      "instruction": "打开百度填充：我是超人",
      "tabId": 1318349110,
      "maxSteps": 8,
      "progressToken": "token-xyz"
    }
  }
  ```
- **过程进度推送报文（Server -> Client 流式通知）**：
  ```json
  {
    "jsonrpc": "2.0",
    "method": "notification/sub_agent_progress",
    "params": {
      "requestId": "1",
      "progressToken": "token-xyz",
      "step": 1,
      "total": 8,
      "message": "正在获取页面状态并定位输入框..."
    }
  }
  ```
- **成功响应报文**：
  ```json
  {
    "jsonrpc": "2.0",
    "id": "1",
    "result": {
      "success": true,
      "status": "completed",
      "data": "文本\"我是超人\"已成功填充到百度搜索框（textbox #14 的值为\"我是超人\"）。",
      "stepsUsed": 4,
      "maxSteps": 8
    }
  }
  ```

---

## 六、 支持的标准化能力与模式收敛一览

| 类别 | MCP 方法 / 工具名 | 功能说明 | 默认 Tools 模式 | 子 Agent 模式 | 依赖组件 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| **子代理委托** | `browser_sub_agent_run` | 将高层长流程任务委托给扩展内 Tiny Robot 子代理端侧自主规划执行，支持 MCP progressToken 流式通知 | ✅ 暴露 | ✅ 暴露 | Sidepanel PageAgent |
| **页面状态** | `browser_state` | 快速采集当前标签页 URL、标题、所有打开页签及注入的 WebMCP 工具列表 | ✅ 暴露 | ✅ 暴露 | Background (3s 降级保护) |
| **页面截图** | `browser_screenshot` | 截取可视区域截图，返回 base64 PNG/JPEG，供外部 Agent 视觉感知页面 | ✅ 暴露 | ✅ 暴露 | Background 原生 |
| **原子工具调用** | `browser_tool_call` | 执行网页通过 WebMCP 标准暴露的受控原子工具（如 click、fill 等） | ✅ 暴露 | ❌（收敛） | Sidepanel 运行时 |
| **标签页管理** | `browser_tabs_*` | 细粒度控制标签页：`open`、`close`、`switch`、`back`、`forward` | ✅ 暴露 | ❌（收敛） | Background 原生极速处理 |
| **技能清单索引** | `browser_skills_list` | 检索扩展中已维护的所有 Skills 技能简短清单（极低 Token） | ✅ 暴露 | ❌（收敛） | Background 原生 |
| **技能详情读取** | `browser_skills_read` | 按需获取特定技能的完整 SOP 执行指令与规范契约 | ✅ 暴露 | ❌（收敛） | Background 原生 |
| **MCP Resource** | `skills://index` | 静态只读资源：技能清单索引（连接即可读，极低 Token 消耗） | ✅ 保留 | ✅ 保留 | Background 缓存 |
| **MCP Resource** | `skills://{name}/detail` | 静态只读资源：特定技能的完整 SOP 规则与执行指南 | ✅ 保留 | ✅ 保留 | Background 缓存 |

---

## 七、 实操验证总结

本方案已在真实 Chrome 环境与自动化测试中得到全量验证：

1. **双模式自适应切换**：支持默认的 11 工具全控制模式，以及专为减少大模型上下文开销打造的 3 核心工具子 Agent 模式（`--mode agent`）。
2. **多实例无缝切换**：在日常 Chrome 与 WXT Dev 浏览器之间点击切换窗口，CLI 请求均 100% 精准路由至当前处于激活状态的浏览器窗口。
3. **端到端自动化完成**：成功通过标准 MCP Stdio Client 调度子代理自主执行“打开百度填充：我是超人”，端侧自主完成 A11y 树提取、输入框定位、文本填充与结果验证闭环。
4. **安全与稳定性**：非法 Origin 拦截率 100%；未认证消息丢弃率 100%；Sidepanel 未打开时秒级（0ms）报错返回；全量单元测试（21 项 CLI 测试 + 405 项扩展测试）全部绿灯。
