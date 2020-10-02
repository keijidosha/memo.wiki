標準入力から受け取った JSON　を pretty print
```curl http://host/api/json | php -r 'echo json_encode(json_decode(fgets(STDIN)), JSON_PRETTY_PRINT);'```

CentOS6 に PHP 5.6 をインストール
```
sudo rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm
sudo rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
sudo yum install --enablerepo=remi,remi-php56 php php-devel php-mbstring php-pdo php-gd php-xml php-mcrypt php-mysqlnd
```

コマンドラインからの OPCacheクリアサンプル
```
#!/bin/bash
WEBDIR=/var/www/html/
RANDOM_NAME=$(head /dev/urandom | tr -dc A-Za-z0-9 | head -c 13)
echo "<?php opcache_reset(); ?>" > ${WEBDIR}${RANDOM_NAME}.php
curl http://localhost/${RANDOM_NAME}.php
rm ${WEBDIR}${RANDOM_NAME}.php
```
(引用) http://phpweb.hostnet.com.br/manual/ja/function.opcache-reset.php
