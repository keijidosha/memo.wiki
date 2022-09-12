## Spotlight
* 拡張子での絞り込みは「ファイル名:*.txt」
* FreeMind ファイル検索時は「種類:ディベロッパ」
* そのファイルの場所を開くには、「command + R」キーを押します
* ターミナルからの検索例  
mdfind -onlyin ~ "kMDItemDisplayName='\*.txt'"  
mdfind -onlyin ~ "kMDItemTextContent=='\*検索文字列\*'"  
mdfind -onlyin ~ "kMDItemDisplayName='\*.txt' && "kMDItemTextContent=='\*検索文字列\*'"  

## Tips

* FTPサーバを起動・停止する
  * 起動  
  ```sudo launchctl load -w /System/Library/LaunchDaemons/ftp.plist```
  * 停止  
  ```sudo launchctl unload -w /System/Library/LaunchDaemons/ftp.plist```
* アプリを 2個起動する
  * アプリを起動する  
    `open -n <アプリのパス, 例:/Application/Hoge.app>`
  * ファイルを開く  
    `open -n <アプリと関連づけられたファイル>`
* スクリーンショットの保存先フォルダを指定(変更)する  
`defaults write com.apple.screencapture location <保存先フォルダ>/;killall SystemUIServer`  
(参考) [Macのスクリーンショットの保存先を変更する](https://book.mynavi.jp/macfan/detail_summary/id=90165)  
デフォルトに戻す場合は  
`defaults delete com.apple.screencapture location; killall SystemUIServer`  
(参考) [Mac - スクリーンショットで撮影した画像の保存場所を変更](https://pc-karuma.net/mac-customize-screencapture-location/)
* tar で圧縮する時、._ で始まる隠しファイルが含まれないようにする。  
COPYFILE_DISABLE=1 を付けて実行する。  
(例) `COPYFILE_DISABLE=1 tar zcvf hoge.tar.gz hoge/`
* アカウント切り替え時に、Tunnelblick が起動しないようにする(二重起動を防ぐ)  
Tunnelblick を起動させたくないアカウント配下の、次のファイルを別の場所に移動、または削除。  
`~/Library/LaunchAgents/net.tunnelblick.tunnelblick.LaunchAtLogin.plist`
* ISO イメージをマウント  
`hdiutil attach xxx.iso`  
アンマウント  
`hdiutil detach /Volumes/xxx`  
* sudo で入力するパスワードのタイムアウト時間を変更  
(例) 1時間に設定する場合  
sudo visudo  
`Defaults    timestamp_timeout=3600`


## pmset

|項目名|説明|
|:---|---|
|sleep|スリープさせるまでの時間|
|displaysleep|ディスプレイをスリープさせるまでの時間|
|womp|ネットワークからのスリープ解除を - 1:有効, 0:無効|
|ttyskeepawake|リモートログイン中は - 1:スリープしない, 0:する|
|hibernatemode|0:sleep, 3:safe sleep, 25:deep sleep|

* pmset sleepnow  
今すぐスリープする

## トラブルシューティング

* Touch Bar のある Mac で、日本語変換をキャンセルするのに、ESCキーを 2度押ししないと戻れない。  
[システム環境設定] - [キーボード] - [ユーザー辞書] で [Touch Barに入力候補を表示] のチェックを外すと解消。
* df コマンドで表示されるディスク残量が、Finder のステータスバーに表示される空き容量と比較してかなり少ない  
ローカルスナップショットで使っている容量が Finder には解放対象として使用量に含まれていないため。  
  * ローカルスナップショット一覧表示  
    tmutil listlocalsnapshots /  
    ```
    com.apple.TimeMachine.2021-02-23-142244
    com.apple.TimeMachine.2021-02-24-075912
    ```
  * ローカルスナップショットを削除  
`sudo tmutil deletelocalsnapshots 2021-02-23-142244`

