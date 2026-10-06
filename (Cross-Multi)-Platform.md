Which now?
- team comp
- existing app? (brownfield)
- product requirements
- company resources
- maturity (lindy effect)
- devXP (buildtime / debugging / error monitoring)
- js/npm eco
- platforms
- simplicity
- arch (lifecycle)
- (declara/impera)tive/both
- (iteration) speed
- [perf](https://github.com/leotm/react-native-template-new-architecture/wiki/Performance)
- typing: static analysis / unsound/dynamic (build/compile) / sound/static (run/exec)
- accessibility
- ai integration support

# Native (Google/Apple)

- https://github.com/leotm/react-native-template-new-architecture/wiki/Platforms

# 2013 Xamarin (Microsoft)

- C# -> native(+Windows)
- succeeded by .NET MAUI, 2024 ☠️

# 2014 NativeScript (Telerik)

- js/ts -> native
- 2015 official
- 20:15 angular ☠️ 19 vue 20 svelte 23 react/solid

# 2015 React Native _RN_ (Meta)

- js/ts -> <s>bridge</s> new arch -> native
  - build: JSI codegen TurboModule(lazy) jsi::HostObject's
  - js/ts TurboModule(APIs)/FabricComponent(UI) type spec (codegen) -> JSI(C++) -> native
  - (e.g. onPress) native UI event (main/UI thread) Fabric -> ...
  - (e.g. battery) native event sub (native thread) TurboModule -> ...
  - (e.g. app logic) js event (js thread) -> JSI(C++) -> TurboModule -> ...
    - ... JSI(C++) -> event loop [React Fiber (async): update tree state/props, logic, new WIP tree, diff algo... RN Fabric (JSI): new shadow(C++) tree in RAM] (js thread) -> Fabric: yoga shadow tree diff, calc mutations queued (shadow/bg thread) -> Fabric: native UI update (main/UI thread)
- js OTA: <s>codepush</s> expo eas)
- js VM: debug: V8, prod: JSC/(Static)Hermes/any

# 2017 Flutter (Google)

- Dart <-> native bridge
- no VM (prod)
- UI: canvas (component updates have no effect)
  - Material Design (Android/iOS)
  - Cuptertino (native iOS)

# 2019 ~~Svelte Native~~

- TODO

# 2020 KMM (JetBrains)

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

# 2025 LynxJS (ByteDance)

- TODO

# 2025 Valdi (SnapChat)

- TODO

# 2026 Angular Native (Google)

- web: Angular
- RN Fabric
- Expo (go, eas, rn-screens)
- e.g. @ng-native/components: rn-gesture-handler, rn-reanimated, rn-safe-area-context, rn-keyboard-controller, @rn-masked-view/masked-view
- [comparison](https://github.com/ng-native/ng-native/blob/main/apps/documentation/src/content/guide/comparison.md)

---

# More
- Mar21 [Infinite Red - Flutter vs RN](https://shift.infinite.red/flutter-is-better-than-react-native-fed10c92a768)
- Mar21 [MobileNativeFoundation - discussion](https://github.com/MobileNativeFoundation/discussions/discussions/43)
- Nov22 [Flutter vs. React Native: Which is the right cross-platform framework for you?](https://stackoverflow.blog/2022/10/31/comparing-frameworks-for-cross-platform-apps-flutter-vs-react-native/)

+ https://appfigures.com/resources/this-week-in-apps/20210910?f=5
+ https://appfigures.com/resources/insights/20220729/3-is-react-native-still-a-hot-non-native-option-for-app-development
+ https://twitter.com/GergelyOrosz/status/1542020036587667457
