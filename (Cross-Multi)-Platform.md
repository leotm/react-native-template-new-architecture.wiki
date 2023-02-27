# Native vs Cross-Platform

- Less people, reduced org scaling problems

> Eventually - you will hire half somebody

# React Native (RN)

- js/ts
- js VM (debug: V8, prod: JSC/Hermes)
- js<->native bridge (soon JSI)
- js-only (logic) updates pos (CodePush)
- UI: js (soon Fabric)
  - native Android/iOS
  - RN Paper (Material Design Android/iOS)

# Flutter

- Dart
- no VM (prod)
- Dart<->native bridge
- UI: canvas (component updates have no effect)
  - Material Design (Android/iOS)
  - Cuptertino (native iOS)

> same design/UI for Android/iOS

# Kotlin Multiplatform Mobile (KMM)

- write native ez
- no VM
- business logic, no UI
- keep native UI
  - no eco, works w native platform eco's
  - SwiftUI / Jetpack Compose
- no intermediate layer
  - no interop bottlenecks

> lots of business logic and the design is easy to achieve

---

# More
- Mar21 [Infinite Red - Flutter vs RN](https://shift.infinite.red/flutter-is-better-than-react-native-fed10c92a768)
- Mar21 [MobileNativeFoundation - discussion](https://github.com/MobileNativeFoundation/discussions/discussions/43)
- Nov22 [Flutter vs. React Native: Which is the right cross-platform framework for you?](https://stackoverflow.blog/2022/10/31/comparing-frameworks-for-cross-platform-apps-flutter-vs-react-native/)

+ https://appfigures.com/resources/this-week-in-apps/20210910?f=5
+ https://appfigures.com/resources/insights/20220729/3-is-react-native-still-a-hot-non-native-option-for-app-development
+ https://twitter.com/GergelyOrosz/status/1542020036587667457
