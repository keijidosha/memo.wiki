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