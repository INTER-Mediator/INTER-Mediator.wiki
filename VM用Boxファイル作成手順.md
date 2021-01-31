# INTER-Mediator-Server VM用Boxファイル作成手順

更新日：2021/01/31

## VirtualBox 6.1.18をインストール

- <https://www.virtualbox.org/wiki/Downloads>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://www.virtualbox.org/download/hashes/6.1.18/SHA256SUMS>

```
% shasum -a 256 VirtualBox-6.1.18-142142-OSX.dmg
baaf9baa0a70bdfb7d878eabc27ac56d8534dbac12913c01842f8fb2aa3444d4  VirtualBox-6.1.18-142142-OSX.dmg
```

## Vagrant 2.2.14をインストール

- <https://www.vagrantup.com/downloads.html>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://releases.hashicorp.com/vagrant/2.2.14/vagrant_2.2.14_SHA256SUMS>
- checksumファイルをGPGでファイル署名を検証 <https://releases.hashicorp.com/vagrant/2.2.14/vagrant_2.2.14_SHA256SUMS.sig>

```
% gpg --verify vagrant_2.2.14_SHA256SUMS.sig vagrant_2.2.14_SHA256SUMS
% shasum -a 256 vagrant_2.2.14_x86_64.dmg
76b849b26e6d6187a7829212b05545d3b424e05f1bcd0f7163da1e5117084fa6  vagrant_2.2.14_x86_64.dmg
```

## VirtualBox上でAlpine Linux 3.10をインストール

- <https://www.alpinelinux.org/downloads/>からstandard版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <http://dl-cdn.alpinelinux.org/alpine/v3.10/releases/x86_64/alpine-standard-3.10.2-x86_64.iso.sha256>
- もしくはGPGでファイル署名を検証

```
$ gpg --verify alpine-standard-3.10.2-x86_64.iso.asc alpine-standard-3.10.2-x86_64.iso
$ openssl sha256 alpine-standard-3.10.2-x86_64.iso
SHA256(alpine-standard-3.10.2-x86_64.iso)= a962e080a51d1114896f1a403142eb217052963e48e85e149e365e502d70bcf2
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
Which NTP client to run ('busybox', 'openntpd', 'chrony', or 'none') [chrony] 
Enter mirror number (1-43) or URL to add (or r/f/e/done) [f] 1
Which SSH server? ('openssh', 'dropbear', or 'none') [openssh] 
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
http://dl-cdn.alpinelinux.org/Linux/alpine/v3.10/main
http://dl-cdn.alpinelinux.org/Linux/alpine/v3.10/community
#http://dl-cdn.alpinelinux.org/Linux/alpine/edge/main
#http://dl-cdn.alpinelinux.org/Linux/alpine/edge/community
#http://dl-cdn.alpinelinux.org/Linux/alpine/edge/testing

$ sudo apk update
$ sudo apk upgrade
$ sudo apk add --no-cache virtualbox-guest-additions virtualbox-guest-modules-vanilla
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
$ vagrant package --base ~/VirtualBox\ VMs/Alpine\ Linux/Alpine\ Linux.vbox --output INTER-Mediator-Server-Alpine-Linux-3.10.2.box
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

- <http://cdimage.ubuntu.com/releases/18.04/release/ubuntu-18.04-server-amd64.iso>からLTS版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <http://cdimage.ubuntu.com/releases/18.04/release/SHA256SUMS>
- もしくはGPGでファイル署名を検証

```
$ shasum -a 256 ubuntu-18.04-server-amd64.iso 
a7f5c7b0cdd0e9560d78f1e47660e066353bb8a79eb78d1fc3f4ea62a07e6cbc  ubuntu-18.04-server-amd64.iso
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
$ vagrant package --base ~/VirtualBox\ VMs/Ubuntu\ Server/Ubuntu\ Server.vbox --output INTER-Mediator-Server-Ubuntu-18.04.box
```
