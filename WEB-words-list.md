# WEB用語

## Index

- [コンピュータでのデータ表現](#コンピュータでのデータ表現)
- [コンピュータの仕組み](#コンピュータの仕組み)
- [インターネットの仕組み](#インターネットの仕組み)
- [WEBサイトの仕組み](#WEBサイトの仕組み)
- [WEB開発基礎知識](#WEB開発基礎知識)
- [WEBセキュリティ](#WEBセキュリティ)
- [WEBマーケティング](#WEBマーケティング)
− [ファイル種別](#ファイル種別)

-----

## コンピュータでのデータ表現

### 電気信号

- コンピュータの中は全て0と1 (電気信号on/off)
  - 0または1 = 2進法

### N進法

- 2進法
  - 0, 1, 10, 11, 100, 101
- 10進法
  - 0, 1, 2, 3, 4, 5
  - 普段私たちが使用
- 16進法
  - 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F
  - カラーコード表示に使用 (e.g. `#RRGGBB`)

### アナログ/デジタル

- アナログ
  - データ化されていない
  - 連続した値(自然界にある音、温度、光)
  - e.g. レコード

- デジタル
  - データ化したもの
  - 離散した値(コンピュータの世界にある)
  - e.g. CD

- デジタル化
  - 時間と値を規則的に切り取りデータ化
  - アナログ信号に対して、切り捨てや切り上げで対応
  - デジタル信号は壊れにくく、コンピュータ処理が簡単

-----

## コンピュータの仕組み

### ソフトウェア

- 目に見えないもの、思考的
- e.g.
  - OS: Windows, Linux
  - アプリケーション: ブラウザ, エディタ

### ハードウェア

- 目に見える、物質的
- e.g.
  - CPU: 演算装置
  - ハードディスク: 主要記録
  - メモリ: 補助記憶

-----

## インターネットの仕組み

### IPアドレス

- コンピュータの住所
  - 2進法(32桁)で表示
    - コンピュータ用
    - e.g. 00000000.00000000.00000000.0000001
  - 10進法(16桁)で表示
    - 人用
    - e.g. 192.23.23.111

### ネットワーク

- ネットワーク
  - 複数の回線が通信末端でつながり通信ができること

### クライアント・サーバ方式

- クライアント
  - サービスを利用する
  - 情報提供を受ける
- サーバ
  - サービスを提供する
  - 情報を提供する
  - e.g. WEBサーバ
    - WEBページを表示するためのデータファイルが保存
    - それらのデータファイルをブラウザに送信(提供)する
    - 画像データやHTMLファイルを保管
    - 通常のPCに対し、高性能CPU、高速ディスク、大容量メモリ
    - 通常のPCでもWEBサーバソフトをインストールするとWEBサーバとして利用可能

### URL

- e.g. http://www.aiueo.co.jp:80/kana/agyo.html
  - スキーム: `http://`, `https://`
  - ホスト名: `www.`
  - ドメイン名: `aiueo.co.jp`
    - トップレベルドメイン: `jp`, `org`, `co`
    - セカンドレベルドメイン: `co`, `go`, `eg`
    - 組織固有ドメイン: `aiueo`
  - ボート番号: `:80`
  - ディレクトリ: `/kana`
  - ファイル名: `agyo.html`

- ホスト＋ドメイン名 = IPアドレスになる
  - http://123.123.111.222/kana/agyo.html
  - メールアドレスでは
    - `aiueo@gmail.com` の `gmail.com` 部分

### ブラウザ

- インターネットでHPを閲覧するためのソフト
  - e.g. IE, Safari, Google Chrom, Fire Foxなど

### 参照リンク

国民のための情報セキュリティサイト  インターネットの仕組み
[2]:なんでものびるWEB  WEBサーバとは何か？WEBサイト運営者に必要な基礎知識
[3]:インターネットとかシロクマとか  WEBサイトの仕組みをやさしく解説してみる(1)
[4]:WEBで学ぶ情報処理概論  ドメインとは
[5]:デジタル回路入門(1)

[1]:http://www.soumu.go.jp/main_sosiki/joho_tsusin/security/basic/service/02.html
[2]:https://nandemo-nobiru.com/web-5118/
[3]:http://white-bear.info/archives/1843
[4]:http://www.infonet.co.jp/ueyama/ip/glossary/domain.html
[5]:https://www.renesas.com/ja-jp/support/technical-resources/engineer-school/digital-circuits-01-and-circuit-or-circuit-not-circuit.html

-----

## WEBサイトの仕組み

### サイトパーツ

- ファビコン
  - タブ部分に表示されるアイコン
- ヘッダー
  - HP上層の画像やHPの名前部分
  - 全ページに表示
- フッダー
  - HP下層部に表示
  - 全ページに表示
  - ヘッダーに戻る手間を省く
- ナビゲーション
  - 全ページに表示されるメニュー
  - 主要コンテンツ
- パンくず
  - ホーム>会社概要>事業内容>部門
  - ページ内のどこを閲覧しているかわかる
- フォーム
  - 問い合わせやアンケート、検索等の利用者が入力する部分

### 動き名

- ロールオーバー(マウスオーバー)
  - HP内の画像やテキストにカーソルを載せた際に色や画像が変わる仕様
- アラート
- アンカーリンク
  - クリックすると任意で指定したページ内へジャンプ

-----

## WEB開発基礎知識

### フロントエンド

- ユーザと直接データのやり取りを行う要素
- WEBブラウザ上で動作
- e.g. HTML, Java Script

### バックエンド

- ユーザから見えないところでデータ処理や保存など行う要素
- サーバ上で動作
- e.g. PHP, Java

### HTML

- Hyper Text Markup Language
- WEB上の文章を記述するためのマークアップ言語の一つ
- 文章の構造をつくる

### CSS

- Cascading Style Sheet
- WEBページのスタイルを指定するための言語
- 色づけやサイズ変更の装飾をおこなう

### マルチメディア

- いろいろな情報をデータ処理しひとまとめにして扱うこと
  - 画像
    - 赤、青、緑の3色の強さを調節し表現
  - 動画
  - 音声
    - 空気の振動を電圧の振動に変え\、電圧振動を数値化したもの
  - テキスト
  - データ
  - Flash

### 開発用語

- Directory
  - フォルダのこと / Folder

###参照リンク

[1]:HTMLクイックリファレンス  CSSの基本
[2]:THE WEB KANZAKI  30分HTML入門
[3]:Code部 「超」初心者のためにPHPとフロントエンド言語の違いをサクッと解説
[4]:Airnet  5章デジタル化の方法

[1]:http://www.htmq.com/csskihon/001.shtml
[2]:http://www.kanzaki.com/docs/html/lesson1.html
[3]:https://blog.codecamp.jp/programming_introduction
[4]:http://www4.airnet.ne.jp/domen/cbyc57.htm

-----

## WEBセキュリティ

### http / https

- http
  - Hyper Text Transfer Protocol
  - 通信プロトコル
  - WEBページ上の通信などの約束事

- https
  - httpにセキュリティ機能追加(saf)
  - WEBページとの通信を暗号化されている
  - フォームに入力された個人情報を不正アクセスから守る

### Basic認証、セッション認証

#### Basic認証

- インターネット上(HTTP)にある認証システム
  - ログイン画面など
  - cookie認証同様
    - 最初の登録以降はブラウザでIDとパスワードの保持可能
    - 毎回打ち込む手間が省ける
    - Cookie
      - HTTPにおけるWebサーバとWebブラウザ間で状態を管理するプロトコル
      - Webブラウザに保存された情報のこと

#### セッション認証

- サーバがクライアントに特定IDを渡す

### 参照外部リンク

[1]:BROOM PROMOTION  httpとhttps(SSL)の違いは、直球と魔球くらい違う
[2]:Basic認証
[3]:システム奮闘記  セッション管理とクッキーの入門
[4]:セキュリティ対策はばっちり？ セッションとCookieの違いとPHPでの使い方をご紹介！

[1]:https://www.bloom-promotion.jp/journal/web-knowledge/http-https-ssl-difference.html
[2]:http://wa3.i-3-i.info/word164.html
[3]:http://www.geocities.jp/sugachan1973/doc/funto62.html
[4]:https://amg-solution.jp/blog/7061

-----

## WEBマーケティング

### アクセス解析

- サイトを訪れたユーザの行動を記録・分析し、サイト運用に役立てるツール
- Googleアナリスク
  - 日本の上場企業の半数以上が導入

### SEO

- Search Engine Optimization
- 検索エンジン最適化の意味
  - 検索結果でWEBサイトがより多く露出されるために行う一連の取り組み
  - 検索を通じてビジネスを成長させること
  - 広告(リスティング)とは異なり、アクセスを獲得しても、直接的な費用がかからない

### 著作権

### 参照外部リンク
- [1]:
- [2]: アクセス解析できる無料解析ツールおすすめ10選比較
- [3]: SEO HACKS  SEO(検索エンジン最適化)とは
- [4]: freet
[1]:http://liskul.com/free-traffic-analysis-tools-12214#01
[2]:http://seolaboratory.jp/other/2016071137946.php
[3]:http://www.seohacks.net/basic/knowledge/seo/
[4]:https://ferret-plus.com/1733

-----

## ファイル種別

### WEB page

- `.html`, `.htm`
  - HTMLファイル

### Image

- `.jpg`, `.jpeg`
- `.png`
- `.gif`

### Text file

- `.md`
  - マークダウンフォーマット / Markdown format