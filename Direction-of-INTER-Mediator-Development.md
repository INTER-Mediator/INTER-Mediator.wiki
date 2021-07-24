(English is available following to Japanese.)

# INTER-Mediatorの方向性（2021-07-24更新）

INTER-Mediator Directive Committee

## 今後の開発課題

### Ver.9以降の取り組み予定（重点項目は未定）

* トライアルVMに相当するものを、Dockerで用意できるようにする
* バッチ処理の定義をできるようにする
* フィールド単位のUndo
* Webサービスやマイクロサービスをデータソースとして利用できるようにする
* Seleniumを利用したサンプルアプリケーションレベルでの統合テスト

## 最近に終了しているバージョン

### Ver.8(2021-07-22)

* 認証に関する部分でのSHA-1の利用箇所をSHA-2に移行
* 従来のハッシュ値を使えるようにしつつ、新たにハッシュ生成する場合はSHA-2になる仕組みも導入
* 認証のクレデンシャル情報を、http-onlyのクッキーに記録するようにした
* SAML認証を可能にした（SimpleSAMLphpを利用）

### Ver.7（2021-03-20）

* クライアント間同期をINTER-Mediator単体で稼働できるようにする（Ver.6ではPusherの実装を一旦取り除いている）
* CSV/TSVファイルのアップロードとレコードの追加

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
# Direction of INTER-Mediator (Updated at 2021-02-21)

INTER-Mediator Directive Committee

## Future Development Plans

### Plan of Efforts after Ver.9

* To be able to prepare the equivalent of a trial VM with Docker
* Enabling the definition of batch processing
* Undo per field
* Enabling the use of web services and microservices as data sources
* Integrated testing at the sample application level using Selenium

## Recently Completed Versions

### Ver.8(2021-07-22)

* The hash algorithm for authentication uses SHA-2 instead of SHA-1. 
* As far as the hash operations go, the interoperability has for working existing applications.
* The credential of authentication stores http-only cookies on client.
* SAML authentication with SimpleSAMLphp.

### Ver.7 (2021-03-20)

* Enable client-to-client synchronization to run on INTER-Mediator alone (Pusher implementation has been removed in Ver.6)
* Uploading CSV/TSV file and adding records for each line.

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