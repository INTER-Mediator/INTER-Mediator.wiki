# INTER-Mediator-Server VM用Boxファイル作成手順

## VirtualBox 5.1.34をインストール

- <https://www.virtualbox.org/wiki/Download_Old_Builds_5_1>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://www.virtualbox.org/download/hashes/5.1.34/SHA256SUMS>

```
$ shasum -a 256 VirtualBox-5.1.34-121010-OSX.dmg
3981d9d7b8b2c64d3f6268c973c3fa52a64a89717225248b3f4119b9c7ef4573  VirtualBox-5.1.34-121010-OSX.dmg
```

## Vagrant 2.0.2をインストール

- <https://www.vagrantup.com/downloads.html>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://releases.hashicorp.com/vagrant/2.0.2/vagrant_2.0.2_SHA256SUMS>
- checksumファイルをGPGでファイル署名を検証 <https://releases.hashicorp.com/vagrant/2.0.2/vagrant_2.0.2_SHA256SUMS.sig>

```
$ gpg --verify vagrant_2.0.2_SHA256SUMS.sig vagrant_2.0.2_SHA256SUMS
$ shasum -a 256 vagrant_2.0.2_x86_64.dmg
c5dd5b8c7193844a6cc5b6f79b0c878cd144f1eebbac72ad70de0f3cfdb31d93  vagrant_2.0.2_x86_64.dmg
```

## VirtualBox上でAlpine Linux 3.7をインストール

- <https://www.alpinelinux.org/downloads/>からstandard版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <http://dl-cdn.alpinelinux.org/alpine/v3.7/releases/x86_64/alpine-standard-3.7.0-x86_64.iso.sha256>
- もしくはGPGでファイル署名を検証

```
$ gpg --verify alpine-standard-3.7.0-x86_64.iso.asc alpine-standard-3.7.0-x86_64.iso
$ openssl sha256 alpine-standard-3.7.0-x86_64.iso
SHA256(alpine-standard-3.7.0-x86_64.iso)= d0fb4b6ef56af0651e2cf398c201deb8e957907cb99421b1a6ade4d8d981b81a
```

- 名前：Alpine Linux
- メモリーサイズ：1024MB
- 起動後にrootアカウントでログイン

```
# setup-alpine
Select keyboard layout [none] jp
Select variant [] jp
Enter system hostname (short form, e.g. 'foo') [localhost] inter-mediator-server
Which one do you want to initialize? (or '?' or 'done') [eth0] 
Ip address for eth0? (or 'dhcp', 'none', '?') [dhcp] 
Do you want to do any manual network configuration? [no] 
Changing password for root
New password: ********* (dist-docs/vm-for-trial/index.phpを参照)
Retype password: *********
Which timezone are you in? ('?' for list) [UTF] Japan
HTTP/FTP proxy URL? (e.g. 'http://proxy:8080', or 'none') [none] 
Enter mirror number (1-22) or URL to add (or r/f/e/done) [f] 27
Which SSH server? ('openssh', 'dropbear', or 'none') [openssh] 
Which NTP client to run ('busybox', 'openntpd', 'chrony', or 'none') [chrony] 
Which disk(s) would you like to use? (or '?' for help or 'none') [none] sda
How would you like to use it? ('sys', 'data', 'lvm' or '?' for help) [?] sys
WARNING: Erase the above disk(s) and continue? [y/N] y

# poweroff
```

## パッケージの追加等

- alpine.isoをアンマウントしてから起動

```
# apk update
# apk upgrade
# apk add --no-cache bash sudo
# adduser developer
# vi /etc/sudoers.d/inter-mediator-server
developer   ALL=(ALL)   NOPASSWD:ALL

# exit
```

## Guest Additionsをインストール

- developerアカウントでログイン

```
$ sudo vi /etc/apk/repositories
#/media/cdrom/apks
http://ftp.tsukuba.wide.ad.jp/Linux/alpine/v3.7/main
http://ftp.tsukuba.wide.ad.jp/Linux/alpine/v3.7/community
http://ftp.tsukuba.wide.ad.jp/Linux/alpine/edge/main
http://ftp.tsukuba.wide.ad.jp/Linux/alpine/edge/community
http://ftp.tsukuba.wide.ad.jp/Linux/alpine/edge/testing

$ sudo apk update
$ sudo apk upgrade
$ sudo apk add --no-cache virtualbox-guest-additions virtualbox-guest-modules-virthardened
$ sudo rc-update add virtualbox-guest-additions default
$ sudo reboot
```

- /etc/sshフォルダ内のファイルを更新

```
$ dmesg | grep vbox
$ sudo poweroff
```

## boxファイルに変換
```
$ vagrant package --base ~/VirtualBox\ VMs/Alpine\ Linux/Alpine\ Linux.vbox --output INTER-Mediator-Server-Alpine-Linux-3.7.0.box
```

## （参考）VirtualBox上でCentOS 7.4をインストールする場合

- <http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1708.iso>からLTS版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://lists.centos.org/pipermail/centos-announce/2017-September/022532.html>
- もしくはGPGでファイル署名を検証

```
$ shasum -a 256 CentOS-7-x86_64-Minimal-1708.iso 
bba314624956961a2ea31dd460cd860a77911c1e0a56e4820a12b9c5dad363f5  CentOS-7-x86_64-Minimal-1708.iso
```

- 名前：CentOS
- メモリーサイズ：1024MB
- Language：日本語
- インストール先：自動パーティション
- ネットワークとホスト名：イーサネットをオン
- ホスト名：inter-mediator-server
- ROOTパスワード：********* (dist-docs/vm-for-trial/index.phpを参照)
- ユーザーの作成：developer（管理者）
- パスワード：********* (dist-docs/vm-for-trial/index.phpを参照)

```
$ sudo yum update
$ sudo vi /etc/sudoers.d/inter-mediator-server
developer   ALL=(ALL)   NOPASSWD:ALL
```

- /etc/sshフォルダ内のファイルを更新

```
$ vagrant package --base ~/VirtualBox\ VMs/CentOS/CentOS.vbox --output INTER-Mediator-Server-CentOS-7.4.box
```


## （参考）VirtualBox上でUbuntu Server 16.04.3 LTSをインストールする場合

- <https://www.ubuntu.com/download/server>からLTS版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <http://releases.ubuntu.com/xenial/SHA256SUMS>
- もしくはGPGでファイル署名を検証

- 名前：Ubuntu Server
- メモリーサイズ：1024MB
- Language：日本語
- Ubuntu Serverをインストール
- 場所の選択：日本
- キーボードの設定：Japanese
- キーボードのレイアウト：Japanese
- ホスト名：inter-mediator-server
- ユーザ名：developer
- パスワード：********* (dist-docs/vm-for-trial/index.phpを参照)
- ホームディレクトリを暗号化：いいえ
- 時間帯：Asia/Tokyo
- ディスクのパーティショニング：ガイド - ディスク全体を使い LVM をセットアップする
- システムのインストール
- HTTP プロキシの情報：空
- システムのアップグレード：セキュリティアップデートを自動的にインストールする
- インストールするソフトウェア：standard system utilities, OpenSSH server
- マスタブートレコードに GRUB ブートローダをインストール：はい

```
$ sudo apt update
$ sudo apt upgrade
$ sudo vi /etc/sudoers.d/inter-mediator-server
developer   ALL=(ALL)   NOPASSWD:ALL
```

- /etc/sshフォルダ内のファイルを更新

```
$ vagrant package --base ~/VirtualBox\ VMs/Ubuntu\ Server/Ubuntu\ Server.vbox --output INTER-Mediator-Server-Ubuntu-16.04.3.box
```
