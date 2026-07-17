---
name: AI编程范式工程化
overview: 按就近原则重建跨工具 AI 知识工程；大 Skill 经 npm+prepare 安装不进 Git；包内 Spec/测试/薄 Skill；GitHub Actions 合入门禁。
todos:
  - id: principles-dir
    content: 建立 docs/ai-engineering/（仅横切：原理、仓级 steering、模板、门禁说明）
  - id: skills-install
    content: Skills 分发：大 Skill 走 npm 依赖 + prepare 同步到 .agents/skills；薄项目 Skill 跟包提交；gitignore 已忽略的安装产物
  - id: package-local
    content: next-sdk 包内落地 AGENTS.md + specs/ + skills/page-agent；prepare 链到 .agents 发现入口
  - id: agents-entry
    content: 重写根 AGENTS.md（短、横切硬规则 + 索引）；细节指向各包
  - id: quality-templates
    content: 可机读 PR/Issue/CONTRIBUTING；Gate Fields 路径跟包
  - id: pr-gate-actions
    content: PR Gate 校验包内 specs/ 与 test/；改动包无测试则失败；文档化 Branch Protection
  - id: self-check
    content: 不合规 PR 拦截自检；合规路径可合入
isProject: false
---

# 将 next-sdk 打造成标准 AI 友好知识工程体系

## 跨工具统一约束

- **唯一约束源**：根 [`AGENTS.md`](AGENTS.md)（横切硬规则 + 索引）+ 各包 [`packages/<pkg>/AGENTS.md`](packages/next-sdk/AGENTS.md)（就近细节）
- **按需能力**：Agent Skills（`SKILL.md`）；**大 Skill 不进 Git，经 npm + install 钩子落地**；薄项目 Skill 跟包
- **横切文档**：`docs/ai-engineering/`（原理、仓级 steering、模板）——**不含**包业务 Spec/API 长文
- **包内资产**：`specs/`（规格文档）与 `test/`（可执行测试）同包不同目录
- **合入强制**：GitHub Actions + Branch Protection

不做：编辑器私有规则树、CLAUDE.md 专项适配。原则：**AGENTS.md First + 就近原则**。

## Agent Skills 分发与安装（大目录不进源码）

### 现状问题

- 本仓库 `.gitignore` 已忽略整个 `.agents/`，本地可有 `tiny-vue-skill`（约 19MB）等，但 **克隆后 `pnpm install` 不会自动出现**，新人/CI Agent 环境缺 Skill。
- 业界共识（[agentskills.io](https://agentskills.io) + [skills-npm](https://github.com/antfu/skills-npm) / [npm-skills](https://www.npmjs.com/package/npm-skills) / [skill-indexer](https://github.com/hymhub/skill-indexer)）：**用 npm 做分发与锁版本**，install 时再同步到编辑器可读目录；**不要把大型 Skill 树当业务源码提交**。

### 两类 Skill（必须区分）

| 类型 | 例子 | 是否进 Git | 安装方式 |
|---|---|---|---|
| **A. 厂商/大型 Agent Skill** | TinyVue / TinyRobot 组件库编码 Skill（文档+示例体积大） | **否**（已由 `.agents` ignore；也不应改去提交） | `devDependencies` 声明 → `pnpm install` 的 `prepare` 同步到 `.agents/skills/` |
| **B. 本仓薄项目 Skill** | `packages/next-sdk/skills/page-agent`（API 索引级） | **是**（就近、体积小） | 同源码；`prepare` 只做 symlink/拷贝到 `.agents/skills/` 供发现 |
| **C. 运行时业务 Skill** | doc-ai / wxt 里给 **终端用户 Agent** 用的 `SKILL.md`（产品功能） | **是**（产品源码的一部分） | 与本问题无关；不是给编码 Agent 装的「开发 Skill」 |

本节只解决 **A+B（编码 Agent Skills）**。

### 推荐机制（本计划选定）

采用业界「**npm 分包 + install 钩子同步**」，配置入口统一、跨编辑器友好：

```text
package.json (根)
  devDependencies:
    @opentiny/tiny-vue-skill: x.y.z      # 示例：大 Skill 发成 npm 包
    @opentiny/tiny-robot-skill: x.y.z
    skills-npm 或 npm-skills             # 同步工具（二选一，实现时锁定一个）
  scripts:
    prepare: pnpm skills:sync
    skills:sync: <同步 CLI>

skills.manifest.json（或 package.json 的 agents.skills 字段）
  # 声明需要哪些 skill 包、目标名；版本靠 pnpm-lock 锁定

.agents/skills/          # gitignore，本地/CI 生成
  tiny-vue-skill/        # 从 node_modules 抽出或 symlink
  tiny-robot-skill/
  next-sdk-page-agent -> ../../packages/next-sdk/skills/page-agent
```

流程：

```mermaid
flowchart LR
  Manifest[skills.manifest / package.json]
  Lock[pnpm-lock 锁版本]
  Install[pnpm install]
  NodeModules[node_modules 内 skills/]
  Sync[prepare: skills:sync]
  AgentsDir[.agents/skills 发现目录]
  Manifest --> Lock
  Lock --> Install
  Install --> NodeModules
  Install --> Sync
  NodeModules --> Sync
  Sync --> AgentsDir
```

开发者动作：**只跑 `pnpm install`**，无需手拷 Skill 大目录。

### 实现要点

1. **大 Skill 发包**：将现有本地 `tiny-vue-skill` / `tiny-robot-skill` 发布（或引用已有）为独立 npm 包，包内约定布局 `skills/<name>/SKILL.md`（或包根即 Skill）；`files` 字段只含 Skill 必要文件。  
2. **根仓声明依赖**：版本写入 `devDependencies` + lockfile，可审计、可回滚。  
3. **同步工具**：优先采用成熟 CLI（`skills-npm` 或 `npm-skills`），避免自研复杂逻辑；输出目录固定为 **`.agents/skills/`**（跨工具常见约定）。若需同时给 Cursor 用，可在 sync 中额外链到 `.cursor/skills/`（可选，非权威源）。  
4. **薄项目 Skill**：继续放 `packages/<pkg>/skills/<name>/`；sync 脚本对其做相对 symlink，**不**复制进 npm。  
5. **gitignore**：保持 `.agents`（及工具生成的 `skills/npm-*` 等）忽略；**锁文件与 manifest 进 Git**。  
6. **CI**：`pnpm install` 后 Agent/门禁若依赖某 Skill，环境即具备；生产 `NODE_ENV=production` 时可跳过 sync（`--skip-production` 类选项）。  
7. **AGENTS.md 索引**：只写「Skill 来自哪些 npm 包 / 包内路径 + 执行 `pnpm skills:sync`」，不写大段 Skill 正文。

### 不采用的方式

- 把 19MB Skill 树提交进业务仓  
- 仅个人 `~/.cursor/skills`（无法团队共享）  
- 只靠 Cursor Marketplace（绑厂商，其它编辑器无）  
- git submodule 拉大目录（锁版本与日常 DX 弱于 npm）

### 与就近原则的关系

| 资产 | 位置 |
|---|---|
| Skill **版本声明** | 根 `package.json` / manifest（横切配置） |
| Skill **包内容** | npm 包或 `packages/<pkg>/skills/`（跟所有者） |
| Skill **本地展开** | `.agents/skills/`（安装产物，不进 Git） |

## 就近原则审计（本次重审结论）

就近 = **谁拥有变更，谁旁边放知识与验收物**；全局目录只放真正横切的内容。

| 资产 | 原计划倾向 | 就近结论 | 落地 |
|---|---|---|---|
| 合入硬规则、质量门禁、命令索引 | 根 AGENTS | **全局合理** | 根 AGENTS.md 短文 |
| Monorepo 包地图、产品定位 | docs steering | **全局合理** | `docs/ai-engineering/steering/{product,structure,tech}.md` |
| next-sdk 架构/API/page-agent 约定 | 易被塞进仓级 architecture 或根 AGENTS | **应跟包** | `packages/next-sdk/AGENTS.md` + 包内薄 Skill |
| Feature Spec 三件套 | 曾想进 docs 或 test/ | **跟包；且不进 test/** | `packages/<pkg>/specs/REQ-*/` |
| 单元测试 / Bug 中文复现 | 已有 `test/` | **跟包，保持** | `packages/<pkg>/test/**/*.test.ts` |
| 大型编码 Skill（Vue/Robot） | 曾放 `.agents/skills` 源码 | **npm 依赖 + prepare 同步**；不进 Git | 见上一节 |
| 薄 page-agent Skill | 仅根 `.agents` | **源文件跟包**；prepare symlink 到 `.agents` | `packages/next-sdk/skills/page-agent/` |
| Spec/Bug **模板** | docs | **全局合理** | `docs/ai-engineering/templates/` |
| VitePress 用户文档 | `docs/webmcp-sdk/` | **发布文档，保持** | 包 AGENTS/Skill 只链过去 |
| PR Gate / CI | `.github/` | **全局合理**；按改动包校验 | `.github/workflows/` |
| Refactor 无测试拦截 | 写死 next-sdk | **按改动包泛化** | 任意改动包要求同包 `test/` 变更或 Skip reason |

**刻意瘦身的全局层**：仓级 `steering/architecture.md` **不写** page-agent/API 细则；包细节一律包内。

```mermaid
flowchart TB
  subgraph global [全局横切]
    RootAgents[根 AGENTS.md]
    DocsAI[docs/ai-engineering 原理与模板]
    GH[.github Gate与CI]
  end
  subgraph pkg [packages/某包 就近]
    PkgAgents[AGENTS.md]
    Specs[specs/]
    Tests[test/]
    Skill[skills/*/SKILL.md]
  end
  RootAgents -->|索引与硬规则| pkg
  DocsAI -->|模板非实例| Specs
  GH -->|校验路径跟包| Specs
  GH --> Tests
  PkgAgents --> Specs
  PkgAgents --> Tests
  PkgAgents --> Skill
```

## 范式依据（文章核心）

1. 上下文质量 > 数量（Context Rot / Lost in the Middle）→ **少放全局、多就近、按需读包内 AGENTS/Skill**
2. 目标可验证 → Spec 定边界，`test/` 给奖励信号
3. 知识供给是护城河 → 资产跟代码一起 diff/review
4. Actions 把规范变成硬拦截

## 设计原则

| 原则 | 工程落地 |
|---|---|
| 统一约束 | 横切规则只在根 AGENTS；包规则在包 AGENTS；CI 执行同一套 |
| 就近 | Spec→`specs/`；测试→`test/`；包 Skill→包内；包约定→包 AGENTS |
| 全局极简 | docs/ai-engineering 无业务 Spec、无包 API 长文 |
| 按需加载 | 改 page-tools 才读 page-agent Skill |
| 先规格再编码 | Feature：包内 requirements → design → tasks |
| Checklist 可强制 | 机读 PR + Actions；Branch Protection |

## Spec vs 单元测试

| | Spec 实例 | 单元测试（含复现用例） |
|---|---|---|
| 本质 | 需求/设计/任务 **文档** | **可执行**断言 |
| 时机 | 编码前 | 编码中/后 |
| 目录 | `packages/<pkg>/specs/` | `packages/<pkg>/test/` |
| CI | Gate 查结构 | Vitest 跑通 |

二者同包、不同目录；**禁止** Spec 进 `test/`。

## 推荐包内布局（以 next-sdk 为样板）

```text
packages/next-sdk/
  AGENTS.md                 # 包约定、模块地图、API 符号索引、链到 Skill/文档
  specs/
    README.md               # 命名与状态机（短）
    REQ-YYYYMMDD-slug/
      requirements.md
      design.md
      tasks.md
  test/                     # 仅 *.test.ts 等可执行测试
    page-tools/...
  skills/
    page-agent/
      SKILL.md              # registerPageAgentTool 等按需详情
```

根发现入口（不存放第二份正文）：

```text
.agents/skills/next-sdk-page-agent -> ../../packages/next-sdk/skills/page-agent
```

其它包（remoter、webmcp-cli、wxt…）**按需**建 `AGENTS.md` / `specs/` / `test/`，不强制空目录占位；有 Feature/Bug 门禁需求时再补。

## 知识分层

| 维度 | 路径 | 就近属性 |
|---|---|---|
| 横切约束 | 根 `AGENTS.md` | 全局 |
| 仓级 steering | `docs/ai-engineering/steering/{product,structure,tech}.md` + 极瘦 `architecture.md` | 全局 |
| 模板/原理/门禁说明 | `docs/ai-engineering/` | 全局 |
| 包约定 + API 索引 | `packages/<pkg>/AGENTS.md` | 包 |
| Spec 实例 | `packages/<pkg>/specs/` | 包 |
| 测试 | `packages/<pkg>/test/` | 包 |
| 包 Skill | `packages/<pkg>/skills/**/SKILL.md` | 包 |
| Skill 发现 | `.agents/skills/`（install 产物，含 npm 同步 + 薄 Skill symlink） | 全局入口 |
| 合入 | `.github/workflows/` + `pr-gate.mjs` | 全局执行、规则按包 |

## 交付物

### 1. 全局横切 `docs/ai-engineering/`

- README、PRINCIPLES、门禁与 Branch Protection 说明
- steering：product / structure / tech + **极瘦** architecture（仅跨包）
- templates：Spec 三件套、bug-repro（无业务实例）

### 2. 包内（优先 next-sdk）

- `packages/next-sdk/AGENTS.md`
- `packages/next-sdk/specs/README.md`
- `packages/next-sdk/skills/page-agent/SKILL.md`（薄，进 Git）
- 根：`skills.manifest` / `prepare`→`skills:sync`；大 Skill 为 devDependency
- 根 `AGENTS.md` 重写：硬规则、就近索引、Skill 安装说明、合入门禁

### 3. 可机读 PR / Issue / CONTRIBUTING

```markdown
## Gate Fields（CI 读取，请按类型填写）

- Issue: #123
- Spec: packages/next-sdk/specs/REQ-YYYYMMDD-slug/
- Repro test: packages/next-sdk/test/page-tools/xxx.test.ts
- Skip reason: （仅豁免时填写）
```

### 4. GitHub Actions PR Gate

新增 `pr-gate.yml` + `.github/scripts/pr-gate.mjs`；汇总 **Merge Ready**。

| PR Type | 校验（就近） |
|---|---|
| Bug fix | `Issue`；`Repro test` 落在某包 `test/` 且含中文复现约定；本 PR 宜包含该测试文件变更 |
| Feature | `Spec` 匹配 `packages/<pkg>/specs/REQ-*/` 且含三件套；拒绝 docs 与 `test/specs` |
| Docs/CI/Build/Style | 轻量 Checklist |
| Refactoring | 若改动 `packages/<pkg>/` 下非 test/specs 源码，则同包 `test/` 须有变更，或填写 `Skip reason` |
| Other | 说明非空 |

Draft 可软失败；`ready_for_review` 后硬拦截。`gate-bypass` label 仅维护者应急。

保留现有路径过滤 CI Test；Merge Ready 依赖其在需要时成功。

## 根 AGENTS.md 结构（短）

1. 定位：横切唯一入口；改某包先读该包 AGENTS.md  
2. 上下文工程 + **就近原则**（读什么、不读什么）  
3. 一页纸 monorepo 地图（链 steering）  
4. 命令与行为边界  
5. 质量门禁 / Spec 流程 / 合入门禁  
6. 知识索引表（各包 AGENTS、Skill symlink、docs 模板）  
7. 文末再强调验收定义  

包 AGENTS（next-sdk）结构：模块地图、入口差异、Page Agent API 符号清单、specs/test/skills 路径、链到 VitePress 长文。

## 实施顺序

1. `docs/ai-engineering/` 横切层  
2. **Skills 安装链**：manifest + 大 Skill 的 npm 依赖（或先写清发包/引用计划）+ `prepare`/`skills:sync`；薄 page-agent 跟包  
3. next-sdk：`AGENTS.md` + `specs/` + `skills/page-agent`  
4. 根 `AGENTS.md`（含「pnpm install 即同步 Skill」说明）  
5. PR/Issue/CONTRIBUTING 机读模板  
6. `pr-gate.yml` + 脚本 + Merge Ready 说明  
7. 自检：门禁红绿路径；以及干净克隆后仅 `pnpm install` 即可在 `.agents/skills` 看到声明的 Skill  

## 缺失材料怎么补（及时补 ≠ 历史债一次还清）

要分开三类，避免「为了范式把全仓库 Spec/测试补一遍」：

| 类型 | 现在缺什么 | 是否本阶段及时补 | 是否补测试 |
|---|---|---|---|
| **A. 范式脚手架** | 根/包 AGENTS、steering、模板、page-agent Skill、**Skill 安装链**、PR Gate、机读 PR 模板 | **必须补**（本计划主体） | Gate/sync 脚本可自测；**不为脚手架虚构业务单测** |
| **B. 进行中的变更** | 新 Feature 无 Spec；修 Bug 无复现用例 | **必须跟变更一起补**（门禁强制） | Feature：`tasks.md` 要求对应测试；Bug：**必须**中文复现测试 |
| **C. 历史已交付代码** | 旧功能无 Spec、部分模块测试薄 | **不主动全量补** | **不**为「补 Spec」而造测试；仅在改到该模块 / 修该处 Bug 时顺带补 |

原则：脚手架与 Skill 安装链现在补全；业务 Spec/测试跟变更走，不搞历史大扫除。

## 明确不做

- 不改业务实现；不为历史功能全量补 Spec + 测试  
- 不为全仓库空建 `specs/`  
- **不把大型 Agent Skill 目录当业务源码提交**  
- 不把包 API/Spec 堆进 docs 或根 AGENTS  
- 不把 Spec 放进 `test/`  
- 不专门适配 Claude；不以编辑器私有规则树为权威源  
- 本阶段不强制全仓 lint/typecheck  

## 成功标准

- 干净环境执行 `pnpm install` 后，声明的大型 Skill 出现在 `.agents/skills/`（无需手拷）  
- 改 next-sdk 时主要读根 AGENTS + 包内 AGENTS/薄 Skill/specs|test  
- Spec 与测试同包分离；大 Skill 不进 Git  
- 新 Bug/Feature 缺材料/缺测试无法合入（Gate + Branch Protection）  
