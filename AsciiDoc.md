
## 書式
* 目次と章立て、イメージディレクトリ  
  ```
  :toc:
  :toclevels: 2
  :sectnums:
  :imagesdir: images/
  ```
* テーブル  
  ```
  .テーブルタイトル
  |===
  |タイトル1|タイトル2|タイトル3
  
  |明細1-1|明細1-2|明細1-3
  |明細2-1|明細2-2|明細2-3
  |===
  ```
* 改ページ  
`<<<`

## 変換
* HTMLに変換  
`asciidoctor -d book -o hoge.html -n hoge.adoc`
* PDF に変換  
`sh asciidoctor-pdf -r asciidoctor-pdf-cjk hoge.adoc -o hoge.pdf`

## 環境構築
* `gem install asciidoctor`
* `gem install --pre asciidoctor-pdf`
* `gem install asciidoctor-pdf-cjk`
