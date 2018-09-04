* トリム  
  ```go
  trimedStr = strings.Trim(" hoge ", " ")
  ```  
  第2パラメータ: 取り除く文字
* 数値変換  
  ```go
  import "strconv"
  import "fmt

  num, err := strconv.Atoi("123")
  if err != nil {
      log.Fatal(err)
  }
  fmt.Println(num)
  ```
* 文字列置換  
  ```go
  str := "Hello Mike !"
  replacedStr := strings.Replace(str, "Hello", "Hi", 1)
  fmt.Println( replacedStr )
  ```  
  第1パラメータ: 置換対象文字列  
  第2パラメータ: 置換前文字列  
  第3パラメータ: 置換後文字列  
  第4パラメータ: 置換回数(-1: すべて置換)
