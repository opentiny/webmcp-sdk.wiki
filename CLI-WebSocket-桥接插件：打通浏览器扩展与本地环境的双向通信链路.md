# CLI WebSocket 桥接插件：打通浏览器扩展与本地环境的双向通信链路

> **受众**：前端/全栈工程师、AI 工程师  
> **关键词**：Chrome Extension、WebSocket、MCP、JSON-RPC 2.0、HMAC 认证  
> **版本**：协议版本 1.1.0 / webmcp-cli ≥ 0.0.9

---

## 目录

1. [业界主流 Agent 操控浏览器方案](#1-业界主流-agent-操控浏览器方案)
2. [webmcp-cli 双模式连接方式](#2-webmcp-cli-双模式连接方式)
3. [ws-bridge 插件核心架构](#3-ws-bridge-插件核心架构)
4. [握手认证协议详解](#4-握手认证协议详解)
5. [消息路由机制](#5-消息路由机制)
6. [宿主机 Bash 工具链路](#6-宿主机-bash-工具链路)
7. [安全防护体系](#7-安全防护体系)
8. [关键设计决策](#8-关键设计决策)
9. [PPT 大纲建议](#9-ppt-大纲建议)

---

## 1. 业界主流 Agent 操控浏览器方案

### 1.1 方案对比总览

> 五种主流方案的快速横向对比（✅ 支持 / ❌ 不支持 / ⚠️ 有限支持）

| 方案 | 用户登录态 | 本地命令 | 人机协同 | 通用性 | 代表产品 |
|------|:---:|:---:|:---:|:---:|------|
| CDP（Puppeteer/Playwright）| ❌ | ❌ | ❌ | ✅ | Browser Use、Playwright |
| 浏览器扩展 API | ✅ | ❌ | ✅ | ⚠️ | Tiny Robot、油猴脚本 |
| 屏幕截图 + 视觉模型 | ✅ | ❌ | ✅ | ✅ | Computer Use、OmniParser |
| 浏览器内置 AI | ✅ | ❌ | ✅ | ❌ | Chrome Built-in AI |
| **WS 桥接（本方案）** | ✅ | ✅ | ✅ | ✅ | **ws-bridge + webmcp-cli** |

**各方案详细说明：**

**① CDP（Chrome DevTools Protocol）**  
- 代表：Puppeteer、Playwright、Browser Use  
- 原理：Node.js 通过调试端口直连 Chrome，操作 DOM、网络请求、执行 JS  
- 优点：能力强大，无需安装扩展，适合全自动化测试场景  
- 缺点：独立进程启动，无法共享用户登录态/Cookie；需要 `--remote-debugging-port` 特权标志  

**② 浏览器扩展 API**  
- 代表：本项目 Tiny Robot、各类爬虫扩展  
- 原理：作为 Chrome 扩展注入页面，调用 `chrome.tabs/scripting` API  
- 优点：与用户浏览器完全共享状态（登录、Cookie、历史记录）  
- 缺点：扩展沙箱限制，无法访问文件系统、执行本地命令；Service Worker 存在 30s 休眠问题  

**③ 屏幕截图 + 视觉模型**  
- 代表：Computer Use (Claude)、OmniParser  
- 原理：AI 识别屏幕截图，模拟鼠标键盘操作  
- 优点：通用性极强，无需关心底层技术栈  
- 缺点：速度慢、成本高、坐标精度差、不支持隐藏元素  

**④ 浏览器内置 AI（Web AI API）**  
- 代表：Chrome Built-in AI  
- 原理：浏览器原生 LLM，可直接读取页面 DOM  
- 优点：零延迟、离线可用  
- 缺点：能力受限、模型固定、非所有浏览器支持  

**⑤ WebSocket 桥接（本方案）**  
- 代表：ws-bridge + webmcp-cli  
- 原理：扩展作为 WS Client 连接本地 CLI WS Server，通过 JSON-RPC 2.0 双向互通  
- 优点：兼顾扩展权限（共享用户态）和本地 Agent 能力（文件读写、命令执行）；无需 CDP headless  
- 缺点：需要用户本地安装 CLI；多一跳本地 loopback 网络

### 1.2 CDP 方案的核心痛点

```
CDP 模式下：
┌─────────────────────────────┐
│   Puppeteer / Playwright    │ ← 独立 Node.js 进程
└──────────┬──────────────────┘
           │ CDP over WebSocket (localhost:9222)
           ▼
┌─────────────────────────────┐
│   Chrome (调试模式启动)       │ ← 用户 Cookie/登录态丢失！
└─────────────────────────────┘
```

- 无法复用用户已登录的会话（如内网系统、银行等）
- 用户无法与 Agent 协同操作同一页面
- 需要 `--remote-debugging-port` 特权标志启动浏览器

### 1.3 ws-bridge 方案的核心价值

```
ws-bridge 模式下：
┌──────────────────────────────────────────────────┐
│             用户的 Chrome 浏览器                   │
│  ┌─────────────────────────────────────────────┐ │
│  │        Tiny Robot 浏览器扩展                 │ │
│  │  ✅ 共享用户 Cookie、localStorage、登录态    │ │
│  │  ✅ 可与用户协同操作                         │ │
│  └──────────────┬──────────────────────────────┘ │
└─────────────────┼────────────────────────────────┘
                  │ WebSocket (127.0.0.1:18999)
                  ▼
┌─────────────────────────────────────────────────┐
│         @opentiny/webmcp-cli (本地 Node.js)      │
│  ✅ 可执行本地 Bash 命令                          │
│  ✅ 可读写本地文件系统                            │
│  ✅ 对外暴露 MCP 协议供 AI Agent 调用             │
└─────────────────────────────────────────────────┘
```

---

## 2. webmcp-cli 双模式连接方式

`webmcp-cli` 支持两种与浏览器连接的底层模式：

```mermaid
graph LR
    A["AI Agent\nClaude/Cursor/Windsurf"] -->|MCP stdio| B["webmcp-cli\nMCP Server"]

    subgraph CLI
        B --> C{连接模式}
        C -->|--mode cdp| D["CDP Adapter\nPuppeteer"]
        C -->|--mode wxt| E["WXT Adapter\nws-bridge"]
    end

    D -->|CDP| F["Chrome DevTools\n调试端口 9222"]
    E -->|"WebSocket\n127.0.0.1:18999"| G["Tiny Robot 扩展\nBackground SW"]
    F --> H["浏览器独立进程\n无用户态"]
    G --> I["用户真实浏览器\n完整用户态"]
```

### 2.1 CDP 模式（`--mode cdp`）

- 通过 Puppeteer 控制浏览器，支持截图、点击、输入等原子操作
- 适合：自动化测试、全自动无人值守场景
- 启动：`npx @opentiny/webmcp-cli mcp`（默认模式）

### 2.2 WXT 桥接模式（`--mode wxt`）

- 通过 WebSocket 连接用户真实浏览器中已安装的 Tiny Robot 扩展
- 适合：需要复用用户登录态、人机协同、调用本地 Bash 的场景
- 启动：`npx @opentiny/webmcp-cli --mode wxt mcp`

**CLI 自动 Daemon 模式**：CLI 启动时先探测 `127.0.0.1:18999` 是否已有服务：

- 若有：以 **Client 模式**接入，通过它向扩展转发请求（多 MCP Client 共用一个扩展连接）
- 若无：以 **Server 模式**启动 `WebSocketServer`，等待扩展连接

---

## 3. ws-bridge 插件核心架构

### 3.1 总体架构图

```mermaid
graph TB
    subgraph 本地环境
        A["AI Agent\nClaude Desktop/Cursor"] -->|MCP stdio| B["webmcp-cli\nMCP Server"]
        B <-->|"JSON-RPC 2.0\nWebSocket 18999"| C["ExtensionBridgeClient\nServer/Client 自适应"]
        C -->|Bash 执行结果| B
    end

    subgraph "Chrome 扩展 tiny-robot-wxt"
        D["Background\nService Worker"] -->|BackgroundWsBridgeClient| E{"WebSocket\nws://127.0.0.1:18999"}
        D -->|"browser.runtime.connect\n长连接 Port"| F["Sidepanel\n侧边栏 UI"]
        D -->|browser.tabs API| G[Tab 管理]
        D -->|skillRepository| H["技能库 Skills"]
        F -->|webmcp-proxy| I["executeScript 注入"]
        I -->|Content Script| J[当前网页]
        J -->|WebMCP 工具| K["页面 DOM 操作"]
    end

    E <-->|"WebSocket 长连接\nHMAC-SHA256 认证"| C

    style A fill:#4A90D9,color:#fff
    style B fill:#5B6F8A,color:#fff
    style C fill:#5B6F8A,color:#fff
    style D fill:#7B68EE,color:#fff
    style F fill:#9B59B6,color:#fff
```

### 3.2 扩展内部消息时序图

```mermaid
sequenceDiagram
    participant CLI as "webmcp-cli\n本地 Node.js"
    participant BG as "Background SW\nBackgroundWsBridgeClient"
    participant SP as "Sidepanel\nws-bridge Fragment"
    participant WEB as "目标网页\nContent Script"

    Note over CLI,BG: 外部 Agent 发起浏览器控制请求

    CLI->>BG: "JSON-RPC 2.0\nmethod: tool/call\nWebSocket(127.0.0.1:18999)"
    BG->>BG: "handleBridgeRequest()\n路由决策"

    alt "method = browser/tabs 或 skills/*"
        BG->>BG: "本地直接处理\n无需 Sidepanel"
        BG-->>CLI: JSON-RPC Response
    else "method = browser/state / tool/call / sub_agent/run"
        BG->>SP: "WS_BRIDGE_SIDEPANEL_REQUEST\nbrowser.runtime.sendMessage"
        SP->>SP: "handleBrowserState()\nhandleToolCall()\nhandleSubAgentRun()"
        SP->>WEB: "executeScript()\nwebmcp-proxy 注入"
        WEB-->>SP: 工具执行结果
        SP-->>BG: WS_BRIDGE_SIDEPANEL_RESPONSE
        BG-->>CLI: JSON-RPC Response
    end
```

### 3.3 文件结构与职责

```
ws-bridge/
├── background.ts        # Background Fragment：WebSocket Client 管理、请求路由
├── ws-client.ts         # BackgroundWsBridgeClient：WS 连接、心跳、握手认证
├── sidepanel.ts         # Sidepanel Fragment：页面工具调用、子代理执行
├── host-bash-tool.ts    # execute_host_bash 工具：通过 CLI 执行本地命令
├── bash-guardrail.ts    # Bash 安全护栏：风险评级 + 红线阻断
├── workspace-binding.ts # 会话↔工作空间路径绑定管理
├── useHostBash.ts       # 封装 WS_BRIDGE_EXEC_BASH 内部消息
├── protocol.ts          # 协议常量：端口/版本/CLI 命令模板
├── types.ts             # 所有消息类型定义（JSON-RPC + 内部消息）
├── manifest.ts          # 插件 manifest：功能声明 + 设置页字段
└── SettingsApp.vue      # 插件设置页 UI（Token 配置、工作空间管理）
```

---

## 4. 握手认证协议详解

### 4.1 认证流程（HMAC-SHA256 Challenge-Response）

```mermaid
sequenceDiagram
    participant EXT as "Chrome 扩展\nBackgroundWsBridgeClient"
    participant CLI as "webmcp-cli\nExtensionBridgeClient (Server)"

    Note over EXT,CLI: TCP 连接建立
    EXT->>CLI: "WebSocket CONNECT\nws://127.0.0.1:18999"

    Note over CLI: 生成随机 challenge + hmacSalt
    CLI->>EXT: "BRIDGE_CHALLENGE\nchallenge: UUID\nhmacSalt: 16字节随机hex\nprotocolVersion: 1.1.0"

    Note over EXT: "1. 验证协议主版本号\n2. 读取本地 Token（存储/随机生成）\n3. 派生共享密钥：SHA-256(token + ':' + hmacSalt)\n4. 计算签名：HMAC-SHA256(sharedKey, challenge)"
    EXT->>CLI: "BRIDGE_AUTH\nclientType: extension\nchallenge: UUID\nhmac: hex签名\nextensionId: ...\ninstanceId: ...\nprotocolVersion: 1.1.0"

    Note over CLI: "1. 验证 challenge 一致性\n2. 验证协议版本兼容性\n3. 用相同算法计算 HMAC\n4. timingSafeEqual() 常量时间比较（防时序攻击）"

    alt HMAC 验证通过
        CLI->>EXT: "BRIDGE_AUTH_OK\nclientType: extension"
        Note over EXT: "isAuthenticated = true\n启动 20s 心跳 PING"
    else HMAC 验证失败
        CLI->>EXT: "WebSocket Close(4001)\nUnauthorized: HMAC verification failed"
        Note over EXT: 触发退避重连（1s→5s 指数退避）
    end
```

### 4.2 Token 管理规则

**CLI Server 端**
- 存储位置：`~/.robot-wxt/bridge-token`（权限 0600，仅当前用户可读）
- 优先级：命令行参数 → 环境变量 `ROBOT_WXT_BRIDGE_TOKEN` → 磁盘文件 → 随机生成

**扩展端**
- 存储位置：`browser.storage.local` 中的 `ws_bridge_token` 字段
- 优先级：已存储值 → 随机生成并持久化

**用户只需做一件事**：在扩展侧边栏设置页将 Token 设置为与 CLI 一致。

---

## 5. 消息路由机制

### 5.1 Background 路由决策树

```
CLI 请求到达 Background
│
├── method = browser/tabs
│   └── Background 直接处理（browser.tabs API 调用）
│       → 立即返回 CLI
│
├── method = skills/list / skills/get / skills/read_resource
│   └── Background 直接处理（skillRepository 读取）
│       → 立即返回 CLI
│
├── method = browser/state
│   ├── Sidepanel 在线？
│   │   ├── YES → 转发 Sidepanel（3s 超时降级为 Background 基础信息）
│   │   └── NO  → Background 降级处理（返回基础 tab 信息，无 WebMCP 工具列表）
│
└── method = tool/call / sub_agent/run
    ├── Sidepanel 在线？
    │   ├── YES → 转发 Sidepanel（25s / 170s 超时）
    │   └── NO  → 立即返回 SIDEPANEL_NOT_READY 错误
```

### 5.2 Sidepanel 存活感知机制（双保险）

```mermaid
graph LR
    subgraph "方案 A: 长连接 Port（零延迟）"
        SP1[Sidepanel] -->|"browser.runtime.connect\nname=ws-bridge-sidepanel"| BG1[Background]
        BG1 -->|"onConnect/onDisconnect\n零延迟感知"| BG1
    end

    subgraph "方案 B: 心跳软超时（兜底）"
        SP2[Sidepanel] -->|"每 5s sendToBackground\nWS_BRIDGE_SIDEPANEL_STATUS"| BG2[Background]
        BG2 -->|"lastSidepanelActiveTime\n15s 窗口"| BG2
    end
```

`isSidepanelReady()` = Port 已连接 **OR** 最近 15 秒内有心跳

### 5.3 内部消息类型汇总

| 消息类型 | 方向 | 说明 |
|----------|------|------|
| `WS_BRIDGE_SIDEPANEL_REQUEST` | BG → SP | 转发 CLI 请求 |
| `WS_BRIDGE_SIDEPANEL_RESPONSE` | SP → BG | 返回处理结果 |
| `WS_BRIDGE_SIDEPANEL_STATUS` | SP → BG | Sidepanel 存活心跳 |
| `WS_BRIDGE_STATUS_CHANGED` | BG → 全局广播 | 连接状态变更通知 |
| `WS_BRIDGE_EXEC_BASH` | SP/插件 → BG | 请求在本地执行 Bash |
| `WS_BRIDGE_PICK_DIRECTORY` | SP/插件 → BG | 请求打开文件夹选择弹窗 |
| `WS_BRIDGE_KEEP_ALIVE` | 内部心跳 | 重置 SW 30s 闲置计时器 |
| `WS_BRIDGE_GET_STATUS` | SP → BG | 查询当前连接状态快照 |
| `WS_BRIDGE_RECONNECT` | 外部 → BG | 触发手动重连 |

---

## 6. 宿主机 Bash 工具链路

### 6.1 完整调用路径

```mermaid
graph LR
    subgraph 扩展端
        A["主 Agent\n调用 execute_host_bash"] --> B["host-bash-tool.ts\nexecute()"]
        B --> C{安全检查}
        C -->|BLOCKED| D["硬阻断\n直接返回错误"]
        C -->|通过| E["useHostBash.ts\nrunHostBash()"]
        E -->|WS_BRIDGE_EXEC_BASH| F["Background SW"]
    end

    subgraph CLI 本地
        F -->|"callHost system/bash\nJSON-RPC over WS"| G[ExtensionBridgeClient]
        G --> H["bash-executor.ts\nchild_process.spawn"]
        H --> I[宿主机 Shell]
        I -->|stdout/stderr/exitCode| H
        H --> G
        G -->|JSON-RPC Response| F
    end

    F --> E
    E --> B
    B --> A
```

### 6.2 工作空间沙箱隔离

```
会话 A (conversationId=xxx)  →  ~/.robot-wxt/workspaces/xxx/
会话 B (conversationId=yyy)  →  /Users/user/my-project/   ← 用户自定义绑定
全局预设                     →  /Users/user/workspace/    ← 未开会话时预设
```

- **路径穿越防护**：禁止 `..` 逃逸出已授权工作空间
- **绑定持久化**：存储在 `chrome.storage.local['ws_bridge_workspace_map']`
- **跨面板同步**：通过 `chrome.storage.onChanged` 事件实时同步

---

## 7. 安全防护体系

### 7.1 Bash 命令风险评级（4 级）

```
BashRiskLevel.SAFE_READONLY  ── git status / ls / cat / grep
BashRiskLevel.MUTATING       ── git commit / npm install / touch / mkdir
BashRiskLevel.DESTRUCTIVE    ── rm -rf / chmod 777 / overwrite redirect
BashRiskLevel.BLOCKED        ── rm / / rm ~ / mkfs / dd (绝对硬阻断)
```

护栏模式可配置：`smart`（默认）| `strict` | `permissive`

### 7.2 多层安全机制

| # | 层级 | 机制描述 |
|---|------|----------|
| 1 | 网络隔离 | 仅绑定 127.0.0.1，拒绝任何外网访问 |
| 2 | 来源校验 | verifyClient 仅允许 chrome-extension:// 或 moz-extension:// 来源 |
| 3 | HMAC 认证 | HMAC-SHA256 Challenge-Response 握手，Token 派生共享密钥 |
| 4 | 防时序攻击 | timingSafeEqual() 常量时间比较，防止 timing side-channel |
| 5 | 协议版本锁 | Major 版本不匹配时双端均拒绝握手（关闭码 4002） |
| 6 | URL 白名单 | tabs.open 仅允许 http / https 协议，禁止 file:// 和 chrome:// |
| 7 | 路径安全 | 禁止 .. 路径穿越逃逸出已授权工作空间 |
| 8 | 命令红线 | BLOCKED 级别命令（rm / 等）硬阻断，任何模式均不可绕过 |
| 9 | 权限收敛 | execute_host_bash 工具仅对 main Agent 可见，子 Agent 无权调用 |

---

## 8. 关键设计决策

### 8.1 为什么从 Offscreen Document 迁移到 Background 原生 WebSocket？

```
旧方案（Offscreen 中转）：
CLI ←→ Offscreen Document ←→ Background ←→ Sidepanel
           （三跳，Offscreen 生命周期不可控）

新方案（Background 直连）：
CLI ←→ Background (BackgroundWsBridgeClient) ←→ Sidepanel
           （两跳，Service Worker 稳定保活）
```

Chrome 116+ 中，活跃 WebSocket 连接可自动延长 Service Worker 寿命，配合 20s PING 心跳实现永久保活。

### 8.2 为什么 CLI 支持 Server/Client 双模式？

```
场景：Claude Desktop（MCP Client A）已启动 webmcp-cli（持有 WS Server）
场景：Cursor（MCP Client B）再次启动 webmcp-cli

双模式解决方案：
MCP Client B 的 webmcp-cli
  → 探测 127.0.0.1:18999 → 已有服务
  → 以 cli-client 身份完成 HMAC 握手
  → 复用已有 WS Server 的扩展连接
  → 无需抢端口，共享同一浏览器实例
```

### 8.3 为什么要 Sidepanel 长连接 Port？

Service Worker 可能随时被 Chrome 休眠，通过 `browser.runtime.connect()` 的长连接 Port 可以实现**零延迟、零误判**的 Sidepanel 存活感知。`onDisconnect` 事件可立即触发待处理请求的快速失败，避免无效等待。

---

## 9. PPT 大纲建议

### 第 1 页：封面

**CLI WebSocket 桥接插件**  
打通浏览器扩展与本地环境的双向通信链路  
技术分享 | OpenTiny 团队 | 2026.10

---

### 第 2 页：业界 Agent 控制浏览器的 4 种主流方案

- CDP（Puppeteer/Playwright）：强大但丢失用户态
- 屏幕截图+视觉模型（Computer Use）：通用但慢
- 浏览器扩展 API：拥有用户态但沙箱限制
- **WebSocket 桥接（本方案）**：兼顾两者

> **痛点**：如何让 AI Agent 既能用用户的浏览器，又能执行本地命令？

---

### 第 3 页：解决方案概览图

使用第 3.1 节总体架构图，三个关键角色：
- **AI Agent**（Claude/Cursor）：发起任务
- **webmcp-cli**：本地桥接服务（MCP + WS Server）
- **Tiny Robot 扩展**：浏览器内执行器

---

### 第 4 页：webmcp-cli 两种连接模式

使用第 2 节 mermaid 图

| | CDP 模式 | WXT 桥接模式 |
|--|--|--|
| 用户登录态 | ❌ | ✅ |
| 本地命令执行 | ❌ | ✅ |
| 人机协同 | ❌ | ✅ |
| 无需额外安装 | ✅ | ❌（需装扩展）|

---

### 第 5 页：CLI 自适应 Server/Client 双模式

使用第 2.2 节描述，核心：`startAuto()` 探测 → 决策 → Server 或 Client

---

### 第 6 页：握手认证协议（HMAC-SHA256）

使用第 4.1 节时序图

5 步握手：Connect → Challenge → Auth → Verify → OK  
防护：常量时间比较防时序攻击，协议版本强检查

---

### 第 7 页：扩展内部消息流

使用第 3.2 节时序图

Background 路由决策：哪些本地处理，哪些转发 Sidepanel

---

### 第 8 页：宿主机 Bash 工具调用链路

使用第 6.1 节调用路径图

扩展 → Background → CLI → shell → 结果回传  
工作空间沙箱隔离（每个会话独立目录）

---

### 第 9 页：安全防护 9 层体系

使用第 7.2 节表格，从网络层到命令层，层层设防

---

### 第 10 页：3 个关键设计决策

1. **Offscreen → Background 直连**：减少一跳，利用 Chrome 116+ WS 保活
2. **CLI Server/Client 双模式**：多 MCP Client 共享一个浏览器实例
3. **长连接 Port 感知 Sidepanel**：零延迟、零误判的存活检测

---

### 第 11 页：总结 & Q&A

**核心价值**：
- 用户的真实浏览器 + AI 的本地能力 = 双赢
- 标准协议（JSON-RPC 2.0 + MCP）= 可被任意 AI 框架接入
- 多层安全 = 生产级可用

**npm**：`npx @opentiny/webmcp-cli --mode wxt mcp`

---

## 附录：核心文件索引

**ws-bridge 插件**（`packages/robot-wxt/src/plugins/built-in/ws-bridge/`）

| 文件 | 核心职责 |
|------|----------|
| [background.ts](file:///Users/zhengzhichao/Desktop/opentiny/web-agent-enterprise/packages/robot-wxt/src/plugins/built-in/ws-bridge/background.ts) | WebSocket Client 管理、请求路由分发 |
| [ws-client.ts](file:///Users/zhengzhichao/Desktop/opentiny/web-agent-enterprise/packages/robot-wxt/src/plugins/built-in/ws-bridge/ws-client.ts) | BackgroundWsBridgeClient：连接、握手、心跳保活 |
| [sidepanel.ts](file:///Users/zhengzhichao/Desktop/opentiny/web-agent-enterprise/packages/robot-wxt/src/plugins/built-in/ws-bridge/sidepanel.ts) | 页面工具调用（tool/call、sub_agent/run） |
| [protocol.ts](file:///Users/zhengzhichao/Desktop/opentiny/web-agent-enterprise/packages/robot-wxt/src/plugins/built-in/ws-bridge/protocol.ts) | 协议常量：端口 18999、版本 1.1.0、CLI 命令模板 |
| [types.ts](file:///Users/zhengzhichao/Desktop/opentiny/web-agent-enterprise/packages/robot-wxt/src/plugins/built-in/ws-bridge/types.ts) | 所有 JSON-RPC 消息类型与内部消息类型定义 |
| [host-bash-tool.ts](file:///Users/zhengzhichao/Desktop/opentiny/web-agent-enterprise/packages/robot-wxt/src/plugins/built-in/ws-bridge/host-bash-tool.ts) | execute_host_bash MCP 工具实现 |
| [bash-guardrail.ts](file:///Users/zhengzhichao/Desktop/opentiny/web-agent-enterprise/packages/robot-wxt/src/plugins/built-in/ws-bridge/bash-guardrail.ts) | Bash 命令风险评级（4级）与硬阻断红线 |

**webmcp-cli**（`packages/webmcp-cli/src/`）

| 文件 | 核心职责 |
|------|----------|
| [bridge/bridge-client.ts](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/webmcp-cli/src/bridge/bridge-client.ts) | ExtensionBridgeClient：Server/Client 自适应双模式 |
| [mcp/server.ts](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/webmcp-cli/src/mcp/server.ts) | MCP Server：CDP/WXT 双模式工具注册与 stdio 传输 |
| [bridge/daemon.ts](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/webmcp-cli/src/bridge/daemon.ts) | Daemon 管理：PID 文件、端口探测、进程守护 |
