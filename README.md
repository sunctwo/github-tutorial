# GitHub 教程（中文入门到协作实战）

> 一份写给新手的 Git & GitHub 速成教程：从注册账号到提交第一个 Pull Request，覆盖日常开发最常用的操作。
>
> 配套速查表见 [CHEATSHEET.md](./CHEATSHEET.md)。

## 目录

1. [Git 与 GitHub 是什么](#1-git-与-github-是什么)
2. [准备工作](#2-准备工作)
3. [创建第一个仓库](#3-创建第一个仓库)
4. [基础工作流：修改 → 提交 → 推送](#4-基础工作流修改--提交--推送)
5. [分支与合并](#5-分支与合并)
6. [Pull Request（PR）协作](#6-pull-requestpr协作)
7. [Issue 使用](#7-issue-使用)
8. [Fork 与上游同步](#8-fork-与上游同步)
9. [认证方式：HTTPS Token 与 SSH](#9-认证方式https-token-与-ssh)
10. [GitHub Actions 入门](#10-github-actions-入门)
11. [常见问题与排错](#11-常见问题与排错)
12. [精选高评分教程与资源](#12-精选高评分教程与资源)
13. [学习建议](#13-学习建议)

---

## 1. Git 与 GitHub 是什么

- **Git**：分布式版本控制系统，运行在本地，记录代码的每一次变化，支持随时回退、分支、合并。
- **GitHub**：基于 Git 的代码托管平台，提供远程仓库、Pull Request、Issue、Actions、代码审查等协作功能。

关系可以理解为：**Git 是工具，GitHub 是存放与协作的地方**。

核心概念：

| 概念 | 说明 |
| --- | --- |
| 仓库（Repository） | 存放项目代码和历史记录的地方 |
| 提交（Commit） | 一次快照，附带作者与说明 |
| 分支（Branch） | 独立开发线，默认分支通常叫 `main` |
| 远程（Remote） | 本地仓库关联的远端仓库，默认名为 `origin` |
| PR（Pull Request） | 请求把自己的分支改动合并到目标分支 |
| Issue | 问题/需求/任务跟踪 |

## 2. 准备工作

### 2.1 注册与安装

1. 注册 GitHub 账号：<https://github.com>
2. 安装 Git：<https://git-scm.com/downloads>（macOS 也可 `brew install git`）
3. 检查安装：`git --version`

### 2.2 配置身份

首次使用必须配置用户名和邮箱（会写入提交记录）：

```bash
git config --global user.name "你的名字"
git config --global user.email "you@example.com"
```

查看配置：

```bash
git config --list
```

建议同时设置默认分支名和换行符处理（Windows）：

```bash
git config --global init.defaultBranch main
git config --global core.autocrlf true   # Windows
```

## 3. 创建第一个仓库

### 方式 A：在 GitHub 网页创建

1. 右上角 `+` → `New repository`
2. 填写仓库名（如 `my-first-repo`）
3. 选择 Public / Private
4. 勾选 `Add a README file`（推荐）
5. 点击 `Create repository`

### 方式 B：从本地推送到远端

先在网页新建一个**空仓库**，然后：

```bash
mkdir my-first-repo && cd my-first-repo
git init
echo "# My First Repo" > README.md
git add README.md
git commit -m "docs: 初始化仓库"
git remote add origin https://github.com/<用户名>/my-first-repo.git
git branch -M main
git push -u origin main
```

### 方式 C：克隆已有仓库

```bash
git clone https://github.com/<用户名>/<仓库名>.git
cd <仓库名>
```

## 4. 基础工作流：修改 → 提交 → 推送

日常开发只需记住四步：

```bash
git status                 # 1. 查看改了哪些文件
git add <文件>             # 2. 暂存（git add . 暂存全部）
git commit -m "说明"       # 3. 提交到本地历史
git push                   # 4. 推送到远端
```

### 查看与撤销

```bash
git log --oneline --graph     # 查看提交历史
git diff                      # 查看未暂存的修改
git diff --staged             # 查看已暂存的修改
git restore <文件>            # 放弃工作区修改（危险）
git restore --staged <文件>   # 取消暂存，保留修改
git revert <commit>           # 生成一个反向提交来撤销某次提交（推荐，安全）
```

### Commit 信息规范

推荐使用 Conventional Commits 风格：

```
feat: 新功能
fix: 修复 bug
docs: 文档变更
refactor: 重构
test: 测试相关
chore: 构建/依赖/杂项
```

例如：`feat: 支持手机号登录`。

### .gitignore

把依赖目录、构建产物、密钥和本地配置排除在版本控制之外：

```gitignore
node_modules/
dist/
.env
.DS_Store
```

创建 `.gitignore` 后再提交；已跟踪的文件需先 `git rm --cached <文件>` 才能被忽略。

## 5. 分支与合并

分支让你在不影响主线的条件下开发新功能。

```bash
git switch -c feature/login   # 新建并切换到分支
git switch main               # 切回 main
git branch                    # 查看本地分支
git branch -a                 # 查看所有分支（含远端）
git merge feature/login       # 在 main 上合并某个分支
git branch -d feature/login   # 删除已合并的本地分支
```

典型流程：

1. 从 `main` 拉新分支
2. 在分支上提交
3. 推送分支：`git push -u origin feature/login`
4. 在 GitHub 上开 Pull Request 合并

### GitHub Flow 与 rebase

- **GitHub Flow**：`main` 始终可发布 → 拉功能分支 → 小步提交 → 开 PR → 审查与 CI 通过 → 合并 → 删除分支
- 同步主分支推荐 `git fetch origin && git rebase origin/main`（或 `git pull --rebase`），保持线性历史
- 不要对已经推送到共享分支的提交执行 rebase，因为它会改写历史；如必须推送需使用 `git push --force-with-lease`

### 解决冲突

当两个分支修改了同一处内容会产生冲突：

```bash
# 1. 合并/拉取后 Git 提示冲突文件
# 2. 打开文件，处理 <<<<<<< ======= >>>>>>> 标记
# 3. 标记解决并提交
git add <冲突文件>
git commit
```

## 6. Pull Request（PR）协作

PR 是 GitHub 协作的核心：**提出改动 → 讨论审查 → 合并**。

### 创建 PR

1. 推送功能分支到 GitHub
2. 打开仓库页面，点击 `Compare & pull request`
3. 选择 `base: main` ← `compare: feature/login`
4. 填写标题与说明（改了什么、为什么、如何测试）
5. 提交 PR

### 审查与合并

- 团队成员可在 `Files changed` 中逐行评论
- 作者继续 push 新提交会自动更新 PR
- 审查通过后点击 `Merge pull request`
- 合并方式：
  - **Merge commit**：保留完整历史
  - **Squash and merge**：把多个提交压成一个，历史更干净
  - **Rebase and merge**：线性历史

### 保护分支

仓库 `Settings → Branches` 可为 `main` 设置保护：要求 PR 审查通过、要求 CI 通过、禁止直接 push 等。

## 7. Issue 使用

Issue 用来跟踪 bug、需求、问题讨论。

- 新建：仓库页 `Issues → New issue`
- 常见操作：打标签（Labels）、指派负责人（Assignees）、关联里程碑（Milestones）
- 在 PR 或提交信息里写 `Closes #12`，合并后会自动关闭对应 Issue
- 使用模板：`.github/ISSUE_TEMPLATE/` 下放置模板文件

## 8. Fork 与上游同步

Fork 用于参与你**没有写权限**的仓库：把别人的仓库复制一份到自己名下，改完再提 PR。

1. 打开目标仓库，点击右上角 `Fork`
2. 克隆你 fork 后的仓库：`git clone https://github.com/<你>/<仓库>.git`
3. 添加原仓库为上游：

```bash
git remote add upstream https://github.com/<原作者>/<仓库>.git
git remote -v
```

4. 同步上游更新：

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

5. 在 fork 仓库创建分支修改并提交 PR 到原仓库。

## 9. 认证方式：HTTPS Token 与 SSH

GitHub 已不支持密码认证，推荐以下方式之一。

### 9.1 Personal Access Token（HTTPS）

1. `Settings → Developer settings → Personal access tokens`
2. 生成 token（经典 token 选 `repo` 权限；Fine-grained 按仓库授权）
3. 推送时用户名填 GitHub 用户名，密码位置填 token

临时使用可以在 URL 中携带（注意不要提交到代码里）：

```bash
git remote set-url origin https://<用户名>:<token>@github.com/<用户名>/<仓库>.git
```

### 9.2 SSH 密钥（推荐长期使用）

```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub    # 复制公钥
```

把公钥粘贴到 `Settings → SSH and GPG keys → New SSH key`，然后：

```bash
ssh -T git@github.com        # 测试连接
git remote set-url origin git@github.com:<用户名>/<仓库>.git
```

> 安全提示：token 等同于密码，切勿写入代码、日志或截图；权限最小化，泄露后立即撤销。

## 10. GitHub Actions 入门

在工作流文件中定义 CI/CD，放在 `.github/workflows/` 下。示例：`.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm test
```

常见用途：自动测试、代码检查、构建镜像、自动发布。可在仓库 `Actions` 标签查看运行结果。

## 11. 常见问题与排错

### `git push` 被拒绝（rejected / non-fast-forward）

远端有你本地没有的提交，先同步再推送：

```bash
git pull --rebase origin main
git push
```

### `denied permission` / 401 / 403

- 检查 token 是否过期、权限是否包含 `repo`
- 检查是否推送到自己没有写权限的仓库（应先 Fork）

### 提交了密码或 token

1. 立即撤销/轮换该凭据
2. 用 `git filter-repo` 或 BFG 清理历史
3. 强制推送并通知协作者重新克隆

### 误提交到 main

```bash
git switch -c feature/fix   # 保留改动到新分支
git switch main
git reset --hard origin/main
```

### 修改最近一次提交信息

```bash
git commit --amend -m "新的提交信息"
```

### 想丢弃所有本地未提交修改

```bash
git restore .
git clean -fd    # 同时删除未跟踪文件（谨慎）
```

## 12. 精选高评分教程与资源

以下是根据官方推荐、社区口碑、平台评分与 GitHub Star 数综合筛选出的优质教程，更完整的对比与数据来源见 [RESOURCES.md](./RESOURCES.md)，优质教程仓库收录见 [REPOS.md](./REPOS.md)，小团队快速落地实战见 [PRACTICAL.md](./PRACTICAL.md)，中型团队工程化实战见 [PRACTICAL_MEDIUM.md](./PRACTICAL_MEDIUM.md)，大厂公开研发规范调研见 [BIGTECH_GUIDELINES.md](./BIGTECH_GUIDELINES.md)。

### 免费首选

| 教程 | 形式 | 亮点 |
| --- | --- | --- |
| [GitHub Docs: Get started](https://docs.github.com/get-started) | 官方文档 | 仓库、提交、PR、Issue 全覆盖，持续更新 |
| [GitHub Skills](https://skills.github.com) | 交互练习 | 官方互动课程，边做边学 |
| [Pro Git（中文版）](https://git-scm.com/book/zh/v2) | 开源电子书 | Git 权威入门到内部原理 |
| [Learn Git Branching](https://learngitbranching.js.org/?locale=zh_CN) | 可视化闯关 | 34k+ Star，理解分支与 rebase 最快 |
| [git-recipes](https://github.com/zhongyi-tong/git-recipes) | 中文教程 | 14.7k+ Star，体系完整、质量高 |
| [廖雪峰 Git 教程](https://liaoxuefeng.com/books/git/) | 中文图文 | 浅显易懂，适合零基础 |
| [猴子都能懂的 Git 入门](https://backlog.com/git-tutorial/cn/) | 中文图文 | 图解友好，入门篇约 1 小时 |
| [Learn Git in 30 days](https://github.com/doggy8088/Learn-Git-in-30-days) | 繁体中文 | 4.5k+ Star，30 天系统学习 |

### 高评分课程

| 课程 | 平台 | 评分 | 说明 |
| --- | --- | --- | --- |
| The Git & GitHub Bootcamp | Udemy | 4.7–4.8（4.3 万+ 评价） | 系统全面，含 GUI 与 AI 工具 |
| Introduction to Git and GitHub | Coursera（Google） | 4.8（8k+ 评价） | 结构清晰，可申请助学金免费旁听 |
| Git Complete | Udemy | 4.5（3.5 万+ 评价） | 命令细节深入，适合当参考 |
| Git & GitHub for Beginners | Udemy | 4.6 | 从首次提交到 PR 的实操 |

## 13. 学习建议

1. 先熟练 `status / add / commit / push / pull`
2. 再掌握分支与 PR，理解协作流程
3. 养成小步提交、清晰 commit message 的习惯
4. 学会看 `git log` 与 `git diff`，遇到问题先看状态
5. 进阶：分支保护、Code Review、Actions、Issues 模板、CODEOWNERS

常用资料：

- GitHub 官方文档：<https://docs.github.com>
- Git 官方文档：<https://git-scm.com/doc>
- GitHub Skills 互动课程：<https://skills.github.com>

---

如果这份教程对你有帮助，欢迎点个 ⭐ Star。
