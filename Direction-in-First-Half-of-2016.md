(English is available following to Japanese.)

# INTER-Mediatorの方向性（2016年上半期）【作成中】

## 2015年下半期の活動報告

2015年の下半期は、比較的規模の大きなイベントの開催や、学習コンテンツの進展などがありましたが、INTER-Mediator自体の機能アップについてバグフィックスや小規模な機能追加が中心となりました。開発に関する重要案件について、多くは達成できていないこともあり、今後の開発体制を強化する必要があると言えるでしょう。以下は、2015年の下半期のトピックです。

* バージョンのVer.5.2をリリースし、Ver.5.3のリリースに向けてアップデート中
* データベース更新処理のための通信を非同期化し、操作性が向上した（開発中版）
* GoogleのOAuth認証に対応した（開発中版）
* jQueryを利用したサンプルを追加するとともに、タッチイベントに最適化した動作を組み込んだ（開発中版）
* CSP（Content Security Policy）との互換性を改善（開発中版）
* 東京で8月に、初心者向けハンズオンを国立情報学研究所で開催した。
* 大阪で11月に開催されたK-OFに出展するとともに、ワークショップを開催し、実用途に即した開発手法をデモした。開発内容はドキュメントも残した。
* 東京の平日夜の勉強会を10月に開催
* 学習用コンテンツをChaper 7まで完成させた

## スローガン

Challenge to Your Practical Application（自分の周りの実用アプリケーションに挑戦しよう）

* 2015 1st Half: Ready to Deployment（すでに実稼働が可能）
* 2015 2nd Half: Take One Step Further（さらに一歩踏み込む）

## 重点開発課題

開発については比較的小規模な改良が中心になりました。2015年下半期に記載した目標は残念ながら達成しておらず、引き続き2016年上半期の重点開発項目とします。

* データベースから読み出す時のAJAX通信の非同期化（Ver.6への目標）
* 有償オンラインコースの改定（予定では、あと2つのChapterの執筆が必要）
* PHP 7のサポート
* 書式を指定して表示する手法の改良、およびその編集結果の更新処理の適正化
* サンプルデータベースのCSSを中心に改良を行い、完成度の高いサイトの見栄えを実現することで、実用性の高さをアピールする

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

2016年1月15日　INTER-Mediator Directive Committee

============
英語は日本語が確定してから翻訳
============

Direction of INTER-Mediator (The second half of 2015)

The Report for the First Half of 2015

We've formed the INTER-Mediator Directive Committee at the beginning of 2015. It led to activate to publish the material to study and also meetings. The Direction of the First Half of 2015 is here. The topics in the first half is below.

Stable version 5.0 was released. Also ver.4.7 and 5.1 were out.
New Feature: the soft-delete (or logical delete) (version 4.7).
Complete the script to generate the VM for trial and study, and prepare it for each minor version.
Renewed our web sites, and each domain (com/info/org) has a different role.
Internet Explorer 8 became not supporting browsers (version 5.0 or later).
New Feature: uploading a file into the container field in FileMaker (version 5.1).
New Feature: Copy the record with associated records (just for PDO, in developing version).
New Feature: authentication with LDAP server (in developing version).
INTER-Mediator Directive Committee got started.
Our repository was moved to the organizational account INTER-Mediator on GitHub.
Study meetings were held at Feb., April and June in Tokyo, and Mokumoku meeting was held at Jan.
The hands-on study meeting was held at April in Osaka.
CircleCI is working for our CI activity, and Travis CI still is.
Slogan

We set up the slogan "Ready to Deployment" for the first half. We decided to do it as "Take One Step Further" for second half. We hope a person with ambition can take a step to build a real web application development with INTER-Mediator.

Focusing Points in Development

So our activities are rising, but the achievement in development is mainly minor updates. We couldn't finish the focusing points of the first half, and they should take over in this half.

Asynchronize the communication between client and server. (for Ver.6)
Revise the paid online course. (based on Ver.5)
Confirm to the CSP (Content Security Policy).
Improve the architecture of formatted value, and fix the but in updating the formatted value.
Focusing Points in Community

Moreover, we are intend to enhance the value of INTER-Mediator and continue to the following activities.

Continuously develop with the Open Source method.
Promote with the study meeting and community activities.
Improve the contents for developers mainly on the web site.
We want to add the following activities to involve in the community.

Listing up the service providers for INTER-Mediator.
Show examples for mobile device.
Show the customization with the web application design from some samples.
Show the migration from existing FileMaker database as concrete samples.
Kick around a GUI-based tool to build the UI for web client intuitively.
July 7, 2015 INTER-Mediator Directive Committee