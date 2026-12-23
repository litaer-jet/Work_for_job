Git 命令速查（可直接复制）

适合 Windows + Git Bash + GitHub。

1. 查看仓库根目录

git rev-parse --show-toplevel

作用：查看当前 Git 仓库根目录。

2. 查看状态

git status

作用：查看修改、新增、删除、暂存情况。

简洁版：

git status --short

常见状态：

??  未跟踪
A   已添加到暂存区
M   已修改
D   已删除
R   已重命名/移动

3. 查看 Git 正在跟踪哪些文件

git ls-files

作用：查看已被 Git 管理的文件。

4. 查看未暂存的修改

git diff

指定文件：

git diff path/to/file

5. 预览 git add，不真正添加

git add -n path/to/file_or_folder

例如：

git add -n SKILL-PPT/

作用：先看 Git 准备加入哪些文件。

6. 添加一个文件

git add path/to/file

作用：把该文件当前修改放入下一次 commit 的暂存区。

7. 添加一个文件夹

git add path/to/folder/

例如：

git add SKILL-PPT/

作用：添加文件夹中未被 .gitignore 排除的内容。

8. 添加当前目录所有允许提交的修改

git add .

作用：添加当前目录及子目录全部未忽略的修改。

9. 查看已经暂存、准备 commit 的文件

git diff --staged --name-status

或：

git diff --cached --name-status

查看详细修改：

git diff --staged

10. 取消暂存

单个文件：

git restore --staged path/to/file

全部取消：

git restore --staged .

作用：取消 git add，不会删除本地文件修改。

11. Commit 到本地 Git

git commit -m "提交说明"

例如：

git commit -m "cpp: add device status exercise"

作用：把暂存区保存成一个新的本地版本节点。

12. 查看历史

git log --oneline --graph --decorate -10

查看所有分支：

git log --oneline --graph --decorate --all

13. 查看远程 GitHub 地址

git remote -v

14. 获取 GitHub 最新状态但不改本地代码

git fetch origin

15. 拉取并合并 GitHub 最新修改

git pull

16. Push 到 GitHub

git push

明确指定：

git push origin main

17. 查看分支和远程跟踪关系

git branch -vv

18. 创建保险分支

git branch backup-name

例如：

git branch backup-before-clean

19. 切换分支

git switch branch-name

例如：

git switch main

创建并切换：

git switch -c new-branch

20. 撤销最近一次本地 commit，但保留文件修改

git reset --mixed HEAD~1

回到远程 main，同时保留本地文件修改：

git fetch origin
git reset --mixed origin/main

不要随便使用：

git reset --hard

21. 从 Git 跟踪中移除，但保留电脑文件

单文件：

git rm --cached path/to/file

文件夹：

git rm -r --cached path/to/folder/

作用：

本地文件：保留
Git 跟踪：移除
Push 后 GitHub 当前版本：删除

22. 根据新的 .gitignore 重新建立 Git 跟踪

git rm -r --cached .
git add .

执行前先确认仓库根目录：

git rev-parse --show-toplevel

23. 删除一个被 Git 跟踪的文件

git rm path/to/file

然后：

git commit -m "remove obsolete file"

作用：删除本地文件并记录 Git 删除。

24. 查看某个文件历史

git log --oneline -- path/to/file

25. 查看某个 commit 修改了哪些文件

git show --name-status commit_id

26. 查看某个 commit 详细修改

git show commit_id

27. 检查文件为什么被 .gitignore 忽略

git check-ignore -v path/to/file

日常推荐流程

git status
git diff
git add -n path/to/file_or_folder
git add path/to/file_or_folder
git diff --staged --name-status
git diff --staged
git commit -m "说明这次完成了什么"
git log --oneline --graph --decorate -5
git push origin main

新增一个文件夹

git add -n Learning-for-job/exercises/cpp/day03_device_status/
git add Learning-for-job/exercises/cpp/day03_device_status/
git diff --staged --name-status
git commit -m "cpp: add device status exercise"
git push origin main

修改一个已有文件

git status --short
git diff Learning-for-job/exercises/cpp/day02_multifile/calculator.cpp
git add Learning-for-job/exercises/cpp/day02_multifile/calculator.cpp
git diff --staged
git commit -m "cpp: improve calculator implementation"
git push

推荐提交说明

cpp: ...
docs: ...
build: ...
fix: ...
jetson: ...
cuda: ...
ppt: ...
repo: ...

示例：

git commit -m "cpp: add multifile calculator exercise"
git commit -m "docs: update Git learning notes"
git commit -m "build: ignore CMake generated files"
git commit -m "ppt: add presentation materials"

Windows 的 LF / CRLF 警告

如果看到：

LF will be replaced by CRLF the next time Git touches it

这是换行符提示，不是 git add 失败。

查看配置：

git config --get core.autocrlf

Windows 常见：

git config --global core.autocrlf true

如果同一套代码会经常在 Windows 和 Linux / Jetson 间使用，后续更推荐用 .gitattributes 统一换行策略。

安全检查

危险操作前：

git status
git rev-parse --show-toplevel

创建保险分支：

git branch backup-before-change

现阶段不要随便执行：

git reset --hard
git clean -fd
rm -rf .git