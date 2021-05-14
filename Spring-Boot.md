* 組み込みの WEB サーバーが起動しないようにする。  
RestTemplate を使うために `spring-boot-starter-web` を依存すると、実行時に WEBサーバーが起動してしまう。  
これを抑止したい場合、application.properties に次の設定を追加。  
`spring.main.web-application-type=none`