## Git 
- ソースコードなどの変更履歴を管理する、分散型のバーション管理システム
  - 分散型
    - ローカルの環境（自分のパソコン)から全ての変更履歴を含む完全なリポジトリの複製を作成
    - 各ローカル環境がリポジトリのサーバーとなれる
  - 以前
    - サーバー上の１つのリポジトリを利用者が共同で使用
    - 更新履歴がわかりづらい、ほかの人の更新を上書きしてしまうことあり
- 

- ローカルリポジトリの構成
  - working directory
    - working directoryからstageへファイルへ実行
      - `git add <filename>`
      - `git add *`
  - Index (stage)
    - stageからHEADへ実行
      - `git commit -m 'Commit message'`
  - HEAD
    - ローカルリポジトリのHEADからリモートリポジトリへ実行
      - `git push origin master`

## Github
- Gitの仕組みを理容師プログラムコードやデザインデーターを保存、公開できるようにしたWEBサービスの名称

##　参照リンク
- [git -簡単ガイド](http://rogerdudler.github.io/git-guide/index.ja.html)
- [gitを使ったバーション管理システム](http://www.backlog.jp/git-guide/intro/intro1_1.html)