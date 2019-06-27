1. /usr/libexec/java_home -V  
   ```
   Matching Java Virtual Machines (3):
    11.0.3, x86_64:	"AdoptOpenJDK 11"	/Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home
    11.0.2, x86_64:	"OpenJDK 11.0.2"	/Library/Java/JavaVirtualMachines/jdk-11.0.2.jdk/Contents/Home
    1.8.0_201, x86_64:	"Java SE 8"	/Library/Java/JavaVirtualMachines/jdk1.8.0_201.jdk/Contents/Home

   /Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home
   ```
1. cd /Applications/FreeMind.app/Contents/PlugIns/  
1. ln -s /Library/Java/JavaVirtualMachines/jdk1.8.0_201.jdk .  
1. vim /Applications/FreeMind.app/Contents/Info.plist  
   ```
   <key>JVMRuntime</key>
   <string>jdk1.8.0_201.jdk</string>
   ```

(参考) https://freemind.asia/faqs/mac/sierra.html