## 日付

### 日付を取得する

* 今日の日付  
date +%Y%m%d
* 現在の日付時刻  
date +%Y%m%d%H%M%S
* 昨日の日付  
date -v-1d +%Y%m%d
* 明日の日付  
date -v+1d +%Y%m%d
* 今月1日  
date -v1d +%Y%m%d
* 翌月1日  
date -v+1m -v1d +%Y%m%d
* 今月末日  
date -v+1m -v1d -v-1d +%Y%m%d

### 日付(時刻)をファイル名にする
    today=`date +%Y%m%d.txt`
    echo hoge > ${today}
    
    now=`date +%Y%m%d%H%M%S.txt`
    echo hoge > ${now}

## 計算する

### 10進数計算する

#### expr を使う
`expr 3 "*" 5`
#### $(()) を使う
`echo $((3 * 5))`
#### bc を使う
echo "3 * 5" | bc
または bc コマンドを実行して、対話的に計算式を入力

### 16進数 ⇔ 10進数計算する

* 10進数 => 16進数  
printf '0x%x\n' 255
* 16進数 => 10進数  
printf '%d\n' 0xff

## 文字列置換

* ${parameter#word}      先頭から前方最短一致した位置まで取り除きます
* ${parameter##word}    先頭から前方最長一致した位置まで取り除きます
* ${parameter%word}     末尾から後方最短一致した位置まで取り除きます
* ${parameter%%word}  末尾から後方最長一致した位置まで取り除きます
* ${parameter/before/after}  最初に一致した文字列を置換します
* ${parameter//before/after}  一致した文字列をすべて置換します

## その他
#### 条件文
* find を実行した結果、見つかったファイルの行数が 1行以上の場合だけ、条件が成立し、処理を実行。  
    ```
    if [ `find /tmp/foo -name '*.txt' -type f | wc -l` -gt 0 ] ; then
        # 処理
    fi
    ```
