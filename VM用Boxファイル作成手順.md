# INTER-Mediator-Server VM用Boxファイル作成手順

更新日：2021/06/29

## VirtualBox 6.1.22をインストール

- <https://www.virtualbox.org/wiki/Downloads>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://www.virtualbox.org/download/hashes/6.1.22/SHA256SUMS>

```
% shasum -a 256 VirtualBox-6.1.22-144080-OSX.dmg
c0dd1d731b12bf6d867ef09b02b8926652a54c0d451e524c655b1e74bd77b4b7  VirtualBox-6.1.22-144080-OSX.dmg
```

## Vagrant 2.2.16をインストール

- <https://www.vagrantup.com/downloads.html>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://releases.hashicorp.com/vagrant/2.2.16/vagrant_2.2.16_SHA256SUMS>
- checksumファイルをGPGでファイル署名を検証 <https://releases.hashicorp.com/vagrant/2.2.16/vagrant_2.2.16_SHA256SUMS.sig>

```
% shasum -a 256 vagrant_2.2.16_x86_64.dmg
607ae066173438da8314c3f050d7e2b65aa08877109b9cd2341c83743d460e42  vagrant_2.2.16_x86_64.dmg
```

## VirtualBox上でAlpine Linux 3.13をインストール

- <https://www.alpinelinux.org/downloads/>からstandard版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://dl-cdn.alpinelinux.org/alpine/v3.13/releases/x86_64/alpine-standard-3.13.5-x86_64.iso.sha256>
- もしくはGPGでファイル署名を検証

```
$ gpg --verify alpine-standard-3.13.5-x86_64.iso.asc alpine-standard-3.13.5-x86_64.iso
% openssl sha256 alpine-standard-3.13.5-x86_64.iso
SHA256(alpine-standard-3.13.5-x86_64.iso)= 61ff66f31276738f18508143ea082a831beca160ad1be8fc07e0cf1e31828aa5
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
Do you want to do any manual network configuration? (y/n) [n] 
Changing password for root
New password: ********* (dist-docs/vm-for-trial/index.phpを参照)
Retype password: *********
Which timezone are you in? ('?' for list) [UTF] Japan
HTTP/FTP proxy URL? (e.g. 'http://proxy:8080', or 'none') [none] 
Which NTP client to run ('busybox', 'openntpd', 'chrony', or 'none') [chrony] 
Enter mirror number (1-43) or URL to add (or r/f/e/done) [1] 1
Which SSH server? ('openssh', 'dropbear', or 'none') [openssh] 
Which disk(s) would you like to use? (or '?' for help or 'none') [none] sda
How would you like to use it? ('sys', 'data', 'lvm' or '?' for help) [?] sys
WARNING: Erase the above disk(s) and continue? (y/n) [n] y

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
http://dl-cdn.alpinelinux.org/Linux/alpine/v3.13/main
http://dl-cdn.alpinelinux.org/Linux/alpine/v3.13/community
#http://dl-cdn.alpinelinux.org/Linux/alpine/edge/main
#http://dl-cdn.alpinelinux.org/Linux/alpine/edge/community
#http://dl-cdn.alpinelinux.org/Linux/alpine/edge/testing

$ sudo apk update
$ sudo apk upgrade
$ sudo apk add --no-cache virtualbox-guest-additions
$ sudo rc-update add virtualbox-guest-additions default
$ sudo reboot
```

- /etc/sshフォルダ内のファイルを更新

```
$ dmesg | grep vbox
$ rm ~/.ash_history
$ sudo poweroff
```

## boxファイルに変換
```
$ vagrant package --base ~/VirtualBox\ VMs/Alpine\ Linux/Alpine\ Linux.vbox --output INTER-Mediator-Server-Alpine-Linux-3.13.5.box
```

## （参考）VirtualBox上でCentOS 7.8をインストールする場合

- <http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-2003.iso>からLTS版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://lists.centos.org/pipermail/centos-announce/2020-April/035696.html>
- もしくはGPGでファイル署名を検証

```
% shasum -a 256 CentOS-7-x86_64-Minimal-2003.iso 
659691c28a0e672558b003d223f83938f254b39875ee7559d1a4a14c79173193  CentOS-7-x86_64-Minimal-2003.iso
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
$ vagrant package --base ~/VirtualBox\ VMs/CentOS/CentOS.vbox --output INTER-Mediator-Server-CentOS-7.8.box
```


## （参考）VirtualBox上でUbuntu Server 18.04 LTSをインストールする場合

- <http://cdimage.ubuntu.com/releases/18.04/release/>からLTS版（64-bit PC (AMD64) server install image）をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://cdimage.ubuntu.com/releases/18.04/release/SHA256SUMS>
- もしくはGPGでファイル署名を検証

```
% shasum -a 256 ubuntu-18.04.5-server-amd64.iso
8c5fc24894394035402f66f3824beb7234b757dd2b5531379cb310cedfdf0996  ubuntu-18.04.5-server-amd64.iso
```

- 名前：Ubuntu Server
- メモリーサイズ：1024MB
- Language：English
- Install Ubuntu Server
- Select your location：Japan
- Configure locales：en_US.UTF-8
- Configure the keyboard：Japanese
- ホスト名：inter-mediator-server
- ユーザ名：developer
- パスワード：********* (dist-docs/vm-for-trial/index.phpを参照)
- 時間帯：Asia/Tokyo
- ディスクのパーティショニング：ガイド - ディスク全体を使い LVM をセットアップする
- システムのインストール
- HTTP プロキシの情報：空
- システムのアップグレード：セキュリティアップデートを自動的にインストールする
- インストールするソフトウェア：OpenSSH server
- マスタブートレコードに GRUB ブートローダをインストール：はい

```
$ sudo apt update
$ sudo apt upgrade
$ sudo vi /etc/sudoers.d/inter-mediator-server
developer   ALL=(ALL)   NOPASSWD:ALL
```

- /etc/sshフォルダ内のファイルを更新

```
$ vagrant package --base ~/VirtualBox\ VMs/Ubuntu\ Server\ 18.04\ LTS/Ubuntu\ Server\ 18.04\ LTS.vbox --output INTER-Mediator-Server-Ubuntu-18.04.5.box
```
