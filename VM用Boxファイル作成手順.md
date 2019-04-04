# INTER-Mediator-Server VM用Boxファイル作成手順

## VirtualBox 6.0.4をインストール

- <https://www.virtualbox.org/wiki/Downloads>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://www.virtualbox.org/download/hashes/6.0.4/SHA256SUMS>

```
$ shasum -a 256 VirtualBox-6.0.4-128413-OSX.dmg 
06d989b5717942ed5c48a3e26277885e69a3f341e459236208d01807d25dcb76  VirtualBox-6.0.4-128413-OSX.dmg
```

## Vagrant 2.2.4をインストール

- <https://www.vagrantup.com/downloads.html>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://releases.hashicorp.com/vagrant/2.2.4/vagrant_2.2.4_SHA256SUMS>
- checksumファイルをGPGでファイル署名を検証 <https://releases.hashicorp.com/vagrant/2.2.4/vagrant_2.2.4_SHA256SUMS.sig>

```
$ gpg --verify vagrant_2.2.4_SHA256SUMS.sig vagrant_2.2.4_SHA256SUMS
$ shasum -a 256 vagrant_2.2.4_x86_64.dmg
a09a2f0fb3fcbd4cfb41c7812c01605173f64056449c3dbcc513b4211e9c1e8d  vagrant_2.2.4_x86_64.dmg
```

## VirtualBox上でAlpine Linux 3.9をインストール

- <https://www.alpinelinux.org/downloads/>からstandard版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <http://dl-cdn.alpinelinux.org/alpine/v3.9/releases/x86_64/alpine-standard-3.9.2-x86_64.iso.sha256>
- もしくはGPGでファイル署名を検証

```
$ gpg --verify alpine-standard-3.9.2-x86_64.iso.asc alpine-standard-3.9.2-x86_64.iso
$ openssl sha256 alpine-standard-3.9.2-x86_64.iso
SHA256(alpine-standard-3.9.2-x86_64.iso)= 3f4b44ced687218b0a29ac561b4cd35cb604bd1ef4c7c6e26beb5b844a5544e5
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
http://dl-cdn.alpinelinux.org/Linux/alpine/v3.9/main
http://dl-cdn.alpinelinux.org/Linux/alpine/v3.9/community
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
$ vagrant package --base ~/VirtualBox\ VMs/Alpine\ Linux/Alpine\ Linux.vbox --output INTER-Mediator-Server-Alpine-Linux-3.9.2.box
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
