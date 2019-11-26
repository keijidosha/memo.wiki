* UTC での現在時刻を取得する  
  ```Go
  utc, _ := time.LoadLocation("UTC")
  now := time.Now().In(utc)
  ```
