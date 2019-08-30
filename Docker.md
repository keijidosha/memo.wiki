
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
