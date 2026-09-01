# AI 规范驱动开发（SDD）现状分析与改造方案

> 基于 `web-agent-enterprise` 仓库的实际工程结构，对标业界成熟 SDD / ATDD / BDD 框架进行分析，提出可落地的改造路线。

---

## 一、当前 SDD Flow 现状梳理

### 1.1 已有的核心机制

| 机制 | 实现 | 说明 |
| --- | --- | --- |
| AI 指令规范层 | `AGENTS.md` / `CLAUDE.md` 分层体系 | 根文件 + 包级文件，覆盖跨包通用规则与包内专属规则 |
| Skill 系统 | `skills/pr-description`、`skills/pr-review` | 按需触发的流程性知识，当前只有 2 个项目 skill |
| CI 门禁 | `dev-pr-gate.yml`（按包变更矩阵并行） | build + test 按包触发，缺口见下文 |
| PR 规范校验 | `conventions-check.yml` | 仅校验 PR 标题格式，未覆盖描述结构 |
| 基线比对机制 | `docs/agents/verification-baselines.md` | 手动比对，无自动化采集 |
| 已知失败管理 | 文档记录 + 退出码判断 | 多个包在干净基线下即存在 type-check/lint 失败 |

### 1.2 当前 CI 门禁覆盖缺口

| 包 | build | test | type-check | lint | e2e |
| --- | --- | --- | --- | --- | --- |
| agent-server | ✅ | ❌（本地 MySQL 依赖） | ❌ | ❌（基线有报错） | ❌ |
| robot-client | ✅ | ✅ | ❌（基线报错） | 只读 ESLint ✅ | ❌ |
| robot-wxt | 通过 e2e 间接触发 | ✅ | ❌（基线报错） | ✅ | ✅ |
| web-portal | ✅ | ❌（配置阶段即失败） | ❌（基线报错） | ❌（基线报错） | ❌ |
| robot-extension | ❌ | 已知失败 ⚠️ | ❌ | ❌ | ❌ |

---

## 二、对比业界成熟 SDD/ATDD/BDD 框架的不足

### 2.1 需求 → 代码 → 测试的可追溯链路缺失

**业界做法（Cucumber / SpecFlow / BDD）：**
- 需求以 `Feature` + `Scenario` 描述，直接链接到测试用例，测试用例再链接到代码实现
- 每条需求有唯一 ID，代码变更可追溯到需求来源

**当前问题：**
- `docs/introduction.md` 中的需求描述（功能需求/非功能需求）与任何测试用例之间没有显式关联
- Agent 编写代码时无法感知「这个函数对应哪条业务需求」
- Bug 修复后无法自动判断「哪条需求验证被恢复」

**影响：** 需求变更时无法快速定位受影响的测试范围，回归测试靠人工经验。

---

### 2.2 Skill 库严重不足，AI 工作流覆盖面窄

**业界做法（Claude Code / Cursor Rules 成熟项目）：**
- 每个核心开发场景都有对应 skill：new-feature、bug-fix、refactor、add-test、write-docs、deploy-check 等
- skill 之间有调用关系，复杂流程可组合

**当前问题：**
- 仅有 `pr-description` 和 `pr-review` 两个 skill
- 没有 `new-feature`（从需求到代码到测试的完整 SDD 流程）
- 没有 `bug-fix`（复现 → 修复 → 回归测试三段式流程）
- 没有 `add-regression-test`（bug 修复后自动补测试的规范）
- 没有 `add-package`（新增包时的完整 checklist）
- Agent 每次处理新场景都在从零推导，缺乏结构化引导

**影响：** AI 辅助效率依赖模型能力，缺乏仓库级别的流程约束，容易跑偏。

---

### 2.3 Bug 修复没有「回归测试闭环」机制

**业界做法（TDD / 测试门禁）：**
- bug-fix PR 必须包含一个能复现该 bug 的测试用例，且该用例在修复前失败、修复后通过
- CI 强制要求测试覆盖率不下降（Istanbul / Vitest coverage）

**当前问题：**
- `AGENTS.md` 和任何指令文件中均未要求 bug fix 必须附带回归测试
- 没有覆盖率门禁：`agent-server` 测试缺口明显（`UserService.test.ts` 编译失败）、`web-portal` 单元测试根本跑不起来
- `tiny-robot-client` 和 `tiny-robot-wxt` 虽然有测试，但覆盖率从未被量化和强制

**影响：** 同一 bug 反复出现的概率高，修复质量无法被客观验证。

---

### 2.4 type-check 失败被接受为「基线状态」

**业界做法：**
- TypeScript 严格模式 + CI 中 `tsc --noEmit` 必须 exit 0
- 已知类型问题在 Issue 中跟踪，不允许新增同类型错误

**当前问题：**
- `robot-client`、`robot-wxt`、`web-portal` 在干净基线下 type-check 均报错
- 这些错误被文档化为「已知问题」并接受为常态
- Agent 在 base 比对时无法区分「我引入的」和「原有的」类型错误，需要人工判断

**影响：** 类型错误持续积累，技术债难以还清；新引入的类型问题很难被检测到。

---

### 2.5 验证闭环依赖人工操作，没有自动化的需求验收

**业界做法（Contract Testing / OpenAPI 驱动）：**
- API 先写 OpenAPI spec，后端实现和前端调用都从 spec 生成，CI 验证 spec 一致性
- 跨包接口变更有 contract test 保护（Pact 等）

**当前问题：**
- `agent-server` 的 Prisma schema 是权威数据源，但 API 层没有 OpenAPI spec 驱动
- `robot-client` 和 `agent-server` 之间的接口靠手写类型维护，无 contract test
- `web-portal` 与 `agent-server` 之间同理
- 接口变更只能靠 build 失败来发现，无法在 PR 阶段提前拦截

**影响：** 接口不一致问题在集成阶段才暴露，修复成本高。

---

### 2.6 Living Documentation 缺失

**业界做法（Serenity / Allure）：**
- 测试执行结果自动生成可读的需求文档
- 哪些需求已验证、哪些待验证，一目了然

**当前问题：**
- 测试报告只有 CI 日志，没有聚合的可视化报告
- `docs/` 下的文档需要人工维护，容易与实现脱节
- 没有「哪些功能有测试覆盖」的全局视图

---

### 2.7 没有性能回归防护

**业界做法：**
- 关键路径有 benchmark（如 MCP 工具调用延迟、页面渲染时间）
- CI 中对比 base 的性能数据，超出阈值则阻断合并

**当前问题：**
- `docs/introduction.md` 明确要求「受控端到遥控端指令转发延迟 P95 < 100ms」
- 但没有任何自动化的性能测试验证这个指标
- 完全依赖上线后的监控数据发现问题

---

## 三、改造方案

### 3.1 优先级矩阵

| 改造项 | 投入 | 收益 | 优先级 |
| --- | --- | --- | --- |
| 补充 `bug-fix` skill（回归测试强制） | 低 | 高 | P0 |
| 修复 `web-portal` 单元测试可运行性 | 中 | 高 | P0 |
| 补充 `new-feature` SDD skill | 低 | 高 | P0 |
| 开启 Vitest 覆盖率门禁（robot-client / robot-wxt） | 低 | 高 | P1 |
| 修复 `agent-server` UserService 测试 | 中 | 中 | P1 |
| 解决 type-check 基线失败（逐包清零） | 高 | 高 | P1 |
| 新增 OpenAPI spec + contract test | 高 | 高 | P2 |
| 需求 ID 与测试用例关联 | 中 | 中 | P2 |
| CI 性能基准测试 | 高 | 中 | P3 |
| Living Documentation（Allure） | 中 | 低 | P3 |

---

### 3.2 P0：补充 `bug-fix` Skill（回归测试强制流程）

新建 `skills/bug-fix/SKILL.md`，强制以下三段式：

```
1. 复现：先写一个能稳定复现 bug 的测试用例（此时测试应该失败）
2. 定位：阅读失败堆栈，找到根因
3. 修复：最小化改动，不引入无关变更
4. 验证：运行该测试，确认从失败变为通过
5. 回归：运行该包的完整测试套件，确认无新增失败
6. PR 描述：在 Verification 段写明「新增测试: tests/xxx.test.ts:L42 - 描述」
```

同时在根 `AGENTS.md` §Verification 追加：

> bug-fix PR 必须附带能复现该问题的测试用例，测试文件和用例名写入 PR 的 Verification 段。

---

### 3.3 P0：补充 `new-feature` SDD Skill

新建 `skills/new-feature/SKILL.md`，约束以下完整 SDD 流程：

```
1. 理解需求：从 docs/ 或 Issue 找到需求描述，明确 AC（验收标准）
2. 写测试先行：根据 AC 写 unit/integration 测试（此时测试失败）
3. 实现代码：让测试通过
4. 联调验证：robot-wxt 改动需跑 test:e2e
5. 文档同步：检查 docs/ 是否需要更新
6. PR 描述：Why 段引用需求来源，Verification 段列出新增测试
```

---

### 3.4 P1：开启覆盖率门禁

`robot-client` 和 `robot-wxt` 已有可运行的测试，立即可加：

```ts
// vitest.config.ts（robot-client）
coverage: {
  provider: 'v8',
  reporter: ['text', 'lcov'],
  thresholds: {
    lines: 60,      // 从现有基线开始，每个 sprint 提升 5%
    branches: 50,
    functions: 60,
  }
}
```

`dev-pr-gate.yml` 对应 gate 改为：

```yaml
pnpm -F tiny-robot-client test --coverage
```

---

### 3.5 P1：type-check 基线失败——分步清零策略

按依赖顺序逐包，每包作为独立 PR：

**Step 1 - web-portal：** 在 `tsconfig.app.json` 追加 `"types": ["node"]`（解决 `TS2503 NodeJS namespace`），修复 `vitest.config.ts` 的 `TS2345`（同时解决 `test:unit` 跑不起来的问题）。

**Step 2 - robot-wxt：** 在 tsconfig 中正确配置 `paths`，对齐 `wxt.config.ts` 的 alias。

**Step 3 - robot-client：** 最后处理，因为改动会联动 robot-extension 和 robot-wxt。

各包清零后，在 `dev-pr-gate.yml` 对应 gate 中追加 type-check，升格为真正门禁。

---

### 3.6 P2：接口层 OpenAPI Spec 驱动（短期可行方案）

不需要大重构，在 `agent-server` 引入 `@asteasolutions/zod-to-openapi` 或 `tsoa`：

1. 从现有 controller 自动生成 OpenAPI spec
2. CI 中生成 spec 并与上次 commit 做 diff，防止实现与 spec 不一致
3. 生成的 spec 作为 GitHub Actions artifact 发布，供 web-portal / robot-client 消费

中期跨包 contract test 用 `msw` + `openapi-msw`：

```ts
import { setupServer } from 'msw/node'
import { createOpenApiHttp } from 'openapi-msw'
// 从 agent-server 生成的 spec 自动 mock，确保 web-portal 调用侧与 spec 一致
```

---

### 3.7 完整改造后的开发验证闭环

**新需求开发路径：**

```
需求录入（Issue / docs）
  → new-feature skill 引导写 AC
  → 先写测试（红）→ 实现代码（绿）
  → 本地：build + test + lint
  → PR 提交 → CI：build + test + type-check + coverage 门禁
  → pr-review skill 检查（含测试覆盖验证）
  → 合并 develop
```

**Bug 修复路径：**

```
Bug 上报
  → bug-fix skill 引导
  → 先写复现测试（红）→ 修复代码（绿）
  → PR：Verification 段必填回归测试路径
  → CI：测试参与覆盖率计算，覆盖率不下降
  → pr-review：检查 Verification 段回归测试是否存在
  → 合并 → 该 bug 被测试永久保护，不再复现
```

---

## 四、执行计划

### 第一周（零依赖，立刻能做）

- [ ] 新建 `skills/bug-fix/SKILL.md`
- [ ] 新建 `skills/new-feature/SKILL.md`
- [ ] 在 `skills/pr-review/references/dimension-tests.md` 追加：bug-fix PR 缺少回归测试视为 P1 问题
- [ ] 在根 `AGENTS.md` §Verification 追加 bug-fix 必须附带回归测试的规范

### 第二周（修复技术债）

- [ ] 修复 `web-portal` vitest.config.ts，让 `test:unit` 可以运行
- [ ] 修复 `agent-server` UserService.test.ts 三类编译错误（`TS2345` ×2，`TS2339` ×1）
- [ ] 为 `robot-client` 和 `robot-wxt` 开启覆盖率报告（先采集基线，不设阈值）

### 第三~四周（门禁升级）

- [ ] 覆盖率阈值写入 CI（从采集到的基线数值开始）
- [ ] `web-portal` gate 追加 `test:unit`
- [ ] `agent-server` gate 追加 `test`（用 `SKIP_TEST_DB_SETUP=1` 跑非 DB 用例）
- [ ] 逐包清零 type-check 失败，加入 type-check gate

### 持续改进

- [ ] `agent-server` 引入 OpenAPI spec 自动生成
- [ ] 关键路径（MCP 工具调用延迟）补充 benchmark 用例
- [ ] skill 库扩展：`add-package`、`refactor`、`write-api-contract`

---

## 五、框架对比速查

| 框架/实践 | 核心理念 | 本仓库对应状态 |
| --- | --- | --- |
| BDD（Cucumber） | 需求即测试，Gherkin 描述业务场景 | 无 Feature 文件，需求与测试割裂 |
| TDD | 先写失败测试再写实现 | 部分包有测试但非强制 |
| ATDD（验收测试驱动） | AC 驱动测试用例，测试通过 = 需求完成 | 无 AC 与测试的显式关联 |
| Contract Testing（Pact） | 跨服务接口靠 consumer-driven contract | 接口靠手写类型，无 contract test |
| Living Documentation | 测试执行 = 文档生成 | 无聚合测试报告 |
| Specification by Example | 用具体例子描述规格，可执行 | AGENTS.md skill 是雏形，但未连接到测试 |
| Shift-Left Testing | 测试越早越好，代码审查即测试审查 | pr-review skill 有测试维度检查，但未强制 |
