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
