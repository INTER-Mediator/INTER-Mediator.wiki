(English is available following to Japanese.)

# INTER-Mediatorの方向性（2020-11-22更新）

INTER-Mediator Directive Committee

## バージョン表記について
　Ver.6-devまでは、バージョン番号と開発中を示すdevの表記を行っていましたが、このバージョン表記ではいつもdevになるということと、開発の実態にバージョン記述が合っていない側面があり、問題であると考えていました。そこで、バージョン表記についての変更を行うこととしました。

　まず、オープンソースプロジェクトは「常に開発中」であるとも言えるので、devの表記は行いません。また、「Ver.Xリリース！」という言い方は、おそらく多くの方が機能の実装を終えて品質を一定以上に揃えているという期待があると思われますが、現実には開発リソースの問題で残念ながら期待される水準までのエンジニアリングを施すことはできていません。

　常に開発中であり、実装中であることを踏まえて、ある機能の実装を開始したところでバージョン番号をアップさせます。そして、Ver.6以降はバージョン番号を整数にします。レポジトリのタグは、新たなバージョンに移行する直前のコミットに割り当てることとします。

　例えば、「Version 13」は、Ver.12に新たな機能を追加している作業中であることを示します。その機能実装が一段落し、次の機能実装に入るとタグを設定して、「Version 14」に移行します。
バージョン番号の付け方と対処について、以上のように変更を行います。あるバージョンに関して1つのバイナリがあるという状況は、実態にそぐわないと考えての変更です。レポジトリが常に変動するのはこれまでと変わりません。

　これまでとの大きな違いとして、当面は特定バージョンのVMの配布を行わないことにしました。つまり、Ver.6のVMはINTER-Mediatorのサイトでの配布は行わない予定です。従来はIntelベースのLinuxのVMで概ねWindows/Macでの試用が簡単にできましたが、MacではAppleシリコン移行という大きな変革が始まろうとしており、「VMで手軽に試用」という状況かどうかは微妙になりつつあります。一旦、Ver.6以降はVMの配布をやめます。Intelプラットフォーム向けのVMはレポジトリから簡単に作成できるので、VMが必要な方は現状のレポジトリをベースに作成してください（[VMを自分で作成して起動する](https://inter-mediator.info/ja/for-novices/vm.html#section005)）。

## 今後の開発課題

### Ver.7のターゲット

* クライアント間同期をINTER-Mediator単体で稼働できるようにする（Ver.6ではPusherの実装を一旦取り除いている）

### Ver.8以降の取り組み予定

* バッチ処理の定義をできるようにする
* フィールド単位のUndo
* Webサービスやマイクロサービスをデータソースとして利用できるようにする
* Seleniumを利用したサンプルアプリケーションレベルでの統合テスト

## 最近に終了しているバージョン

### Ver.6（2020-11-21）

* データベースから読み出す時のAJAX通信の非同期化し、クライアントとサーバー間の通信は全て非同期になった
* PHP 5をサポート対象から外し、PHP 7以降がサーバー側の要件となったが、事実上、PHP 7.1以降となる
* ECMAScript 6の機能で実装を進める。ブラウザはPromise, async/awaitの実装を必須とするため、Internet Explorerをサポート対象から外した
* Node.jsベースのサーバー（サービスサーバー）も稼働させ、主にサーバーサイドでValidationを実施できるようにした
* JavaScriptの単体テストをjestで実行できるようにした
* 単体で稼働できるような機能や、外部のライブラリを使う仕組みをプラグインとして独立させた
* 電子メールの送信をSwiftMailerを使うようにし、テンプレートを向上させるとともに、テンプレート自体をデータベースに保存できるようにした（[メール送信(Ver.6)](https://inter-mediator.info/ja/for-developers/sendmail6.html)）
* Slackへのメッセージ送信ができるようになった（[Slackにメッセージを送信する](https://inter-mediator.info/ja/for-developers/slack.html)）
* composerを利用してライブラリの統合を行うようにした。また、composerのスクリプト内でnpmをインストールし、JavaScriptのライブラリについても自動的にインストールされるようにした。ただし、composer updateコマンドの実施が必須となった（[ダウンロードとインストール(Ver.6以降)](https://inter-mediator.info/ja/for-novices/deploy6.html)）
* ファイル保存場所として、Amazon S3に対応した（[時差対応、S3対応のデモ](https://youtu.be/40PwpOPmHk8)）
* ブラウザのタイムゾーンに合わせて時刻の表示や変更ができるようにした（[時差に対応した時刻処理の実装](https://www.youtube.com/watch?v=NYnyc3aGVv8)、[時差対応、S3対応のデモ](https://youtu.be/40PwpOPmHk8)）
* Post-Onlyモードで、ファイルのアップロードができるようになった（[ファイルのアップロードとダウンロード](https://youtu.be/nfl0oupMIjs)）
* サーバーへのリクエストをデータベースに記録できるようにした（[サーバー利用ログ作成機能](https://youtu.be/O7hchIUS7R4)）
* ルックアップ、つまりマスターから取り出した値をフィールドに入力する機能を実装した（[ルックアップの実装](https://www.youtube.com/watch?v=CM7Awq1cYuw)）

### Ver.5.x系列

* Ver.5.xは安定版としてサポートを継続する。サポート期間は特に定めない

==========
# Direction of INTER-Mediator (Updated at 2019-01-12)

INTER-Mediator Directive Committee

## Focusing Points in Development

### Ver.5.x Series
* Ver.5.x Series are going to continue to development as the stable version. We don't set he termination date.

### Ver.6 (expected in the middle of 2019 or around)
* Internet Explorer is going to be out of supporting browsers.
* PHP 5 is going to be out of supporting environments.
* JapaScript codes follows ECMAScript 6, and browsers should support Promise and await/async. 
* [Done] Asynchronies the communication between client and server on reading.
* [Working] Improve the implementation about the validation as both client and server side.
* [Working] Node.js server is introduced alone with PHP components.

### After Ver.6
* Synchronization with multiple clients works within INTER-Mediator, and no other services.
* Undo within each UI components, customizable error handling, adding field information in query access.
* Integration testing with Selenium for sample applications.

## Focusing Points in Community

Moreover, we are intend to enhance the value of INTER-Mediator and continue to the following activities.

* Continuously develop with the Open Source method.
* Promote with the study meeting and community activities.
* Improve the contents for developers mainly on the web site.

We want to add the following activities to involve in the community.

* Listing up the service providers for INTER-Mediator.
* Show the customization with the web application design from some samples.
* Show the migration from existing FileMaker database as concrete samples.
* Kick around a GUI-based tool to build the UI for web client intuitively.
