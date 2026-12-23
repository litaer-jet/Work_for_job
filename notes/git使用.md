# Git 与 GitHub 使用速查

## 第一部分　常用命令

### 常用命令测试

| 命令 | 作用 |
| --- | --- |
| `git init` | 初始化本地仓库 |
| `git clone <地址>` | 下载远程仓库及其历史 |
| `git rev-parse --show-toplevel` | 查看仓库根目录 |
| `git status` | 查看文件状态和操作提示 |
| `git status -sb` | 简要查看分支和文件状态 |
| `git ls-files` | 列出已跟踪的文件 |

### 暂存与提交

| 命令 | 作用 |
| --- | --- |
| `git diff` | 查看已跟踪文件中尚未暂存的修改 |
| `git add -n -- <路径>` | 预览将要暂存的文件 |
| `git add -- <路径>` | 跟踪新文件，暂存指定文件或目录的当前变化 |
| `git add -p` | 逐块选择要暂存的修改 |
| `git add .` | 暂存当前目录树中的新增、修改和删除 |
| `git diff --staged --name-status` | 列出本次准备提交的文件及状态 |
| `git diff --staged` | 查看本次准备提交的具体内容 |
| `git restore --staged -- <路径>` | 取消暂存，保留工作区修改 |
| `git commit -m "提交说明"` | 把暂存区的全部变更提交到本地 |

### GitHub 同步

| 命令 | 作用 |
| --- | --- |
| `git remote -v` | 查看远程仓库地址 |
| `git remote add origin <地址>` | 将远程仓库命名为 origin |
| `git fetch origin` | 更新远程分支记录，保留当前工作区 |
| `git pull --ff-only` | 拉取更新，分支已分叉时停止 |
| `git push -u origin <分支>` | 推送分支并设置上游关联 |
| `git push` | 按默认配置推送本地提交 |
| `git log --oneline origin/main..HEAD` | 查看本地比远程 main 多出的提交 |
| `git log --oneline HEAD..origin/main` | 查看远程 main 比本地多出的提交 |

### 分支与临时保存

| 命令 | 作用 |
| --- | --- |
| `git branch -vv` | 查看分支及其上游关联 |
| `git branch <分支>` | 在当前提交创建分支 |
| `git switch <分支>` | 切换分支 |
| `git switch -c <分支>` | 创建并切换到新分支 |
| `git stash push -u` | 临时收起修改，包含未跟踪文件 |
| `git stash list` | 查看临时保存的记录 |
| `git stash pop` | 取回最近一次保存的修改，成功后移除记录 |

### 查询历史

| 命令 | 作用 |
| --- | --- |
| `git log --oneline -10` | 查看最近 10 次提交 |
| `git log --oneline --graph --decorate --all` | 查看各分支的提交关系图 |
| `git log --follow --oneline -- <文件>` | 追溯单个文件的历史，包括重命名前的记录 |
| `git show --name-status <提交号>` | 查看某次提交改动的文件清单 |
| `git show <提交号>` | 查看某次提交的详细修改 |
| `git show <提交号>:<文件路径>` | 查看旧版文件内容，路径从仓库根目录算起 |
| `git diff <提交号> HEAD -- <路径>` | 比较旧版本与当前提交的差异 |

### 恢复与撤销

| 命令 | 作用 |
| --- | --- |
| `git switch --detach <提交号>` | 临时切换到历史版本 |
| `git restore -- <路径>` | 从暂存区恢复文件，丢弃该路径未暂存的修改 |
| `git restore --source=<提交号> -- <路径>` | 用历史版本覆盖工作区中的指定文件或目录 |
| `git revert <提交号>` | 新建一次提交，抵消指定普通提交的改动 |
| `git reset --soft HEAD~1` | 撤销最近一次本地提交，保留暂存内容 |
| `git reset --mixed HEAD~1` | 撤销最近一次本地提交，修改留在工作区 |
| `git reflog` | 查看本地 HEAD 移动记录，查找误回退前的提交 |

### 删除与忽略

| 命令 | 作用 |
| --- | --- |
| `git rm -- <文件>` | 删除本地文件并暂存删除操作 |
| `git rm --cached -- <文件>` | 停止跟踪文件，保留本地副本 |
| `git rm -r --cached -- <目录>` | 停止跟踪整个目录，保留本地副本 |
| `git check-ignore -v -- <路径>` | 查看命中的忽略规则及其位置 |
| `git config --get core.autocrlf` | 查看换行符自动转换设置 |

---

## 第二部分　实际操作示例

以下示例在 [Work_for_job](https://github.com/litaer-jet/Work_for_job) 仓库根目录执行。本地 `main` 已关联 GitHub 的 `origin/main`。

### 1. 日常学习，更新一份笔记

**开始前**，确认当前分支为 `main`，工作区干净后拉取最新代码。

```bash
git status -sb
git pull --ff-only
```

**写完后**，查看修改，暂存这份笔记，检查本次提交的全部内容

```bash
git diff -- notes/git使用.md
git add -- notes/git使用.md
git diff --staged
```

**确认无误后**，提交到本地并推送到 GitHub。

```bash
git commit -m "docs: 整理 Git 命令和回溯示例"
git push
git status -sb
```

### 2. 新增一个 C++ 练习目录

先预览文件清单，确认没有混入编译产物。

```bash
git add -n -- practice/
git add -- practice/
git diff --staged --name-status
```

如果清单里多了一个已暂存的文件，可以单独取消暂存。

```bash
git restore --staged -- practice/main.exe
```

检查代码后提交。

```bash
git diff --staged
git commit -m "cpp: 添加指针练习"
git push
```

> Git 按文件跟踪。以后在目录里新建文件，或在暂存后继续改代码，都要再次执行 `git add` 才能提交最新内容。

### 3. 换电脑后从 GitHub 继续学习

在准备存放项目的父目录中执行一次克隆。

```bash
git clone https://github.com/litaer-jet/Work_for_job.git
cd Work_for_job
git branch -vv
```

以后在两台电脑间切换，离开前提交并推送，换机后先执行 `git pull --ff-only`。

### 4. 从 GitHub 找到历史版本

打开 [main 分支提交历史](https://github.com/litaer-jet/Work_for_job/commits/main/)，按日期或说明找到提交，复制提交号。只查一个文件时，可以打开该文件的 **History**。

下面用这份笔记的历史提交 `256d057` 举例。实际操作时换成你选中的提交号。

```bash
git fetch origin
git show 256d057:notes/git使用.md
```

想运行当时的整个项目，先确认工作区干净，再切换版本。

```bash
git switch --detach 256d057
```

查看完毕后回到主分支。

```bash
git switch main
```

### 5. 恢复一份旧笔记，再同步到 GitHub

**选内容正确的那次提交。** 先确认在已同步的 `main` 上，并保存好未提交的修改。恢复操作会覆盖目标文件。

```bash
git restore --source=256d057 -- notes/git使用.md
git diff -- notes/git使用.md
```

确认内容正确后，把恢复结果作为新版本推送。

```bash
git add -- notes/git使用.md
git commit -m "docs: 恢复旧版 Git 笔记"
git push
```

恢复整个目录时，把上述文件路径换成 `notes/`。旧版本里没有的已跟踪文件也会被移除。

### 6. 撤销已经推送的错误提交

**选引入错误的那次提交。** 假设已同步的 `main` 上最后一次普通提交有误，先核对其内容。

```bash
git show HEAD
```

确认后创建反向提交并推送。GitHub 会保留原提交和撤销记录。

```bash
git revert --no-edit HEAD
git push
```

如果错误出在更早的普通提交，将 `HEAD` 换成对应提交号。遇到冲突想退出时，执行 `git revert --abort`。

### 7. 整个项目恢复到旧版本

先确认工作区干净，且位于仓库根目录的 `main` 分支。创建备份分支，保留恢复前的提交位置。

```bash
git status -sb
git branch backup-before-restore
```

将已跟踪内容恢复到目标版本，同时更新暂存区。仔细检查新增和删除的文件。

```bash
git restore --source=256d057 --staged --worktree -- .
git diff --staged --stat
git diff --staged
```

确认后推送，其他电脑也能通过拉取获得恢复后的版本。

```bash
git commit -m "repo: 恢复项目到 256d057"
git push
```

### 8. 刚提交就发现漏了文件，还没推送

撤销最近一次本地提交，保留已暂存的内容，再补上漏掉的文件。

```bash
git reset --soft HEAD~1
git add -- notes/README.md
git diff --staged
git commit -m "docs: 更新 Git 笔记和目录"
git push
```
