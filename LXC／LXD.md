## 準備

* パッケージを最新に更新  
`sudo apt update`  
`sudo apt upgrade`
* ログインユーザを lxd グループに追加  
`sudo gpasswd -a $USER lxd`  
確認  
`getent group lxd`

## 設定

* 初期設定  
`lxd init`
* リモートの一覧を表示  
`lxc remote list`
* リモートで公開しているイメージの一覧を表示  
`lxc image alias list images:`
* ローカルにダウンロードずみのイメージ一覧を表示  
`lxc image list`
* デフォルトプロファイルの内容を表示  
`lxc profile show default`
* ブリッジインターフェースの情報を表示  
`lxc network show lxdbr0`
* コンテナの詳細情報を表示  
`lxc config show --expanded <コンテナ名>`

## 実行

* コンテナの一覧と状態を表示  
`lxc list`
* コンテナの情報を表示  
`lxc info <コンテナ名>`
* CentOS7 のコンテナを作成  
`lxc launch images:centos/7/amd64 <コンテナ名>`  
使用可能なイメージの一覧  
https://us.images.linuxcontainers.org/
* コンテナを開始  
`lxc start <コンテナ名>`
* コンテナを終了  
`lxc stop <コンテナ名>`
* コンテナを削除  
`lxc delete <コンテナ名>`
* コンテナに bash で接続  
`lxc exec <コンテナ名> bash`
* コンテナのスナップショットをとる  
`lxc snapshot <コンテナ名> <スナップショット名>`
* コンテナにスナップショットを復元する  
`lxc restore <コンテナ名> <スナップショット名>`
* スナップショットを削除する  
`lxc delete <スナップショット名>`
* lxc のバージョンを表示  
`lxc --version`
* lxd のバージョンを表示  
`lxd --version`

## ファイルアップロード/ダウンロード
### アップロード
* ホストからコンテナにファイルコピー  
`lxc file push /localdir/hoge.txt <コンテナ名>/remotedir/`
* ホストからコンテナにディレクトリコピー  
`lxc file push -r /localdir <コンテナ名>/remotedir/`

### ダウンロード
* コンテナからホストにファイルコピー  
`lxc file pull <コンテナ名>/remotedir/hoge.txt /localdir/`
* コンテナからホストにディレクトリコピー  
`lxc file push -r <コンテナ名>/remotedir /localdir/`

## (調査中)LAN から DHCP で IPアドレスを取得し、LAN から接続できるようにする
### CentOS7のコンテナ
* ホストで実行  
`lxc config device add <コンテナ名> eth1 nic name=eth1 nictype=macvlan parent=enp0s3`
* コンテナ内で実行  
  `vi /etc/sysconfig/network-scripts/ifcfg-eth1`  
    
  ```
  DEVICE=eth1
  BOOTPROTO=dhcp
  ONBOOT=yes
  HOSTNAME=centos7-1
  NM_CONTROLLED=no
  TYPE=Ethernet
  MTU=
  DHCP_HOSTNAME=`hostname`
  ```  
  `systemctl restart network`

