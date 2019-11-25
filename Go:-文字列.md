## 数値
* 数値変換  
  ```go
  import "strconv"
  import "fmt"

  func main() {
      num, err := strconv.Atoi("123")
      if err != nil {
          log.Fatal(err)
      }
      fmt.Println(num)
  }
  ```
* 数値から文字列に変換  
  ```go
  fmt.Println(strconv.Itoa(123))
  ```

## 日付
日付をフォーマットして文字列に変換

```go
now := time.Now()
fmt.Println(now.Format(time.RFC1123))
// Mon, 25 Nov 2019 11:55:35 JST
fmt.Println(now.Format(time.RFC1123Z))
// Mon, 25 Nov 2019 11:55:35 +0900
fmt.Println(now.Format(time.RFC822))
// 25 Nov 19 11:55 JST
fmt.Println(now.Format(time.RFC822Z))
// 25 Nov 19 11:55 +0900
fmt.Println(now.Format(time.RFC850))
// Monday, 25-Nov-19 11:55:35 JST
fmt.Println(now.Format(time.RFC3339))
// 2019-11-25T11:55:35+09:00
fmt.Println(now.Format(time.RFC3339Nano))
// 2019-11-25T11:55:35.587984+09:00

// ISO8601
fmt.Println(now.Format("2006-01-02T15:04:05.000Z"))
// 2019-11-25T11:55:35.587Z
fmt.Println(now.Format("2006-01-02T15:04:05.999Z"))
// 2019-11-25T11:55:35.587Z
```

## 文字列置換

  ```go
  str := "Hello Mike !"
  replacedStr := strings.Replace(str, "Hello", "Hi", 1)
  fmt.Println( replacedStr )
  ```  
  第1パラメータ: 置換対象文字列  
  第2パラメータ: 置換前文字列  
  第3パラメータ: 置換後文字列  
  第4パラメータ: 置換回数(-1: すべて置換)

## 正規表現

  ```go
  package main

  import (
      "fmt"
      "regexp"
      "strings"
  )

  var rgx = regexp.MustCompile(`(\d{2}):(\d{2}):(\d{2})`)

  func main() {
      if result := rgx.FindStringSubmatch("09:15:30"); len(result) >= 4 {
          fmt.Println("Hour=", result[1])
          fmt.Println("Minute=", result[2])
          fmt.Println("Second=", result[3])
      }
  }
  ```

## その他

* トリム  
  ```go
  trimedStr = strings.Trim(" hoge ", " ")
  ```  
  第2パラメータ: 取り除く文字

