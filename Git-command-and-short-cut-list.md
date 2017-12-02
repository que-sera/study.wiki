## Command list


- `cd レポジトリ名`　ディレクトリ移動
```
~/Documents/sandbox/gittest$ cd ../../study
~/Documents/study$ 
```

- `mkdir　 ディレクトリ名` ディレクトリ作成
```
~/Documents/sandbox/gittest$ mkdir sample2
```
- ディレクトリがない場合
```
~/Documents/sandbox/gittest$ cd ../sandbox
-bash: cd: ../sandbox: No such file or directory
```

- ` git status`  変更されたファイルの一覧表示
```
~/Documents/sandbox/gittest$ git status
On branch master
Your branch is up-to-date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   test.txt
```

- `rm ファイル名` ファイルの削除
```
```

#### ``
```
```


####``
```
```


- `git diff` 変更された箇所を確認
```
~/Documents/sandbox/gittest$ git diff
diff --git a/test.txt b/test.txt
index 08cf7f1..8b5a697 100644
--- a/test.txt
+++ b/test.txt
@@ -1,3 +1 @@
 it is test to know how to use git and git hub
-1
-2https://github.com/que-sera/gittest.git
\ No newline at end of file
```

- `git add ファイル名 `　更新したファイルをstageへ追加
```
~/Documents/sandbox/gittest$ git add test.txt
```

- `git add --cached` stagingととHEADの差分表示
```
~/Documents/sandbox/gittest$ git diff --cached
diff --git a/.DS_Store b/.DS_Store
new file mode 100644
index 0000000..a70fa64
Binary files /dev/null and b/.DS_Store differ
diff --git a/test.txt b/test.txt
index 9daeafb..8b5a697 100644
--- a/test.txt
+++ b/test.txt
@@ -1 +1 @@
-test
+it is test to know how to use git and git hub
```

- `git commit -m 'message'` stagingからHEADへコミット
```
~/Documents/sandbox/gittest$ git commit -m 'Checking how to push'
[master 44c3021] Checking how to push
 2 files changed, 1 insertion(+), 1 deletion(-)
 create mode 100644 .DS_Store
```

- `git push origin master` リモートリポジトリへプッシュ
```
~/Documents/sandbox/gittest$ git push origin master
Counting objects: 6, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 839 bytes | 0 bytes/s, done.
Total 4 (delta 0), reused 0 (delta 0)
To https://github.com/que-sera/gittest.git
   828de86..44c3021  master -> master
```
- `ifconfig`
  - ipアドレスの確認

- `php -S ip address:port`
  - e.g. `php -S localhost:8080`
  - PHPビルトインWEBサーバー立ち上げ (終了時は`Ctrl-C`)
  - ローカル環境でPHPの動きを確認

- `pwd`
  - print working directory　作業中のディレクトリ確認

-----
## Short Cut

- Control+C
 - 
