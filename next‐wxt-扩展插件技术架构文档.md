# @opentiny/next-wxt 整体架构

本文档描述 OpenTiny AI 浏览器扩展（WXT + Vue3）的运行时架构：各扩展上下文职责、WebMCP 工具注册与调用链路、WebAgent 远程能力，以及 Skills 的加载与编辑。

> 面向用户的产品说明见 `docs/ai-extension/`；包内开发入口见本包 `README.md`。

---

## 1. 一句话总览

**页面 MAIN world** 通过 `document.modelContext`（内置 WebMCP）注册工具；**Content Script** 负责注入 runtime / 域名工具；**Sidepanel** 用 `browser.scripting.executeScript` 把当前页工具代理到本机 `modelContext`，再交给 TinyRemoter（本地对话）或 Background 的 WebMcpClient（远程 WebAgent）；**Skills** 由构建期内置 + Options 页 storage 覆盖，合并后交给 Remoter 做渐进式披露。

---

## 2. 工程目录与入口

```text
packages/next-wxt/
├── entrypoints/
│   ├── background.ts              # 扩展后台：WebAgent 连接、消息路由、SidePanel 行为
│   ├── content.ts                 # 内容脚本（Isolated）：注入 MAIN 脚本、浮层 UI
│   ├── sidepanel/                 # 侧边栏聊天 UI（TinyRemoter）
│   │   ├── main.ts                # initializeBuiltinWebMCP + 挂载 App
│   │   ├── App.vue                # TinyRemoter：模型 / skills / MCP 市场
│   │   ├── mcpServer.ts           # 本地工具 + 页面工具代理（核心）
│   │   ├── extraTools.ts          # tabs-manager 等扩展内置工具
│   │   └── composable/
│   │       ├── useWebAgentServer.ts    # 连接远程 WebAgent（也在 BG 调用）
│   │       └── useBrowserExtensions.ts # 把 modelContext 注册进 Remoter
│   ├── options/                   # 选项页：模型、Token、Skills 编辑
│   └── background/tab-history.ts  # 标签页历史
├── mcp-servers/                   # 按域名的第三方/站点专属 WebMCP 工具（编译为 IIFE）
├── skills/                        # 内置 Skill（import.meta.glob）
├── public/vendor/
│   ├── runtime.js                 # next-sdk runtime（IIFE，暴露 registerPageAgentTool 等）
│   └── register-page-agent-tool.js
├── utils/messages.ts              # content ↔ side ↔ bg 消息约定
└── wxt.config.ts                  # manifest：scripting / sidePanel / WAR
```

| 入口 | 执行环境 | 主要职责 |
| :--- | :--- | :--- |
| **Background** | Service Worker | 启动 WebAgent 连接；处理 `who-am-i` / 重连 / Session；打开 SidePanel |
| **Content Script** | Isolated World | 注入 MAIN 脚本；ping 就绪；挂载 PageUI 浮层 |
| **MAIN World** | 页面 JS 上下文 | `document.modelContext` 上注册/执行工具（page-agent + 域名工具） |
| **Sidepanel** | 扩展页 | TinyRemoter 对话；代理页面工具；本地 tabs 等工具 |
| **Options** | 扩展页 | 模型配置、Skills 增删改、覆盖存储 |

---

## 3. 总架构图

```mermaid
flowchart TB
  subgraph User["用户 / 外部 Agent"]
    Chat["侧边栏对话<br/>TinyRemoter"]
    Cursor["远程 WebAgent<br/>Cursor / 云端 Agent"]
  end

  subgraph Ext["浏览器扩展 @opentiny/next-wxt"]
    SP["Sidepanel<br/>modelContext + mcpServer"]
    BG["Background<br/>WebMcpClient + builtinProxy"]
    CS["Content Script<br/>Isolated World"]
    OPT["Options<br/>Skills / 模型"]
  end

  subgraph Page["目标网页"]
    MAIN["MAIN World"]
    MC["document.modelContext"]
    PAT["page-agent-tool<br/>通用 a11y 操作"]
    DOM["域名 mcp-servers 工具<br/>业务 API / DOM"]
  end

  Chat --> SP
  Cursor <-->|"SSE / Stream / Socket<br/>MCP JSON-RPC"| BG
  BG -->|"setupLocalTools<br/>+ tools/list|call 代理"| SP
  SP -->|"scripting.executeScript<br/>world: MAIN"| MC
  CS -->|"script src=vendor/*.js<br/>+ mcp-servers/*/index.js"| MAIN
  MAIN --> MC
  MC --> PAT
  MC --> DOM
  OPT -->|"storage: skills-overrides<br/>reload-sidepanel"| SP
```

---

## 4. 三层执行环境与消息

```mermaid
flowchart LR
  subgraph BG["Background"]
    B1["WebAgent 连接"]
    B2["tabs / scripting 权限中枢"]
  end

  subgraph ISO["Content · Isolated"]
    C1["注入 &lt;script src&gt;"]
    C2["PAGE_CONTROL/ping"]
    C3["PageUI 浮层"]
  end

  subgraph MAIN["Page · MAIN"]
    M1["runtime.js"]
    M2["registerPageAgentTool"]
    M3["mcp-servers 域名工具"]
    M4["document.modelContext"]
  end

  subgraph SIDE["Sidepanel"]
    S1["TinyRemoter"]
    S2["代理工具 execute"]
  end

  BG <-->|"runtime message"| ISO
  BG <-->|"runtime message"| SIDE
  SIDE -->|"tabs.sendMessage ping"| ISO
  SIDE -->|"scripting.executeScript"| MAIN
  ISO -->|"appendChild script"| MAIN
```

消息约定（`utils/messages.ts`）：

- **runtime**：`content ↔ side ↔ bg`，`direction` 匹配（如 `content->bg`）。
- **向 content 发消息**：按 tab 广播 `tabs.sendMessage`。
- **历史窗口消息**（`page↔content`）仍保留工具调用动画等场景；**页面 DOM/业务工具不再经 content 中转执行**，一律走 MAIN 的 `modelContext`。

---

## 5. WebMCP 工具：注册与调用

### 5.1 页面侧注册（注入链路）

Content Script 在页面可见且拿到 `tabId` 后：

1. `injectScript('vendor/runtime.js')` —— 加载 next-sdk runtime，准备 WebMCP / page-agent API。
2. `injectScript('vendor/register-page-agent-tool.js')` —— 调用 `registerPageAgentTool`（控制台云站点用专用 options，其它站点暴露 `cf-uba` 等）。
3. 若 `mcp-servers/<hostname>/` 存在：再注入 `mcp-servers/<hostname>/index.js`，在 MAIN 里 `document.modelContext.registerTool(...)`。
4. 发送 `page-tools-injected`，通知 Sidepanel / Background 刷新工具列表。

```mermaid
sequenceDiagram
  participant CS as Content Script
  participant MAIN as MAIN World
  participant MC as document.modelContext
  participant SP as Sidepanel mcpServer

  CS->>MAIN: script src vendor/runtime.js
  CS->>MAIN: script src register-page-agent-tool.js
  MAIN->>MC: registerPageAgentTool(...)
  opt 匹配 mcp-servers 域名
    CS->>MAIN: script src mcp-servers/host/index.js
    MAIN->>MC: registerTool(域名专属工具)
  end
  CS-->>SP: page-tools-injected { tabId }
  SP->>MAIN: executeScript getTools()
  MAIN-->>SP: 工具元数据列表
  SP->>SP: registerTool 代理到 sidepanel modelContext
  SP-->>SP: onPageToolsUpdated / page-tools-updated
```

构建侧：`vite-plugin-mcp-servers` 把 `mcp-servers/*/index.ts` 打成 IIFE `index.js`，并列入 `web_accessible_resources`，以便 content 用 `<script src="chrome-extension://...">` 注入（兼容严格 CSP，且 **不在 content 里调用 `browser.scripting`**）。

### 5.2 工具有哪些来源

| 来源 | 注册位置 | 典型能力 |
| :--- | :--- | :--- |
| **page-agent-tool** | MAIN `modelContext` | 无障碍树、点击/填充/滚动等通用页面操作 |
| **mcp-servers/\<domain\>** | MAIN `modelContext` | 站点业务工具（如换背景色、绘图站点专用 API） |
| **页面自身** | MAIN `modelContext` | 业务站自行 `registerTool`（无需插件注入） |
| **extraTools** | Sidepanel `modelContext` | `tabs-manager` 等扩展能力（不在页面内） |
| **代理副本** | Sidepanel `modelContext` | 把当前 Tab MAIN 工具的元数据镜像过来，`execute` 再打回 MAIN |

### 5.3 调用时谁真正执行

核心原则：**工具定义与执行都在 MAIN 的 `document.modelContext`；Sidepanel / Background 只持有「同名代理」**。

Sidepanel `mcpServer.ts` 中代理 `execute`：

```text
Agent/Remoter
  → sidepanel.modelContext.executeTool(代理工具)
    → browser.scripting.executeScript({ world: 'MAIN', func: ... })
      → page.modelContext.getTools() + executeTool(tool, argsJSON)
        → 返回 { content: [...] }
```

---

## 6. 各上下文如何「调用页面中的工具」

### 6.1 MAIN World

- **不「远程调用」**，本地直接：`document.modelContext.registerTool` / `getTools` / `executeTool`。
- 注入脚本与页面业务同上下文，可访问 `window`、页面全局 API、DOM。
- page-agent 与域名工具共享同一 `modelContext`。

### 6.2 Content Script（Isolated）

- **不负责执行**页面 WebMCP 工具（注释已明确：页面操作由 MAIN 的 registerPageAgentTool 承担）。
- 职责：注入脚本、`PAGE_CONTROL/ping` 握手、挂载 PageUI、转发少量 UI 消息（如工具调用动画）。
- 无法直接读 MAIN 的 JS 变量；与 MAIN 的桥是「注入脚本 + 事件」，不是 runtime 代调工具。

### 6.3 Sidepanel

1. `initializeBuiltinWebMCP()`（`sidepanel/main.ts`）确保本页有 `modelContext`。
2. `setupLocalTools()`：注册 `tabs-manager`；监听 Tab 切换 / `page-tools-injected`，用 `executeScript` **同步并代理**当前页工具。
3. `useBrowserExtensions`：`loadMcpServerToPlugin('mcp-server-builtin', { type: 'builtin', client: sidepanelModelContext })`，TinyRemoter 把其当作「浏览器内置工具」。
4. 用户对话 → LLM 选工具 → Remoter 调 builtin client → 代理 `execute` → MAIN 真正执行。
5. 对话结束：`dispatchPageAgentChatEnd` 向 MAIN 派发 `page-agent-chat-end`，收起高亮/遮罩。

```mermaid
sequenceDiagram
  participant User as 用户
  participant Remoter as TinyRemoter
  participant SPCtx as Sidepanel modelContext
  participant Chrome as browser.scripting
  participant PageCtx as Page modelContext

  User->>Remoter: 自然语言
  Remoter->>SPCtx: tools/call 代理工具
  SPCtx->>Chrome: executeScript MAIN
  Chrome->>PageCtx: executeTool(name, args)
  PageCtx-->>Chrome: MCP content 结果
  Chrome-->>SPCtx: result
  SPCtx-->>Remoter: 工具结果
  Remoter-->>User: 回复
```

### 6.4 Background

- 启动时 `useWebAgentServer()` → 同样 `setupLocalTools()`（在 BG 上下文挂 fallback / 本机 `modelContext`），并用 `WebMcpClient.connect({ agent: true, builtin: true })` 连远程 Agent。
- **远程 Agent 调工具**：服务端经 MCP 发 `tools/list` / `tools/call` → `setupBuiltinProxy` 拦截 → 读 **当前上下文** 的 `document`/`globalThis.modelContext`（BG 侧已代理了页面工具）→ 代理层再 `executeScript` 进页面 MAIN。
- 页面工具变化后：`onPageToolsUpdated` → `notifications/tools/list_changed`，外部 Cursor 等会重新 `tools/list`。
- 另：处理 `reconnect-web-agent`、`get-mcp-session-id`、`who-am-i`、`focus-current-tab`、`active-pre-tab`。

> 注意：Sidepanel 与 Background **各自**会跑 `setupLocalTools`。远程路径以 Background 连接为主；侧边栏本地对话走 Remoter + Sidepanel 的 builtin MCP。两者都通过 `scripting` 打到同一 Tab 的 MAIN `modelContext`。

---

## 7. WebAgent 集成

```mermaid
flowchart TB
  subgraph Remote["远程 WebAgent 服务"]
    AgentRoot["VITE_AGENT_ROOT / 用户自定义 URL"]
    MCP["MCP 端点 sse | mcp"]
  end

  subgraph BG["Background"]
    Client["WebMcpClient"]
    Proxy["setupBuiltinProxy<br/>拦截 tools/list & tools/call"]
    Local["setupLocalTools<br/>本地 modelContext + 页面代理"]
  end

  subgraph Page["当前 Tab MAIN"]
    Tools["document.modelContext 工具"]
  end

  AgentRoot --> MCP
  Client <-->|"Transport"| MCP
  Client --> Proxy
  Proxy --> Local
  Local -->|"executeScript"| Tools
  Local -.->|"list_changed"| Client
```

关键点摘要（`useWebAgentServer.ts`）：

| 项 | 说明 |
| :--- | :--- |
| 连接类型 | `sse` / `socket` / `stream`（`getConnectType()`） |
| URL | `AGENT_ROOT` 或 Options 中自定义 WebAgent URL |
| 标志 | `agent: true` + `builtin: true` → 建代理并挂 `setupBuiltinProxy` |
| Session | 存 `browser.storage.local`（`mcp-sessionId`），支持断线重连 / 手动重连 |
| 工具刷新 | 连接成功 `forceRefreshTools`；页面代理更新后发 `notifications/tools/list_changed` |

侧边栏 `App.vue` 还可把 `agent-root` 传给 TinyRemoter，用于 UI 侧展示/关联同一远程能力。

---

## 8. Skills：加载、实施与编辑

### 8.1 数据流

```mermaid
flowchart LR
  subgraph Build["构建期"]
    Disk["skills/**/*"]
    Glob["skills/index.ts<br/>import.meta.glob ?raw"]
  end

  subgraph Runtime["运行时"]
    Storage["local:skills-overrides<br/>WXT storage"]
    Unify["getUnifiedSkills()"]
    Remoter["TinyRemoter :skills"]
    SDK["next-sdk<br/>getSkillOverviews<br/>createSkillTools"]
    LLM["systemPrompt 大纲<br/>+ get_skill_content 工具"]
  end

  subgraph Edit["Options · SkillsTab"]
    Tree["树编辑 / 导入导出 zip"]
    Save["setSkillOverride / remove..."]
  end

  Disk --> Glob
  Glob --> Unify
  Storage --> Unify
  Unify --> Remoter
  Remoter --> SDK --> LLM
  Tree --> Save --> Storage
  Save -.->|"reload-sidepanel"| Remoter
```

### 8.2 加载（实施）

1. **内置**：`packages/next-wxt/skills/` 下所有文件经 `import.meta.glob` 打进扩展包（含 `SKILL.md` 与 reference）。
2. **覆盖**：Options 无法写回扩展包文件，用户改动写入 `local:skills-overrides`。
3. **合并**：`getUnifiedSkills()` = built-in ⊕ overrides（同路径覆盖优先）。
4. **Remoter**：`useSkillWithTools` 解析 front matter → 把技能大纲写入 systemPrompt → 注入 `get_skill_content`（及关联文件读取），模型按需拉取正文，无 `@` 唤起。

### 8.3 编辑

Options `SkillsTab.vue`：

- 树展示：built-in + overrides。
- 编辑 / 重命名 / 增删文件与文件夹；内置路径不可真正删除包内文件，只能覆盖或管理用户新增。
- 导入/导出 zip 备份。
- 保存后发 `reload-sidepanel`，侧边栏重新 `getUnifiedSkills()`。

开发者新增内置技能：在 `skills/<id>/SKILL.md` 按标准 front matter 编写，重建/热更新后即可出现在合并结果中。

---

## 9. 本地对话 vs 远程 Agent（对照）

| | 侧边栏 TinyRemoter | Background WebAgent |
| :--- | :--- | :--- |
| 入口 | `sidepanel/App.vue` | `background.ts` → `useWebAgentServer` |
| LLM | 用户配置的模型（ModelConfig） | 远程 Agent 服务侧模型 |
| 工具入口 | `loadMcpServerToPlugin(builtin)` | MCP `tools/list`/`call` + `builtinProxy` |
| 页面执行 | 同：`scripting` → MAIN `modelContext` | 同 |
| Skills | Remoter 合并 skills + `get_skill_content` | 取决于远程 Agent 是否消费扩展侧能力（工具列表以 builtin 代理为主） |
| 市场 MCP | `customMarketMcpServers`（SSE 等外挂） | 不经过该市场面板 |

页面 WebMCP **不会**走「MCP 市场」条目；市场是额外的云端/SSE Server。页面工具始终出现在「浏览器内置工具」builtin 通道。

---

## 10. 关键时序：打开网页到第一次工具调用

```mermaid
sequenceDiagram
  participant Tab as 新标签页
  participant CS as Content
  participant MAIN as MAIN modelContext
  participant SP as Sidepanel
  participant BG as Background
  participant Agent as 远程 WebAgent

  Tab->>CS: document_idle + 可见
  CS->>MAIN: runtime + registerPageAgentTool + 可选域名工具
  CS-->>SP: page-tools-injected
  CS-->>BG: page-tools-injected（runtime 广播）
  SP->>MAIN: sync getTools → 注册代理
  BG->>MAIN: sync getTools → 注册代理（若已 setupLocalTools）
  SP-->>SP: Remoter refreshPluginTools
  BG-->>Agent: notifications/tools/list_changed

  Note over SP,Agent: 用户或远程发起 tools/call
  SP->>MAIN: executeScript executeTool
  MAIN-->>SP: 结果
```

`tabs-manager` 打开/切换 Tab 后会 `waitForPageToolsReady`（ping content + 等 `page-tools-updated`），避免 Agent 在工具列表未同步时继续操作。

---

## 11. 相关文件速查

| 主题 | 文件 |
| :--- | :--- |
| 注入与域名工具 | `entrypoints/content.ts`、`mcp-servers/`、`plugins/vite-plugin-mcp-servers.ts` |
| 页面代理 | `entrypoints/sidepanel/mcpServer.ts` |
| Remoter 挂载 builtin | `entrypoints/sidepanel/composable/useBrowserExtensions.ts` |
| WebAgent | `entrypoints/sidepanel/composable/useWebAgentServer.ts`、`entrypoints/background.ts` |
| builtin 拦截 | `@opentiny/next-sdk` → `utils/builtinProxy.ts` |
| Skills 合并 | `utils/skills-unified.ts`、`skills/index.ts` |
| Skills 编辑 | `entrypoints/options/SkillsTab.vue`、`options/utils/skills-storage.ts` |
| 用户文档 | `docs/ai-extension/architecture.md`、`next-wxt.md`、`skills.md` |

---

## 12. 设计要点（便于排障）

1. **执行永远在 MAIN**：排查工具失败时先看页面是否有 `document.modelContext`、content 是否注入成功、CSP/WAR 是否拦截脚本。
2. **代理有两份上下文**：Sidepanel 与 Background 各自 `setupLocalTools`；本地聊 Remoter、远程聊 BG 连接。
3. **刷新竞态**：`refreshPageTools` 用序号丢弃过期同步，避免快速切 Tab 时旧工具列表覆盖新页。
4. **runtime 消息不回发给发送页**：同页刷新必须订阅 `onPageToolsUpdated`，不能只靠 `page-tools-updated`。
5. **Skills 不可写包内文件**：用户编辑只进 storage；清缓存会丢覆盖，可用 zip 备份恢复。
