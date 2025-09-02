# Native (Android/iOS) _Google/Apple_

# 2013 Xamarin _Microsoft_

- C# -> native(+Windows)
- succeeded by .NET MAUI, 2024 ☠️

# 2014 NativeScript _Telerik_

- js/ts -> native
- 2015 official
- 20:15 angular ☠️ 19 vue 20 svelte 23 react/solid

# 2015 React Native (RN) _Meta_

- js/ts -> <s>bridge</s> new arch -> native
  - js/ts TurboModule(APIs)/FabricComponent(UI) type spec (codegen) -> JSI(C++) -> native
  - (e.g. onPress) native UI event (main/UI thread) -> FabricComponent-> ...
  - (e.g. battery) native event sub (native thread) -> TurboModule -> ...
  - (e.g. app logic to do smth) js event (js thread) -> TurboModule -> ...
    - ... JSI(C++) -> event loop, React, logic, new vDOM + shadow(C++) (js thread) -> JSI(C++) -> yoga shadow tree calc (shadow/bg thread) -> native UI update (main/UI thread)
- js OTA: <s>codepush</s> expo eas)
- js VM: debug: V8, prod: JSC/(Static)Hermes

# 2017 Flutter _Google_

- Dart <-> native bridge
- no VM (prod)
- UI: canvas (component updates have no effect)
  - Material Design (Android/iOS)
  - Cuptertino (native iOS)

# 2020 Kotlin Multiplatform Mobile (KMM) _JetBrains_

- write native ez
- no VM
- shared logic
- keep native UI
  - no eco, works w native platform eco's
  - SwiftUI / Jetpack Compose
- no intermediate layer
  - no interop bottlenecks

# 2020 .NET Multi-platform App UI (.NET MAUI) _Microsoft_

- C#, XAML -> native(+Windows/macOS)
- 2022 official

---

# More
- Mar21 [Infinite Red - Flutter vs RN](https://shift.infinite.red/flutter-is-better-than-react-native-fed10c92a768)
- Mar21 [MobileNativeFoundation - discussion](https://github.com/MobileNativeFoundation/discussions/discussions/43)
- Nov22 [Flutter vs. React Native: Which is the right cross-platform framework for you?](https://stackoverflow.blog/2022/10/31/comparing-frameworks-for-cross-platform-apps-flutter-vs-react-native/)

+ https://appfigures.com/resources/this-week-in-apps/20210910?f=5
+ https://appfigures.com/resources/insights/20220729/3-is-react-native-still-a-hot-non-native-option-for-app-development
+ https://twitter.com/GergelyOrosz/status/1542020036587667457
