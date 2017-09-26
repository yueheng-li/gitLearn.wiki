## git init 仓库的初期化

```
打开git bash（git bash安装（https://git-scm.com/downloads））
使用git init 命令，进行git的初期化
# 使用cd 进入你想放置代码的路径，然后新建git-tutorial文件件，进行初期化，成功之后，生成.git目录
$ cd D:/git/XXXXXXXXXXXXXXXXX/
$ mkdir git-tutorial
$ cd git-tutorial/
$ git init
Initialized empty Git repository in D:/git/XXXXXXXXXXXXXXXXX/git-tutorial/.git/
```

## git status 仓库状态确认
```
$ git status
On branch master
Initial commit
nothing to commit (create/copy files and use "git add" to track)

$ touch README.md
$ git status
On branch master
Initial commit
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
nothing added to commit but untracked files present (use "git add" to track)
```

## git add stage领域追加文件
```
$ git add README.md
$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   README.md
```

## git commit 记录仓库的历史
```
#-m 选项追加历史记录的message，不适用-m的时候，会打开一个文件，可以往文件中记入修改信息。
$ git commit -m "first commit"
[master (root-commit) dc43616] first commit
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 README.md


# commit后的状态确认
 $ git status
On branch master
nothing to commit, working tree clean
```

## git log 确认commit log 
```
$ git log
commit da69c6235e0dc5bee881e7b0d2421f55ad10a64e (HEAD -> master)
Author: XXX
Date:   Tue Sep 26 08:55:12 2017 +0800

    modify add title
    xxxx
    yyyy

commit dc43616268881c2756ad8f9973a484679774321f
Author: XXXX
Date:   Tue Sep 26 08:51:50 2017 +0800

    first commit

# git log (filename)
指定文件提交历史确认

#git log -p (filename)
commit的差分记录也表示
$ git log -p README.md
commit da69c6235e0dc5bee881e7b0d2421f55ad10a64e (HEAD -> master)
Author: xxxx
Date:   Tue Sep 26 08:55:12 2017 +0800

    modify add title
    xxxx
    yyyy

diff --git a/README.md b/README.md
index e69de29..1593231 100644
--- a/README.md
+++ b/README.md
@@ -0,0 +1 @@
+## GIT tutorial
\ No newline at end of file

commit dc43616268881c2756ad8f9973a484679774321f
Author: xxxx
Date:   Tue Sep 26 08:51:50 2017 +0800

    first commit

diff --git a/README.md b/README.md
new file mode 100644
index 0000000..e69de29
```


## git diff（确认变更差分）
```
README.md中追加 ### first

$  git diff
diff --git a/README.md b/README.md
index 1593231..5a151e5 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,2 @@
-## GIT tutorial
\ No newline at end of file
+## GIT tutorial
+### first
\ No newline at end of file
```
