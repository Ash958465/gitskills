# Git 日常使用场景手册（git-daily-guide.md）

按「遇到什么问题 → 怎么做」编排。说明为中文，**命令保持英文**。

配套命令分类清单：`git-commands.md`。

> 约定：`<file>`、`<branch>`、`<url>`、`<commit>` 为占位符。  
> 标注 **危险** 的操作可能丢数据，执行前先看 `git status`，必要时先建备份分支。

---

## 目录

0. [总流程图（先看这里）](#0-总流程图先看这里)
1. [首次配置](#1-首次配置)
2. [创建或克隆仓库](#2-创建或克隆仓库)
3. [日常改代码并提交](#3-日常改代码并提交)
4. [查看状态、差异与历史](#4-查看状态差异与历史)
5. [分支：创建、切换、删除、重命名](#5-分支创建切换删除重命名)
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
18. [多人协作与 PR 流程](#18-多人协作与-pr-流程)
19. [紧急线上修复 hotfix](#19-紧急线上修复-hotfix)
20. [子模块常见操作](#20-子模块常见操作)
21. [远程仓库管理 / fork 同步](#21-远程仓库管理--fork-同步)
22. [补充日常场景（易漏）](#22-补充日常场景易漏)
23. [实用一句话速查](#23-实用一句话速查)

---

## 0. 总流程图（先看这里）

### 0.1 日常开发主路径

```mermaid
flowchart TD
    A[开始一天的工作] --> B{本地已有仓库?}
    B -->|否| C[git clone 或 git init]
    B -->|是| D[git switch main]
    C --> D
    D --> E[git pull]
    E --> F[git switch -c feature/xxx]
    F --> G[改代码]
    G --> H[git status / git diff]
    H --> I[git add]
    I --> J[git commit]
    J --> K{还要继续改?}
    K -->|是| G
    K -->|否| L[git push -u origin feature/xxx]
    L --> M[开 PR / 等评审]
    M --> N{有冲突或需更新?}
    N -->|是| O[git fetch + rebase/merge]
    O --> P[解决冲突]
    P --> L
    N -->|否| Q[合并进 main]
    Q --> R[git switch main + git pull]
    R --> S[结束 / 删本地功能分支]
```

### 0.2 遇到问题时怎么选操作

```mermaid
flowchart TD
    A[我遇到了什么?] --> B{改动提交了吗?}
    B -->|还没提交| C{想保留改动?}
    C -->|保留并稍后再做| D[git stash]
    C -->|不要了| E[git restore / git clean]
    C -->|准备提交| F[git add + git commit]
    B -->|已提交未 push| G{想怎么处理?}
    G -->|改说明/补文件| H[git commit --amend]
    G -->|取消提交保留改动| I[git reset HEAD~1]
    G -->|完全丢掉| J[git reset --hard HEAD~1]
    B -->|已 push| K{能否改历史?}
    K -->|共享分支不要改| L[git revert]
    K -->|仅自己的功能分支| M[改完后 git push --force-with-lease]
```

---

## 1. 首次配置

**场景：** 第一次在这台机器用 Git。

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false

git config --list
git config --global --list

# 仅当前仓库
git config user.email "work@company.com"
```

**场景：** 设置常用别名。

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --decorate --all"
```

**场景：** 配置凭证（HTTPS 反复输密码时）。

```bash
git config --global credential.helper cache
# 或长期存储（注意机器安全性）
git config --global credential.helper store
```

---

## 2. 创建或克隆仓库

```mermaid
flowchart LR
    A[没有本地代码] --> B{远程已有仓库?}
    B -->|有| C[git clone url]
    B -->|无| D[mkdir + git init]
    D --> E[git remote add origin url]
    E --> F[git add + git commit]
    F --> G[git push -u origin main]
    C --> H[cd 进目录开始开发]
```

**场景：** 本地新建项目。

```bash
mkdir my-project && cd my-project
git init
echo "# my-project" > README.md
git add README.md
git commit -m "Initial commit"
```

**场景：** 克隆远程项目。

```bash
git clone https://github.com/org/repo.git
cd repo
git clone https://github.com/org/repo.git my-folder
git clone --depth 1 https://github.com/org/repo.git
```

**场景：** 本地已有目录，关联空远程。

```bash
git remote add origin https://github.com/org/repo.git
git push -u origin main
```

---

## 3. 日常改代码并提交

```mermaid
flowchart TD
    A[修改文件] --> B[git status]
    B --> C[git diff]
    C --> D[git add 文件或 -p]
    D --> E[git diff --staged]
    E --> F[git commit -m 说明]
    F --> G{还要改?}
    G -->|是| A
    G -->|否| H[准备 push / 开 PR]
```

```bash
git status
git diff
git diff --staged

git add <file>
git add src/
git add -p
git add .

git commit -m "Fix login validation"
git commit
```

**场景：** 刚提交完漏文件 / 说明写错（**尚未 push**）。

```bash
git add forgotten.py
git commit --amend --no-edit
git commit --amend -m "Correct commit message"
```

> 已 push 的共享分支不要随意 amend。

---

## 4. 查看状态、差异与历史

```bash
git status
git status -sb
git branch -vv

git diff
git diff --staged
git diff HEAD
git diff main...feature
git diff commit1 commit2

git log
git log --oneline
git log --oneline --graph --decorate --all
git log -5
git log --author="Alice"
git log --since="2 weeks ago"
git log -- <file>
git log -p -- <file>
git show <commit>
git show HEAD
```

**场景：** 比较本地分支和远程跟踪分支。

```bash
git fetch
git log HEAD..origin/main --oneline
git diff HEAD...origin/main
```

---

## 5. 分支：创建、切换、删除、重命名

```mermaid
flowchart TD
    A[在 main 上] --> B[git pull]
    B --> C[git switch -c feature/xxx]
    C --> D[开发并提交]
    D --> E[git push -u origin feature/xxx]
    E --> F[PR 合并后]
    F --> G[git switch main]
    G --> H[git pull]
    H --> I[git branch -d feature/xxx]
```

```bash
git switch -c feature/login
git checkout -b feature/login

git fetch origin
git switch -c feature/login origin/main

git switch main
git switch -
git switch feature/login

git branch
git branch -r
git branch -a

git branch -d feature/login
git branch -D feature/login          # 危险：未合并也删
git push origin --delete feature/login

git branch -m new-name
```

**场景：** 有未提交改动导致无法切换分支。

```bash
git stash -u
git switch other-branch
git stash pop
```

---

## 6. 与远程同步：fetch / pull / push

```mermaid
flowchart TD
    A[需要远程最新代码] --> B{只看不合并?}
    B -->|是| C[git fetch]
    C --> D[git log / git diff 对比]
    B -->|否| E[git pull 或 git pull --rebase]
    E --> F{成功?}
    F -->|有冲突| G[按冲突流程解决]
    F -->|成功| H[继续开发]
    H --> I[git push]
    I --> J{被拒绝?}
    J -->|是| K[先 fetch/rebase 再 push]
    J -->|否| L[完成]
```

```bash
git fetch origin
git log HEAD..origin/main --oneline
git diff HEAD...origin/main

git pull
git pull origin main
git pull --rebase origin main

git push -u origin feature/login
git push
git push origin main

git fetch origin
git rebase origin/main
git push

git push --force-with-lease   # 危险：仅限自己的功能分支
```

**场景：** 提示 divergent branches（分叉了）。

```bash
git status
git pull --rebase
# 或合并方式
git pull --no-rebase
```

---

## 7. 合并 merge 与变基 rebase

```mermaid
flowchart TD
    A[功能分支要合进 main] --> B{团队偏好?}
    B -->|保留合并节点| C[switch main → merge feature]
    B -->|线性历史| D[在 feature 上 rebase main]
    D --> E[push --force-with-lease]
    E --> F[开 PR / merge]
    C --> F
    F --> G[main 上 pull 同步]
```

```bash
# merge
git switch main
git pull origin main
git merge feature/login
git push origin main

# rebase
git switch feature/login
git fetch origin
git rebase origin/main
# 冲突：git add <file> && git rebase --continue
# 放弃：git rebase --abort
git push --force-with-lease

git merge --ff-only feature/login
```

**如何选择：**
- 共享 `main`：多用 `merge`
- 个人功能分支更新：常用 `rebase`
- 已多人共用的分支：不要随意 rebase

---

## 8. 撤销、回退与恢复

```mermaid
flowchart TD
    A[想撤销] --> B{改动在哪?}
    B -->|工作区未 add| C[git restore 文件]
    B -->|已 add 未 commit| D[git restore --staged 文件]
    B -->|已 commit 未 push| E{还要文件内容?}
    E -->|要| F[git reset --soft/--mixed HEAD~1]
    E -->|不要| G[git reset --hard HEAD~1]
    B -->|已 push| H[git revert 提交]
```

```bash
# 丢弃工作区改动
git restore <file>
git checkout -- <file>
git restore .                 # 危险

# 取消暂存（保留内容）
git restore --staged <file>
git reset HEAD <file>

# 取消最近提交
git reset --soft HEAD~1       # 改动仍在暂存区
git reset HEAD~1              # 改动回工作区
git reset --hard HEAD~1       # 危险：改动丢弃

# 已推送：用新提交反向撤销
git revert <commit>
git revert HEAD
git push

git reset --hard <commit>     # 危险：本地指针硬回退
```

---

## 9. 暂存改动 stash

```bash
git stash push -m "wip: login form"
git stash
git switch main
# ...
git switch feature/login
git stash list
git stash pop
git stash apply stash@{0}

git stash push -u -m "include untracked"
git stash drop stash@{0}
git stash clear
```

**场景：** stash 弹出时发生冲突。

```bash
git status
# 手动改冲突文件
git add <file>
# stash pop 已尝试应用；必要时
git stash drop
```

---

## 10. 解决合并冲突

```mermaid
flowchart TD
    A[merge/rebase/pull 报冲突] --> B[git status 看冲突文件]
    B --> C[打开文件改掉冲突标记]
    C --> D[git add 文件]
    D --> E{当前是什么操作?}
    E -->|merge/pull| F[git commit]
    E -->|rebase| G[git rebase --continue]
    E -->|cherry-pick| H[git cherry-pick --continue]
    F --> I[完成]
    G --> I
    H --> I
    B --> J{不想继续?}
    J --> K[git merge --abort / rebase --abort / cherry-pick --abort]
```

```bash
git status
# 编辑文件，删除 <<<<<<< ======= >>>>>>> 标记
git add <file>

git commit                  # merge
git rebase --continue       # rebase
git cherry-pick --continue  # cherry-pick

git merge --abort
git rebase --abort
git cherry-pick --abort

git mergetool
```

---

## 11. 改写最近提交

```bash
git rebase -i HEAD~3
# pick / reword / edit / squash / fixup

git push --force-with-lease
```

**场景：** 多个 WIP 压成一个。

```bash
git rebase -i origin/main
# 除第一条外改为 squash 或 fixup
```

---

## 12. 挑选提交 cherry-pick

```bash
git switch main
git cherry-pick <commit>
git cherry-pick <commit1> <commit2>
git cherry-pick A^..B

git add <file>
git cherry-pick --continue
git cherry-pick --abort
```

---

## 13. 标签与版本发布

```mermaid
flowchart LR
    A[main 达到可发布状态] --> B[git tag -a vX.Y.Z -m 说明]
    B --> C[git push origin vX.Y.Z]
    C --> D[部署 / 发 Release 说明]
```

```bash
git tag v1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"
git tag -a v0.9.0 <commit> -m "Hotfix tag"

git tag
git show v1.0.0

git push origin v1.0.0
git push origin --tags

git tag -d v1.0.0
git push origin --delete v1.0.0
```

---

## 14. 搜索代码与提交

```bash
git grep "TODO"
git grep -n "functionName"

git blame <file>
git blame -L 20,40 <file>

git bisect start
git bisect bad
git bisect good v1.2.0
git bisect good
git bisect bad
git bisect reset
```

---

## 15. 清理无用文件

```bash
git clean -nd                 # 先预览
git clean -ndX
git clean -fd                 # 危险
git clean -fdx                # 更危险

git gc
git maintenance run
```

---

## 16. 忽略文件 .gitignore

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

# 已被跟踪后才忽略
git rm --cached <file>
git rm -r --cached node_modules/
git add .gitignore
git commit -m "Stop tracking ignored files"

git check-ignore -v <file>
```

---

## 17. 误操作找回（reflog）

```mermaid
flowchart TD
    A[误 reset / 丢提交 / 删错分支] --> B[git reflog]
    B --> C[找到误操作前的 HEAD@{n}]
    C --> D{怎么恢复?}
    D -->|当前分支直接回去| E[git reset --hard HEAD@{n}]
    D -->|先保住再看| F[git switch -c recover-work HEAD@{n}]
```

```bash
git reflog
git show HEAD@{3}
git reset --hard HEAD@{3}
git switch -c recover-work HEAD@{3}
git reflog show main
```

---

## 18. 多人协作与 PR 流程

```mermaid
flowchart TD
    A[git switch main + pull] --> B[git switch -c feature/xxx]
    B --> C[开发提交]
    C --> D[git push -u origin feature/xxx]
    D --> E[创建 Pull Request]
    E --> F{评审意见?}
    F -->|要改| G[继续提交并 push]
    G --> E
    F -->|main 已前进| H[fetch + rebase origin/main]
    H --> I[push --force-with-lease]
    I --> E
    F -->|通过| J[合并 PR]
    J --> K[本地 main pull 并删功能分支]
```

```bash
git switch main
git pull origin main
git switch -c feature/add-payment

git add .
git commit -m "Add payment form"
git push -u origin feature/add-payment
# 在 GitHub/GitLab 开 PR

git switch feature/add-payment
git fetch origin
git rebase origin/main
git push --force-with-lease

git switch main
git pull origin main
git branch -d feature/add-payment
```

---

## 19. 紧急线上修复 hotfix

```mermaid
flowchart TD
    A[线上严重 bug] --> B[switch main + pull]
    B --> C[switch -c hotfix/xxx]
    C --> D[修复并测试]
    D --> E[commit + push]
    E --> F[PR 合进 main]
    F --> G[打 tag 并 push tag]
    G --> H[如有 develop：合并或 cherry-pick]
```

```bash
git switch main
git pull origin main
git switch -c hotfix/null-crash

git add <file>
git commit -m "Fix null crash in checkout"
git push -u origin hotfix/null-crash

git switch main
git merge hotfix/null-crash
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git push origin main
git push origin v1.0.1
```

---

## 20. 子模块常见操作

```bash
git submodule add https://github.com/org/lib.git libs/lib
git commit -m "Add lib submodule"

git clone --recurse-submodules https://github.com/org/repo.git
git submodule update --init --recursive

git submodule update --remote --merge
git add libs/lib
git commit -m "Bump lib submodule"
```

---

## 21. 远程仓库管理 / fork 同步

```bash
git remote -v
git remote add origin https://github.com/org/repo.git
git remote add upstream https://github.com/upstream/repo.git
git remote rename origin old-origin
git remote remove old-origin
git remote set-url origin git@github.com:org/repo.git

# fork 同步上游
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

---

## 22. 补充日常场景（易漏）

### 22.1 文件重命名 / 移动

```bash
git mv old_name.py new_name.py
git mv src/a.py src/utils/a.py
git commit -m "Rename and move file"
```

### 22.2 只提交部分改动

```bash
git add -p
git commit -m "Commit only related hunks"
```

### 22.3 暂时跳过钩子（本地救急，慎用）

```bash
git commit --no-verify -m "Emergency commit"
```

### 22.4 进入 detached HEAD 后怎么处理

```bash
git status
# 若只是查看历史：回到分支
git switch main
# 若在游离态做了有用提交：新建分支保住
git switch -c recover-detached
```

### 22.5 恢复已删除的本地分支

```bash
git reflog
git branch recover-branch <commit>
```

### 22.6 查看某次提交改了哪些文件

```bash
git show --name-status <commit>
git diff --name-only <commit>^ <commit>
```

### 22.7 本地提交太多，推送前先整理

```bash
git rebase -i origin/main
git log --oneline origin/main..HEAD
git push
```

### 22.8 远端分支有了，本地要跟踪它

```bash
git fetch origin
git switch feature/from-remote
# 或
git switch -c feature/from-remote --track origin/feature/from-remote
```

### 22.9 比较两个分支差在哪

```bash
git log main..feature --oneline
git diff main...feature
git range-diff main...feature
```

### 22.10 工作区很乱，先备份再清理

```bash
git switch -c backup-$(date +%Y%m%d-%H%M)
git switch -
git status
git stash -u
# 或确认无用后
git clean -nd
```

### 22.11 同时在两个目录开发同一仓库（worktree）

```bash
git worktree add ../repo-hotfix hotfix/null-crash
cd ../repo-hotfix
# 做完后
git worktree remove ../repo-hotfix
```

### 22.12 提交后发现不该提交敏感文件

```bash
git rm --cached secrets.env
echo "secrets.env" >> .gitignore
git commit -m "Remove secrets from tracking"
# 若已 push：立刻轮换密钥，并考虑历史清理（需团队配合）
```

---

## 23. 实用一句话速查

| 我想做的事 | 命令 |
| --- | --- |
| 当前状态 | `git status` |
| 未暂存差异 | `git diff` |
| 已暂存差异 | `git diff --staged` |
| 暂存文件 | `git add <file>` |
| 提交 | `git commit -m "msg"` |
| 拉远程 | `git pull` |
| 推送 | `git push` |
| 新分支 | `git switch -c <branch>` |
| 切换分支 | `git switch <branch>` |
| 临时保存 | `git stash -u` |
| 恢复文件 | `git restore <file>` |
| 取消暂存 | `git restore --staged <file>` |
| 撤销已推送提交 | `git revert <commit>` |
| 本地硬回退 | `git reset --hard <commit>` |
| 找回丢失提交 | `git reflog` |
| 看分支图 | `git log --oneline --graph --decorate --all` |
| 打标签 | `git tag -a v1.0.0 -m "msg"` |
| 预览清理 | `git clean -nd` |
| 部分暂存 | `git add -p` |
| 重命名文件 | `git mv old new` |

---

## 场景覆盖自检

本手册已覆盖这些日常高频问题：

| 类别 | 是否覆盖 |
| --- | --- |
| 配置 / 别名 / 凭证 | 是 |
| 初始化与克隆 | 是 |
| add / commit / amend | 是 |
| status / diff / log | 是 |
| 分支增删改切 | 是 |
| fetch / pull / push / 分叉 | 是 |
| merge / rebase 选择 | 是 |
| restore / reset / revert | 是 |
| stash | 是 |
| 冲突处理 | 是 |
| 交互 rebase / squash | 是 |
| cherry-pick | 是 |
| tag 发布 | 是 |
| grep / blame / bisect | 是 |
| clean / gc | 是 |
| gitignore / 取消跟踪 | 是 |
| reflog 找回 | 是 |
| PR 协作 | 是 |
| hotfix | 是 |
| submodule | 是 |
| remote / fork 同步 | 是 |
| mv、add -p、detached HEAD、worktree、敏感文件 | 是 |

---

## 安全提醒

1. `git reset --hard`、`git clean -fdx`、`git push --force` 可能丢数据。  
2. 共享分支优先 `git revert`，不要强推改写历史。  
3. 不确定时先：`git switch -c backup-$(date +%Y%m%d)`，再用 `git reflog` 保底。
