* tar ファイルに圧縮後、圧縮したファイルを削除。  
    ```
    tar zcvf xxx.tar.gz –remove-files *.txt
    ```
* tar ファイルに格納されたファイルの内容を画面に表示  
  * すべてのファイルを画面に表示
    ```
    tar zxOf xxx.tar.gz
    ```
  * 特定のファイルを画面に表示  
    ```
    tar zxOf xxx.tar.gz foo.txt
    ```
  (ワイルドカード指定はダブルクォートで囲む)
    ```
    tar zxOf xxx.tar.gz “*.txt”
    ```
* vi, less を使って tar に格納されたファイルを表示  
    ```
    tar zxOf xxx.tar.gz “*.txt” | less
    tar zxOf xxx.tar.gz “*.txt” | view -
    tar zxOf xxx.tar.gz “*.txt” | vi -R -
    ```
