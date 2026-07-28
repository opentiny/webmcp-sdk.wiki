# DOM 元素到源码定位：跨 Vue / React / Angular 技术调研

> 调研日期：2026-07-28  
> 目标：页面检视时只获取 `file:line:column` 并写入元素卡片，不打开 IDE，不引入第二套点选 UI。

## 1. 结论摘要

当前没有一个现成库能同时满足：

1. Vue、React、Angular（含新旧 Angular CLI）全部覆盖；
2. Vite、Webpack、Angular application/esbuild 全部可接入；
3. 只做源码元数据注入，不加载自己的热键、浮层、服务端和 IDE 跳转；
4. 使用统一、稳定的 DOM 属性协议。

推荐采用“统一消费协议 + 框架适配器”的分层方案，而不是把某个第三方 Inspector 当成全栈依赖：

```mermaid
flowchart LR
  subgraph Build["开发态编译 / 模板读取层"]
    Vue["Vue + Vite<br/>clickToSourceVue()"]
    React["React + Vite<br/>clickToSourceReact()"]
    AngularNew["Angular application<br/>HTML 读取注入器"]
    AngularOld["旧 Angular + webpack<br/>readResource / builder 注入"]
  end

  Vue --> Attr["DOM 源码位置属性<br/>file:line:column"]
  React --> Attr
  AngularNew --> Attr
  AngularOld --> Attr

  Attr --> SDK["@opentiny/next-sdk<br/>resolveElementSource()"]
  SDK --> Card["Inspect Assist 元素卡片<br/>SOURCE"]

  Runtime["第三方热键 / 浮层 / IDE 跳转"]:::disabled
  Runtime -. "不接入" .-> SDK

  classDef disabled fill:#eee,stroke:#999,color:#666,stroke-dasharray: 5 5;
```

短期建议：

- Vue / React Vite：使用 `click-to-source` 的构建插件，但不导入 `click-to-source/init`。
- Angular 21 application：保留当前 HTML 读取注入器。
- 旧 Angular CLI + webpack：使用能介入 Angular `readResource` 的 builder/补丁；不能仅因为底层是 webpack 就直接使用普通 webpack Inspector。
- next-sdk：保持软耦合消费，不依赖第三方运行时。
- 移除 Vue 的 `vite-plugin-vue-devtools`，因为本需求不需要 DevTools 和 IDE 跳转。

长期建议：

- 定义 OpenTiny 自有的规范属性，例如
  `data-opentiny-source="src/views/Order.vue:12:5"`。
- 将 Vue / React / Angular 注入逻辑封装成薄适配器；next-sdk 优先读取自有协议，同时兼容第三方属性。
- 第三方库只负责或参考“编译期定位”，不让其运行时 UI、HTTP 服务和编辑器能力进入产品链路。

## 2. 问题本质

DOM 本身不携带源码位置。实现 DOM → Source 必须在源码仍保留文件名、行号和列号的阶段建立映射。

```mermaid
sequenceDiagram
  participant Source as Vue/JSX/Angular HTML
  participant Transform as 编译器或模板读取适配器
  participant DOM as 浏览器 DOM
  participant Inspect as Inspect Assist

  Source->>Transform: 源文件 + AST/模板位置信息
  Transform->>DOM: 注入 file:line:column 属性
  Inspect->>DOM: 点选元素并读取属性
  Inspect-->>Inspect: 解析为 ElementSource
  Inspect-->>Inspect: 输出 SOURCE 到剪贴板卡片
```

因此“支持某个打包器”不等于“支持该打包器之上的所有框架”：

- React JSX/TSX 通常直接进入 Babel、SWC 或 esbuild 转换，插件容易获得元素位置。
- Vue SFC 需要理解 `<template>` 编译。
- Angular 外部 `.html` 由 Angular Compiler 通过资源读取接口处理，并不等同于普通 esbuild/webpack 模块。

## 3. 方案详细对比

### 3.1 产品能力对比

| 方案 | 主要定位 | Vue | React | Angular 模板 | 纯注入、无运行时 | 属性协议 | 结论 |
|---|---|---:|---:|---:|---:|---|---|
| `click-to-source` | 跨框架构建注入 + 可选运行时 | 支持 Vite | 支持 Vite/webpack | 有 Angular builder；新 application 实测不兼容 | **可以**：不导入 `init` | `data-click-to-source` | 最贴合“只要 SOURCE”，但项目较新 |
| `code-inspector-plugin` | 成熟的点选跳 IDE 工具 | 支持 | 支持 | 未明确支持 Angular 模板 | 没有明确的 transform-only 公共入口 | `data-insp-path/row/col` | Vue/React 生态成熟，但不是本需求的最佳形态 |
| LocatorJS | 浏览器点组件跳 IDE | 支持 | 强项 | 不支持 | 不适合 | 自有 React/Vue 定位机制 | 产品目标与本需求不同 |
| `vite-plugin-vue-devtools` | Vue DevTools + Inspector | 支持 Vue | 不支持 | 不支持 | 不适合 | `data-v-inspector` / vnode 元数据 | 仅 Vue，能力过重，应移除 |
| `vite-plugin-vue-inspector` | Vue 点选跳 IDE | 支持 Vue | 不支持 | 不支持 | 通常带 Inspector 运行时 | `data-v-inspector` | 可兼容读取，不作为统一方案 |
| `vite-plugin-dev-inspector` | Vite 通用 Inspector | 声称支持 | 声称支持 | 声称支持 Vite 场景 | 不适合 | 插件自有协议 | 活跃度和 Angular 适配可信度不足 |
| dom-xray 系列 | DOM 元数据/调试适配 | 支持情况依包而定 | 支持情况依包而定 | 有 Angular 方向实现 | 需要按包验证 | 常见为 `data-source` | 可参考，不宜作为统一基座 |
| 自研模板/AST 适配器 | 只注入约定属性 | 可实现 | 可实现 | 可覆盖新旧 Angular | **完全可控** | 自有协议 | 长期最稳，但维护成本最高 |

### 3.2 框架与构建链适配矩阵

图例：`✅` 直接适合；`△` 需要限制或额外适配；`❌` 不适合。

| 场景 | click-to-source | code-inspector | LocatorJS | 当前自研注入 |
|---|---:|---:|---:|---:|
| Vue 3 + Vite | ✅ 构建插件，不加载 `init` | △ 插件成熟但运行时偏重 | △ 支持但偏 IDE 跳转 | △ 需自研 Vue AST |
| React + Vite | ✅ 构建插件，不加载 `init` | △ 插件成熟但运行时偏重 | ✅ React 是其强项，但功能不匹配 | △ 需自研 JSX AST |
| React + webpack | ✅ Babel/webpack 路径 | ✅ | △ | △ |
| Angular 21 application/esbuild + 外部 HTML | ❌ 当前 builder 实测未注入 | ❌ 普通 esbuild 插件接不到模板资源读取 | ❌ | ✅ 当前 fs 读取注入 |
| 旧 Angular CLI + webpack + 外部 HTML | △ 需 Angular builder/readResource 路径 | ❌ 普通 webpack 转换不处理 Angular HTML | ❌ | ✅ 可改为 readResource/loader 注入 |
| Angular inline template | △ 官方仍标为不完整 | ❌ | ❌ | ❌ 当前未覆盖，需 TypeScript AST |
| 任意已构建第三方网页 | ❌ 无源码编译上下文 | ❌ | ❌ | ❌ 只能输出 DOM/PATH，不应伪造 SOURCE |

## 4. 为什么 code-inspector 的 esbuild 支持不能直接用于 Angular

`code-inspector-plugin({ bundler: 'esbuild' })` 适用于开发者直接控制
`esbuild.build({ plugins: [...] })` 的工程。插件可拦截 JSX/TSX/JS/TS 等模块并注入定位信息。

Angular 21 的 `@angular-devkit/build-angular:application` 不同：

```mermaid
flowchart TD
  A["angular.json<br/>application builder"] --> B["Angular Compiler"]
  B --> C["读取 templateUrl HTML"]
  C --> D["Angular 模板编译"]
  D --> E["内部 esbuild/Vite 打包"]

  P["普通 esbuild plugin"] -. "通常只能看到后续模块<br/>看不到原始 Angular HTML" .-> E
  H["HTML readResource / fs 注入"] --> C
```

关键差异：

1. esbuild 由 Angular CLI 内部管理，项目没有普通 `esbuild.config.js` 插件入口。
2. `templateUrl` 资源由 Angular Compiler 读取，不是普通 esbuild `.html` 模块。
3. code-inspector 默认转换 Vue/JSX/TSX/JS/TS，并不理解 Angular 模板语法。
4. 简单把 `match` 改成 `.html` 也不安全；转换器必须保留 `*ngFor`、`[ngClass]`、`(click)` 等大小写和语法。

同理，旧 Angular CLI 使用 webpack 也不意味着普通 webpack Inspector 自动支持 Angular：

- webpack 只是底层构建器；
- Angular HTML 仍由 `@ngtools/webpack` / Angular Compiler 处理；
- 插件必须接入 `readResource`、专用 loader 或 builder，才能对外部模板注入。

## 5. 当前仓库状态

### 5.1 已实现

- `enableInspectAssist()` 提供独立的点选、复制和 SOURCE 输出能力。
- `resolveElementSource()` 当前识别：
  - `data-v-inspector`
  - `data-click-to-source`
  - `data-source`
  - Vue vnode `__v_inspector`
  - Vue `__vueParentComponent.type.__file` 回退
- Angular 21 示例在开发态读取外部 HTML 时注入
  `data-click-to-source="file:line:column"`。
- Angular 注入器按源码偏移 splice，不使用 `parse5.serialize`，避免把
  `*ngFor` 小写化并触发 `NG0303 ngforOf`。
- SOURCE 属性不会重复出现在元素卡片的普通 ATTRIBUTES 区域。

### 5.2 尚未完成

- Vue 仍使用 `vite-plugin-vue-devtools`，能力超出“只获取 SOURCE”的需求。
- React 示例尚未接入统一源码注入。
- next-sdk 尚未识别 code-inspector 的 `data-insp-*` 属性。
- 当前 Angular 方案通过 Node `fs` monkey patch 接入，能工作但属于工程适配，不是 Angular 官方扩展点。
- Angular inline template 尚未覆盖。
- 当前第三方属性名属于兼容协议，尚未定义 OpenTiny 自有稳定协议。

## 6. 推荐技术方案

### 6.1 总体架构

将能力明确拆成三层：

1. **Source Instrumentation**
   - 仅开发态运行；
   - 在源码编译/模板读取阶段注入位置；
   - 不注册热键、不渲染 UI、不启动打开 IDE 的 HTTP 服务。
2. **Source Metadata Contract**
   - 统一值格式为 `relative/file:line:column`；
   - 路径统一使用 `/`；
   - 优先相对 workspace/package root；
   - 禁止生产构建默认携带本地绝对路径。
3. **Inspect Assist Runtime**
   - 由 next-sdk 唯一负责 hover、点选、复制和卡片格式；
   - 软读取自有协议及第三方兼容协议；
   - 无 SOURCE 时正常退化为 ELEMENT/PATH。

### 6.2 短期落地方案

#### Vue + Vite

使用 `clickToSourceVue()` 做编译期注入：

```ts
import vue from '@vitejs/plugin-vue'
import { clickToSourceVue } from 'click-to-source/vite'

export default defineConfig({
  plugins: [
    clickToSourceVue(),
    vue(),
  ],
})
```

注意：

- 不导入 `click-to-source/init`；
- 删除 `vite-plugin-vue-devtools`；
- 继续由 `enableInspectAssist()` 提供唯一交互 UI。

#### React + Vite

使用 `clickToSourceReact()`：

```ts
import react from '@vitejs/plugin-react'
import { clickToSourceReact } from 'click-to-source/vite'

export default defineConfig({
  plugins: [
    react(),
    clickToSourceReact(),
  ],
})
```

同样不导入 `click-to-source/init`。

#### Angular 21 application

继续使用当前 `register-source-inject.mjs`：

- 在 Angular Compiler 读取 `src/**/*.html` 时注入；
- 只在 `dev:ng` 启动命令中注册；
- 保持原文 splice，禁止整体序列化 Angular 模板。

#### 旧 Angular CLI + webpack

优先级：

1. 使用经过目标 Angular CLI 版本验证的 Angular builder/readResource 注入；
2. 或实现专用 Angular template loader；
3. 不直接使用 code-inspector 的普通 webpack 配置宣称已支持。

### 6.3 长期演进方案

建议形成独立工具包，例如：

```text
@opentiny/source-locator-contract
@opentiny/source-locator-vite
@opentiny/source-locator-angular
```

推荐自有 DOM 协议：

```html
<button data-opentiny-source="src/views/Order.vue:42:7">
  提交
</button>
```

next-sdk 解析优先级：

1. `data-opentiny-source`
2. `data-click-to-source`
3. `data-v-inspector`
4. `data-insp-path` + `data-insp-row` + `data-insp-col`
5. `data-source`
6. 框架运行时回退（如 Vue `__file`）

这能避免将 next-sdk 的长期协议绑定到某个第三方包名。

## 7. code-inspector-plugin 应如何定位

`code-inspector-plugin` 的优势是真实使用量较高、Vue/React 和多打包器覆盖成熟，适合完整的“点选并打开 IDE”开发工具。

但对本需求有三个问题：

1. 没有明确、稳定的 transform-only 公共 API；
2. 插件通常还会注入客户端、快捷键、浮层和本地服务能力；
3. `data-insp-path/row/col` 与当前 SOURCE 协议不同，需增加解析兼容。

因此建议：

- 不把整个 code-inspector-plugin 作为默认依赖；
- 可以参考其 AST 转换、文件匹配和多打包器实现；
- 若后续确认其配置能完全关闭客户端行为，且属性协议稳定，可作为 Vue/React 的可选适配器；
- 不用于宣称支持 Angular 模板。

## 8. 风险与约束

### 8.1 开发态与安全

- 源码路径可能泄露本机目录或仓库结构，只允许开发态默认启用。
- 优先写相对路径，不写用户主目录绝对路径。
- 生产、UAT 如需携带 SOURCE，应另行设计显式开关、脱敏和 source map 策略。

### 8.2 行号准确性

- 插件顺序会影响 Vue/JSX 行号，应在框架转换前获取原始源码位置。
- 模板宏、条件编译、代码生成可能让 DOM 与源码并非一一对应。
- 动态列表中的多个 DOM 节点指向同一个模板位置是正常现象。

### 8.3 Angular 模板

- `parse5` 可用于获取标签偏移，但不能用它重新 serialize Angular 模板。
- `ng-container`、`ng-template`、`ng-content` 不直接产生 DOM，应跳过注入。
- inline template 需要 TypeScript AST 定位，不能由外部 HTML 注入器覆盖。

### 8.4 第三方依赖

- `click-to-source` 与本需求契合，但发布时间短、使用量低，应锁版本并保留回归测试。
- 第三方属性协议可能变化，next-sdk 应保持宽容解析和独立测试。
- 避免同时加载多个 Inspector 运行时，否则会发生快捷键、事件捕获和覆盖层冲突。

## 9. 最终决策

```mermaid
flowchart TD
  Start["需要 DOM → SOURCE"] --> NeedUI{"是否需要第三方<br/>跳 IDE/UI？"}
  NeedUI -- "需要" --> Full["可选 code-inspector / LocatorJS"]
  NeedUI -- "不需要" --> Framework{"框架与构建链"}

  Framework -- "Vue/React + Vite" --> CTS["click-to-source 构建插件<br/>不加载 init"]
  Framework -- "Angular application" --> FS["HTML 读取注入器"]
  Framework -- "旧 Angular + webpack" --> NG["Angular builder / readResource 注入"]

  CTS --> Contract["统一 SOURCE 协议"]
  FS --> Contract
  NG --> Contract
  Contract --> Assist["next-sdk Inspect Assist"]
```

最终推荐不是“统一使用某一个 Inspector 库”，而是：

> **统一 SOURCE 协议和 Inspect Assist 消费层；按框架选择最靠近源码的开发态注入适配器。**

当前实施优先级：

1. Vue 移除 `vite-plugin-vue-devtools`，改用无运行时的源码注入。
2. React 示例接入相同属性协议。
3. Angular 保留已验证的模板读取注入。
4. next-sdk 增加自有规范属性，并兼容 `data-insp-*`。
5. 为 Vue、React、Angular 分别添加构建结果回归测试。

## 10. 参考资料

- [click-to-source（npm）](https://www.npmjs.com/package/click-to-source)
- [click-to-source（GitHub）](https://github.com/mattkawczynski/click-to-source)
- [code-inspector-plugin（npm）](https://www.npmjs.com/package/code-inspector-plugin)
- [code-inspector-plugin（GitHub）](https://github.com/zh-lx/code-inspector)
- [LocatorJS](https://github.com/infi-pc/locatorjs)
- [vite-plugin-dev-inspector](https://github.com/hellof2e/vite-plugin-dev-inspector)
