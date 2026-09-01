# web-agent-enterprise SDD 整改计划

> 基于 webmcp-sdk wiki 规范 + 本仓库实际工程结构定制，聚焦 robot-client / robot-wxt 两个主包。

---

## 一、整改范围与原则

### 范围

- **主整改包**：`robot-client`、`robot-wxt`（共享 srcDir，联动改动）
- **不整改**：`agent-server`、`web-portal`、`robot-extension`（不再维护，不花时间）

### 核心原则

1. **只记录稳定的需求与设计**：specs 记录 What（输入/输出契约）+ Why（设计决策）+ 验证标准，不记录实现细节和 task 列表
2. **轻量先行**：从最高 ROI 的事情开始，不搞大重构
3. **验证优先**：每条需求都要有对应的可执行验证手段

---

## 二、specs 目录结构设计

参考 webmcp-sdk 的 `REQ-YYYYMMDD-slug/` 模式，本仓库采用**更精简的两文件结构**（去掉 tasks.md）：

```
packages/
  robot-client/
    specs/
      README.md                      # 索引 + 写法说明
      REQ-20260901-auth-flow/
        requirements.md              # 需求：背景、输入/输出契约、验收标准、验证方式
        design.md                    # 设计：模块交互、关键决策、已知约束
      REQ-20260901-mcp-host/
        requirements.md
        design.md
  robot-wxt/
    specs/
      README.md
      REQ-20260901-plugin-runtime/
        requirements.md
        design.md
      REQ-20260901-sidepanel-lifecycle/
        requirements.md
        design.md
```

**不写 `tasks.md`**：任务在 PR / Issue 里管理，不进 specs。

---

## 三、specs 文件模板

### `requirements.md` 模板

```markdown
# Spec：[需求标题]

## 元信息

- 状态：草稿 | 评审 | 稳定
- 主责包：`robot-client` / `robot-wxt`
- 关联 Issue/PR：

## 背景

为什么需要这个需求，解决什么问题。

## 输入 / 输出契约

### 输入

| 来源 | 类型 | 说明 |
| --- | --- | --- |
| （调用方 / 事件 / 配置） | （类型） | （含义） |

### 输出

| 目标 | 类型 | 说明 |
| --- | --- | --- |
| （返回值 / 副作用 / 事件） | （类型） | （含义） |

### 边界条件

- 列出关键的异常/边界处理要求

## 验收标准（AC）

1. 当 [条件] 时，[结果]
2. ...

## 验证方式

| 验证手段 | 文件路径 | 说明 |
| --- | --- | --- |
| 单元测试 | `tests/xxx.test.ts` | 覆盖 AC1、AC2 |
| e2e 测试 | `tests/e2e/xxx.spec.ts` | 覆盖 AC3 |
```

### `design.md` 模板

```markdown
# 设计：[需求标题]

## 模块交互

（用文字或 ASCII 图描述主要流程，不涉及函数名等实现细节）

## 关键决策

| 决策 | 备选方案 | 选择理由 |
| --- | --- | --- |

## 已知约束与风险

- 列出影响稳定性的约束

## 与其他模块的接口

- 依赖哪些稳定接口
- 对外暴露哪些接口
```

---

## 四、要补充的 specs（按模块）

### robot-client — 值得记录的稳定需求

| 需求 | 对应现有测试文件 | 优先级 |
| --- | --- | --- |
| 认证流程（OAuth 状态恢复、路由守卫） | `tests/authNavigation.test.ts` | P0 |
| MCP Host 连接与工具调用 | `tests/mcpHostConnection.test.mjs`, `mcpHostCallTool.test.ts` | P0 |
| 流式响应处理 | `tests/streamResponse.test.ts` | P0 |
| 扩展宿主契约（`RobotExtensionHost`） | `tests/runtimeUrl.test.ts` | P1 |
| Skill 指令加载与执行 | `tests/skill-instruction.test.ts` | P1 |
| Token 管理 | `tests/tokenManager.test.ts` | P1 |
| 会话迁移（导入/导出） | `conversationTransferExport/Import.test.ts` | P2 |

### robot-wxt — 值得记录的稳定需求

| 需求 | 对应现有测试文件 | 优先级 |
| --- | --- | --- |
| 插件运行时生命周期（activate/teardown） | `tests/unit/` | P0 |
| Sidepanel 启动时序（首次、Tab 切换、重建） | `tests/e2e/` | P0 |
| 插件 URL 匹配规则 | `tests/unit/` | P0 |
| WebMCP Content Script 消息路由 | `tests/unit/` | P1 |
| 跨环境消息传递契约（sendToBackground 等） | `tests/unit/` | P1 |

---

## 五、SDD 流程整改（Skill + 门禁）

### 5.1 新增 `skills/new-feature/SKILL.md`

约束新功能开发走 SDD 流程：

```
1. 在对应包 specs/ 新建 REQ-xxx/requirements.md，写清 AC
2. 先写测试（红）
3. 实现代码（绿）
4. PR 描述 Verification 段：引用 specs 路径 + 测试文件
```

### 5.2 新增 `skills/bug-fix/SKILL.md`

三段式回归测试强制：

```
1. 先写能复现 bug 的测试（红）
2. 最小化修复（绿）
3. 全包测试通过，PR 必填 Verification 段（测试文件路径 + 行号）
```

### 5.3 覆盖率门禁（robot-client / robot-wxt 已可立即执行）

```ts
// vitest.config.ts 追加 coverage 配置
coverage: {
  provider: 'v8',
  reporter: ['text', 'lcov'],
  thresholds: {
    lines: 60,      // 从现有基线起步，不要一开始设太高
    branches: 50,
    functions: 60,
  }
}
```

CI gate 追加：`pnpm -F tiny-robot-client test --coverage`

---

## 六、SDD 框架工具推荐

### 推荐：**StrictDoc**（但当前阶段先不引入）

| 维度 | 说明 |
| --- | --- |
| 本地启动 | `strictdoc server .`，浏览器打开即可看需求全览 |
| 需求追踪 | 支持需求 → 源码 → 测试三向追踪（traceability matrix） |
| 进度可视化 | 内置 coverage matrix，精确看哪些需求有测试覆盖 |
| Markdown 兼容 | 支持 `.md` + 自定义 node 类型，学习成本低 |
| Git 友好 | 纯文本存储，PR diff 清晰 |
| 安装 | `pip install strictdoc`，无需额外服务 |
| 导出 | `strictdoc export .` 生成静态 HTML，可托管 GitHub Pages |

**当前建议**：StrictDoc 的 `.sdoc` 格式有一定学习成本，本项目体量不大。**先用 Markdown specs + GitHub Issues/Projects 追踪进度**，等 specs 积累到 15+ 条、需要需求→测试追踪矩阵时再引入 StrictDoc。

### 备选工具对比

| 工具 | 适合场景 | 不足 |
| --- | --- | --- |
| **StrictDoc** | specs 多、需要追踪矩阵 | 需要 Python；`.sdoc` 格式学习成本 |
| **Allure Report** | 测试报告可视化（Living Doc） | 只是测试报告，不管理需求文档 |
| **Doorstop** | CLI 驱动、极简 | 无可视化 UI |
| **Linear / GitHub Projects** | 需求 + bug 进度管理 | SaaS，非本地 |

---

## 七、执行顺序

### P0（本周，零依赖）

- [ ] 在 `packages/robot-client/specs/` 和 `packages/robot-wxt/specs/` 建目录 + `README.md`
- [ ] 补充 `skills/bug-fix/SKILL.md`
- [ ] 补充 `skills/new-feature/SKILL.md`
- [ ] 根 `AGENTS.md` §Verification 追加：bug-fix PR 必须附带回归测试

### P1（下周）

- [ ] 为 robot-client P0 需求（认证、MCP Host、流式响应）补 specs
- [ ] 为 robot-wxt P0 需求（插件生命周期、Sidepanel 启动、URL 匹配）补 specs
- [ ] robot-client / robot-wxt vitest 追加 coverage 阈值，先采集基线不阻断
- [ ] 确认基线后开启 CI coverage 门禁

### P2（持续迭代）

- [ ] 其余 P1/P2 需求补 specs
- [ ] `skills/pr-review` 追加 specs 检查维度（非琐碎新功能 PR 需关联 specs 路径）
- [ ] specs 积累到 15+ 条后评估引入 StrictDoc

---

## 八、明确不做

- ❌ `agent-server` / `web-portal` / `robot-extension` 的 specs 补全（不维护）
- ❌ OpenAPI contract test（当前优先级不够）
- ❌ Allure Living Documentation（specs 体量不够）
- ❌ `tasks.md`（任务在 PR/Issue 管理）
- ❌ 函数名、变量名、调用时序等实现细节文档（易变，不稳定）
