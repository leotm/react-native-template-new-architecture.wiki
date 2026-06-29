https://developer.android.com/guide/platform

https://developer.android.com/about/versions
https://apilevels.com

https://cs.android.com

---

rncli > gradlew
- metro > index.android.bundle
- hermesc > index.android.bundle.hbc
- rngp > node(codegen) > moduleJSI.h, moduleJSI.cpp
- javac/kotlinc (.class)
- ndk: /android/CMakeLists.txt > clang (.cpp -> .o -> .so native machinecode)
- d8/r8 (app+libs .class -> classes.dex)
- .apk

runtime
- .apk
- ART(vm>process): classes.dex(bytecode: MainApplication.kt > SoLoader)
- /lib/<cpu-arch>/libfbjni.so, libyoga.so, libhermes.so, libreactnative.so, libappmodules.so
- MainActivity.kt
- mmap: /assets/index.android.bundle(hbc)

---

# SDK

- Nov 2007 - Android SDK
- Oct 2008 - Google Play (service)
- Oct 2010 - <s>Google TV (OS)</s>
- Mar 2014 - Wear/Watch (OS)
- Jun 2014 - Android TV (OS)

# Source

- https://source.android.com
- https://android-review.googlesource.com
- https://ci.android.com/builds/branches/aosp-master/grid

# Gradle

> ...open-source build automation tool focused on flexibility and performance...

> ...build scripts are written using a Groovy or Kotlin DSL...

- https://newsletter.gradle.com

* https://docs.gradle.org/current/release-notes.html
* https://docs.gradle.org/X.X-rc-X/release-notes.html
* https://docs.gradle.org/nightly/release-notes.html

_~/.gradle/caches/*_

```sh
cd android
./gradlew wrapper --gradle-version=7.x --distribution-type=all
```

- https://gradle.com/training

* https://github.com/gradle/gradle

```sh
gradle <command> -PreactNativeArchitectures=arm64-v8a
```

# AGP

> The Android Studio build system is based on Gradle, and the Android Gradle plugin adds several features that are specific to building Android apps

> Altho the Android plugin is typically updated in lock-step with Android Studio, the plugin (and the rest of the Gradle system) can run independent of Android Studio and be updated separately

* https://developer.android.com/studio/projects/install-ndk#default-ndk-per-agp
* https://maven.google.com/web/index.html#com.android.tools.build:gradle
* https://mvnrepository.com/artifact/com.android.tools.build/gradle?repo=google
* https://android.googlesource.com/platform/tools/base/+log

# NDK

> ...a toolset that lets you implement parts of your app in native code, using languages like C and C++

> For certain types of apps, this can help you reuse code libraries written in those languages

* https://developer.android.com/ndk/downloads
* M1: https://github.com/android/ndk/issues/1299

# Emu's

- <s>e.g. https://dl.google.com/android/repository/emulator-darwin_aarch64-8129060.zip</s>
- e.g. https://dl.google.com/android/repository/sys-img/google_apis/arm64-v8a-31_r09.zip
- installs to `/Users/<user>/Library/Android/sdk/emulator`

```sh
emulator -list-avds
emulator -avd Pixel_3a_API_31_arm64-v8a -wipe-data
```

# Android Studio (IDE)

* https://androidstudio.googleblog.com
* https://developer.android.com/studio/releases

<details>
 <summary>Badges badges everywhere</summary>
 <img width="680" alt="Screenshot 2022-02-23 at 11 57 46" src="https://user-images.githubusercontent.com/1881059/155315064-ef415f15-4735-49a4-9c5d-a9bdeef32a1f.png">
</details>

# Logs

```sh
/Users/<user>/Library/Logs/Google
```

# Codegen

```
android/.gradle/
android/.idea/
android/app/build/
android/build/
android/local.properties
```

# Bundles

- `android/app/build/ASSETS/createBundleReleaseJsAndAssets/index.android.bundle`
- `android/app/build/generated/sourcemaps/react/release/index.android.bundle.map`

+ `android/app/build/outputs/bundle/debug/app-debug.aab`
+ `android/app/build/outputs/bundle/release/app-release.aab`

# JDK

_Any aarch64 JDK v11+ (unofficial, [~x2 faster](https://github.com/facebook/react-native-website/pull/3027#discussion_r835914930)), official 32-bit slower_

```sh
java --version # Current
```

```sh
/usr/libexec/java_home -V # JVMs
```

```sh
export JAVA_HOME=`/usr/libexec/java_home -v 11` # Set v11
```

https://github.com/mdogan/homebrew-zulu#versions

<details>
<summary>Set JDK for Android Studio</summary>
<img width="1440" alt="Screenshot 2022-04-03 at 16 26 21" src="https://user-images.githubusercontent.com/1881059/161435388-88706904-6f8e-4108-b635-43c7b5f46c41.png">
</details>

[Setting up the development environment](https://reactnative.dev/docs/next/environment-setup?guide=native&os=macos&platform=android)

_[Which version of JDK should I use? (whichjdk.com)](https://news.ycombinator.com/item?id=28820601)_

## Set project custom

```properties
# gradle.properties
# ...
# Android Studio (aarch64 or aarch32) e.g.
org.gradle.java.home=/Users/<user>/Library/Java/JavaVirtualMachines/azul-18.0.1/Contents/Home
# Brew e.g.
org.gradle.java.home=/Library/Java/JavaVirtualMachines/zulu-18.jdk/Contents/Home
```

## Switch locally

```sh
jenv add <path>
```

# Build Tools

e.g.
- https://dl.google.com/android/repository/build-tools_r33-rc3-macosx.zip to
- `/Users/<user>/Library/Android/sdk/build-tools/33.0.0-rc3`

# ADB

## Connect device

```sh
adb reverse tcp:8097 tcp:8097
```

## Install apk

```sh
adb install <path-to-apk>
```

## Uninstall app

```sh
adb uninstall <applicationId>
```

_e.g. io.metamask_

---

# 🐛

## Android app:install

<details>

```sh
Execution failed for task ':app:installDebug'
> java.util.concurrent.ExecutionException: com.android.builder.testing.api.DeviceException: com.android.ddmlib.InstallException: INSTALL_FAILED_INSUFFICIENT_STORAGE
```

Wipe/reset (`-wipe-data`) emu data (user data image copied from initdata)

---

```sh
Execution failed for task ':app:installDebug'
> java.util.concurrent.ExecutionException: com.android.builder.testing.api.DeviceException: com.android.ddmlib.InstallException: Unknown failure: Exception occurred while executing 'install':
  android.os.ParcelableException: java.io.IOException: Requested internal only, but not enough space
```

Restart emu

</details>

## Android Studio

<details>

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

```
Internal error. Please refer to https://code.google.com/p/android/issues

com.intellij.ide.plugins.StartupAbortedException: UI initialization failed
    at com.intellij.idea.StartupUtil.lambda$start$15(StartupUtil.java:268)
    at java.base/java.util.concurrent.CompletableFuture.uniExceptionally(CompletableFuture.java:986)
    at java.base/java.util.concurrent.CompletableFuture$UniExceptionally.tryFire(CompletableFuture.java:970)
    at java.base/java.util.concurrent.CompletableFuture.postComplete(CompletableFuture.java:506)
    at java.base/java.util.concurrent.CompletableFuture.postFire(CompletableFuture.java:610)
    at java.base/java.util.concurrent.CompletableFuture$UniRun.tryFire(CompletableFuture.java:791)
    at java.base/java.util.concurrent.CompletableFuture$Completion.run(CompletableFuture.java:478)
    at java.desktop/java.awt.event.InvocationEvent.dispatch(InvocationEvent.java:316)
    at java.desktop/java.awt.EventQueue.dispatchEventImpl(EventQueue.java:770)
    at java.desktop/java.awt.EventQueue$4.run(EventQueue.java:721)
    at java.desktop/java.awt.EventQueue$4.run(EventQueue.java:715)
    at java.base/java.security.AccessController.doPrivileged(AccessController.java:391)
    at java.base/java.security.ProtectionDomain$JavaSecurityAccessImpl.doIntersectionPrivilege(ProtectionDomain.java:85)
    at java.desktop/java.awt.EventQueue.dispatchEvent(EventQueue.java:740)
    at java.desktop/java.awt.EventDispatchThread.pumpOneEventForFilters(EventDispatchThread.java:203)
    at java.desktop/java.awt.EventDispatchThread.pumpEventsForFilter(EventDispatchThread.java:124)
    at java.desktop/java.awt.EventDispatchThread.pumpEventsForHierarchy(EventDispatchThread.java:113)
    at java.desktop/java.awt.EventDispatchThread.pumpEvents(EventDispatchThread.java:109)
    at java.desktop/java.awt.EventDispatchThread.pumpEvents(EventDispatchThread.java:101)
    at java.desktop/java.awt.EventDispatchThread.run(EventDispatchThread.java:90)
Caused by: java.util.concurrent.CompletionException: java.lang.IllegalAccessException: symbolic reference class is not accessible: class com.apple.laf.AquaLookAndFeel, from class com.intellij.ide.ui.laf.darcula.DarculaLaf (unnamed module @6ae7f2a3)
    at com.intellij.idea.StartupUtil.lambda$scheduleInitUi$22(StartupUtil.java:464)
    at java.base/java.util.concurrent.CompletableFuture$UniRun.tryFire(CompletableFuture.java:783)
    ... 14 more
Caused by: java.lang.IllegalAccessException: symbolic reference class is not accessible: class com.apple.laf.AquaLookAndFeel, from class com.intellij.ide.ui.laf.darcula.DarculaLaf (unnamed module @6ae7f2a3)
    at java.base/java.lang.invoke.MemberName.makeAccessException(MemberName.java:957)
    at java.base/java.lang.invoke.MethodHandles$Lookup.checkSymbolicClass(MethodHandles.java:3675)
    at java.base/java.lang.invoke.MethodHandles$Lookup.resolveOrFail(MethodHandles.java:3647)
    at java.base/java.lang.invoke.MethodHandles$Lookup.findConstructor(MethodHandles.java:2757)
    at com.intellij.ide.ui.laf.darcula.DarculaLaf.createBaseLaF(DarculaLaf.java:345)
    at com.intellij.idea.StartupUtil.lambda$scheduleInitUi$22(StartupUtil.java:458)
    ... 15 more

-----
Your JRE: 16.0.1+9 x86_64 (AdoptOpenJDK)
/Library/Java/JavaVirtualMachines/adoptopenjdk-16.jdk/Contents/Home
```

<img width="720" alt="Screenshot 2022-02-23 at 11 50 36" src="https://user-images.githubusercontent.com/1881059/155314061-7a0db61e-fd22-4941-9b43-935f57cd7d4a.png">

<img width="1440" alt="Screenshot 2022-02-15 at 11 11 00" src="https://user-images.githubusercontent.com/1881059/155314727-fa9db4bb-45c2-46c7-b62e-a11fbced34c8.png">

<img width="304" alt="Screenshot 2022-02-23 at 11 53 40" src="https://user-images.githubusercontent.com/1881059/155314486-6c03e6c9-a360-4d17-ad94-bac28c1ab706.png">

_Issue here was incompatible [JDK](https://github.com/leotm/react-native-template-typescript/wiki/JDK)_

<img width="816" alt="Screenshot 2022-02-23 at 13 07 26" src="https://user-images.githubusercontent.com/1881059/155325370-ea464d9f-32ed-4cad-a017-fc8228d188b0.png">

_Issue here was corrupted Android SDK, re-install_

</details>

## Emu

<details>
<img width="742" alt="Screenshot 2022-02-15 at 10 58 29" src="https://user-images.githubusercontent.com/1881059/155312461-beb10fe2-0e4f-4125-af96-3461639475e8.png">
<img width="478" alt="Screenshot 2022-02-23 at 11 38 45" src="https://user-images.githubusercontent.com/1881059/155312458-2780c7c2-90a8-4293-baef-2f732cb42d35.png">
<img width="639" alt="Screenshot 2022-02-23 at 11 47 51" src="https://user-images.githubusercontent.com/1881059/155313732-8f07c950-fe58-441c-9ea6-11aa3c3d405d.png">
</details>
