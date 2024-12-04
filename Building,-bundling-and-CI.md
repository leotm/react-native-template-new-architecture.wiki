# History
* 1970s: Yacc (Yet Another Compiler-Compiler) (Unix) - LALR parser generator
* 1976: **Make** (Unix) - Makefiles
* 1985: **Bison** (GNU) - general-purpose language parser generator (CFG -> LR/GLR)
* 1987: Flex (fast lexical analyzer generator) - tokenise input
* 1995: **Ruby** - high-lvl general-purpose language
* 1999: (Apache) Tomccat - Java HTTP server
* 2000: **CMake** - generate another system's build files - used w Make/Ninja/AndroidStudio/Xcode/MSVisualStudio/etc
* Jul00: (Apache) Ant - Java Make replacement (needs Java plat), XML
* Mar04: **RubyGems** - Ruby pkg man
* Jul04: (Apache) **Maven** - Java + C#/Ruby/Scala

![Capture](https://user-images.githubusercontent.com/1881059/166101811-93e6ae18-9c17-43ff-a4dc-81404b16193a.PNG)

* 2007: Qt Creator / Workbench (Qt) - C++/JS/QML IDE for GUIs/widgets on desktop/mobile/Linux - can use qmake/CMake/GNUAutotools
* Apr08: **Gradle** - Groovy/Kotlin DSL (bundles RN w Metro) (top-down)
* Nov09: Leiningen - Clojure
* 2010: **Ninja** (Google) - Make replacement, speed up Chrome, parts of Android, LLVM, other
* 2011: (chromium/gyp, Google) - Generate Your Projects (native IDE project files to build Chrome)
* Sep11: **CocoaPods** - Obj-C/Swift dep man (inspired by RubyGems) and auto Xcode integ 
* May14: Sbt - Scala (needs Java)
* Mar15: **Bazel** (_Blaze_) - Starlark (Python) rules/macros - Java/C/C++/Go/Python/Objective-C/Bourne - Android/iOS - (bottom-up)
* 2016: GN (Google) - generate Ninja builds (replaced GYP)
* Feb16: **Please** - not Maven, pip, or go build - not make - not Bazel, Buck or Pants - no Windows
* Apr18: [**Metro**](https://developers.facebook.com/blog/post/2021/11/01/eli5-metro-javascript-bundler-react-native/) (Meta) - RN JS bundler (customise w rnx-kit) - [minify faster](https://github.com/EvanBacon/metro-minify-esbuild)
* Jun18: Pants - Python/Go/Java/Scala/Shell/Docker - inspired by Blaze - JS help needed (contribute after CLI or earlier)
* Jun20: nodejs/gyp-next - forked GYP for Node.js projects
* Nov20: **ESBuild** - extremely fast JS/CSS bundler/minifier
* Jan21: **Buck** (Meta) - Java/Android/iOS/Other - inspired by Bazel
* Mar21: **Re.Pack** (_Haul_, Webpack-based) - RN builder
* May21?: nodejs/node-gyp - build Node.js native addons
* 🚧: [**swcpack**](https://swc.rs/docs/usage/bundling) (Rust-based) - bundle JS/TS
* 🚧: [**Buck2**](https://github.com/leotm/react-native-template-new-architecture/issues/1673)

# Android

- IDE: Android Studio [Stable / Preview - RC/Canary]
- Build Tool / Bundler (CLI): Gradle Wrapper `./gradlew`

# iOS

- IDE: Xcode [stable / beta]
- Build Tool / Bundler (CLI): `xcodebuild`

# Automate

- fastlane (CLI)
  - [Contribute: Write a Buck plugin](https://github.com/leotm/react-native-template-typescript/projects/8)
- [Renovate](https://github.com/leotm/react-native-template-new-architecture/wiki/Renovate)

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
  - [Self-hosted](https://docs.github.com/en/actions/hosting-your-own-runners) (e.g. M2 Mac Mini)

---

- [Testing](https://github.com/leotm/react-native-template-typescript/wiki/Testing)
- [Android Emu's](https://gist.github.com/mikehardy/f076172f3b28826898c55dc03fe202de)
