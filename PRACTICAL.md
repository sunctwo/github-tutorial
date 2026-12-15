# 小公司 / 小团队 GitHub 快速实战指南

> 目标：2–10 人的小团队，没有专职 DevOps，也想在**一天内**把代码托管、协作、CI、发布流程跑起来。
>
> 原则：**流程够用就好**，先跑通「分支 → PR → 审查 → 自动检查 → 合并发布」，之后再逐步加规则。
>
> 团队规模更大（20–100 人）时，见 [PRACTICAL_MEDIUM.md](./PRACTICAL_MEDIUM.md)。

## 一、小团队最小落地清单（5 件套）

| 项目 | 做什么 | 耗时 |
| --- | --- | --- |
| 1. 分支策略 | 采用 **GitHub Flow**：`main` 永远可发布，功能走短分支 `feature/*`、`fix/*` | 5 分钟约定 |
| 2. 分支保护 | 保护 `main`：必须 PR、至少 1 人批准、CI 通过才能合并、禁止强推 | 5 分钟 |
| 3. PR / Issue 模板 | 统一描述格式，减少反复沟通 | 10 分钟 |
| 4. CI 流水线 | GitHub Actions 自动 lint / test / build | 20 分钟 |
| 5. 发布方式 | 打 tag + GitHub Release；能自动部署就从 `main` 触发 | 10 分钟 |

### 推荐的分支命名

- `feature/<简短描述>`：新功能
- `fix/<简短描述>`：普通 bug
- `hotfix/<简短描述>`：线上紧急修复
- `chore/<简短描述>`：依赖升级、配置调整

### 合并策略建议

小团队优先选 **Squash and merge**：一个 PR 压成一个提交，历史干净、回滚方便。

## 二、可直接复制的配置

在仓库根目录创建以下文件即可生效。

### 1. PR 模板：`.github/PULL_REQUEST_TEMPLATE.md`

```markdown
## 改动说明

<!-- 这个 PR 做了什么、为什么 -->

## 关联 Issue

Closes #

## 自测情况

- [ ] 本地已验证主要流程
- [ ] 已补充/更新测试
- [ ] 无敏感信息（密钥、密码、.env）

## 截图 / 录屏（如有 UI 变化）
```

### 2. Bug 模板：`.github/ISSUE_TEMPLATE/bug_report.md`

```markdown
---
name: Bug 反馈
about: 报告一个问题
labels: bug
---

## 问题现象

## 复现步骤

1.
2.

## 期望结果

## 实际结果 / 报错日志

## 环境信息

- 系统 / 浏览器：
- 版本 / 分支：
```

### 3. 需求模板：`.github/ISSUE_TEMPLATE/feature_request.md`

```markdown
---
name: 需求建议
about: 提出新功能或改进
labels: enhancement
---

## 需求背景

## 期望方案

## 验收标准

- [ ]
- [ ]
```

### 4. 最小 CI：`.github/workflows/ci.yml`

按项目技术栈保留对应部分（以 Node.js 为例）：

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint --if-present
      - run: npm test --if-present
      - run: npm run build --if-present
```

Python 项目把中间步骤换成：

```yaml
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pytest
```

### 5. 依赖自动更新：`.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: monthly
```

### 6. 代码负责人：`.github/CODEOWNERS`

```text
# 指定目录/文件的默认审查人（小团队可按模块分工）
*           @your-name
/frontend/  @frontend-lead
/backend/   @backend-lead
```

### 7. 分支保护设置

仓库 `Settings → Rules`（Rulesets）或 `Branches` → 保护 `main`：

- Require a pull request before merging（至少 1 个 approval）
- Require status checks to pass（勾选 CI）
- Require conversation resolution before merging
- Block force pushes
- 允许合并后自动删除分支（`Automatically delete head branches`）

## 三、团队日常协作节奏

### 每个任务

```bash
git switch main
git pull --rebase
git switch -c feature/xxx
# 开发并小步提交
git add .
git commit -m "feat: xxx"
git push -u origin feature/xxx
# 在 GitHub 创建 PR → 同事审查 → CI 通过 → Squash 合并
```

### 建议的节奏

- **每天**：开 PR、互相 review，尽量 24 小时内合并，避免长期分支
- **每周**：清理已合并分支、处理 Dependabot PR、发布一个小版本（tag + Release）
- **每次上线**：用 GitHub Release 记录变更，方便回滚和追溯

## 四、小团队避坑清单

- ❌ 所有人在 `main` 上直接提交 → ✅ 强制走 PR，哪怕只有 2 个人
- ❌ 把 `.env`、密钥、token 提交进仓库 → ✅ 用 `.gitignore` + GitHub Secrets
- ❌ 分支开一两周不合并 → ✅ 分支存活尽量不超过 2–3 天，大需求拆小 PR
- ❌ CI 又慢又爱失败 → ✅ 先只跑 lint + 单测，控制在 2–3 分钟内
- ❌ 只靠口头约定 → ✅ 把规则写进分支保护和模板
- ❌ 滥用复杂分支模型（Git Flow）→ ✅ 小团队 GitHub Flow 足够
- ❌ 给所有人 admin 权限 → ✅ 按最小权限分配，保护 `main`

## 五、偏实战的教程与仓库推荐

| 资源 | 类型 | 解决什么问题 |
| --- | --- | --- |
| [skills/introduction-to-github](https://github.com/skills/introduction-to-github)（11k★） | 官方互动课程 | 1 小时内跑通仓库、提交、PR |
| [skills/review-pull-requests](https://github.com/skills/review-pull-requests)（390★） | 官方互动课程 | 学会团队 PR 审查流程 |
| [skills/resolve-merge-conflicts](https://github.com/skills/resolve-merge-conflicts)（279★） | 官方互动课程 | 实战解决合并冲突 |
| [skills/test-with-actions](https://github.com/skills/test-with-actions)（322★） | 官方互动课程 | 给项目配置 CI 自动测试 |
| [skills/hello-github-actions](https://github.com/skills/hello-github-actions)（1.2k★） | 官方互动课程 | 第一次编写 Actions 工作流 |
| [actions/starter-workflows](https://github.com/actions/starter-workflows)（12.4k★） | 官方模板库 | 各语言/框架现成 CI 模板，复制即用 |
| [sdras/awesome-actions](https://github.com/sdras/awesome-actions)（28.5k★） | 资源合集 | 部署、通知、代码质量等常用 Action |
| [stevemao/github-issue-templates](https://github.com/stevemao/github-issue-templates)（4.5k★） | 模板合集 | Issue / PR / Security 模板可直接抄 |
| [tiimgreen/github-cheat-sheet](https://github.com/tiimgreen/github-cheat-sheet)（61k★） | 技巧速查 | GitHub 高效操作与快捷键 |
| [k88hudson/git-flight-rules](https://github.com/k88hudson/git-flight-rules)（42.6k★） | 排错手册 | 合并错了、提交错了怎么救 |
| [GitHub Flow 官方介绍](https://githubflow.github.io/) | 方法论 | 小团队分支协作模型 |
| [GitHub Docs: Actions 快速入门](https://docs.github.com/en/actions/quickstart) | 官方文档 | CI/CD 从零配置 |

## 六、7 天落地路线

| 时间 | 要做的事 |
| --- | --- |
| 第 1 天 | 建组织/仓库，配置 `.gitignore`、README、PR/Issue 模板 |
| 第 2 天 | 配置 `main` 分支保护，约定分支命名与 Squash 合并 |
| 第 3 天 | 加最小 CI（lint + test），要求 PR 必须通过 |
| 第 4 天 | 团队全员走一遍「开分支 → PR → 审查 → 合并」 |
| 第 5 天 | 配置 Dependabot、CODEOWNERS，按模块分工 |
| 第 6 天 | 用 tag + Release 发布第一个版本，或接自动部署 |
| 第 7 天 | 复盘：删掉没人看的检查、补上缺失的模板 |

> 先建立肌肉记忆，再逐步加规则；能跑起来的小流程，胜过停在文档里的完美流程。
