# OpenTiny NEXT-SDK (WebMCP) 开源之夏 2026 赛题规划与竞品对比分析

> [!NOTE]
> 本文档基于 `@opentiny/next-sdk` 与 `@opentiny/webmcp-cli` 仓库当前真实源码实现进行剖析，结合业界主流 Browser Agent / Web Automation 开源产品横向对比，提炼核心架构短板，并按照**开源之夏（OSPP 2026）**官方标准格式输出三道赛题。

---

## 一、 业界优秀同类型开源产品对比与本项目不足剖析

### 1.1 业界标杆开源产品对标矩阵

| 对比维度 | Playwright MCP (`@playwright/mcp`) | Browser-Use | Stagehand (Browserbase) | `@mcp-b/webmcp-polyfill` | **OpenTiny WebMCP (本项目现状)** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **元素引用与索引稳定性** | 基于 Chromium 内部 AXNode / backendDOMNodeId 映射稳定的 `ref`（如 `e12`），局部 DOM 变动不影响全局其他节点 ID | 基于 `backend_node_id` 结合元素哈希签名（Element Hash Signature）追踪跨轮次节点变化 | 基于混合 DOM 快照 + 语义 XPath/CSS 锚点缓存，支持跨渲染周期复用动作节点 | 仅提供 `navigator.modelContext` 标准 API 注册表，不含 A11y 树快照能力 | **每次 `buildA11yTree` 从 `0` 自增分配 `#N`**（`refCounter.value++`），顶部插入 1 个节点导致全树所有 `#N` 偏移 |
| **页面状态 Diff 算法** | 基于无障碍树结构快照对比与增量区域摘要 | 基于 DOM Tree 节点级对比，仅高亮新增与变更交互元素（`is_new` 标记） | 按视口/容器分块提取，避免全量树对比带来的上下文污染 | 无 | **纯文本行级 `diffLines(prev.yaml, yaml)`**。因 `#N` 顺延，1 个元素变化会导致后续数百行全部变成 `- #k` / `+ #(k+1)`，Diff 完全退化为全量两倍体积 |
| **CLI / 操作连贯性与顺畅度** | 持久守护进程长连接 + 内置 Actionability 自动等待（Visible/Stable/Enabled/Network） | 支持多动作批处理（Multi-Action per Step：单轮次连续填表+点击），遇到页面重绘自动中断后续批动作 | 原子化的 `act()` / `extract()` / `observe()` 原语，自动处理跨页导航与动画平滑过渡 | 无 CLI | **单次命令重连 CDP（每次 `run` 均 `connectBrowser` + `disconnect`）**；仅支持单步 `action`；导航销毁上下文靠硬编码 `setTimeout(800)`；操作靠固定 `waitForDomSettled(600, 150)` |
| **生产环境动态工具与路由同步** | 基于 CDP Target/Frame 生命周期事件强同步 | 侧重通用 DOM 操作，无应用内业务 Tool 概念 | 侧重外部自动化，无应用内组件级生命周期绑定 | 提供 `toolchange` 事件与 `AbortSignal` 注销，但无路由屏障与框架生命周期深度集成 | `waitForRouteTools` 需**手动维护静态 `routeToolsMap` 字典**；无法感知异步懒加载组件何时全部挂载完毕；`AgentModelProvider` 不会随 `toolchange` 自动热更新工具集且缺少旧页陈旧工具自动回收机制 |
| **业务知识 (WebSkill) 与工具协同** | 仅暴露底层浏览器动作工具 | 通过 System Prompt 注入自定义 Action，无结构化分级技能与工具联动 | 通过 Schema 约束提取，无内置 SOP 技能编排 | 无 | `skills/index.ts`（L1/L2/L3 Markdown 读取）与 `document.modelContext` 动态工具**完全割裂**：技能不会随路由动态激活，也未与具体业务工具建立绑定校验与前置就绪检查 |

---

### 1.2 本项目三大核心模块的具体源码级不足

#### 1. `page-agent-tool`（无障碍树感知与 Diff 模块）
* **递增编号雪崩引发 Diff 爆炸（核心痛点）**：在 [`vnode.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/next-sdk/page-tools/a11y/vnode.ts#L198-L201) 中，每次调用 `buildA11yTree` 都初始化 `refCounter = { value: 0 }` 并按 DFS 遍历顺序分配 `#0, #1, #2...`；而在 [`page-state-cache.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/next-sdk/page-tools/page-state-cache.ts#L51) 中直接使用 `diffLines(this.prev.yaml, yaml)` 对带 `#N` 的 YAML 文本做逐行对比。**后果**：当页面顶部出现一条错误提示、展开一个下拉菜单或某个容器缩进变化 2 个空格时，后面所有未变化交互元素的 `#N` 全部 `+1` 或缩进改变，`diffLines` 会判定整棵树 90% 以上的行被删除并重建，输出的 `diffText` 甚至比 `full` 模式下的 YAML 还要大一倍。
* **缺乏结构化 AST 级 Diff 与增量语义归并**：当前 Diff 仅输出裸的 `+ line` 和 `- line`，丢失了变更发生所在的父级 Landmark / 容器上下文；同时对于高频微小状态变化（如输入框 `fill` 后的 value 更新、倒计时文本、大表格分页刷新），缺乏语义级的“属性更新（Modified）”表达与局部子树裁剪能力。

#### 2. `webmcp-cli`（页面操作连贯性、顺畅度与执行引擎）
* **每次 CLI 命令重复建连/断连，冷启动开销高**：在 [`commands/run.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/webmcp-cli/src/commands/run.ts#L12-L95) 中，每次执行 `webmcp-cli run` 都会经历 `connectBrowser()`（探测端口 `/json/version`、建立 Puppeteer WebSocket 连接）→ `getTargetPage()` → `injectIntoPage()` → `evaluate()` → `browser.disconnect()`。Agent 连续执行 10 步操作就要经历 10 次完整的 CDP 握手与断开，操作卡顿感明显。
* **缺乏多步动作批处理（Action Pipelining / Batching）**：当前 `page-agent-tool` 每次只能执行单一动作（如填一个输入框就需要一次完整的 LLM 往返 + CLI 进程启停 + 全树重建）。在登录或复杂表单场景（需连续填写 5 个字段并点击提交），无法像 `Browser-Use` 一样单次下发动作序列，并在检测到 DOM 发生非预期结构弹窗/报错时自动短路（Short-circuit）中断。
* **跨页跳转与异步渲染等待机制脆弱**：在 [`commands/run.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/webmcp-cli/src/commands/run.ts#L69-L72) 与 [`cdp-adapter.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/webmcp-cli/src/adapters/cdp-adapter.ts#L130) 中，遇到页面导航导致 `Execution context was destroyed` 时，直接硬编码 `setTimeout(800)`，随后未自动在新页面预注入 WebMCP 并返回新页面首屏状态，迫使 Agent 再多花一轮调用 `state` 和 `browserState`；此外 [`dom.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/next-sdk/page-tools/utils/dom.ts#L37) 的 `waitForDomSettled(600, 150)` 仅监听基础 DOM 属性，未感知飞行中的网络请求（In-flight Fetch/XHR）、CSS 过渡动画以及跨页面遮罩/光标（`SimulatorMask`）的平滑连续过渡。

#### 3. `next-sdk` 生产环境落地（动态工具生命周期、路由就绪与 WebSkill 协同）
* **路由切换时的工具就绪判定过于原始**：在 [`wait-for-route-tools.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/next-sdk/page-tools/wait-for-route-tools.ts#L43-L53) 中，`waitForRouteTools(path, routeToolsMap)` 强依赖开发者手工硬编码静态的 `Record<string, string[]>` 映射表，且只支持精确路径匹配。在真实企业级 SPA（Vue Router / React Router 动态参数路由 `/orders/:id`、异步懒加载 Chunk、权限条件渲染组件、微前端子应用）中，开发者根本无法静态枚举每个 URL 最终会挂载多少个工具，也没有**路由级工具注册事务/屏障（Transaction / Barrier）**机制来告知 Agent “新页面的异步组件及工具已全部加载完毕”。
* **动态工具生命周期泄漏与 Agent 同步断层**：组件卸载若漏传 `AbortSignal` 会导致旧路由的僵尸工具残留在全局 `document.modelContext` 中被大模型误调；同时 [`AgentModelProvider.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/next-sdk/agent/AgentModelProvider.ts#L87-L94) 在初始化后不会监听 `document.modelContext` 的 `toolchange` 事件，多步 ReAct 循环中一旦某个工具触发了路由跳转，后续步骤拿到的仍是旧路由的 `allTools` 快照。
* **WebSkill 与 WebMCP 工具缺乏运行时联动闭环**：[`skills/index.ts`](file:///Users/zhengzhichao/Desktop/opentiny/next-sdk/packages/next-sdk/skills/index.ts#L197) 仅实现了静态 Markdown 的 `get_skill_content` 检索，WebSkill 没有与页面的路由作用域或动态 WebMCP 工具建立声明式绑定（例如：声明某 Skill 依赖哪些 WebMCP 工具、进入特定业务路由时自动向 Agent 渐进式披露当前可用 Skill 与就绪工具、在 Skill 指引下执行工具调用时自动触发路由工具就绪等待）。

---

## 二、 开源之夏 2026 三道赛题详情

---

### 赛题一：`page-agent-tool` 稳定元素标识与无障碍树 AST 级语义 Diff 引擎

**项目名称：** OpenTiny WebMCP 页面感知引擎升级：基于稳定引用的无障碍树 AST 级语义 Diff 算法

**项目导师：** 待填写（OpenTiny 核心维护者）

**项目描述：**
`@opentiny/next-sdk` 内置的 `page-agent-tool` 通过提取页面的语义化 ARIA 无障碍树（YAML 格式）并在交互后返回增量 Diff，帮助 AI Agent 以低 Token 消耗感知网页变化。然而，当前实现（`page-tools/a11y/` 与 `page-state-cache.ts`）在每次构建无障碍树时均采用从 `0` 开始的深度优先顺序自增编号（`#0, #1, #2...`），并使用基于纯文本行的 `diffLines` 算法计算差异。这种设计存在严重的“编号雪崩”缺陷：当页面顶部仅插入一个错误提示或展开一个小型菜单时，后续所有未发生变化的可交互元素索引 `#N` 全部发生偏移，导致整棵树几乎所有行都被判定为“删除并新增”，输出的 Diff 体积甚至超过全量树的两倍，不仅浪费大量 LLM Token，还导致旧索引大面积失效。

本项目参考 Playwright MCP、Browser-Use 等业界前沿方案，旨在为 `page-agent-tool` 设计一套**跨渲染周期的稳定元素引用机制（Stable Element Reference）**与**基于 VNode AST 的结构化语义 Diff 引擎**，彻底解决页面局部微调引发全局 Diff 爆炸的问题，在复杂动态网页上实现 70% 以上的增量 Token 压缩率。

**支持架构：** RISC-V64

**项目综合难度：** 进阶

**开发周期：** 3个月

**技术领域标签：** AI Agent、前端工程化、Web 无障碍（A11y）、树 Diff 算法、WebMCP

**编程语言标签：** TypeScript、JavaScript

**项目产出要求：**
1. **稳定元素标识分配器（Stable Ref Allocator）**：在 `packages/next-sdk/page-tools/a11y/` 中实现跨轮次稳定的元素索引分配机制（基于 WeakMap DOM 实例缓存 + 结构路径/属性指纹回退），确保页面局部 DOM 增删不会导致未变更元素的 `#N` 编号发生雪崩偏移，并支持对重新渲染替换的同语义节点进行平滑引用继承。
2. **基于 VNode AST 的结构化语义 Diff 引擎**：重构 `PageStateCache`，废弃直接对含动态编号的 YAML 字符串做 `diffLines` 的方案，实现基于无障碍树 `VNode` 的树级最小编辑距离/分层匹配算法，精确区分节点的**新增（Added）、移除（Removed）、状态/属性变更（Modified，如 `value`/`checked`/`expanded` 变化）与移动（Moved）**。
3. **高信噪比增量序列化格式**：设计面向 LLM 友好的紧凑型 Diff 输出协议（保留变更节点所属的最小祖先 Landmark / 容器上下文路径，折叠未变更兄弟子树，支持列表/表格批量变更折叠摘要），并兼容现有的 `responseMode: 'diff' | 'full' | 'both'` 接口契约。
4. **完备的 Spec 文档、单元测试与基准评测集**：遵循仓库 `AGENTS.md` 规范，在 `packages/next-sdk/specs/` 下沉淀完整的需求、架构设计与任务拆解 Spec；在 `packages/next-sdk/test/page-tools/` 编写覆盖局部插入、表单校验报错、弹窗展开、虚拟列表滚动等典型场景的测试与 Benchmark 脚本，证明局部变更场景下 Diff Token 消耗相比现有实现降低 70% 以上，且在 RISC-V64 Linux 环境下通过全部测试。

**项目技术要求：**
1. 精通 TypeScript 与浏览器 DOM / Shadow DOM API，深入理解 W3C ARIA 无障碍树规范与 AccName 计算机制。
2. 扎实的数据结构与算法功底，熟悉虚拟 DOM Diff、树编辑距离（Tree Edit Distance）或 LCS（最长公共子序列）算法及其时间复杂度优化（确保千级 DOM 节点页面单次构建 + Diff 耗时控制在 30ms 以内）。
3. 了解 LLM Agent 浏览器自动化（如 Playwright MCP、Browser-Use）的工作原理与上下文 Token 优化策略。
4. 具备在 RISC-V64 架构（或 QEMU / VisionFive2 / Milk-V 等 RISC-V 开发环境）下使用 Node.js / Vitest 进行跨架构构建与验证的能力。

**项目成果仓库(PR提交地址）：** https://github.com/opentiny/next-sdk

---

### 赛题二：`webmcp-cli` 高连贯性动作流水线与零断层浏览器操控引擎

**项目名称：** OpenTiny WebMCP CLI 操控体验升级：长连接守护、多步动作流水线与跨页丝滑交互引擎

**项目导师：** 待填写（OpenTiny 核心维护者）

**项目描述：**
`@opentiny/webmcp-cli` 是面向第三方 AI Agent（如 Claude Code、Cursor、Antigravity）的浏览器自动化命令行与 MCP Server 工具，支持 CDP 直连与 WXT 扩展桥接双模式。在实际多步网页操作中，当前实现在**操作连贯性与视觉/执行顺畅度**上存在明显瓶颈：
1. **连接与注入开销大**：CDP 模式下每次执行 `webmcp-cli run` 都会重新探测端口、建立并断开 Puppeteer 连接；
2. **单步交互碎片化**：不支持多动作连续批处理（如填写 4 个表单项并点击提交需经历 5 次独立进程调用与 5 次全量无障碍树重建）；
3. **跨页导航与异步等待生硬**：工具触发页面跳转导致上下文销毁时，仅依赖硬编码 `setTimeout(800)` 且未自动衔接新页面的脚本注入与状态采集；`waitForDomSettled` 仅监听简单 DOM 变动，未联动飞行中的网络请求（Fetch/XHR）与 CSS 动画，导致 Agent 经常在骨架屏或动画中途过早抓取残缺状态；同时 `SimulatorMask` 仿真光标在连续动作之间缺乏平滑轨迹衔接。

本项目旨在对标 Browser-Use 与 Stagehand，为 `webmcp-cli` 与 `page-tools` 打造一套**低延迟会话复用、智能动作流水线（Action Pipeline）、自适应页面稳态等待与平滑视觉反馈**的高顺畅度操控引擎。

**支持架构：** RISC-V64

**项目综合难度：** 进阶

**开发周期：** 3个月

**技术领域标签：** CLI 工具、Browser Automation、Chrome DevTools Protocol (CDP)、MCP Server、AI Agent

**编程语言标签：** TypeScript、Node.js

**项目产出要求：**
1. **多步动作流水线（Action Batching & Short-circuiting）**：扩展 `page-agent-tool` 与 `webmcp-cli run`，支持单次调用下发连续动作序列（如 `fill -> fill -> select -> click`）。在流水线执行期间，若某一步触发了页面弹窗（Dialog）、表单校验错误（ValidationError）、URL 跳转或目标元素结构突变，引擎须自动短路（Short-circuit）中断剩余未执行动作，并立即返回精准的中断现场状态与已完成步骤报告。
2. **跨页导航无缝接力与智能稳态等待（Smart Actionability & Settled Wait）**：升级 `waitForDomSettled` 与 CDP/WXT 调用链路，综合感知 DOM Mutation、关键网络请求空闲（In-flight XHR/Fetch 计数）、元素可见性与动画过渡结束；当操作触发跨页跳转（Context Destroyed / History Push）时，自动完成新页面生命周期等待、`webmcp-polyfill` 及领域工具即时重注入，并在同一次命令响应中直接带回新页面的首屏感知结果，消除“跳转后再手动查一次 state”的断层。
3. **CLI 本地会话加速与平滑视觉仿真轨迹**：优化 `webmcp-cli` 连续命令执行的连接复用机制，将连续单步 CLI 调用通信开销降低 60% 以上；优化 `SimulatorMask` 在连续动作流水线中的光标移动插值轨迹与高亮边框过渡，避免遮罩与光标在连续操作间频繁闪烁。
4. **跨平台/跨架构测试与文档更新**：补充 Vitest 单元测试与端到端浏览器自动化测试（涵盖多步表单连填、异步加载列表、跨页跳转接力场景），更新 `webmcp-cli-cdp` 与 `webmcp-cli-wxt` Skill 指引文档，确保在 RISC-V64 架构下完整编译通过并稳定运行。

**项目技术要求：**
1. 熟练掌握 Node.js、TypeScript、Puppeteer Core 及 Chrome DevTools Protocol (CDP) 底层会话与 Target 生命周期管理。
2. 深入理解现代前端框架（Vue / React / Angular）的异步渲染机制、浏览器事件循环、MutationObserver、PerformanceObserver 及网络拦截原理。
3. 熟悉 Model Context Protocol (MCP) 标准协议及 Chrome Extension (Manifest V3 / WXT) WebSocket 通信机制。
4. 具备在 RISC-V64 Linux 环境下构建 Node.js CLI 工具与运行无头 Chromium / 集成测试的实践能力。

**项目成果仓库(PR提交地址）：** https://github.com/opentiny/next-sdk

---

### 赛题三：`next-sdk` 生产级 WebMCP 动态工具生命周期治理与 WebSkill 协同编排框架

**项目名称：** OpenTiny WebMCP 生产环境落地架构：SPA 动态路由工具确定性同步与 WebSkill 协同编排框架

**项目导师：** 待填写（OpenTiny 核心维护者）

**项目描述：**
当企业级单页应用（SPA）在生产环境接入 `@opentiny/next-sdk` 的内置 WebMCP（`document.modelContext`）时，面临三大落地难题：
1. **动态工具与组件生命周期脱节**：生产环境的工具往往随业务组件、权限状态、异步弹窗动态注册与卸载，若缺乏声明式生命周期绑定，极易产生旧页面的“僵尸工具”残留或同名工具冲突；
2. **路由切换时的工具就绪判定不可靠**：现有的 `waitForRouteTools` 强依赖人工维护静态的 `routeToolsMap` 字符串列表，无法应对动态参数路由（如 `/order/:id`）、懒加载异步分包（Async Chunk）以及微前端子应用场景——当 Agent 触发路由跳转后，无法准确知晓新页面的异步组件及其 WebMCP 工具何时真正注册完毕；
3. **WebSkill 业务知识与动态工具割裂**：现有的 `skills/` 模块仅提供静态 Markdown 文档读取（`get_skill_content`），未与当前激活路由及页面实时注册的 WebMCP 工具建立协同关系，导致大模型或加载了过多无关业务 Skill，或在未加载业务 SOP 规范及前置工具未就绪时盲目调用工具。

本项目旨在为 `@opentiny/next-sdk` 构建一套面向生产环境的**动态工具生命周期管理、路由级工具就绪屏障（Route Tool Readiness Barrier）以及 WebSkill 与 WebMCP 工具的动态协同编排机制**，并提供完整的多路由企业级实战样板。

**支持架构：** RISC-V64

**项目综合难度：** 进阶

**开发周期：** 3个月

**技术领域标签：** WebMCP、AI Agent 架构、前端框架生命周期（Vue3/React）、WebSkill 编排、生产级 SDK

**编程语言标签：** TypeScript、Vue3 / JavaScript

**项目产出要求：**
1. **生产级动态工具注册与作用域治理机制**：在 `@opentiny/next-sdk` 中设计支持路由作用域（Route Scope）与组件生命周期自动绑定的工具注册与管理 API（提供框架无关的核心事务控制器及 Vue3 Composition API 如 `useWebMcpTool` / `useRouteToolBarrier` 封装），确保路由离开或组件卸载时自动清理过期工具，杜绝“僵尸工具”污染。
2. **路由切换工具就绪屏障（Deterministic Route Readiness Barrier）**：重构并演进 `waitForRouteTools`，摆脱纯手工硬编码静态工具名清单的限制。支持动态路由模式匹配（Pattern Matching）、异步组件挂起计数（Pending Tool Registration Counter / Promise Barrier）以及路由切换静默期稳定检测（Settled Detection），让 Agent 在执行路由跳转后能确定性地等待新页面所有异步业务工具挂载完毕后再发起下一步推理。
3. **`AgentModelProvider` 响应式工具流与 WebSkill 联动编排**：
   - 打通 `document.modelContext` 的 `toolchange` 事件与 `AgentModelProvider`，支持在多步对话/ReAct 循环跨路由跳转后，无需重启会话即可动态热刷新当前可用工具集；
   - 升级 `skills/` 模块，建立 **WebSkill 与路由/WebMCP 工具的关联契约**（在 Skill 元数据或注册配置中声明适用路由规则与关联的 `requiredTools`），实现按当前路由上下文向 Agent 渐进式披露推荐 Skill、并在 Skill 执行阶段自动校验与等待关联 WebMCP 工具就绪。
4. **生产级落地样板、Spec 与文档**：在 `packages/next-sdk/specs/` 下完成完整架构 Spec；在 `packages/next-sdk/test/` 下编写覆盖异步路由切换、懒加载工具注册、旧工具自动卸载及 WebSkill 联动的完备测试；在仓库示例工程（如 `playground` 或 `doc-ai`）中落地一个包含多路由异步加载、权限动态工具与业务 WebSkill（如订单->价保跨页流转）的生产级参考示例，并补齐 VitePress 用户落地指南（`docs/webmcp-sdk/`）。所有构建与测试须在 RISC-V64 环境下验证通过。

**项目技术要求：**
1. 精通 TypeScript 与现代前端工程架构（Vue 3 响应式原理、Vue Router / History API、异步组件与微前端生命周期）。
2. 深入理解 `@opentiny/next-sdk` 的 `initializeBuiltinWebMCP`、`document.modelContext` 规范及 Vercel AI SDK（`streamText` / `dynamicTool`）多轮工具调用机制。
3. 具备良好的 SDK API 设计能力，能够兼顾框架无关的核心层（Core）与框架集成层（Vue/React Adapter）的解耦以及向后兼容性。
4. 熟悉 RISC-V64 架构下的前端工具链（Node.js、pnpm、Vite、Vitest）运行与调试。

**项目成果仓库(PR提交地址）：** https://github.com/opentiny/next-sdk
