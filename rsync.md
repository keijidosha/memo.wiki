## rsync で指定するパス
* (正解) /var/log が /opt/log にコピーされます。  
`rsync -auv /var/log/ /opt/log/`
* (間違い) /var/log が /opt/log/log としてコピーされます。  
`rsync -auv /var/log /opt/log/`
* (間違い) /var/log が /opt/log/log としてコピーされます。  
`rsync -auv /var/log /opt/log`
* (正解) /var/log が /opt/log にコピーされます。  
`rsync -auv /var/log /opt`
