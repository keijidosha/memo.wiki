## mac
* 起動: sudo launchctl load -w /System/Library/LaunchDaemons/org.net-snmp.snmpd.plist
* 停止: sudo launchctl unload -w /System/Library/LaunchDaemons/org.net-snmp.snmpd.plist
* 確認: snmpwalk -v 2c -c public localhost


