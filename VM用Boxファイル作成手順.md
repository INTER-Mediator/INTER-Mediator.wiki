# INTER-Mediator-Server VM用Boxファイル作成手順

## VirtualBox 5.1.xをインストール

- <https://www.virtualbox.org/wiki/Downloads>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://www.virtualbox.org/download/hashes/5.1.28/SHA256SUMS>

```
$ openssl sha256 VirtualBox-5.1.28-117968-OSX.dmg 
SHA256(VirtualBox-5.1.28-117968-OSX.dmg)= a85053baaf4e56a7be100d585ebff3c11dc3b48b20b8e1446a1caeeb913e42eb
```

## Vagrant 1.9.xをインストール

- <https://www.vagrantup.com/downloads.html>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://releases.hashicorp.com/vagrant/1.9.1/vagrant_1.9.1_SHA256SUMS>
- もしくはGPGでファイル署名を検証

## VirtualBox上でAlpine Linux 3.5.xをインストール

- <https://www.alpinelinux.org/downloads/>からstandard版をダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://fr.alpinelinux.org/alpine/v3.5/releases/x86_64/alpine-standard-3.5.0-x86_64.iso.sha256>
- もしくはGPGでファイル署名を検証

- 名前：Alpine Linux
- メモリーサイズ：1024MB
- 起動後にrootアカウントでログイン

```
# setup-alpine
Select keyboard layout [none] jp
Enter system hostname (short form, e.g. 'foo') [localhost] inter-mediator-server
Which one do you want to initialize? (or '?' or 'done') [eth0] 
Ip address for eth0? (or 'dhcp', 'none', '?') [dhcp] 
Do you want to do any manual network configuration? [no] 
Changing password for root
New password: ********* (dist-docs/vm-for-trial/index.phpを参照)
Retype password: *********
Which timezone are you in? ('?' for list) [UTF] Japan
HTTP/FTP proxy URL? (e.g. 'http://proxy:8080', or 'none') [none] 
Enter mirror number (1-22) or URL to add (or r/f/e/done) [f] 6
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

# apk add --no-cache bash

# apk add --no-cache sudo
# adduser developer
# vi /etc/sudoers.d/inter-mediator-server
developer   ALL=(ALL)   NOPASSWD:ALL

# exit
```

## Guest Additionsをインストール

- developerアカウントでログイン

```
$ sudo vi /etc/apk/repositories
http://dl-5.alpinelinux.org/alpine/v3.5/main
http://dl-5.alpinelinux.org/alpine/v3.5/community
http://dl-5.alpinelinux.org/alpine/edge/main
http://dl-5.alpinelinux.org/alpine/edge/community
http://dl-5.alpinelinux.org/alpine/edge/testing

$ sudo apk update
$ sudo apk upgrade
$ sudo apk add --no-cache virtualbox-guest-additions
$ sudo rc-update add virtualbox-guest-additions default
$ sudo reboot
```

- /etc/sshフォルダ内のファイルを更新

```
$ dmesg | grep vboxsf
$ sudo poweroff
```

## boxファイルに変換
```
$ vagrant package --base ~/VirtualBox\ VMs/Alpine\ Linux/Alpine\ Linux.vbox --output INTER-Mediator-Server-Alpine-Linux-3.5.0.box
```
