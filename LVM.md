## ボリュームグループをマウント  
* ボリュームグループを検索  
    ```
    lvm vgscan
    Reading all physical volumes. This may take a while… Found volume group “VolGroup00” using metadata type lvm2
    ```
* ボリュームグループを使用可に設定  
    ```
    lvm vgchange -a y 2
    logical volume(s) in volume group “VolGroup00” now active
    ```
* 論理ボリュームをマウント  
    ```
    mount /dev/VolGroup00/LogVol00 /mnt/sda1
    ```

## ボリュームグループの名前を変更
* ボリュームグループを使用不可に設定  
    ```
    lvm vgchange -an <ボリュームグループ名>
    ```
* ボリュームグループをリネーム  
    ```
    lvm vgrename <旧ボリュームグループ名> <新ボリュームグループ名>
    ```
