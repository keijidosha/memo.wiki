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
