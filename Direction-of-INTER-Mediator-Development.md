(English is available following to Japanese.)

# INTER-Mediatorの方向性（2019-01-12更新）

INTER-Mediator Directive Committee

## 重点開発課題

### Ver.5.x系列
* Ver.5.xは安定版としてサポートを継続する。サポート期間は特に定めない

### Ver.6（2019年前半を予測）
* Internet Explorerをサポート対象から外す
* PHP 5をサポート対象から外す
* ECMAScript 6の機能で実装を進める。ブラウザはPromise, async/awaitの実装を必須とする
* データベースから読み出す時のAJAX通信の非同期化[完了]
* Validationに関して実装を見直して、クライアント及びサーバーの両方での適用[作業中]
* Node.jsベースのサーバーも稼働させ、Validationに利用する[作業中]

### Ver.6より後のバージョン
* クライアント間同期をINTER-Mediator単体で稼働できるようにする
* フィールド単位のUndo、エラー処理の洗練化、読み出し時のフィールド制約
* Seleniumを利用したサンプルアプリケーションレベルでの統合テスト

## 重点的に取り組むコミュニティ活動

以下の方針をふまえて、INTER-Mediatorの利用価値の向上に力を注ぎます。

* オープンソースに基づいた継続的な開発を行う
* 勉強会やイベントなどを実施し、コミュニティ活動を通じて普及活動を行う（東京での勉強会の継続、夏頃に大きなイベントを開催）
* Webサイトを中心とした、開発者向けコンテンツを充実させる

加えて、以下の項目を、コミュニティ活動で取り組む目標とします。

* INTER-Mediatorサービスプロバイダーリストの作成・公募。
* Webアプリの外観デザインのカスタマイズ方法を示す。現在提供しているサンプルの中の数点に対し、実際にカスタマイズ例を見せる。
* 既存のFileMaker Databaseアプリケーションの移行方法を数点、具体的サンプルとして示す。
* WebクライアントのUIをGUIで簡単に作成できるツールを追加する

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
