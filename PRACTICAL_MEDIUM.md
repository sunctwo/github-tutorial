# 中型团队 GitHub 工程化实战指南

> 适用：20–100 人研发团队、多个业务小组、多个服务/仓库，有兼职或专职的 DevOps / QA / 技术负责人。
>
> 核心变化：小团队靠「约定」，中型团队要靠「**平台化规则 + 自动化门禁 + 可追溯发布**」。目标不是流程越重越好，而是让正确的事默认发生、错误的事难以绕过。
>
> 小团队版本见 [PRACTICAL.md](./PRACTICAL.md)。

## 一、组织与权限架构

### 1. 用好 Organization + Teams

- 代码放在 **GitHub Organization** 下，而不是个人账号
- 按「职能 + 业务小组」建 Team，例如：
  - `@org/frontend`、`@org/backend`、`@org/qa`、`@org/sre`
  - `@org/team-payments`、`@org/team-growth`
- 权限授予 **Team 而不是个人**，人员流动时只改成员关系
- 开启 **2FA 强制**、成员入职/离职清单（必要时配 SSO/SCIM）

### 2. 权限分级原则

| 角色 | 建议授予对象 | 说明 |
| --- | --- | --- |
| Org Owner | 2–3 名核心负责人 | 避免单点，也不宜过多 |
| Admin | Tech Lead / SRE | 仓库设置、分支规则 |
| Maintain | 模块负责人 | 合并 PR、管理 Issue |
| Write | 日常开发 | 推送分支、开 PR |
| Triage | QA / 产品 | 处理 Issue，不能改代码 |
| Read | 外部协作/临时人员 | 只读 |

### 3. 仓库分层与模板

- **核心生产仓库**：私有、强保护、双人审查、环境审批
- **内部工具/文档仓库**：私有、单人审查
- **开源/对外仓库**：公开、单独的 secrets 与治理策略
- 用 **Repository template** 固化新仓库标配：README、`.gitignore`、PR/Issue 模板、`CODEOWNERS`、CI workflow
- 用组织级 **Rulesets（Repository Rules）** 统一批量管理多个仓库的保护规则，避免逐仓手工配置

## 二、分支与合并策略

### 1. 默认采用 Trunk-based / GitHub Flow

- `main` 始终保持可发布，功能用**短生命周期分支**（建议 1–3 天内合并）
- 分支命名：`feature/<ticket>-<desc>`、`fix/<ticket>-<desc>`、`hotfix/<desc>`、`chore/<desc>`
- 确实需要多版本并行时，才引入 `release/1.x` 分支；不要默认照搬完整 Git Flow
- 发布分支只做 cherry-pick 修复，修复必须回流 `main`

### 2. 合并方式与提交规范

- 默认 **Squash and merge**，PR 标题遵循 Conventional Commits（`feat:` / `fix:` / `chore:`）
- 在分支保护里限制可用的合并方式，避免历史风格混乱
- 开启 **Merge queue**（合并队列）：高并发仓库下，PR 会在合并前与最新 `main` 及队列中其他 PR 一起重新验证，避免「各自通过、合起来挂」
  - CI 需同时监听 `pull_request` 与 `merge_group` 事件

### 3. 处理多人冲突

- 开发分支定期 `git pull --rebase origin main`，合并前自行解决冲突
- 禁止对共享分支 force push（在 ruleset 中拦截）
- 明确「谁的分支谁负责解决冲突」，避免 reviewer 代劳

## 三、代码审查与质量门禁

### 1. 审查规则

- **至少 1 人批准**，核心模块/公共库要求 2 人
- 用 `CODEOWNERS` 按目录绑定负责人，改到什么模块自动找对应 Team
- 推行小 PR：目标 **≤ 400 行变更**，大需求拆多个 PR
- 设定审查 SLA（如 4 工作小时内首次响应），并纳入团队度量
- PR 模板强制写清：改动目的、关联 Issue、测试方式、风险/回滚方案

### 2. 必需状态检查（Required checks）

建议作为合并门禁的检查项：

| 检查 | 目的 |
| --- | --- |
| lint / format | 代码风格统一 |
| unit test + 覆盖率阈值 | 防止回归 |
| build | 确保可构建 |
| CodeQL / SAST | 安全漏洞扫描 |
| dependency-review | PR 引入有漏洞/不合规许可证的依赖时阻断 |
| secret scanning / push protection | 阻止密钥入库 |

### 3. 自动化减负

- **Dependabot / Renovate** 自动升级依赖，补丁版本可配置 auto-merge（前提是 CI 通过）
- 自动打标签（按路径/大小）、自动关联 Issue、PR 过期提醒
- 自动生成 Release Notes / Changelog
- 代码扫描开启 **Code scanning** 与 **Secret scanning + Push protection**
- 定期查看 Security 页面，指定安全负责人处理告警

## 四、CI/CD 工程化

### 1. 分层复用

- **组织级 `.github` 仓库**存放公共 reusable workflows / composite actions
- 业务仓库只写调用方 workflow，减少重复维护
- Action 版本固定到 commit SHA（至少固定主版本），降低供应链风险
- workflow 权限默认最小化（`permissions: contents: read`，按需提升）

### 2. 示例：组织复用 CI

组织仓库 `.github/workflows/node-ci.yml`：

```yaml
name: Reusable Node CI

on:
  workflow_call:
    inputs:
      node-version:
        type: string
        default: "20"
    secrets:
      NPM_TOKEN:
        required: false

jobs:
  ci:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: npm
      - run: npm ci
      - run: npm run lint --if-present
      - run: npm test --if-present
      - run: npm run build --if-present
```

业务仓库 `.github/workflows/ci.yml`：

```yaml
name: CI

on:
  pull_request:
  merge_group:
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: your-org/.github/.github/workflows/node-ci.yml@main
    with:
      node-version: "20"
```

### 3. 环境与发布隔离

在仓库 `Settings → Environments` 创建 `staging`、`production`：

- `production` 配置 **Required reviewers**（发布需人工批准）
- 限制可部署的分支（仅 `main` 或 `release/*`）
- 部署流水线使用 **OIDC 联合身份**访问云厂商，不长期存放云密钥
- **构建产物一次构建、多处部署**，用产物摘要/镜像 digest 保证可追溯

```yaml
jobs:
  deploy-prod:
    needs: ci
    runs-on: ubuntu-latest
    environment: production
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh   # 使用 OIDC 获取临时云凭证
```

### 4. 运行器与成本

- 公共仓库/SaaS 项目优先 GitHub 托管 runner
- 需要访问内网或大算力时，再引入 **self-hosted runners**，按团队/项目分组并限定可用仓库
- 使用缓存、路径过滤（paths-filter）、矩阵并行控制成本

## 五、发布与变更管理

- **发布节奏**：明确「持续部署」还是「固定发布列车」，并写入团队手册
- **版本管理**：遵循 SemVer，用工具自动生成 tag、Release Notes、Changelog
- **风险控制**：大功能用 Feature Flag 渐进放量；上线支持灰度/回滚
- **变更留痕**：PR ↔ Issue ↔ Release ↔ 部署记录可追溯
- **应急流程**：`hotfix` 分支 + 简化审批（明确谁有权批准）+ 事后补 PR 记录
- **故障复盘**：统一 incident issue 模板，记录时间线、根因、改进项并跟踪关闭

## 六、项目管理与文档协作

- **GitHub Projects**：按小组建看板/路线图，Issue 与 PR 自动流转状态
- **Issue Forms**（`.yml`）：统一 Bug / 需求 / 事故模板，强制填写环境、复现步骤、验收标准
- **标签体系**：`type:`（bug/feature/docs）、`priority:`、`area:`、`status:`，避免标签爆炸
- **Milestones**：按迭代/版本收敛范围
- **Discussions**：技术方案讨论、公告、FAQ
- **Docs as Code**：架构文档、Runbook、ADR 与代码同仓或同组织管理，指定文档 Owner

## 七、安全与合规清单

- [ ] 组织强制 2FA；必要时开启 SSO/SCIM
- [ ] 个人 PAT 使用 Fine-grained token，设置过期时间；优先 OIDC / GitHub App
- [ ] 密钥只放 GitHub Secrets / Environments，禁止进仓库与日志
- [ ] 开启 Secret scanning + Push protection
- [ ] 开启 Dependabot alerts / security updates，或 Renovate
- [ ] 核心仓库开启 CodeQL 等代码扫描
- [ ] 分支保护禁止 force push / 删除，限制直接推 `main`
- [ ] Actions 限制允许的 Action 来源（组织策略），仓库选择「只读」默认权限
- [ ] 生产环境配置审批人；定期轮换审批与权限
- [ ] 每季度做一次成员权限与外部协作者审查
- [ ] 开启 Audit log 留存/导出（按合规要求）

## 八、度量：用 DORA 指标检验流程

| 指标 | 含义 | 关注点 |
| --- | --- | --- |
| 部署频率 | 多久发布一次 | 是否小步高频 |
| 变更前置时间 | 提交到上线耗时 | PR 等待与排队瓶颈 |
| 变更失败率 | 发布导致故障/回滚比例 | 质量门禁是否有效 |
| 平均恢复时间 MTTR | 故障到恢复时长 | 可观测性与回滚能力 |

辅助指标：PR 首次响应时长、PR 存活时长、Review 轮次、CI 平均时长、flaky 测试比例。

## 九、分阶段落地路线

### 第 1 个月：打地基

- 建 Organization 与 Teams，梳理仓库清单与 Owner
- 统一仓库模板（README、模板、CODEOWNERS、基础 CI）
- 组织级 Rulesets 保护 `main`：PR + 1 审查 + 必需检查 + 禁止强推
- 开启 Secret scanning、Dependabot、Code scanning
- 选 1–2 个试点小组跑通并收集反馈

### 第 2 个月：提效率

- 沉淀组织级 reusable workflows / composite actions
- 引入 Merge queue、auto-merge 低风险 PR
- 配置 Environments 与发布审批，统一 Release 流程
- 推广 GitHub Projects 与 Issue Forms
- 引入 DORA 指标看板

### 第 3 个月：强治理

- 安全基线全量检查（Action 白名单、OIDC、权限最小化）
- 权限与协作规范季度审查机制
- 完善 on-call / 故障复盘 / Runbook
- 推广到全部小组，复盘并删减低价值流程

## 十、中型团队常用工具与仓库

| 仓库 | Star | 用途 |
| --- | ---: | --- |
| [nektos/act](https://github.com/nektos/act) | 72.9k | 本地运行 GitHub Actions，调试 workflow |
| [sdras/awesome-actions](https://github.com/sdras/awesome-actions) | 28.5k | Action 资源合集 |
| [semantic-release/semantic-release](https://github.com/semantic-release/semantic-release) | 24.2k | 自动化版本号与发布 |
| [pre-commit/pre-commit](https://github.com/pre-commit/pre-commit) | 15.7k | 多语言本地预提交钩子 |
| [changesets/changesets](https://github.com/changesets/changesets) | 12.6k | Monorepo 版本与 Changelog 管理 |
| [actions/starter-workflows](https://github.com/actions/starter-workflows) | 12.4k | 官方 CI 模板库 |
| [googleapis/release-please](https://github.com/googleapis/release-please) | 7.9k | 根据提交自动生成 Release PR |
| [docker/build-push-action](https://github.com/docker/build-push-action) | 5.4k | 构建并推送镜像 |
| [github/codeql-action](https://github.com/github/codeql-action) | 1.7k | CodeQL 代码安全扫描 |
| [slackapi/slack-github-action](https://github.com/slackapi/slack-github-action) | 1.4k | 构建通知、发布通知 |
| [actions/dependency-review-action](https://github.com/actions/dependency-review-action) | 0.9k | PR 依赖漏洞/许可证检查 |

## 十一、中型团队常见坑

- **流程一步到位**：规则一次性加太严，团队绕过或抵触 → 试点、灰度、按反馈调整
- **只保护一个仓库**：其余服务裸奔 → 用组织级 Rulesets 批量覆盖
- **CODEOWNERS 形同虚设**：写了没人维护 → Owner 随组织架构定期更新
- **CI 太慢**：所有人等 20 分钟 → 拆分必跑检查、缓存、并行、按路径触发
- **长期分支 + 大 PR**：合并地狱 → 强制短分支、限制 PR 大小、鼓励小步提交
- **发布靠手工**：环境不一致、无回滚 → 环境隔离 + 产物一次构建 + 审批与回滚预案
- **密钥管理混乱**：用长期云密钥 → OIDC + GitHub Secrets + 最小权限
- **只建指标不行动**：看板好看但没人看 → 明确指标 Owner 与改进目标
- **无架构决策记录**：知识只在个人脑中 → 用 ADR / Docs as Code 沉淀
