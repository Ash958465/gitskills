# Git 日常使用场景手册

按「你遇到的问题 → 该怎么做」编排。命令保持英文原样，说明为中文。

配套命令总表见：`git-commands.md`。

> 约定：`<file>`、`<branch>`、`<url>` 等为占位符，按实际替换。  
> 危险操作会标注 **危险**，执行前请先确认当前分支与未提交改动。

---

## 目录

1. [首次配置](#1-首次配置)
2. [创建或克隆仓库](#2-创建或克隆仓库)
3. [日常改代码并提交](#3-日常改代码并提交)
4. [查看状态、差异与历史](#4-查看状态差异与历史)
5. [分支：创建、切换、删除](#5-分支创建切换删除)
6. [与远程同步：fetch / pull / push](#6-与远程同步-fetch--pull--push)
7. [合并 merge 与变基 rebase](#7-合并-merge-与变基-rebase)
8. [撤销、回退与恢复](#8-撤销回退与恢复)
9. [暂存改动 stash](#9-暂存改动-stash)
10. [解决合并冲突](#10-解决合并冲突)
11. [改写最近提交](#11-改写最近提交)
12. [挑选提交 cherry-pick](#12-挑选提交-cherry-pick)
13. [标签与版本发布](#13-标签与版本发布)
14. [搜索代码与提交](#14-搜索代码与提交)
15. [清理无用文件](#15-清理无用文件)
16. [忽略文件 .gitignore](#16-忽略文件-gitignore)
17. [误操作找回（reflog）](#17-误操作找回reflog)
18. [多人协作常见流程](#18-多人协作常见流程)
19. [紧急线上修复 hotfix](#19-紧急线上修复-hotfix)
20. [子模块常见操作](#20-子模块常见操作)
21. [远程仓库管理](#21-远程仓库管理)
22. [实用一句话速查](#22-实用一句话速查)

---

## 1. 首次配置

**场景：** 第一次在这台机器用 Git，需要设置姓名、邮箱，以及常用默认行为。

```bash
# 全局身份（所有仓库共用）
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 默认分支名（新建仓库时）
git config --global init.defaultBranch main

# 拉取时更稳妥：只快进，不自动产生合并提交
git config --global pull.rebase false

# 看当前配置
git config --list
git config --global --list

# 只对当前仓库生效（去掉 --global）
git config user.email "work@company.com"
```

**场景：** 想把常用命令设成别名。

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --decorate --all"
```

之后可直接：`git st`、`git lg`。

---

## 2. 创建或克隆仓库

**场景：** 本地新建项目并初始化 Git。

```bash
mkdir my-project
cd my-project
git init
echo "# my-project" > README.md
git add README.md
git commit -m "Initial commit"
```

**场景：** 从远程克隆已有项目。

```bash
git clone https://github.com/org/repo.git
cd repo

# 克隆到指定目录名
git clone https://github.com/org/repo.git my-folder

# 只克隆最近历史（更快）
git clone --depth 1 https://github.com/org/repo.git
```

**场景：** 已有本地目录，想关联到空的远程仓库。

```bash
cd my-project
git remote add origin https://github.com/org/repo.git
git push -u origin main
```

---

## 3. 日常改代码并提交

**场景：** 改完代码，准备提交。

```bash
# 1) 看改了什么
git status
git diff                 # 工作区未暂存的差异
git diff --staged        # 已暂存、待提交的差异

# 2) 加入暂存区
git add <file>
git add src/             # 添加目录
git add -p               # 交互式按块添加（推荐精细提交）
git add .                # 添加当前目录下所有改动（慎用）

# 3) 提交
git commit -m "Fix login validation"

# 打开编辑器写更完整的提交说明
git commit
```

**场景：** 提交后发现漏了一个文件（且**尚未 push**）。

```bash
git add forgotten.py
git commit --amend --no-edit
```

**场景：** 提交信息写错了（且**尚未 push**）。

```bash
git commit --amend -m "Correct commit message"
```

> 已 push 的提交尽量不要 amend；需要改历史时用后续「改写提交」并与团队确认。

---

## 4. 查看状态、差异与历史

**场景：** 不知道当前在哪、有没有脏文件。

```bash
git status
git status -sb           # 短格式
git branch -vv           # 本地分支及跟踪关系
```

**场景：** 对比差异。

```bash
git diff                 # 工作区 vs 暂存区
git diff --staged        # 暂存区 vs 最近提交
git diff HEAD            # 工作区+暂存区 vs HEAD
git diff main...feature  # 分叉以来 feature 相对 main 的改动
git diff commit1 commit2
```

**场景：** 看提交历史。

```bash
git log
git log --oneline
git log --oneline --graph --decorate --all
git log -5                       # 最近 5 条
git log --author="Alice"
git log --since="2 weeks ago"
git log -- <file>                # 某个文件的历史
git log -p -- <file>             # 带补丁内容
git show <commit>                # 某次提交详情
git show HEAD
```

---

## 5. 分支：创建、切换、删除

**场景：** 基于当前分支开新功能分支。

```bash
git switch -c feature/login
# 或（旧写法）
git checkout -b feature/login
```

**场景：** 基于远程/其他分支开新分支。

```bash
git fetch origin
git switch -c feature/login origin/main
```

**场景：** 切换分支。

```bash
git switch main
git switch -
git switch feature/login
```

> 有未提交改动时，切换可能被拒绝。可先 `git stash`，或先提交。

**场景：** 查看分支。

```bash
git branch                 # 本地
git branch -r              # 远程跟踪分支
git branch -a              # 全部
```

**场景：** 删除分支。

```bash
# 已合并的本地分支
git branch -d feature/login

# 强制删除未合并分支（危险）
git branch -D feature/login

# 删除远程分支
git push origin --delete feature/login
```

**场景：** 重命名当前分支。

```bash
git branch -m new-name
```

---

## 6. 与远程同步：fetch / pull / push

**场景：** 只想看看远程有什么更新，先不合并。

```bash
git fetch origin
git log HEAD..origin/main --oneline
git diff HEAD...origin/main
```

**场景：** 把远程改动拉到本地当前分支。

```bash
# 默认：fetch + merge
git pull

# 等价明确写法
git pull origin main

# 用 rebase 方式更新（历史更线性）
git pull --rebase origin main
```

**场景：** 推送本地提交。

```bash
# 首次推送并设置上游
git push -u origin feature/login

# 之后同一分支
git push

# 推送到指定远程分支
git push origin main
```

**场景：** 远程已更新，普通 push 被拒绝。

```bash
git fetch origin
git rebase origin/main
# 或
git pull --rebase
git push
```

**场景：** 需要强推（**危险**，仅限你自己的功能分支，且团队允许）。

```bash
git push --force-with-lease
```

> 优先 `--force-with-lease`，比 `--force` 更安全：若远程有你不知道的新提交会拒绝覆盖。

---

## 7. 合并 merge 与变基 rebase

**场景：** 把 `feature` 合进 `main`（保留合并提交）。

```bash
git switch main
git pull origin main
git merge feature/login
git push origin main
```

**场景：** 把功能分支变基到最新 `main`（历史更干净）。

```bash
git switch feature/login
git fetch origin
git rebase origin/main
# 解决冲突后：
#   git add <file>
#   git rebase --continue
# 放弃变基：
#   git rebase --abort
git push --force-with-lease
```

**场景：** 合并时只想快进。

```bash
git merge --ff-only feature/login
```

**场景：** 合并但不产生合并提交（仅快进时成功）。

```bash
git merge --ff-only <branch>
```

**如何选择：**
- 共享的 `main`/`develop`：通常用 `merge`
- 个人功能分支更新：常用 `rebase` 后再 push
- 已推送且多人共用的分支：避免随意 rebase

---

## 8. 撤销、回退与恢复

### 8.1 丢弃工作区未提交改动

**场景：** 某个文件改乱了，想恢复成上次提交的样子。

```bash
git restore <file>
# 旧写法
git checkout -- <file>
```

**场景：** 丢弃所有未提交的跟踪文件改动（**危险**）。

```bash
git restore .
```

### 8.2 取消暂存

**场景：** `git add` 多了，想从暂存区拿下来（保留文件内容）。

```bash
git restore --staged <file>
# 旧写法
git reset HEAD <file>
```

### 8.3 撤销已提交的改动

**场景：** 最近一次提交有问题，想彻底取消这次提交，但保留改动在工作区。

```bash
git reset --soft HEAD~1
```

**场景：** 取消最近一次提交，改动回到未暂存状态。

```bash
git reset --mixed HEAD~1
# 默认就是 --mixed
git reset HEAD~1
```

**场景：** 取消最近一次提交，并丢弃改动（**危险**）。

```bash
git reset --hard HEAD~1
```

**场景：** 已经 push 到共享分支，不能改历史，用新提交反向撤销。

```bash
git revert <commit>
git revert HEAD
git push
```

**场景：** 回到某个旧提交（仅本地移动 HEAD）。

```bash
git reset --hard <commit>
```

---

## 9. 暂存改动 stash

**场景：** 改到一半要切分支，但不想提交。

```bash
git stash push -m "wip: login form"
git stash                # 等价简写
git switch main
# ... 做别的事
git switch feature/login
git stash list
git stash pop            # 取出并删除该条 stash
# 或
git stash apply stash@{0}  # 取出但保留 stash 记录
```

**场景：** 连未跟踪的新文件也要一起暂存。

```bash
git stash push -u -m "include untracked"
```

**场景：** 删掉某条/全部 stash。

```bash
git stash drop stash@{0}
git stash clear
```

---

## 10. 解决合并冲突

**场景：** `merge` / `rebase` / `pull` 时出现冲突。

```bash
# 1) 查看冲突文件
git status

# 2) 打开文件，搜索冲突标记：
#    <<<<<<< HEAD
#    =======
#    >>>>>>> other-branch
#    手动改成最终内容并删掉标记

# 3) 标记已解决
git add <file>

# 4a) 若是 merge / pull
git commit
# （有时 Git 会自动打开合并提交说明）

# 4b) 若是 rebase
git rebase --continue

# 放弃本次合并/变基
git merge --abort
git rebase --abort
```

**场景：** 用可视化工具解决冲突。

```bash
git mergetool
```

---

## 11. 改写最近提交

**场景：** 交互式整理最近若干提交（压缩、改说明、调序）。

```bash
git rebase -i HEAD~3
```

在编辑器中常见操作：
- `pick`：保留
- `reword`：改提交说明
- `edit`：停下来改内容
- `squash` / `fix`：并入上一个提交

完成后若已推送过：

```bash
git push --force-with-lease
```

**场景：** 把多个「WIP」提交压成一个。

```bash
git rebase -i origin/main
# 将除第一条外的提交改为 squash/fix
```

---

## 12. 挑选提交 cherry-pick

**场景：** 只要另一个分支里的某一次（或几次）提交，不要整支合并。

```bash
git switch main
git cherry-pick <commit>
git cherry-pick <commit1> <commit2>
git cherry-pick A^..B          # 一段范围（含 B，不含 A 的父）

# 冲突时
git add <file>
git cherry-pick --continue
# 或放弃
git cherry-pick --abort
```

---

## 13. 标签与版本发布

**场景：** 给当前提交打版本号。

```bash
# 轻量标签
git tag v1.0.0

# 附注标签（推荐发布用）
git tag -a v1.0.0 -m "Release 1.0.0"

# 给历史提交打标签
git tag -a v0.9.0 <commit> -m "Hotfix tag"

# 查看
git tag
git show v1.0.0

# 推送标签
git push origin v1.0.0
git push origin --tags

# 删除本地/远程标签
git tag -d v1.0.0
git push origin --delete v1.0.0
```

---

## 14. 搜索代码与提交

**场景：** 在仓库里搜字符串。

```bash
git grep "TODO"
git grep -n "functionName"
git grep "api_key" $(git rev-list --all)   # 全历史搜索（较慢）
```

**场景：** 谁改了这行？何时引入的 bug？

```bash
git blame <file>
git blame -L 20,40 <file>

# 二分查找引入问题的提交
git bisect start
git bisect bad                # 当前是坏的
git bisect good v1.2.0        # 某个已知好的点
# 按提示切换提交，每次标记：
git bisect good
git bisect bad
git bisect reset              # 结束
```

---

## 15. 清理无用文件

**场景：** 编译产物、临时文件很多，想删未跟踪文件。

```bash
# 先预览（强烈建议）
git clean -nd
git clean -ndX               # 只预览被 ignore 的文件

# 删除未跟踪文件和目录（危险）
git clean -fd

# 连 ignored 文件一起删（更危险，如删 node_modules）
git clean -fdx
```

**场景：** 仓库变大，做一次本地清理优化。

```bash
git gc
git maintenance run
```

---

## 16. 忽略文件 .gitignore

**场景：** 不想提交依赖、构建产物、密钥等。

在仓库根目录创建 `.gitignore`：

```gitignore
node_modules/
dist/
build/
.env
*.log
.DS_Store
```

```bash
git add .gitignore
git commit -m "Add gitignore"
```

**场景：** 文件已经被跟踪了，现在才写进 `.gitignore`。

```bash
git rm --cached <file>
git rm -r --cached node_modules/
git add .gitignore
git commit -m "Stop tracking ignored files"
```

**场景：** 检查某个路径为何被忽略/未被忽略。

```bash
git check-ignore -v <file>
```

---

## 17. 误操作找回（reflog）

**场景：** 误 `reset --hard`、删错分支、rebase 丢了提交。

```bash
git reflog
# 找到误操作前的 HEAD 记录，例如 HEAD@{3}
git show HEAD@{3}
git reset --hard HEAD@{3}
# 或新建分支保住那个状态
git switch -c recover-work HEAD@{3}
```

**场景：** 看某个引用的历史移动。

```bash
git reflog show main
```

> reflog 默认本地保留一段时间，尽早找回。

---

## 18. 多人协作常见流程

**场景：** 标准功能开发（fork/共享仓库都适用的主干流程）。

```bash
git switch main
git pull origin main
git switch -c feature/add-payment

# ... 开发、多次提交 ...
git add .
git commit -m "Add payment form"
git push -u origin feature/add-payment

# 在 GitHub/GitLab 上开 Pull Request / Merge Request
# 评审通过后合并；本地同步：
git switch main
git pull origin main
git branch -d feature/add-payment
```

**场景：** PR 评审期间 `main` 前进了，需要更新你的分支。

```bash
git switch feature/add-payment
git fetch origin
git rebase origin/main
# 或：git merge origin/main
git push --force-with-lease
```

**场景：** 同步别人刚合并的代码。

```bash
git switch main
git pull origin main
```

---

## 19. 紧急线上修复 hotfix

**场景：** `main` 有严重 bug，需要立刻修并发布。

```bash
git switch main
git pull origin main
git switch -c hotfix/null-crash

# 修复、测试
git add <file>
git commit -m "Fix null crash in checkout"
git push -u origin hotfix/null-crash

# 合并进 main（经 PR 或直接）
git switch main
git merge hotfix/null-crash
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git push origin main
git push origin v1.0.1

# 若还有 develop/release 分支，记得一并合并或 cherry-pick
```

---

## 20. 子模块常见操作

**场景：** 添加子模块。

```bash
git submodule add https://github.com/org/lib.git libs/lib
git commit -m "Add lib submodule"
```

**场景：** 克隆含有子模块的仓库。

```bash
git clone --recurse-submodules https://github.com/org/repo.git
# 若已经普通克隆了：
git submodule update --init --recursive
```

**场景：** 更新子模块到远程最新。

```bash
git submodule update --remote --merge
git add libs/lib
git commit -m "Bump lib submodule"
```

---

## 21. 远程仓库管理

**场景：** 查看、添加、改名、删除远程。

```bash
git remote -v
git remote add origin https://github.com/org/repo.git
git remote add upstream https://github.com/upstream/repo.git
git remote rename origin old-origin
git remote remove old-origin
git remote set-url origin git@github.com:org/repo.git
```

**场景：** fork 工作流：同步上游。

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

---

## 22. 实用一句话速查

| 我想做的事 | 命令 |
| --- | --- |
| 当前状态 | `git status` |
| 看未暂存差异 | `git diff` |
| 看已暂存差异 | `git diff --staged` |
| 暂存文件 | `git add <file>` |
| 提交 | `git commit -m "msg"` |
| 拉远程 | `git pull` |
| 推送 | `git push` |
| 新分支 | `git switch -c <branch>` |
| 切换分支 | `git switch <branch>` |
| 临时保存改动 | `git stash -u` |
| 恢复文件 | `git restore <file>` |
| 取消暂存 | `git restore --staged <file>` |
| 撤销已推送提交 | `git revert <commit>` |
| 本地回退提交（危险） | `git reset --hard <commit>` |
| 找回丢失提交 | `git reflog` |
| 图形化历史 | `git log --oneline --graph --decorate --all` |
| 打标签 | `git tag -a v1.0.0 -m "msg"` |
| 预览将删除的未跟踪文件 | `git clean -nd` |

---

## 安全提醒（请记住）

1. `git reset --hard`、`git clean -fdx`、`git push --force` 可能丢数据，执行前先 `git status` / `git stash` / 建备份分支。
2. 已推送到共享分支的历史，优先用 `git revert`，不要强推改写。
3. 不确定时：`git switch -c backup-$(date +%Y%m%d)` 先留一条退路，再用 `git reflog` 保底。
