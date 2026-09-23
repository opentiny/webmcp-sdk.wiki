# TinyRobot WXT v1.0.2 Release Note

本版本发布基于 WXT + Vue 3 的 Chrome MV3 扩展。扩展以 Sidepanel 为运行宿主，采用「微内核 + 插件运行时」架构，页面 DOM 操作统一隔离在目标页面的 MAIN world 中执行。

## Highlights

- 插件运行时：业务能力按 background / content / sidepanel / MAIN world Fragment 拆分，支持独立启用、配置与生命周期回收。
- 浏览器工作区：提供多标签页工作区、目标 Tab 上下文和浏览器工具。
- 页面 Agent：通过 WebMCP 页面工具执行多步骤网页理解与操作。
- 用户入口：提供悬浮助手、右键菜单、内容助手和 Markdown 导出等页面级入口。

## Plugin Capabilities

| Plugin | Type | Capability |
| --- | --- | --- |
| `workspace` | Core | 维护多标签页工作区与目标 Tab 上下文，提供 `browser_open_tab`、`browser_switch_tab`、`browser_close_tab`、`browser_list_tabs` 等浏览器工具，并将页面工具绑定到目标 Tab。 |
| `skills` | Core | 加载与刷新侧边栏内置及用户 Skills，并向插件运行时暴露 Skills 服务。 |
| `webmcp-proxy` | Core | 发现目标 Tab MAIN world 中的 WebMCP 页面工具，并将其代理到 Sidepanel 供 Agent 调用；负责工具刷新、调用转发、结果归一化与目标 Tab 锁定。 |
| `sub-agent` | Core | 提供 `web_page_operator` 页面操作工具，支持多步骤网页任务、任务进度展示、中止与目标 Tab 选择。 |
| `user-mcp-scripts` | Core | 按用户配置的 URL 匹配规则，将自定义 MCP 脚本注入目标页面 MAIN world 执行；脚本可在 WebMCP 脚本管理页逐条启停，并支持内置域名工具。 |
| `float-ui` | Core | 在普通网页上提供可拖动悬浮助手，支持左右贴边、hover 插件快捷菜单、右键隐藏选项，以及任务进行中的任务胶囊与停止入口。 |
| `context-menu-summarize` | Business, default on | 选中文本或点击页面空白处后，通过右键菜单唤起侧边栏并执行 AI 总结，支持自定义总结 Prompt。 |
| `dom-inspect` | Business, default off | 点选网页 DOM 元素并提取结构化元信息，支持复制到剪贴板、域名白名单和自定义快捷键，默认快捷键为 Alt+Shift+C。 |
| `content-assistant` | Business, default off | 提供文章优化、文章总结与 AI 对话入口，唤起侧边栏 Agent 扫描页面内容；帮写结果可确认后替换回页面，支持站点级配置与默认提示词。 |
| `md-export` | Business, default on | 将当前网页或选区内容导出为 Markdown 文件，支持右键菜单与悬浮菜单入口，并支持按站点配置正文选择器。 |
| `ws-bridge` | Business, dev only | 通过本地 WebSocket 服务将扩展能力暴露给 Claude Desktop、Cursor 等第三方 Agent，并提供宿主机 Bash 工具；仅建议在受信任的本地开发环境开启。 |

## Notes

- 业务插件可在 Options 的功能管理页开关；内核插件常驻运行。
- `user-mcp-scripts` 不提供整体关闭，脚本范围与启停在 WebMCP 脚本管理页逐条维护；没有匹配脚本时不向页面注入源码。
- `ws-bridge` 仅在开发构建中注册，生产包默认不展示。
- 扩展面向 Chrome MV3；`chrome://` 等受限页面不支持页面级能力。