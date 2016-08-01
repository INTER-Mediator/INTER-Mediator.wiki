# INTER-Mediator-Server VM用Boxファイル作成手順

## VirtualBox 5.1.xをインストール

- <https://www.virtualbox.org/wiki/Downloads>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://www.virtualbox.org/download/hashes/5.1.2/SHA256SUMS>

## Vagrant 1.8.4以降をインストール

- <https://www.vagrantup.com/downloads.html>からダウンロード
- ダウンロードしたファイルのSHA256 checksumも確認 <https://releases.hashicorp.com/vagrant/1.8.5/vagrant_1.8.5_SHA256SUMS>
- もしくはGPGでファイル署名を検証

## VirtualBox上でUbuntu Server 14.04.3 LTSをインストール
	名前：Ubuntu Server
	メモリーサイズ：1024MB
	Language：English
	Keyboard：Japanese
	Hostname：inter-mediator-server
	Username：developer
	Software：OpenSSH server、LAMP server、Mail server、PostgreSQL database
	Postfix：Local only、証明書は作らない

```
$ sudo vi /etc/sudoers.d/inter-mediator-server
developer   ALL=(ALL)   NOPASSWD:ALL
```

## カーネル等をアップデート
```
$ sudo aptitude update
$ sudo aptitude full-upgrade --assume-yes
```

## Guest Additionsをインストール
```
$ sudo aptitude install build-essential module-assistant
$ sudo m-a prepare
$ sudo /sbin/reboot
```

```
$ aptitude show linux-generic
$ sudo vi /etc/apt/preferences.d/linux-kernel.pref
```
	Package: linux-generic
	Pin: version 3.13.0.92.99
	Pin-Priority: 1001

	Package: linux-headers-generic
	Pin: version 3.13.0.92.99
	Pin-Priority: 1001

	Package: linux-image-generic
	Pin: version 3.13.0.92.99
	Pin-Priority: 1001

### Insert Guest Additions CD image...を選択後
```
$ sudo blkid
$ sudo mount /dev/sr0 /media/cdrom/
$ cd /media/cdrom
$ sudo ./VBoxLinuxAdditions.run
$ lsmod | grep -io vboxguest
$ ls -al /sbin/mount.vboxsf
$ sudo /sbin/shutdown -h now
```

## boxファイルに変換
```
$ vagrant package --base ~/VirtualBox\ VMs/Ubuntu\ Server/Ubuntu\ Server.vbox --output INTER-Mediator-Server-Ubuntu-14.04.3.box
```

## 32bit版VM関連のメモ
### Vagrantfile
	config.vm.box_url = "https://cloud-images.ubuntu.com/vagrant/trusty/current/trusty-server-cloudimg-i386-vagrant-disk1.box"
	#config.ssh.username = "developer"
	#config.ssh.password = "*********"
	#config.ssh.pty = true

```
sudo aptitude install mysql-server --assume-yes
sudo aptitude install php5-mysql --assume-yes
source /var/www/html/INTER-Mediator/dist-docs/vm-for-trial/dbupdate.sh
```
