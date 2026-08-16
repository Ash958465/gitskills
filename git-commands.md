# Git 命令分类清单（git-commands.md）

本文件已对照本机 `git help -a` / `git help -av` 核对：**命令完整**。

按 Git 官方类型分成多个「窗口」。每个窗口先说明用途，再逐条列出命令及简短功能说明。

查阅详情：`git help <command>` 或 `git help <topic>`。

---

## 总览

| 窗口 | 类型 | 用途一句话 |
| --- | --- | --- |
| 1 | Main Porcelain Commands | 面向日常开发者的高层命令。 |
| 2 | Ancillary Commands / Manipulators | 辅助类、会修改仓库状态的命令。 |
| 3 | Ancillary Commands / Interrogators | 辅助类、只读或诊断向的命令。 |
| 4 | Interacting with Others | 与邮件、补丁流、或其他版本控制系统（SVN、CVS、Perforce 等）交互的命令。 |
| 5 | Low-level Commands / Manipulators | 底层“管道”命令，直接创建或修改 Git 对象、索引与引用。 |
| 6 | Low-level Commands / Interrogators | 底层只读查询命令，用于检查对象内容、树、引用、合并基点等。 |
| 7 | Low-level Commands / Syncing Repositories | 实现仓库间对象传输与服务端协议的底层同步命令。 |
| 8 | Low-level Commands / Internal Helpers | 供 Git 自身或其他脚本调用的内部辅助工具，例如凭证、钩子、邮件解析、属性检查等。 |
| 9 | User-facing repository, command and file interfaces | 不是可执行子命令，而是用户需要理解的接口与约定文档（忽略规则、钩子、修订范围写法、仓库布局等）。 |
| 10 | Developer-facing file formats, protocols and other interfaces | 面向工具作者/开发者的文件格式与网络协议文档。 |
| 11 | External Commands | 扩展提供的外部命令（随环境变化）。 |
| 12 | Concept Guides | 概念指南文档（`git help -g`）。 |
| 13 | Synonyms / Internal | 同义或内部命令备注。 |

---

## 窗口 1：主命令（Main Porcelain）

**窗口用途：** 面向日常开发者的高层命令。用于初始化仓库、提交改动、查看历史、分支管理、远程同步、合并变基、撤销恢复等最常见操作。优先学习和使用本窗口中的命令。

### `git add`

将工作区文件内容加入暂存区（index）

### `git am`

从邮箱补丁序列应用提交

### `git archive`

从指定 tree 打包归档文件

### `git bisect`

用二分法定位引入问题的提交

### `git branch`

列出、创建或删除分支

### `git bundle`

把对象和引用打包成归档以便传递

### `git checkout`

切换分支，或恢复工作区文件

### `git cherry-pick`

把已有提交的改动应用到当前分支

### `git citool`

图形化提交工具（commit 的 GUI）

### `git clean`

删除工作区中未跟踪的文件

### `git clone`

克隆远程仓库到本地新目录

### `git commit`

把暂存区改动记录为一次提交

### `git describe`

基于可用引用给对象起可读名称

### `git diff`

显示提交之间、提交与工作区等差异

### `git fetch`

从其他仓库下载对象与引用

### `git format-patch`

生成用于邮件发送的补丁文件

### `git gc`

清理并优化本地仓库

### `git gitk`

Git 仓库图形化浏览器

### `git grep`

在已跟踪文件中按模式搜索行

### `git gui`

便携的 Git 图形界面

### `git init`

创建空仓库或重新初始化已有仓库

### `git log`

查看提交日志

### `git maintenance`

运行仓库数据维护优化任务

### `git merge`

合并两条或多条开发历史

### `git mv`

移动或重命名文件/目录/符号链接

### `git notes`

添加或查看对象备注（notes）

### `git pull`

拉取并与另一仓库/本地分支集成

### `git push`

推送本地引用及对象到远程

### `git range-diff`

比较两个提交区间的差异

### `git rebase`

把提交变基到另一个基点之上

### `git reset`

把当前 HEAD 重置到指定状态

### `git restore`

恢复工作区文件

### `git revert`

用新提交撤销某些已有提交

### `git rm`

从工作区与暂存区删除文件

### `git scalar`

管理大型 Git 仓库的工具

### `git shortlog`

汇总 `git log` 输出

### `git show`

显示各类 Git 对象内容

### `git sparse-checkout`

把工作区裁剪为跟踪文件的子集

### `git stash`

临时搁置脏工作区中的改动

### `git status`

显示工作区状态

### `git submodule`

初始化、更新或检查子模块

### `git switch`

切换分支

### `git tag`

创建、列出、删除或校验标签

### `git worktree`

管理多个工作树

---

## 窗口 2：辅助命令 · 状态修改（Ancillary Manipulators）

**窗口用途：** 辅助类、会修改仓库状态的命令。用于配置、远程管理、仓库维护、历史改写、冲突解决工具等，不属于每天最高频，但对仓库治理很重要。

### `git config`

读取或设置仓库/全局配置

### `git fast-export`

导出 Git 数据

### `git fast-import`

快速导入 Git 数据的后端

### `git filter-branch`

改写分支历史

### `git mergetool`

启动合并冲突解决工具

### `git pack-refs`

打包 heads/tags 以提升访问效率

### `git prune`

清理对象库中不可达对象

### `git reflog`

管理引用日志（reflog）

### `git remote`

管理已跟踪的远程仓库集合

### `git repack`

重新打包仓库中的松散对象

### `git replace`

创建/列出/删除用于替换对象的引用

---

## 窗口 3：辅助命令 · 查询检查（Ancillary Interrogators）

**窗口用途：** 辅助类、只读或诊断向的命令。用于查看责任归属、校验对象完整性、诊断问题、比对差异工具、查看帮助与版本信息。

### `git annotate`

按行标注提交信息（类似 blame）

### `git blame`

显示每行最后修改的版本与作者

### `git bugreport`

收集用于提交缺陷报告的信息

### `git count-objects`

统计松散对象数量及磁盘占用

### `git diagnose`

生成诊断信息压缩包

### `git difftool`

用常见 diff 工具查看差异

### `git fsck`

校验对象库连通性与有效性

### `git gitweb`

Git Web 前端界面

### `git help`

显示 Git 帮助信息

### `git instaweb`

立刻用 gitweb 浏览当前仓库

### `git merge-tree`

在不改动索引/工作区的情况下执行合并

### `git rerere`

复用已记录的冲突解决结果

### `git show-branch`

显示分支及其提交

### `git verify-commit`

校验提交的 GPG 签名

### `git verify-tag`

校验标签的 GPG 签名

### `git version`

显示 Git 版本信息

### `git whatchanged`

显示带差异的提交日志

---

## 窗口 4：与其他系统交互（Interacting with Others）

**窗口用途：** 与邮件、补丁流、或其他版本控制系统（SVN、CVS、Perforce 等）交互的命令。日常纯 Git 协作中较少使用，迁移或邮件补丁工作流时需要。

### `git archimport`

把 GNU Arch 仓库导入 Git

### `git cvsexportcommit`

把单次提交导出到 CVS checkout

### `git cvsimport`

从 CVS 抢救/导入数据到 Git

### `git cvsserver`

Git 的 CVS 服务器模拟器

### `git imap-send`

把补丁集合从标准输入发到 IMAP 文件夹

### `git p4`

与 Perforce 双向导入/提交

### `git quiltimport`

把 quilt 补丁集应用到当前分支

### `git request-pull`

生成待合并变更摘要（请求拉取）

### `git send-email`

把补丁集合作为邮件发送

### `git svn`

在 Subversion 与 Git 之间双向操作

---

## 窗口 5：底层命令 · 对象操作（Plumbing Manipulators）

**窗口用途：** 底层“管道”命令，直接创建或修改 Git 对象、索引与引用。通常由脚本或高层命令内部调用；手动使用时需清楚对象模型，避免破坏仓库。

### `git apply`

把补丁应用到文件和/或暂存区

### `git checkout-index`

把暂存区文件拷贝到工作区

### `git commit-graph`

写入并校验 commit-graph 文件

### `git commit-tree`

创建新的 commit 对象

### `git hash-object`

计算对象 ID，可选写入对象库

### `git index-pack`

为已有 pack 构建索引文件

### `git merge-file`

执行三方文件合并

### `git merge-index`

对需要合并的文件执行合并

### `git mktag`

创建带额外校验的 tag 对象

### `git mktree`

根据 ls-tree 文本构建 tree 对象

### `git multi-pack-index`

写入并校验 multi-pack-index

### `git pack-objects`

创建对象的 packed 归档

### `git prune-packed`

删除已在 pack 中的多余松散对象

### `git read-tree`

把 tree 信息读入暂存区

### `git symbolic-ref`

读取、修改或删除符号引用

### `git unpack-objects`

从 packed 归档解包对象

### `git update-index`

把工作区文件内容登记到暂存区

### `git update-ref`

安全更新引用中保存的对象名

### `git write-tree`

根据当前暂存区创建 tree 对象

---

## 窗口 6：底层命令 · 对象查询（Plumbing Interrogators）

**窗口用途：** 底层只读查询命令，用于检查对象内容、树、引用、合并基点等。适合调试、脚本化分析与理解 Git 内部结构。

### `git cat-file`

提供仓库对象的内容或详情

### `git cherry`

找出尚未应用到上游的提交

### `git diff-files`

比较工作区与暂存区文件

### `git diff-index`

比较某个 tree 与工作区或暂存区

### `git diff-tree`

比较两个 tree 中 blob 的内容与模式

### `git for-each-ref`

输出每个引用的信息

### `git for-each-repo`

在一组仓库上运行 Git 命令

### `git get-tar-commit-id`

从 git-archive 归档中提取提交 ID

### `git ls-files`

显示暂存区与工作区文件信息

### `git ls-remote`

列出远程仓库中的引用

### `git ls-tree`

列出 tree 对象内容

### `git merge-base`

查找合适的共同祖先（合并基点）

### `git name-rev`

为给定修订查找符号名

### `git pack-redundant`

找出冗余的 pack 文件

### `git rev-list`

按逆时间顺序列出 commit 对象

### `git rev-parse`

解析并整理修订/参数

### `git show-index`

显示 packed 归档索引

### `git show-ref`

列出本地仓库引用

### `git unpack-file`

把 blob 内容写入临时文件

### `git var`

显示 Git 逻辑变量

### `git verify-pack`

校验 packed Git 归档

---

## 窗口 7：底层命令 · 仓库同步（Syncing Repositories）

**窗口用途：** 实现仓库间对象传输与服务端协议的底层同步命令。普通开发者日常用 fetch/pull/push 即可；搭建 Git 服务或排查传输问题时才会直接用到。

### `git daemon`

简易 Git 仓库服务端

### `git fetch-pack`

从另一仓库接收缺失对象

### `git http-backend`

Git over HTTP 的服务端实现

### `git send-pack`

通过 Git 协议向另一仓库推送对象

### `git update-server-info`

更新辅助信息文件以支持 dumb 服务器

---

## 窗口 8：底层命令 · 内部辅助（Internal Helpers）

**窗口用途：** 供 Git 自身或其他脚本调用的内部辅助工具，例如凭证、钩子、邮件解析、属性检查等。一般不作为日常手工工作流入口。

### `git check-attr`

显示 gitattributes 信息

### `git check-ignore`

调试 gitignore / exclude

### `git check-mailmap`

显示联系人规范姓名与邮箱

### `git check-ref-format`

检查引用名是否合法

### `git column`

按列显示数据

### `git credential`

检索与存储用户凭证

### `git credential-cache`

在内存中临时保存密码的助手

### `git credential-store`

在磁盘上存储凭证的助手

### `git fmt-merge-msg`

生成合并提交说明

### `git hook`

运行 git hooks

### `git interpret-trailers`

添加或解析提交说明中的结构化 trailer

### `git mailinfo`

从单封邮件提取补丁与作者信息

### `git mailsplit`

简单的 UNIX mbox 拆分工具

### `git merge-one-file`

配合 git-merge-index 的标准合并助手

### `git patch-id`

计算补丁的唯一 ID

### `git sh-i18n`

Shell 脚本用的 Git i18n 设置代码

### `git sh-setup`

Git shell 脚本公共初始化代码

### `git stripspace`

去除不必要空白

---

## 窗口 9：用户向接口文档（User-facing Interfaces）

**窗口用途：** 不是可执行子命令，而是用户需要理解的接口与约定文档（忽略规则、钩子、修订范围写法、仓库布局等）。用 `git help <topic>` 阅读。

### `attributes`

按路径定义属性

### `cli`

Git 命令行接口与约定

### `hooks`

Git 使用的钩子

### `ignore`

指定故意不跟踪的文件

### `mailmap`

映射作者/提交者姓名与邮箱

### `modules`

定义子模块属性

### `repository-layout`

Git 仓库布局

### `revisions`

指定修订与修订范围

---

## 窗口 10：开发者向格式与协议（Developer-facing Interfaces）

**窗口用途：** 面向工具作者/开发者的文件格式与网络协议文档。用于实现兼容 Git 的工具或深入理解 pack、index、协议细节。用 `git help <topic>` 阅读。

### `format-bundle`

bundle 文件格式

### `format-chunk`

基于 chunk 的文件格式

### `format-commit-graph`

commit-graph 格式

### `format-index`

Git index 格式

### `format-pack`

Git pack 格式

### `format-signature`

Git 加密签名格式

### `protocol-capabilities`

协议 v0/v1 capabilities

### `protocol-common`

多种协议的共性

### `protocol-http`

基于 HTTP 的 Git 协议

### `protocol-pack`

pack 如何在线路上传输

### `protocol-v2`

Git 线路协议第 2 版

---

## 窗口 11：外部命令（External Commands）

**窗口用途：** 由已安装扩展提供的 `git-*` 外部命令，不同机器可能不同。本环境检测到的示例如下。

### `git lfs`

Git 大文件存储扩展（需安装 git-lfs）

---

## 窗口 12：概念指南（Concept Guides）

**窗口用途：** 概念与教程类文档，不是可执行子命令。阅读：`git help <guide>`。

### `core-tutorial`

面向开发者的 Git 核心教程

### `credentials`

如何向 Git 提供用户名和密码

### `cvs-migration`

CVS 用户迁移到 Git

### `diffcore`

调整 diff 输出的细节

### `everyday`

日常 Git 的最小常用命令集

### `faq`

使用 Git 的常见问题

### `glossary`

Git 术语表

### `namespaces`

Git 命名空间

### `remote-helpers`

与远程仓库交互的辅助程序

### `submodules`

在一个仓库中挂载另一个仓库

### `tutorial`

Git 入门教程

### `tutorial-2`

Git 入门教程（第二部分）

### `workflows`

推荐工作流概览

---

## 窗口 13：同义 / 内部命令备注

**窗口用途：** 通常不出现在 `git help -a` 主列表，但实际存在或可调用的同义/内部命令，便于对照理解。

### `git stage`

`git add` 的同义词

### `git receive-pack` / `git upload-pack`

服务端 pack 协议相关辅助命令（push/fetch 底层会用到）。

### `git init-db`

与 `git init` 相关的较旧入口/同义路径。

---

## 完整性核对说明

- 对照来源：`git help -a`、`git help -av`、`git help -g`
- 结论：官方列出的主 porcelain / ancillary / plumbing / 接口文档主题均已收录到对应窗口
- 重新生成本地列表：

```bash
git help -a
git help -av
git help -g
```
