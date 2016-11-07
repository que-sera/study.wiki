## Git 
- ソースコードなどの変更履歴を管理する、分散型のバーション管理システム
  - 分散型
    - ローカルの環境（自分のパソコン)から全ての変更履歴を含む完全なリポジトリの複製を作成
    - 各ローカル環境がリポジトリのサーバーとなれる
  - 以前（CVS、Subversion)
    - サーバー上の１つのリポジトリを利用者が共同で使用
    - 更新履歴がわかりづらい、ほかの人の更新を上書きしてしまうことあり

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

- よく使うコマンド
  - `git status`
    - リポジトリの状態を確認する
    - 追加・変更されたファイルやディレクトリの一覧表示
  - `git log`
    - ローカルリポジトリのコミット履歴を表示

## Github
- Gitの仕組みを利用しプログラムコードやデザインデーターを保存、公開できるようにしたWEBサービスの名称
- Gitのリモート部分を提供しているサービス

- 機能
  - Repository
    - プロジェクトに関するファイルをまとめて保管する単位
    - StudyというプロジェクトがここのRepository
    - 共有されていないRepositoryに書き込むことはできない
  - Pull
    - ほかのRepositoryから更新を取り込む
  - Branch
    - 作業目的ごとにつくられるコピー
  - Master Branch
    - コピーに対してオリジナル
    - コピー後に更新されたものをMaster Branchに反映する
  - Forking
    - 1つのプロジェクトが複数に分かれていくこと
    - 既存のRepositoryの複製
    - 複製したものをベースとし、自分の作業可能
  - Pull Request
    - オリジナルのRepository管理者に更新を依頼する
  - Merge
    - Forkし更新されたRepositoryをオリジナルに反映する

##　参照リンク
- [git -簡単ガイド](http://rogerdudler.github.io/git-guide/index.ja.html)
- [gitを使ったバーション管理システム](http://www.backlog.jp/git-guide/intro/intro1_1.html)
- [Githubの使い方【初心者向け】](http://techacademy.jp/magazine/6235)
- [GitとGithubの違いとは](https://blog.codecamp.jp/git-github)
- [Githubとは一体何か?](http://jp.techcrunch.com/2012/07/15/20120714what-exactly-is-github-anyway/)
- [Githubのforkとpull requestの使い方](http://cuaoar.jp/2013/03/github-fork-pull-request.html)