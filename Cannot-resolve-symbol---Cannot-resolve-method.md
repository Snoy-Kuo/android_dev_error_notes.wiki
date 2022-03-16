## Message
Cannot resolve symbol 'somePackage'<br/>
Cannot resolve method 'getResources' in 'SomeActivity'

## Description
The Android Studio project can build and run, but got error of that symbol or method.

## Dev env

 - macOS 11.6 (Big Sur) x64
 - Android Studio Bumblebee Patch 1
 - Android SDK version 27
 - buildTool: 28.0.3
 - Android Gradle Plugin: 3.2.1
 - Gradle: 4.10.1
 - Gradle JDK: corretto-1.8
 - Kotlin: 1.3.72

## References
 - [Java project with Gradle in IntelliJ IDEA: cannot resolve symbol 'google' but project compiles](https://stackoverflow.com/questions/24600804/java-project-with-gradle-in-intellij-idea-cannot-resolve-symbol-google-but-pr)
   - sync proj with gradle files.
   - not work for me.
 - [Android Studio 出现“Cannot resolve symbol” 解决办法](https://blog.csdn.net/WuLex/article/details/83414031)
   - Invalidate caches / restart
   - sync proj with gradle files.
   - comment out dependencies libs -> sync -> uncomment -> sync
   - modify dependencies libs version -> sync
   - delete /username/.gradle folder
   - none of the above approaches works for me.
 - 

## Solutions
 - 