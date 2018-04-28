# 操作
* 実行  
`go run hello.go`
* コンパイル  
`go build hello.go`
* 依存ライブラリダウンロード  
`go get xxx.org/x/xxx`  
~/go/ 配下にソースとバイナリがダウンロードされる。

# 日付・時刻
* 現在時刻
  ```golang
  import (
  	"fmt"
  	"time"
  )
  
  func main() {
  	fmt.Println(time.Now())
  }
  ```

# 関数呼び出し
* 名前付き戻り値
  ```golang
  package main
  
  import "fmt"
  
  func split(sum int) (x, y int) {
  	x = sum * 4 / 9
  	y = sum - x
  	return
  }
  
  func main() {
  	fmt.Println(split(17))
  }
  ```