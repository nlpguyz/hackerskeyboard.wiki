Welcome to the hackerskeyboard wiki!

# Features to come
1. RIME (中州韵) Input Method Support
2. Custom schemata (拼音、五笔、方言等）
3. Custom theme/skins

# FAQ

* Android Studio is stuck with indexing or building symbols
  The JVM options for Android Studio need to be updated. Go to the menu Help -> Edit Custom VM Options... and enter the following<br>
-Xms256m<br>
-Xmx4192m<br>
-XX:ReservedCodeCacheSize=2048m<br>
-XX:+UseCompressedOops<br>
-XX:MaxPermSize=4096m<br>