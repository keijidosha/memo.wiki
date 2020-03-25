Table of Contents
=================

* [操作](#操作)
* [ラベル](#ラベル)
* [shell](#shell)
* [環境/設定](#環境設定)
   * [日付・時刻を設定](#日付時刻を設定)
   * [タイムゾーン](#タイムゾーン)
   * [ハードウェアクロックをシステムクロックに同期。](#ハードウェアクロックをシステムクロックに同期)
* [swap](#swap)
   * [swap ファイルを 1GB追加。](#swap-ファイルを-1gb追加)
* [service](#service)
* [プロセス](#プロセス)
   * [プロセスを確認する](#プロセスを確認する)
      * [プロセス番号と実行ファイル](#プロセス番号と実行ファイル)
      * [プロセスが使用(オープン)しているファイル](#プロセスが使用オープンしているファイル)
* [ファイル](#ファイル)
* [メモリ](#メモリ)
* [initrd](#initrd)
* [トラブルシューティング](#トラブルシューティング)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)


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
* 最初の 5行を表示  
    ```
    head -n 5 hoge.txt
    ```
* 最後の 5行を表示  
    ```
    tail -n 5 hoge.txt
    ```
* 10から15行目を表示  
    ```
    sed -n -e '10,15p' hoge.txt
    ```
* 20行目だけを表示  
    ```
    sed -n -e '20p' hoge.txt
    ```
* 16進数表示  
    ```
    hexdump -C hoge.bin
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

## トラブルシューティング
* knoppix の CD から起動して、Volume Group で作成したパーティションを認識させる。  
  1. knoppix をダウンロード  
    http://www.ring.gr.jp/archives/linux/knoppix/iso/
  1. CDイメージから knoppix の CD を作成
  1. knoppix の CD から起動
  1. shell を起動
  1. su - で root になる
  1. 次のコマンドを実行します。  
    ```
    lvm vgscan
    Reading all physical volumes. This may take a while...
    Found volume group "VolGroup00" using metadata type lvm2
    ```
    ```
    lvm vgchange -a y
    2 logical volume(s) in volume group "VolGroup00" now active
    ```
    ```
    mount /dev/VolGroup00/LogVol00 /mnt/sda1
    ```
* AMD Athlon 64 X2 に Kernel 2.6.x をセットアップすると、「kernel panic - not syncing:PCI-DMA:high address but no IOMMU.」というエラーが発生。  
  起動時のカーネルパラメータに次のいずれかを指定すると回避できるかもしれません。  
    ```
    -acpi=off~ -iommu=off
    -iommu=soft
    ```
  grub.conf の例
    ```
    default=0~ timeout=5
    splashimage=(hd0,0)/grub/splash.xpm.gz
    hiddenmenu
    title CentOS (2.6.18-8.el5)
    &nbsp;&nbsp;root (hd0,0)
    &nbsp;&nbsp;kernel /vmlinuz-2.6.18-8.el5 ro root=/dev/VolGroup00/LogVol00 &color(blue){acpi=off};
    &nbsp;&nbsp;initrd /initrd-2.6.18-8.el5.img
    ```
* CentOS, Fedora でシャットダウン後、電源が切れない  
シャットダウン実行後、最後に電源が切れないままになるため、その後 BIOS の自動起動や WOL による起動ができない。  
この時コンソールに表示されていたメッセージ~ Shutdown: hdb Power down. acpi_power_off called このメッセージが表示された状態で止まっていました。  
chkconfig で実行しているデーモンを確認すると、acpid が on になっていましたので、acpid を実行しないようにすると、シャットダウン後、電源が切れるようになりました。  chkconfig acpid off /etc/grub.conf のカーネルパラメータに acpi=off を指定する、という方法もあるらしい。  
acpi経由で電源を切ろうとしてうまく動いていない?  
※この時は Dell SC430(Intel Pentium D) + CentOS5.1 の組み合わせでしたが、他のハードや Fedora でも発生している模様。
* CentOS5.x を yum update すると、起動にかなり時間がかかるようになった。  
  現象
  * DHCP設定された eth0 の IPアドレス取得にかなり時間がかかる。
  * syslog が起動しないため、/var/log/message が出力されてない。  
  * dmesgを確認すると selinux で権限が不足らしきメッセージが表示される。  
  何らかのモジュールを update した時に、selinux の設定が enforce になっていたのが原因。/etc/sysconfig/selinux を確認。
* Windows に建てた HTTP サーバからネットワークインストールすると、パッケージの読み込みエラーが頻発する。  
DVDドライブのない PC で、ネットワークインストール用 CD を使って起動し、インストール元として Windows に建てた HTTP サーバを指定すると、パッケージ(RPM)の読み込みエラーが頻発する、という現象。  
Linux に建てた HTTP サーバを指定した場合は発生しないことから、Windows 固有の現象と思われます。 アンチウィルスが邪魔をしているのか?、HTTP サーバを建てている Windows マシンでブラウザを開いて、パッケージ(RPM)をダウンロードしようとした場合も、ダウンロード開始までに 15秒程度時間がかかる。  
  * 解決策  
    Linux マシンに HTTP サーバを建て、DVD をマウントし、そのサーバをインストール元として指定する。
* 起動時に「/dev/hda3 swapon: /dev/hda3: Invalid argument.」というメッセージが表示される  
スワップフアイルが初期化されていない可能性がありますので、初期化しましょう。
    ```
    mkswap /dev/hda3
    ```
* du と df の数字が一致しない  
du で確認したディレクトリ使用量の合計よりも、df で確認したディスク使用量の方がかなり大きい。  
削除したにもかかわらずプロセスが終了していないため、つかんだままになっているファイルが存在しないかを、次のコマンドで確認します。  
    ```
    lsof | grep deleted
    ```