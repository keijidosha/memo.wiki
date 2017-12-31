## 操作
* シングルユーザモードで起動。
  1. 起動時に表示されるカウントダウンの画面で何かキーを押す。
  1. パーティションの一覧が表示されるので e を押す。
  1. xxxKernelxxx を選択して e(edit)を押す。
  1. パラメータの最後に single を入力して Enter を押す。
  1. b(boot)を押して起動する。  
  この時 /(ルートディレクトリ)はリードオンリーでマウントされています。 そのため、設定ファイルの編集などはできません。 読み書き可能にするためには、再マウントします。
      ```
      mount -n -o remount,rw /dev/hda1
      ```
* knoppix を使ってメンテナンス目的で起動する場合の、起動パラメータ  
knoppix 2 noswap vga=normal
* ps コマンドをコンソールの右端で切れないように表示する。  
ps axww
* ps コマンドを環境変数も含めた長い表示形式で、ツリー表示する。  
ps alefxww
* 起動時に実行するサービスを設定・確認する。 
  * TurboLinux の場合  
  turboservice
  * RedHat の場合  
  ntsysv
* リスンしているポートを表示する。  
nmap localhost
* ランレベルごとに実行されるサービスの一覧を表示、設定  
  * 表示  
  chkconfig –list
  * 設定  
  chkconfig –level <ランレベル> <サービス名(例:ssh)> on|off
* inode の消費状況を表示  
df -i
* sudo で実行するコマンドにリダイレクトを使う。  
sh -c パラメータを使います。
    ```
    sudo sh -c "command xxx > xxx.log"
    ```
* USBメモリを使う。  
    ```
    mkdir /media/usbfm
    mount -t vfat /dev/sda1 /media/usbfm
    ```
  または  
    ```
    mount -t vfat /dev/sda2 /media/usbfm
    ```
  デバイス名は USBメモリを挿した直後に dmesg で確認することができます。
* マウントを解除  
    ```
    umount /media/usbfm
    eject /dev/sda2
    ```
* DVD+/-RWをフォーマット  
    ```
    dvd+rw-format -full /dev/dvdwriter
    ```
  または  
    ```
    dvd+rw-format -blank=full /dev/dvdwriter
    ```
* DVD+/-RWにデータを追記  
root で行う必要があります。(sudo では実行できません。)
    ```
    growisofs -Z /dev/dvdwriter -R -J <ファイル名> または <ディレクトリ名>
    ```
* 複数に分割されたファイルを結合  
(例) splitedfile.001, splitedfile.002, splitedfile.003 を originalfile.dat に結合
    ```
    cat splitedfile.* > originalfile.dat
    ```
* 複数のディレクトリを一気に作成する。  
例えば RPM 作成用ディレクトリを一気に作成する場合。
    ```
    mkdir -p ~/rpm/{BUILD,SOURCES,SPECS,SRPMS,RPMS/{i386,i586,i686,noarch}}
    ```

## ラベル
* ディスクパーティションにラベルを付ける。  
`e2label <device> <ラベル名>`  
(例)  
`e2label /dev/sda3 mydata`
* パーティションのラベルを表示。  
`e2label <device>`  
(例)  
`e2label /dev/sda3`
* ラベルを指定してパーティションをマウント  
`mount -t <fstype> -L <ラベル> <マウント先>`  
(例)  
`mount -t ext3 -L data /data`
* パーティションのバックアップ  
`dd if=/dev/sda1 bs=8129 | gzip > host1_xvda-sda1.gz`  
この時は Xen 仮想VM 用に割り当てたパーティションをバックアップしました。

## shell
* kshell 等で補完機能を使えるようにする。  
`set -o emacs`

## 環境/設定
### 日付・時刻を設定
* 時刻を設定  
    ```
    date -s 18:00
    ```
* 2009.04.01 00:00:00 に設定  
    ```
    date -s 090401
    date -s "2009/04/01 00:00:00"
    ```
* 2009.04.01 15:30:00 に設定  
    ```
    date -s "090401 15:30:00"
    date -s "2009/04/01 15:30:00"
    ```
(参考)  
http://www.atmarkit.co.jp/flinux/rensai/eeepc01/eeepc01b.html   
http://itpro.nikkeibp.co.jp/article/COLUMN/20060228/231082/
* 経過秒数を日付・時刻に変換して表示  
`perl -e '$dt = localtime <経過秒数>; print “$dt\n”;'`

### タイムゾーン
* タイムゾーンを日本(+0900)に設定  
`ln -s /usr/share/zoneinfo/Japan /etc/localtime`

### ハードウェアクロックをシステムクロックに同期。
```
hwclock –systohc
```
> Fedora Core で「kernel-headers is needed by xxx」というメッセージが表示されるが、Fedore Core には「kernel-headers」の RPM が含まれていない。  
> Fedora Core に gcc を入れようとすると、依存関係から kernel-headers が必要となりますが。Fedora Core には kernel-headers の RPM が含まれていません。  
代わりに glibc-kernheaders を使うとうまくいきます。

## swap
### swap ファイルを 1GB追加。  
1. swap ファイル用ディレクトリを作成  
    ```
    mkdir /var/swap
    cd /var/swap
    ```
1. swap 用ファイルを作成  
    ```
    dd if=/dev/zero of=swap1 bs=1024 count=1024000
    読み込んだブロック数は 1024000+0
    書き込んだブロック数は 1024000+0
    ```
1. 作成したファイルを swap ファイルとして初期化
    ```
    /sbin/mkswap swap1
    Setting up swapspace version 1, size = 104853504 kB
    ```
1. 作成した swap ファイルを優先度30でアクティブに設定
    ```
    /sbin/swapon swap1 -p 30
    ```
1. swap ファイルの状況を表示
    ```
    /sbin/swapon -s
    Filename                                Type            Size    Used    Priority
    /dev/mapper/VolGroup00-LogVol01         partition       524280  0       -1
    /var/swap/swap1                         file            599992  0       30
    ```
1. swap ファイルをはずしてみる
    ```
    /sbin/swapoff -a swap1
    ```
1. swap ファイルの状況を表示してみるが、何も表示されない
    ```
    /sbin/swapon -s
    ```
1. 再び swap ファイルをアクティブに
    ```
    /sbin/swapon swap1 -p 30
    ```
## service
* /etc/rc.d/init.d 配下にある、自作の起動/停止用スクリプトを service に登録  
次の行をスクリプトに記述しておく  
`chkconfig: 345 99 01`
* 345  
on にする runlevel
* 99  
on にする時用のシンボリックリンクの番号 ⇒ 起動する順序  
* 01  
off にする時用のシンボリックリンクの番号 ⇒ 停止する順序
* 登録する  
`chkconfig –add xxx`

## プロセス
* プロセスの優先度を変更  
プロセスID を指定
    ```
    renice <優先度> -p <プロセスID>
    ```
* ユーザ名を指定
    ```
    renice <優先度> -u <ユーザ名>  
    ```
  :優先度|-20(最優先) ～ 19(一番後回し) の間で指定

### プロセスを確認する
#### プロセス番号と実行ファイル  
* 実行ファイルからプロセス番号をしらべる  
    ```
    fuser (実行ファイル)
    ```
* プロセス番号から実行ファイルをしらべる  
    ```
    ls -l /proc/(プロセス番号)/exe
    ```
* プロセス番号と実行中のファイルの関連をしらべる  
    ```
    pstree -p, ps aux , top または ls -lv /proc/[0-9]*/exe
    ```
* ファイル/ポート/ファイルシステムとプロセス  
    ```
    fuser -v (ファイル|ディレクトリ)
    ```
  プロセス番号にはファイルへのアクセス形式を表すマークがつく.
  * c(カレントディレクトリ)
  * e(実行ファイル)
  * f(オープンファイル)
  * r(ルートディレクトリ)
  * m(mmap されたファイルか共有ライブラリ)
* TELNET ポートにアクセスしているプロセス.   
    ```
    fuser -v telnet/tcp
    ```
  /etc/servicesを参照.
* ファイルシステム上のファイルにアクセスしているすべてのプロセス.  
    ```
    fuser -mv (マウントポイント)
    ```
  umount でデバイスを使用中のときに確認に使える.
#### プロセスが使用(オープン)しているファイル  
* 使用中のファイル/socket/pipe をしらべる.  
    ```
    ls -lv /proc/(プロセス番号)/fd |sed -n 's/^.* -> //p'
    ```
* ファイルのみを表示する場合  
    ```
    ls -lv /proc/(プロセス番号)/fd |sed -n 's:^.* -> /:/:p'
    ```

## ファイル
* バイナリ(実行)ファイルの依存関係を表示  
    ```
    ldd <ファイル名>
    ```

## メモリ
* OOM Killer を無効に設定する。  
    ```
    echo 0 > /proc/sys/vm/oom-kill
    ```
* OOM Killer にこのプロセスは対象外であることを通知する。  
    ```
    echo -17 > /proc/〈PID〉/oom_adj
    ```
* malloc の overcommit を無効にする。  
  カーネルパラメータを次のように設定。
    ```
    vm.overcommit_memory=2
    ```
* overcommit を無効にした時の、全プロセスで malloc 可能なメモリサイズの計算式  
  swap領域のサイズ[MB] + (物理メモリ量[MB] * overcommit_ratio / 100)
* メモリを占有している順番でプロセスを表示  
  ps -axl –sort -vsize または top を実行して、'M'(大文字のM)をタイプ

## initrd
* initrd の中身を展開して見る  
  1. mkdir /tmp/initrd
  1. cd /tmp/initrd  
    した後
  1. gzip -dc /boot/initrd-2.6.xx-xxx.img | cpio -id  
    または  
    zcat /boot/initrd-2.6.xx-xxx.img | cpio -i -c  
  1. 展開したファイルを編集してブートイメージを作成する場合は  
    find . | cpio --quiet -c -o | gzip -c > /boot/initrd-2.6.xx-xxx_2.img
