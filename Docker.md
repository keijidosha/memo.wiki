## docker コマンド

* Docker イメージをダウンロード  
docker pull <イメージ名>[:タグ名]  
(例)  
`docker pull ubuntu`
* イメージの一覧を表示する  
docker images -a
* タグ名を指定してイメージを一覧表示  
docker images -a \\*:latest
* イメージの ID だけを表示  
docker images -q
* イメージの中身を確認する  
docker images [option] <イメージ名>[:タグ名]
* イメージを削除する  
docker rmi <イメージ名|イメージID>  
* コンテナから参照されていないメイージをすべて削除  
docker image prune


## docker-machine

* 作成  
docker-machine create [--driver virtualbox] <マシン名>
* 起動  
docker-machine start <マシン名>
* 接続  
docker-machine ssh <マシン名>
* 停止  
docker-machine stop <マシン名>
* 強制停止  
docker-machine kill <マシン名>
* 更新  
docker-machine upgrade <マシン名>
* コピー  
docker-machine scp <ローカルファイルパス> <マシン名>:<コピー先のパス>
* 削除  
docker-machine rm <マシン名>

## Docker インストール

Ubuntu
```
sudo apt update
sudo apt upgrade
sudo apt install docker.io
docker -v
sudo usermod -aG docker $USER
```

CentOS
```
sudo yum install update
sudo yum install docker
```

インストール後
```
# バージョン確認
docker -v
# セキュリティリスクを認識した上でログインユーザーを docker グループに追加
sudo usermod -aG docker $USER
# いったんログアウントすると反映される
exit
# 再ログイン後に docker コマンドを実行できることを確認
docker images
```
