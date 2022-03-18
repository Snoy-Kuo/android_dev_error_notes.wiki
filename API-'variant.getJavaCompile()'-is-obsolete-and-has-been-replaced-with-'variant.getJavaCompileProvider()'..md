## Messages
API 'variant.getJavaCompile()' is obsolete and has been replaced with 'variant.getJavaCompileProvider()'.

## Description
The Android Studio project can build and run, but got error of 'getJavaCompile'. <br/>
But search in the project, find no such words.

## Dev env

 - macOS 11.6 (Big Sur) x64
 - Android Studio Bumblebee Patch 1
 - Android SDK version 27
 - buildTool: 28.0.3
 - Android Gradle Plugin: 3.3.3
 - Gradle: 4.10.3
 - Gradle JDK: corretto-1.8
 - Kotlin: 1.3.72

## Tried approaches
 - [WARNING: API 'variant.getJavaCompile()' is obsolete and has been replaced with 'variant.getJavaCompileProvider()'](https://stackoverflow.com/a/54213973)
   - Add 'android.debug.obsoleteApi=true' to your gradle.properties file which will log error with a more details
   <br/>=> This may be help. But I still can't find out which lib goes wrong.

## Solutions

 - not found yet.