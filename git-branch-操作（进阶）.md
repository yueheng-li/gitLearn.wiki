# branch 操作
## git branch 表示branch一览

```
$ git branch
* master
*表示现在正在使用的branch
```

## git checkout -b  作成，并且切换到作成的branch
```
$ git checkout -b feature-A
Switched to a new branch 'feature-A'

$ git branch
* feature-A
  master

git checkout -b feature-A
↓
git branch feature-A
git checkout feature-A

```

修改README.md
```
## GIT tutorial
### first

- feature-A
```

修改后的文件commit
```
$ git add README.md
$ git commit -m "Add feature-A"
[feature-A ee2dbf2] Add feature-A
 1 file changed, 3 insertions(+), 1 deletion(-)

$ cat README.md
## GIT tutorial
### first

- feature-A
```


切换回master，查看README.md
```
$ git checkout master
Switched to branch 'master'
$ cat README.md
## GIT tutorial
### first

```

## git merge 合并分支代码
修改master/README.md
```
## GIT tutorial
### first

- master
```
```
$ git add README.md

$ git commit -m "Add master"
[master 68083a9] Add master
 1 file changed, 3 insertions(+), 1 deletion(-)

$ git diff master feature-A
diff --git a/README.md b/README.md
index 3bb34bb..b92ff7c 100644
--- a/README.md
+++ b/README.md
@@ -1,4 +1,4 @@
 ## GIT tutorial
 ### first

-- master
\ No newline at end of file
+- feature-A
\ No newline at end of file

$ git merge --no-ff feature-A
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```


合并后的README.md
```
## GIT tutorial
### first

<<<<<<< HEAD
- master
=======
- feature-A
>>>>>>> feature-A
```

手动merge文件冲突部分README.md
```
## GIT tutorial
### first

- master
- feature-A

$ git add README.md
$ git commit -m "merge master and feature-A"
[master 8eb64c4] merge master and feature-A
$ cat README.md
## GIT tutorial
### first

- master
- feature-A


```

## git log --graph 确认branch提交视图
```
$ git log --graph
*   commit 8eb64c464e8c0d23aad7a4d49de1cf0901994ec3 (HEAD -> master)
|\  Merge: 68083a9 ee2dbf2
| | Author: XXX
| | Date:   Tue Sep 26 10:15:41 2017 +0800
| |
| |     merge master and feature-A
| |
| * commit ee2dbf2eea08041cb5383248d5700065aa844738 (feature-A)
| | Author: XXX
| | Date:   Tue Sep 26 10:06:51 2017 +0800
| |
| |     Add feature-A
| |
* | commit 68083a9ac1667dd2ed24d2b1c317c08ced56153d
|/  Author: XXX
|   Date:   Tue Sep 26 10:14:04 2017 +0800
|
|       Add master
|
* commit c2e661155272c00b07284b90f7ae42788c4a9d36
| Author: XXX
| Date:   Tue Sep 26 09:07:54 2017 +0800
|
|     ### first
|
* commit da69c6235e0dc5bee881e7b0d2421f55ad10a64e
| Author: XXX
| Date:   Tue Sep 26 08:55:12 2017 +0800
|
|     modify add title
|     xxxx
|     yyyy
|
* commit dc43616268881c2756ad8f9973a484679774321f
  Author: XXX
  Date:   Tue Sep 26 08:51:50 2017 +0800

      first commit
```


## git reset 回复到历史版本
恢复到c2e661155272c00b07284b90f7ae42788c4a9d36版本
```
$ git reset --hard c2e661155272c00b07284b90f7ae42788c4a9d36
HEAD is now at c2e6611 ### first

$ git log --graph
* commit c2e661155272c00b07284b90f7ae42788c4a9d36 (HEAD -> master)
| Author: XXX
| Date:   Tue Sep 26 09:07:54 2017 +0800
|
|     ### first
|
* commit da69c6235e0dc5bee881e7b0d2421f55ad10a64e
| Author: XXX
| Date:   Tue Sep 26 08:55:12 2017 +0800
|
|     modify add title
|     xxxx
|     yyyy
|
* commit dc43616268881c2756ad8f9973a484679774321f
  Author: XXX
  Date:   Tue Sep 26 08:51:50 2017 +0800

      first commit

```

## 作成branch fix-B
