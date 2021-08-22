* Gradleプロジェクトを作成  
  * Spring Initializer を開く  
https://start.spring.io/
  * Gradle Project を選択
    * Java を選択
    * Spring Boot のバージョンを選択
    * Java のバージョンを選択
  * WEBクライアント/サーバーアプリケーションを作成する場合
    * ADD DEPENDENCIES をクリック
    * Spring Web を選択
  * GENERATE をクリック
  * ZIP が DL される
  * DL した ZIP を解凍
  * 解凍したディレクトリを IDEA で開く
* 組み込みの WEB サーバーが起動しないようにする。  
RestTemplate を使うために `spring-boot-starter-web` を依存すると、実行時に WEBサーバーが起動してしまう。  
これを抑止したい場合、application.properties に次の設定を追加。  
`spring.main.web-application-type=none`