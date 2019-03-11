
## 書式
* 目次と章立て、イメージディレクトリ  
  ```
  :toc:
  :toclevels: 2
  :toc-title: Table of Contents
  :sectnums:
  :chapter-label:
  :imagesdir: images/
  :author: Hoge
  :revnumber: 1.0
  :revdate: 2018/01/01
  :lang: ja
  :doctype: book
  ```
  sectnums を付けて PDF 化すると、各章のタイトルに「Chapter」と文字列が付与される。そこでパラメータ指定のない chapter-label を追加することで「Chapter」消去する。
* テーブル  
  ```
  .テーブルタイトル
  [options="autowidth"]
  |===
  |タイトル1|タイトル2|タイトル3
  
  |明細1-1|明細1-2|明細1-3
  |明細2-1|明細2-2|明細2-3
  |===
  ```
  * 2行結合  
`.2+` を行頭に記述  
(例)  
`.2+|Apple|iPhone`
  * 2列結合  
`2+` を列の前に記述  
(例)  
`|Apple 2+|iPhone`
* 文字色  
`[red]#色を付けたい文字#`  
この方法では PDF に反映されない。=> 最新版の asciidoctor では反映された  
(回避策)  
`pass:[<span style="color:#ff0000">色を変えたい文字</span>]`
* 強調表示(マーカー)  
`#強調したい文字#`
* 改ページ  
`<<<`
* イメージファイル挿入  
`image::<パス>[]`  
(例) `image::./hoge.png[]`

## 変換
* HTMLに変換  
`asciidoctor -d book -o hoge.html -n hoge.adoc`
* PDF に変換  
`asciidoctor-pdf -r asciidoctor-pdf-cjk hoge.adoc -o hoge.pdf`

## 環境構築
* `gem install asciidoctor`
* `gem install --pre asciidoctor-pdf`
* `gem install asciidoctor-pdf-cjk`
