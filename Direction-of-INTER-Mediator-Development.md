(English is available following to Japanese.)

# INTER-Mediatorの方向性（2020-11-29更新）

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

### Ver.6（2020-11-29）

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
# Direction of INTER-Mediator (Updated at 2020-11-29)

INTER-Mediator Directive Committee

## About The Version Notation

Until Ver.6-dev, the version number and dev indicating that it was under development were written as the version notation, but this becomes dev at anytime, and there is an aspect that the version description does not match the actual state of development. I thought it was a problem. Therefore, we decided to change the version notation.

First of all, since it can be said that an open source project is "always under development", dev is not described. Also, the phrase "Ver.X released!" Is probably expected to mean that many people have finished implementing the functions and the quality is above a certain level, but in reality it is a matter of development resources. Unfortunately, we have not been able to engineer to the expected level.

Based on the fact that it is always under development and is being implemented, we will increase the version number when we start implementing a certain function. And, after Ver.6, the version number is just an integer. The repository tag will be assigned to the commit just before migrating to the new version.

For example, "Version 13" indicates that we are in the process of adding new functions to Ver.12. When the function implementation is completed and the next function implementation is started, the tag is set and it moves to "Version 14". Make the above changes regarding the version numbering method and countermeasures. The situation where there is one binary for a version is a change that seems unrealistic. The repository is constantly changing.

The big difference from the past is that we have decided not to distribute a specific version of VM for the time being. In other words, the Ver.6 VM will not be distributed on the INTER-Mediator site. In the past, it was easy to try on Windows / Mac with Intel-based Linux VM, but with Mac, a big change called Apple silicon migration is about to begin, and whether it is a situation of "easy trial with VM" It's becoming more subtle. Once Ver.6 or later, we will stop distributing VMs. You can easily create a VM for the Intel platform from the repository, so if you need a VM, create it based on the current repository ([Create and Start the VM Yourself(Japanese)](https://inter-mediator.info/ja/for-novices/vm.html#section005))

## Future Development Plans

### Target to the Ver.7

Enable client-to-client synchronization to run on INTER-Mediator alone (Pusher implementation has been removed in Ver.6)

### Plan of Efforts after Ver.8

* Allows you to define batch processing
* Undo per field
* Make web services and microservices available as data sources
* Sample application level integration testing with Selenium

## Recently Completed Versions

### Ver.6 (2020-11-29)

* AJAX communication when reading from the database is asynchronous, and all communication between the client and server is asynchronous.
* PHP 5 was removed from supported platforms, and PHP 7 or later became a server-side requirement, but in effect it will be PHP 7.1 or later.
* Implement with ECMAScript 6 features. Internet Explorer is no longer supported because browsers require implementation of Promise and async / await.
* We also started a Node.js-based server (service server) so that validation can be performed mainly on the server side.
* JavaScript unit tests can now be run with jest
* Independent functions that can be operated independently and mechanisms that use external libraries as plug-ins
* SwiftMailer is now used to send emails, improving templates and allowing the templates themselves to be stored in the database（[Sending Mail (Ver.6/Japanese)](https://inter-mediator.info/ja/for-developers/sendmail6.html)）
* You can now send messages to Slack ([Send Messages to Slack](https://inter-mediator.info/ja/for-developers/slack.html))
* Using composer to integrate libraries. Also, npm is going to be installed in the composer script so that the JavaScript library is also installed automatically. However, it is now mandatory to execute the composer update command ([Download and Installation (Ver.6 or later)](https://inter-mediator.info/ja/for-novices/deploy6.html))
* Compatible with Amazon S3 as a file storage location ([Time Difference and S3 Compatible Demo](https://youtu.be/40PwpOPmHk8])
* Enabled to display and change the time according to the time zone of the browser ([Implementation of Time Processing Corresponding to Time Difference](https://www.youtube.com/watch?v=NYnyc3aGVv8), [Time Difference and S3 Compatible Demo](Https://youtu.be/40PwpOPmHk8))
* You can now upload files in Post-Only mode ([File Upload and Download](https://youtu.be/nfl0oupMIjs))
* Enabled to record the request to the server in the database ([Server Usage Logging](https://youtu.be/O7hchIUS7R4))
* Implemented lookup, that is, the function to input the value fetched from the master into the field ([Implementation of Lookup](https://www.youtube.com/watch?v=CM7Awq1cYuw))

### Ver.5.x Series

* Ver.5.x will continue to be supported as a stable version. There is no specific support period.