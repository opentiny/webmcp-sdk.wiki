# OfficeAce：下一代多智能体协同研发与办公平台

## 一、架构与核心技术底座

OfficeAce 在打包构建后，并不是一个简单的单体 Web 应用，而是采用了**跨进程的复合桌面/服务架构**。通过各技术栈的优势互补，实现了极高的性能、安全的进程隔离与业务扩展性。

### 1. 核心技术栈与进程职责划分 (Tech Stack & Responsibilities)

为了避免混淆，我们需要明确界定**前后端通信**与**内部进程通信**的职责边界：

*   **客户端宿主 (Electron)**
    *   **主要职责**：作为整个 App 的载体和运行容器，提供跨平台桌面端的原生能力。
    *   **具体处理**：负责系统托盘管理、本地文件系统的高权限静默访问、原生窗口管理，是前端界面与本地系统资源之间的桥梁。
*   **前端展现层 (React)**
    *   **主要职责**：运行在 Electron 的渲染进程中，负责处理一切与用户的视觉与操作交互。
    *   **具体处理**：构建现代化的复合 UI（如对话流与 PPT Studio 并排展示），运行多格式文件（Docx/Excel）的原生预览解析引擎，以及处理诸如“PPT 区域框选唤起 AI 气泡”的高级富客户端交互。
*   **前后端实时通信网关 (Node.js + Socket.io)**
    *   **主要职责**：负责“前端 UI”与“后端引擎”之间的全双工实时通信及数据调度。
    *   **具体处理**：Node.js 作为核心 API 网关，依托内置的 `Socket.io` 服务，与 React 前端建立毫秒级双向长连接。大模型打字机效果的流式输出、工具执行的进度反馈，全部由 Socket.io 负责推送到前端；同时 Node 进程还负责处理本地 SQLite 的轻量化读写。
*   **内部状态与缓存共享层 (Redis)**
    *   **主要职责**：作为“Node.js 网关进程”与“Python 智能体进程”之间的内部状态中心与高速缓存。
    *   **具体处理**：**请注意，Redis 不负责与前端的实时通信**。它的作用是解决后端内部跨进程的数据壁垒，维护高并发的任务队列状态，存储多轮对话的 Session 记忆。Node 接收到任务后丢进 Redis 队列，Python 进程再去 Redis 认领任务执行。
*   **智能体执行环境 (Python)**
    *   **主要职责**：大模型大脑与复杂算法逻辑的实际执行载体（Sidecar 进程）。
    *   **具体处理**：执行数据抓取分析、运行重度算法脚本、直接调用大语言模型（LLM）API 进行复杂推理。将 AI 执行层放到独立的 Python 进程中，既契合 AI 生态圈，又保证了重度算力消耗绝对不会卡顿 Node 主流程和前端界面。

### 2. 运行时架构图 (Runtime Architecture Diagram)

```mermaid
graph TD
    subgraph Frontend["展现与交互进程 (Frontend)"]
        Electron["Electron 宿主容器"]
        UI["React 前端应用<br/>负责: UI渲染、PPT预览、选区交互"]
        SocketClient["Socket.io 客户端"]
        
        Electron --- UI
        UI --> SocketClient
    end

    subgraph Backend["实时网关进程 (Backend - Node.js)"]
        NodeGateway["Node.js 核心引擎<br/>负责: API分发、数据路由、SQLite读写"]
        SocketServer["WebSocket 服务端 (Socket.io)<br/>负责: 前后端双向实时通信"]
        
        SocketClient <-->|打字机流式推送 / 事件回传| SocketServer
        SocketServer --> NodeGateway
    end

    subgraph Cache["内部状态与缓存 (Cache & Queue)"]
        Redis[("Redis 内存数据库<br/>负责: 内部任务队列、Session缓存")]
        
        NodeGateway <-->|写入任务 / 读取结果| Redis
    end

    subgraph AIExecution["智能体与 AI 进程组 (AI Execution - Python)"]
        PythonProcess["Python 智能体进程群<br/>负责: Agent调度、模型推理、重度计算"]
        AgentPlanner["主控 Planner Agent"]
        SkillExecutor["技能与脚本沙箱"]
        
        Redis <-->|认领任务 / 状态上报| PythonProcess
        PythonProcess --> AgentPlanner
        AgentPlanner --> SkillExecutor
    end
    
    subgraph LLM_sub["大模型基座 (LLM)"]
        LLM["云端 / 本地大语言模型"]
        PythonProcess <--> LLM
    end
```

### 3. 运行时的多智能体协同流转
*   **指令下发**：用户在 React 前端输入指令，由 **Socket.io** 实时发送到 Node.js 网关，Node 随即将任务打包写入 **Redis** 的任务队列。
*   **任务处理**：独立的 Python 智能体进程在后台监听 Redis，认领任务后进行拆解与模型推理。
*   **状态同步**：Python 进程执行中产生的中间思考状态、最终结果等写回 Redis，Node.js 监听到变化后，再通过 **Socket.io** 实时推送到 React 前端渲染。全程做到**职责清晰、进程解耦、UI 不卡顿**。

---

## 二、平台核心功能全景解析

我们打破了传统对话框的局限，将大模型能力真正下沉到了复杂业务流、文档处理和团队资产管理中。以下**九大核心功能**构成了 OfficeAce 平行互补、缺一不可的完整产品矩阵：

### 1. 零代码自定义智能体 (Custom Agents)
平台支持每一个团队或个人打造“专属数字员工”。通过直观的交互界面，用户可以零代码定义 Agent 的角色设定、系统指令（System Prompt）、严苛的约束条件，并为其挂载特定的技能箱和私有知识库，完美适配财务、研发、设计等垂直领域的不同业务需求。

### 2. 多模型灵活接入与智能调度 (Model Configuration)
拒绝被单一模型绑架。平台底层架构打通了多方大模型基座。对于简单的日常问答或文字润色，系统可配置调用小参数模型以提升响应速度和降低成本；而在面对复杂的代码生成或长文本逻辑推理时，则可一键无缝切换至满血版的云端顶尖模型。

### 3. 可扩展的技能生态系统 (Skills)
赋予大模型“手和脚”。基于标准化的扩展协议，开发者可以为 OfficeAce 接入外部世界的能力（如执行终端 Shell 命令、查询企业内部数据库、操作 Web 浏览器环境）。技能支持热插拔与权限阻断，使 Agent 具备了在真实生产环境中执行落地任务的能力。

### 4. 自动化后台定时任务 (Scheduled Tasks)
突破 AI 只能被动响应的传统模式。借助 Redis 与后端调度机制，用户可配置基于 Cron 表达式或一次性延时的自动化任务（例如：夜间自动拉取代码并跑测、早晨八点定时生成数据汇总日报）。这些任务在后台无声运行，并在完成后通过 Socket 机制主动推送结果通知，真正实现 24 小时全天候运转。

### 5. 灵感广场与资产沉淀 (Inspiration Square)
团队 AI 资产的核心管理中枢。用户可以一键将自己打磨好的自定义 Agent、经典高效的提示词（Prompt）或成熟的自动化工作流（Workflow）发布到灵感广场。新成员可直接搜索并克隆复用，极大地降低了 AI 工具的学习成本，帮助企业快速构建内部的最佳实践库。

### 6. 多端与全渠道无缝触达 (Channels)
让 AI 存在于你工作的地方，而不是强迫你打开特定网页。OfficeAce 的核心能力通过“渠道架构”无缝映射到了多种工作场景：无论是 VSCode/WebStorm 等代码编辑器的扩展插件、浏览器侧边栏，还是钉钉、飞书等企业协同通讯软件，均能实现数据流转与跨端体验的高度一致性。

### 7. 多格式文件原生预览引擎 (File Preview)
告别繁琐的下载与跳转。系统内置强大的文档解析组件（深度集成 `docx-preview`、`exceljs` 等库），用户可在聊天侧边栏或独立画板中，高保真地即时预览 `.docx` 文档、`.xlsx` 数据表格、`.html` 页面乃至代码源文件，实现“边看边问、边审边改”的沉浸式工作体验。

### 8. 专属演示空间与 AI 精准编辑 (PPT Studio & AI Editing)
为幻灯片创作打造的专属右侧预览工作台与交互底座。
*   **实时渲染与预览**：支持大纲树状图与多页缩略图导航。当大模型在逐步生成幻灯片时，Studio 会实时追踪并动态渲染每一页的布局与内容，做到真正的所见即所得。
*   **气泡式选区交互**：用户可以在 PPT 预览区直接鼠标框选任意图文元素，唤起局部的 AI 对话气泡（Region Selection Bubble）。结合后端的 `pptx-craft` 专属技能，大模型能直接下发渲染指令，实现诸如“将这里的配图换成科技风”、“精简这段文案”的微调，彻底解决传统生成式 AI 只能“推倒重来”的痛点。

### 9. 智能 PPT 模版与排版系统 (PPT Templates)
系统内置且高度可扩展的专业模版配置系统（如 `office-claw-template.json` 和 `soul-templates.json`）。AI 在理解用户意图（如“年终总结”或“产品发布大纲”）后，会自动匹配最优的配色方案和排版模版，确保最终输出的幻灯片不仅内容扎实，视觉上也达到专业的设计级别。

---

## 三、整体功能总结与愿景

OfficeAce 的核心价值在于实现了从**“仅提供建议的对话助手 (Chatbot / Copilot)”**向**“主动承担并执行工作的数字同事 (Agentic Co-worker)”**的跨越。

通过独创的 `Electron + React + Node.js + Python + Redis` 混合进程架构，OfficeAce 既拥有媲美原生应用的交互流畅度，又具备跑在后台的重载 AI 算力底座。它不仅能出色地完成日常对话和代码辅助，更将触角深度伸向了复杂格式的文档预览、PPT 的自动化生成排版与局部调优，以及后台的无人工干预自动化调度。

再配合高度灵活的模型配置策略、多端打通的渠道体系与沉淀团队智慧的灵感广场，OfficeAce 为现代企业团队提供了一个功能全面、高扩展性、体验极致流畅的下一代 AI 核心工作平台。
