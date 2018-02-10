Welcome to the hackerskeyboard wiki!

# FAQ

* Android Studio is stuck with indexing or building symbols
  The JVM options for Android Studio need to be updated. Go to the menu Help -> Edit Custom VM Options... and enter the following<br>
-Xms256m<br>
-Xmx4192m<br>
-XX:ReservedCodeCacheSize=2048m<br>
-XX:+UseCompressedOops<br>
-XX:MaxPermSize=4096m<br>