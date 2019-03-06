
* RPM が依存するパッケージをダウンロード  
`yum install --downloadonly --downloaddir=/tmp/hoge/ hoge.rpm`
* ダウンロードしたパッケージをアップデートする  
`yum --nogpgcheck --disablerepo=* update *.rpm`
* ダウンロードしたパッケージをオフラインでインストールする  
`yum --nogpgcheck --disablerepo=* localinstall *.rpm`
