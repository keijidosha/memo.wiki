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