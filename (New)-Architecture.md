![medium.com/@Kelset/the-react-native-re-architecture-ab7219850d4f](https://miro.medium.com/max/2000/1*mSGPH9SIopScxnpF7Wimdg.png)

> 2022 <s>is going to be</s> was the year of the New Architecture in open source

Processes (single-threaded)
- UI (main): mount host (native) views
- JS: logic -> render: React Elements (tree) -> React Shadow Nodes (C++) tree
- Bg: calc (yoga) React Shadow Tree -> promote/mount to UI

_C++ State update skip (React) renders_

+ [React Native New Architecture Working Group](https://github.com/reactwg/react-native-new-architecture)

- [Blog](https://reactnative.dev/blog)
- [New Architecture](https://reactnative.dev/docs/next/new-architecture-intro) ([Kotlinization](https://github.com/facebook/react-native-website/issues/3018))
- [Architecture Overview](https://reactnative.dev/architecture/overview) (rendering w Fabric)

+ [RNNewArchitectureApp](https://github.com/react-native-community/RNNewArchitectureApp)
+ [RNNewArchitectureLibraries](https://github.com/react-native-community/RNNewArchitectureLibraries)

* _[Deep dive into React Native’s New Architecture](https://medium.com/coox-tech/deep-dive-into-react-natives-new-architecture-fb67ae615ccd)_

+ [How JSI powers the most advanced Camera library (VisionCamera Frame Processing)](https://youtu.be/bT4VL8t2JBM) RN EU 21
+ [The New React Native: Bringing the Fabric renderer to the Facebook app](https://www.youtube.com/watch?v=xKOkILSLs0Q&t=3985s) RN EU 21
+ [The New React Native](https://youtu.be/52El0EUI6D0) RN EU 19

- [👓 Transparency](https://github.com/react-native-community/discussions-and-proposals/issues?q=label%3A%22%F0%9F%91%93+Transparency%22+)
  - <s>[CodeGen Discussion](https://github.com/react-native-community/discussions-and-proposals/issues/92)</s>
  - <s>[JSI (JavaScript Interface) & JSC (JavaScript Core) Discussion](https://github.com/react-native-community/discussions-and-proposals/issues/91)</s>
  - <s>[TurboModules (NativeModules Re-architecture)](https://github.com/react-native-community/discussions-and-proposals/issues/40)</s>
    - [Turbo Modules + Developer Scenarios](https://github.com/react-native-community/discussions-and-proposals/issues/195)
  - <s>[React Native Fabric (UI-Layer Re-architecture)](https://github.com/react-native-community/discussions-and-proposals/issues/4)</s>
- <s>[📚 Guide: Getting Started with The New Architecture (a.k.a. the Playbook)](https://github.com/facebook/react-native-website/pull/2879)</s>

<s>_https://github.com/facebook/react-native/tree/main/ReactCommon/jsi_</s>

https://github.com/facebook/react-native/tree/main/packages/react-native/ReactCommon/jsi/jsi

https://github.com/facebook/hermes/tree/main/API/jsi/jsi

# Old 🌉

- [Native Modules intro](https://reactnative.dev/docs/next/native-modules-intro) (then Android/iOS/npm)
- Native Components (Android/iOS/Direct Manipulation)

Processes (single-threaded)
- UI (main) ... JS ... Bg ...
- RN modules: platform API (via 🌉)
- [RN render (Android L 5.0 to draw UI w OpenGL)]

# JS (browser) ➰

![JS (browser)](https://user-images.githubusercontent.com/1881059/138594266-e062c093-051e-47de-86eb-7bf8cbc9c5ab.png)

---

# Building for iOS Intel x86_64 Architecture

Rosetta 2: for running on Apple Silicon machines, while emulating Intel behaviour

```sh
rm -rf /Users/<user>/Library/Developer/Xcode/DerivedData
```

```sh
cd ios
arch -x86_64 pod install
..
arch -x86_64 yarn ios
```

Or patching ndk-build pre-CMake

_Excluding arm64_

```diff
# project.pbxproj
# ...
- "EXCLUDED_ARCHS[sdk=iphonesimulator*]" = i386;
+ "EXCLUDED_ARCHS[sdk=iphonesimulator*]" = arm64;
# ...
- "EXCLUDED_ARCHS[sdk=iphonesimulator*]" = i386;
+ "EXCLUDED_ARCHS[sdk=iphonesimulator*]" = arm64;
# ...
```

Open [Xcode 13 using Rosetta](https://i.stack.imgur.com/jj508.png) or iTerm

[Details](https://github.com/leotm/react-native-template-new-architecture/commit/266670e70e9c2e99224eafc076e809f902303805)

---

<s> React Native > _[Feature requests](https://react-native.canny.io/feature-requests)_ </s>