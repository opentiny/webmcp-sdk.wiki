# 机器人客户端与扩展架构开发规范

这份文档总结了 `robot-client` 和 `robot-wxt` 之间最新的架构设计、模块通信协议以及插件开发规范。这份指南适用于后续的特性开发与重构，也是团队成员对齐架构认知的重要参考。

## 1. 架构总览

最新的架构采用了**分层与微内核（Microkernel）设计**，将 UI 渲染层（Client）与核心业务逻辑/扩展层（WXT）进行了解耦分离。

- **`robot-client` (UI 渲染层)**：纯 Web 前端代码，负责聊天界面、GenUI 渲染等。不直接包含对浏览器原生扩展能力或特定上下文的硬编码依赖。
- **`robot-wxt` (扩展宿主层)**：提供 Chrome 扩展特有的能力，例如 MCP 代理、页面注入、Tab 工作空间管理等。它通过挂载全局桥接对象向 `robot-client` 提供底层的原生能力支持。

### 架构示意图

```mermaid
graph TD
    subgraph Client ["robot-client (UI 渲染层)"]
        UI[App / Chat UI]
        MCPClient[MCP API Clients]
        GenUI[GenUI 渲染沙箱]
        WxtBridge["wxt-bridge (内部状态暴露层)"]
    end

    subgraph WXT ["robot-wxt (Extension Host)"]
        ExtHost[Extension Host Bridge / window.robotExtensionHost]
        
        subgraph MicroKernel ["Plugin Runtime (插件运行时)"]
            Host[PluginHost 宿主]
            Ctx[PluginContext / Service Bus 服务总线]
            
            P1[Workspace Plugin]
            P2[Skills Plugin]
            P3[Webmcp Proxy Plugin]
            P4[SubAgent Plugin]
            
            Host -->|激活与生命周期管理| P1
            Host --> P2
            Host --> P3
            Host --> P4
            
            P1 <-->|注册 & 获取服务| Ctx
            P2 <--> Ctx
            P3 <--> Ctx
            P4 <--> Ctx
        end
    end

    UI -- "getRobotExtensionHost().xxx()" --> ExtHost
    MCPClient -- "操作 ModelContext / PageModelContext" --> ExtHost
    GenUI -- "使用 CustomFunction 构造函数" --> ExtHost
    WxtBridge -- "Vite 打包时相对路径动态导入" --> MicroKernel
    
    ExtHost --> MicroKernel
```

---

## 2. 模块通信与调用规范

### 2.1 `robot-client` 与 `robot-wxt` 的通信

`robot-client` 需要依赖 `robot-wxt` 提供的能力时，采用**单向桥接调用**的规范。

- **核心规范**：`robot-client` 侧的业务代码**严禁**直接通过 `(window as any).robotExtensionHost?.xxx` 的方式调用。必须统一使用 `packages/robot-client/src/extension/host.ts` 中定义的 `getRobotExtensionHost()`。
- **能力暴露**：`robot-wxt` 负责在 Sidepanel 启动时（`injectExtensionHost()`），将能力挂载到 `window.robotExtensionHost`，并严格实现 `RobotExtensionHost` TypeScript 接口的契约。

**示例：在 Client 中调用宿主能力**

```typescript
import { getRobotExtensionHost } from '@/extension/host'

const host = getRobotExtensionHost()
if (host) {
  // 正确：通过桥接获取类型安全的方法进行调用
  await host.ensureInnerAuthToken()
  
  // 获取 GenUI 使用的隔离沙箱构造函数
  const dynamicFn = new host.CustomFunction('return 1 + 1')
} else {
  // 降级处理逻辑（非扩展环境）
}
```

### 2.2 `robot-wxt` 读取 `robot-client` 的导出变量 (wxt-bridge)

由于 `robot-wxt` 和 `robot-client` 运行在同一 JS 进程（Sidepanel/Options），但在代码组织上分为两个包，为了在 `robot-wxt` 中使用 `robot-client` 的内部响应式状态（例如 Token、用户选中的模型、Skill 列表等），采用了同构打包的桥接设计：

- **白名单导出目录**：`robot-client/src/extension/wxt-bridge/` 是专门对 `robot-wxt` 暴露变量的导出目录。
- **动态/静态引入**：`robot-wxt` （如 SubAgent 的大模型端点逻辑）通过相对路径 `await import('../../../../robot-client/src/extension/wxt-bridge/...')` 导入这些变量。
- **打包机制**：WXT (Vite) 在构建时会将这些导入一同打包到扩展侧，从而在运行时能够直接读取由 `robot-client` Vue 主应用初始化的内存对象，无需序列化和跨上下文通信。

---

## 3. 插件开发与通信规范 (`robot-wxt`)

为了解耦并提高扩展能力，`robot-wxt` 侧采用了基于 `PluginHost` 的微内核架构。诸如 Workspace 监听、Skill 编排、Sub-Agent 调度等核心模块都作为独立的**插件 (Plugin)** 接入。

### 3.1 插件结构规范

每个新功能插件需实现 `ExtensionPlugin` 接口，暴露必要的核心生命周期钩子：

- `id`: 插件唯一标识符。
- `activate(ctx: PluginContext)`: 插件激活时调用，进行服务注册、事件监听等初始化。
- `deactivate?(ctx: PluginContext)`: 插件卸载时调用，用于资源清理、事件反注册。
- `registerTools?(ctx: PluginContext)`: 用于向本地 MCP 上下文注册 MCP Tools。
- `onPageToolsUpdated?(tabId: number)`: 监听页面级工具树发生变化时的回调。

### 3.2 插件间的通信规范（服务总线 / Service Bus）

**关键规范**：插件之间**严格禁止**直接使用直接路径进行硬依赖引入（例如避免导致循环引用的静态 Import），所有跨插件通信必须通过 `PluginContext` 提供的**服务注册机制**进行。

- **提供服务 (Provider)**：插件在 `activate` 生命周期内，通过 `ctx.registerService(SERVICE_ID, serviceInstance)` 暴露对外的能力接口。
- **使用服务 (Consumer)**：当需要使用其他插件能力时，通过 `ctx.getService<ServiceType>(SERVICE_ID)` 动态获取。

**示例：定义并注册服务**

```typescript
// packages/robot-wxt/src/plugins/my-plugin/index.ts
import type { ExtensionPlugin } from '../types'

export const MY_PLUGIN_SERVICE_ID = 'my-plugin-service'

export interface MyPluginService {
  doSomething: () => void
}

export function createMyPlugin(): ExtensionPlugin {
  return {
    id: 'my-plugin',
    activate(ctx) {
      const service: MyPluginService = {
        doSomething() { ctx.log('Service called!') }
      }
      // 将当前插件能力挂载到服务总线上
      ctx.registerService(MY_PLUGIN_SERVICE_ID, service)
    }
  }
}
```

**示例：在其他插件中消费该服务**

```typescript
// packages/robot-wxt/src/plugins/other-plugin/index.ts
import type { ExtensionPlugin } from '../types'
import { MY_PLUGIN_SERVICE_ID, type MyPluginService } from '../my-plugin'

export function createOtherPlugin(): ExtensionPlugin {
  return {
    id: 'other-plugin',
    activate(ctx) {
      // 动态获取服务并调用
      const myService = ctx.getService<MyPluginService>(MY_PLUGIN_SERVICE_ID)
      if (myService) {
        myService.doSomething()
      }
    }
  }
}
```

### 3.3 MCP 工具注册规范

如果一个插件提供了 AI 能力（即作为大模型能够调用的 Tool），那么应该在 `registerTools` 生命周期内，通过 `ctx.modelContext.registerTool` 将符合 `LocalMcpTool` 规范的定义注册到当前宿主的上下文中：

```typescript
// 伪代码示例
export function createMyToolsPlugin(): ExtensionPlugin {
  return {
    id: 'my-tools',
    activate() {},
    registerTools(ctx) {
      ctx.modelContext.registerTool({
        name: 'my_awesome_tool',
        description: '执行某些特殊操作',
        inputSchema: { ... },
        execute: async (args) => {
          // ... 工具逻辑
          return { content: [...] }
        }
      })
    }
  }
}
```
