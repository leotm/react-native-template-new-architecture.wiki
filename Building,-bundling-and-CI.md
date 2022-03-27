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
  - [Contribute: Write a Buck plugin](https://github.com/leotm/react-native-template-typescript/projects/8)

# CI workflow (yml)

- Examples
  - [React Native](https://app.circleci.com/pipelines/github/facebook/react-native?filter=all)
  - [RN Storybook](https://app.circleci.com/pipelines/github/facebook/react-native?filter=all)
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

---

- [Testing](https://github.com/leotm/react-native-template-typescript/wiki/Testing)
