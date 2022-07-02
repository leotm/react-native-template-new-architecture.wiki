# History
+ 1976: Make (Unix) - Makefiles 
* 1999: Tomccat (Apache) - Java HTTP server
* 2000: CMake - generates build files - used w Make/Ninja/AndroidStudio/Xcode/MVS/more
* Jul00: Ant (Apache) - Java Make replacement (needs Java platform), XML
* Jul04: Maven (Apache) - Java + C#/Ruby/Scala

![Capture](https://user-images.githubusercontent.com/1881059/166101811-93e6ae18-9c17-43ff-a4dc-81404b16193a.PNG)

* 2007: Qt Creator / Workbench (Qt) - C++/JS/QML IDE for GUIs/widgets on desktop/mobile/Linux - can use qmake/CMake/GNUAutotools
* Apr08: Gradle - Groovy/Kotlin DSL (for RN calls Metro)
* Nov09: Leiningen - Clojure
* 2010: Ninja (Google) - Make replacement, speed up Chrome, parts of Android, LLVM, other
* May14: Sbt - Scala (needs Java)
* Mar15: Bazel (Blaze) - Starlark (Python) rules/macros - Java/C/C++/Go/Python/Objective-C/Bourne - Android/iOS
* Feb16: Please - not Maven, pip, or go build - not make - not Bazel, Buck or Pants - no Windows
* Apr18: Metro (Meta) - JS bundler for RN
* Jun18: Pants - Python/Go/Java/Scala/Shell/Docker - inspired by Blaze - JS help needed (contribute after CLI or earlier)
* Jan21: Buck (Meta) - Java/Android/iOS/Other - inspired by Bazel
* Mar21: Re.Pack (Haul, Webpack-based) - RN builder
* 🚧: swcpack (Rust-based) - bundle JS/TS

# JS bundle/sourcemap

- Gradle calls Metro
- Re.Pack (WebPack)
- [React Native Developer Tools](https://microsoft.github.io/rnx-kit/blog/react-native-developer-tools#community-first)
- 🚧 swcpack (Rust)

# Android

- IDE: Android Studio [Stable / Preview - RC/Canary]
- Build Tool / Bundler (CLI): Gradle Wrapper

# iOS

- IDE: Xcode [stable / beta]
- Build Tool / Bundler (CLI): `xcodebuild`

# Automate

- fastlane (CLI)
  - [Contribute: Write a Buck plugin](https://github.com/leotm/react-native-template-typescript/projects/8)

# CI workflow (yml)

- Examples
  - [React Native](https://app.circleci.com/pipelines/github/facebook/react-native?filter=all) CircleCI
  - [RN Storybook](https://app.circleci.com/pipelines/github/storybookjs/react-native?filter=all) CircleCI
- GitHub Actions (yml)
  - Xcode - Build and Analyze
  - iOS (build and test on sim)
  - Java with Gradle (wrapper)
  - Android CI (Gradle)
  - fastlane
  - Super Linter
  - etc
- BitRise (yml)
  - CocoaPods
  - Cert/Profile install
  - Xcode Archive/Export
  - Android Build
  - fastlane
  - etc
- CircleCI
- AppCenter
  - CodePush only
  - Unreliable, Detox E2E not pos
- Host runner
  - [Remote](https://github.com/actions/virtual-environments)
  - [Self-hosted](https://docs.github.com/en/actions/hosting-your-own-runners) (for M1/M2)

---

- [Testing](https://github.com/leotm/react-native-template-typescript/wiki/Testing)
- [Android Emu's](https://gist.github.com/mikehardy/f076172f3b28826898c55dc03fe202de)
