![Capture](https://media4.giphy.com/media/Plg469Oxmig6lowyVM/giphy.gif?cid=ecf05e47uul7s1wjgzc6s6w7zy894dfpp7xaoy8mw7s4bvbl&rid=giphy.gif&ct=g)

# Android

- Build Tool / Bundler (CLI)
  - Gradle Wrapper (via CI/fastlane)
  - Buck
- Dev Tool (UI)
  - Android Studio [Stable / Preview - RC/Canary]

# iOS

- Build Tool / Bundler (CLI)
  - [xcodebuild](https://github.com/leotm/react-native-template-typescript/wiki/Xcode#xcodebuild) (via CI/fastlane)
  - Buck
- Dev Tool (UI)
  - Xcode [stable / beta]

# JS bundle/sourcemap

- Metro (via RN CLI)
- Re.Pack (WebPack)

# Android/iOS automation

- fastlane (CLI)
  - [Write a Buck plugin](https://github.com/leotm/react-native-template-typescript/projects/8)

# CI workflow (yml)

- GitHub Actions / BitRise
  - Xcode - Build and Analyze
  - iOS (build and test on sim)
  - Java with Gradle (wrapper)
  - Android CI (Gradle)
  - fastlane
  - Super Linter
- BitRise
  - CocoaPods / Cert/Profile install / Xcode Archive/Export
  - Android Build
  - fastlane
- Host
  - Remote
  - Self
