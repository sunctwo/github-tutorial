# Git & GitHub 命令速查表

## 初始配置

```bash
git config --global user.name "名字"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
```

## 创建与克隆

```bash
git init
git clone <url>
git remote add origin <url>
git remote -v
```

## 日常提交

```bash
git status
git diff
git add <文件>
git add .
git commit -m "feat: 描述"
git push
git push -u origin <分支>
git pull
git pull --rebase
```

## 分支

```bash
git branch
git branch -a
git switch -c <分支>     # 新建并切换
git switch <分支>
git merge <分支>
git branch -d <分支>
git branch -D <分支>     # 强制删除
```

## 历史与回退

```bash
git log --oneline --graph
git show <commit>
git revert <commit>        # 安全撤销
git reset --soft HEAD~1    # 撤销 commit，保留暂存
git reset --hard <commit>  # 丢弃改动（危险）
git commit --amend -m "新信息"
```

## 暂存与恢复

```bash
git stash
git stash list
git stash pop
git restore <文件>
git restore --staged <文件>
```

## 标签与发布

```bash
git tag v1.0.0
git tag -a v1.0.0 -m "release"
git push origin v1.0.0
git push origin --tags
```

## Fork 同步上游

```bash
git remote add upstream <原仓库url>
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

## 查看与排错

```bash
git reflog                # 找回误操作
git diff main..feature    # 分支差异
git log --stat
git blame <文件>
```

## GitHub 常用对应操作

| 需求 | 位置 |
| --- | --- |
| 新建仓库 | 右上角 `+` → New repository |
| 提 PR | 仓库页 `Pull requests` → New |
| 提 Issue | 仓库页 `Issues` → New issue |
| Fork | 仓库右上角 Fork |
| 保护分支 | Settings → Branches |
| Token | Settings → Developer settings → Personal access tokens |
| SSH Key | Settings → SSH and GPG keys |
| Actions | 仓库 `Actions` 标签 / `.github/workflows/*.yml` |
