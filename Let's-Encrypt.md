### Mac に certbot をインストール
`brew install certbot`

### Bitnami Redmine 用 SSL証明書を作成
* 作業用ディレクトリ作成  
  ```
  cd ~/tmp
  mkdir hoge.example.com
  cd hoge.example.com
  ```
* 証明書を対話的にリクエスト  
  `certbot certonly --logs-dir . --work-dir . --config-dir . --manual -d hoge.example.com`  
  
  ```
  - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
  Create a file containing just this data:
  2J_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  And make it available on your web server at this URL:
  http://redmine.sgap.jp/.well-known/acme-challenge/2J_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
  ```
* サーバに認証用ファイルを作成  
  ```
  cd /opt/redmine-x.x.x/apps/redmine/htdocs/public
  mkdir -p .well-known/acme-challenge
  vim .well-known/acme-challenge/2J_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  2J_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  ```
* 次のパスに受信した証明書をコピー
  ```
  SSLCertificateFile "/opt/redmine-x.x.x/apache2/conf/cert.pem"
  SSLCertificateKeyFile "/opt/redmine-x.x.x/apache2/conf/privkey.pem"
  SSLCertificateChainFile "/opt/redmine-x.x.x/apache2/conf/chain.pem"
  ```
* HTTPサーバリスタート  
  `sh /opt/redmine-x.x.x/ctlscript.sh restart apache`