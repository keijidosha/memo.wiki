# 操作
* 実行  
`go run hello.go`
* コンパイル  
`go build hello.go`
* 依存ライブラリダウンロード  
`go get xxx.org/x/xxx`  
~/go/ 配下にソースとバイナリがダウンロードされる。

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

# 変数
## 型
* bool
* string
* int  int8  int16  int32  int64
* uint uint8 uint16 uint32 uint64 uintptr
* byte // alias for uint8
* rune // alias for int32  
     // represents a Unicode code point
* float32 float64
* complex64 complex128
----
* 定数  
  ```golang
  package main
  import "fmt"
  const Pi = 3.14
  func main() {
      fmt.Println(Pi)
  }
  ```
* 型を表示  
  ```golang
  package main
  import "fmt"
  func main() {
      v := 42 // change me!
      fmt.Printf("v is of type %T\n", v)
  }
  ```


## 使用
* 変数初期化
  ```golang
  package main
  import "fmt"
  var i, j int = 1, 2
  func main() {
      var c, python, java = true, false, "no!"
      k := 3
      fmt.Println(i, j, k, c, python, java)
  }
  ```
  「:=」による var を省略した代入は関数内だけ有効

# 制御
## for
* 例1  
  ```golang
  package main
  import "fmt"
  func main() {
      sum := 0
      for i := 0; i < 10; i++ {
          sum += i
      }
      fmt.Println(sum)
  }
  ```
* for の次の変数初期化は省略できる  
  ```golang
  package main
  import "fmt"
  func main() {
      sum := 1
      for ; sum < 1000; {
          sum += sum
      }
      fmt.Println(sum)
  }
  ```
* while として使える  
  ```golang
  package main
  import "fmt"
  func main() {
      sum := 1
      for sum < 1000 {
          sum += sum
      }
      fmt.Println(sum)
  }
  ```
* for の後ろを省略すると永久ループになる  
  ```golang
  package main
  func main() {
      for {
      }
  }
  ```

# 日付・時刻
* 現在時刻
  ```golang
  package main
  import (
      "fmt"
      "time"
  )
  func main() {
      fmt.Println(time.Now())
  }
  ```

