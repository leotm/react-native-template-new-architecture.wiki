# Source
- https://source.android.com
- https://android-review.googlesource.com
- https://ci.android.com/builds/branches/aosp-master/grid

# Gradle
* https://docs.gradle.org/current/release-notes.html
* https://docs.gradle.org/X.X-rc-X/release-notes.html
* https://docs.gradle.org/nightly/release-notes.html

- https://gradle.com/training

* https://github.com/gradle/gradle

# AGP
* https://maven.google.com/web/index.html#com.android.tools.build:gradle
* https://mvnrepository.com/artifact/com.android.tools.build/gradle?repo=google
* https://android.googlesource.com/platform/tools/base/+log

# NDK
* https://developer.android.com/ndk/downloads
* https://developer.android.com/ndk/downloads#beta-downloads

# Emu's
- https://dl.google.com/android/repository/emulator-darwin_aarch64-XXXXXXX.zip
- e.g. https://dl.google.com/android/repository/emulator-darwin_aarch64-8129060.zip
- installs to `/Users/<user>/Library/Android/sdk/emulator`

# Android Studio
* https://androidstudio.googleblog.com
* https://developer.android.com/studio/releases

## ⚠️ _Beware of bugz_ ⚠️

<img width="873" alt="Screenshot 2022-02-11 at 17 07 41" src="https://user-images.githubusercontent.com/1881059/153636489-c9fa3a81-7170-459a-b94d-aff81444be12.png">

```sh
!bootstrap.error.message.internal.error.please.refer.to.0!https://code.google.com/p/android/issues!

java.lang.IllegalAccessError: class com.intellij.idea.StartupUtil (in unnamed module @0x11a5a6ea) cannot access class sun.awt.AWTAutoShutdown (in module java.desktop) because module java.desktop does not export sun.awt to unnamed module @0x11a5a6ea
    at com.intellij.idea.StartupUtil.start(StartupUtil.java:301)
    at com.intellij.idea.Main.bootstrap(Main.java:140)
    at com.intellij.idea.Main.main(Main.java:83)

-----
!bootstrap.error.message.jre.details!16.0.1+9 x86_64 (AdoptOpenJDK)
/Library/Java/JavaVirtualMachines/adoptopenjdk-16.jdk/Contents/Home!
```