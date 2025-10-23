https://reactnative.dev/docs/next/performance

https://react.dev/reference/dev-tools/react-performance-tracks

# Problems
- no boot
- slow tti
- crash
- freeze/lock
- hanging
- slow response (ui/rtt)
- stutter (fps)
- error (un)handled
- tearing (ui:fps/hz, [data](https://github.com/reactwg/react-18/discussions/69))
- missing/wrong data
- broken ui
- high battery (cpu)
- fat binary/bundle
- high/leaky ram

# Causes
- js
  - logic/renders, caching, nested views, ScrollView
  - native libs (reanimated/nav/flashlist/etc), state man arch, react 19 (compiler/useSyncExternalStore/etc)
- js engine
  - (webkit/android)jsc/v8/(static)hermes
- rn arch
  - old 60ps
  - new(jsi) 120fps
- renderer
  - fabric/skia
- modules
  - (turbo/nitro)modules
- backend
  - http (rest/gql)
  - websockets (tcp)
  - webrtc (p2p)
- starvation
  - 5% battery
  - power save mode
  - storage 99% used
  - offline
  - 3G
- user agent
  - blue light filter
  - magnification
- concurrency (threads)
  - hogging
  - (dead/live)lock
  - race condition

# Metrics
- release
  - adoption
  - crash-free sessions
  - new/retained/resurrected/inactive users
  - reviews/rating
- tti
  - tfcp
  - tfmp
- errors
  - (un)handled
  - stacktrace (sourcemaps)
  - events (analytics)
- ui
  - fps (js/native)
  - renders
- cpu
- ram
- network
  - rtt
  - downtime
- battery
- size
  - apk/ipa
  - js bundle
- analytics
  - events (single, series)
  - users (data, groups)
- [The only metric that matters to me](https://world.hey.com/jason/the-only-metric-that-matters-to-me-ada11073)
- e2e screens/vids

# Tools

Dev mode (errors/warnings)
- ~~Flipper~~ React Native DevTools
  - Perf Monitor

Release builds (perf)

- iOS: Xcode > Instruments
  - `xcrun` ~~`instruments`~~ `xctrace`
- Android: Studio Profiler
  - ~~Systrace~~ Perfetto

# Libs

- 15Mar: ~~Chrome DevTools (Remote JS Debugging)~~
- 16Apr: [infinitered/reactotron](https://github.com/infinitered/reactotron)
- 18Oct: [rnfirebase>perf](https://rnfirebase.io/perf/usage) 💵
- 18Dec: [welldone-software/why-did-you-render](https://github.com/welldone-software/why-did-you-render)
- 20Feb: ~~[facebook/flipper](https://github.com/facebook/flipper)~~
- 21Feb: [oblador/react-native-performance](https://github.com/oblador/react-native-performance)
- 21Mar: [getsentry/sentry-react-native](https://github.com/getsentry/sentry-react-native) 💵
- 21Mar: [DataDog/dd-sdk-reactnative](https://github.com/DataDog/dd-sdk-reactnative) 💵
- 22Jun: [Shopify/react-native-performance](https://github.com/Shopify/react-native-performance)
- 22Jul: [callstack/reassure](https://github.com/callstack/reassure)
- 22Sep: [bamlab/android-performance-profiler](https://github.com/bamlab/android-performance-profiler) _flashlight_
- 23Aug: [newrelic/newrelic-react-native-agent](https://github.com/newrelic/newrelic-react-native-agent) 💵
- 23May: Expo dev menu
- 24May: [expo/atlas](https://github.com/expo/atlas)
- 24Oct: Expo dev tools (menu) plugins
- 24Oct: React Native DevTools ([docs](https://reactnative-archive-august-2025.netlify.app/docs/0.76/react-native-devtools), [Issues and Feedback](https://github.com/react-native-community/discussions-and-proposals/discussions/819))
  - [@react-native/debugger-frontend](https://github.com/facebook/react-native/tree/main/packages/debugger-frontend) ([facebook/react-native-devtools-frontend](https://github.com/facebook/react-native-devtools-frontend))
    - [@react-native/dev-middleware](https://www.npmjs.com/package/@react-native/dev-middleware)
  - [react-native/ReactCommon/jsinspector-modern](https://github.com/facebook/react-native/tree/main/packages/react-native/ReactCommon/jsinspector-modern)
- 24Dec: [software-mansion/radon-ide](https://github.com/software-mansion/radon-ide)

<img width="836" height="313" alt="image" src="https://github.com/user-attachments/assets/8bececb8-a04a-4345-ad59-8e0a53d9d7d0" />

# [No Problem](https://youtu.be/Sss9aNbtEpA)
