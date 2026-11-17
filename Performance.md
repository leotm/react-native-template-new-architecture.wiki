# Problems
- no boot
- slow (cold/warm/hot) start
- crash
- freeze/lock
- hanging
- slow/delay resp (ui, rtt)
- jank/stutter (fps)
- error (un)handled (fe, be)
- tearing (ui:fps/hz, [data](https://github.com/reactwg/react-18/discussions/69))
- broken ui
- high battery (cpu)
- high/leaky ram
- fat bundle/app

# Causes
- js
  - logic/renders, caching, nested views, ScrollView, Animated API
  - native libs (reanimated/nav/flashlist/etc), state man arch, react 19 (compiler/useSyncExternalStore/etc)
- js engine
  - (webkit/android)jsc/v8/(static)hermes(v1)
- rn arch
  - old(bridge) 60ps
  - new(jsi) 120fps (soon Animated API)
- renderer
  - fabric/skia
- modules
  - (turbo/nitro)modules
- starvation
  - 5% power saver mode (cpu)
  - 99% used (disk)
  - offline / 3G (network)
- user agent
  - blue light filter
  - magnification
- concurrency (threads)
  - hogging
  - (dead/live)lock
  - race condition
- backend
  - rest
  - gql
  - socket
  - hls
  - rpc
  - rtc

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
  - js bundle (txt)
  - hbc (bin)
- analytics
  - events (single, series)
  - users (data, groups)
- e2e screens/vids
- [The only metric that matters to me](https://world.hey.com/jason/the-only-metric-that-matters-to-me-ada11073)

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
- 16Oct: [bugsnag-react-native](https://github.com/bugsnag/bugsnag-react-native) 💵
- 18Apr: React 16.3 `<StrictMode><App />`
- 18Oct: [rnfirebase>perf](https://rnfirebase.io/perf/usage) 💵
- 18Dec: ~~[welldone-software/why-did-you-render](https://github.com/welldone-software/why-did-you-render)~~
- 19Apr: @dynatrace/react-native-plugin 💵
- 20Feb: ~~[facebook/flipper](https://github.com/facebook/flipper)~~
- 21Feb: [oblador/react-native-performance](https://github.com/oblador/react-native-performance)
- 21Mar: [getsentry/sentry-react-native](https://github.com/getsentry/sentry-react-native) 💵
- 21Mar: [DataDog/dd-sdk-reactnative](https://github.com/DataDog/dd-sdk-reactnative) 💵
- 21Mar: @logrocket/react-native 💵
- 22Jun: [Shopify/react-native-performance](https://github.com/Shopify/react-native-performance)
- 22Jul: [callstack/reassure](https://github.com/callstack/reassure)
- 22Sep: [bamlab/android-performance-profiler](https://github.com/bamlab/android-performance-profiler) _flashlight_
- 23May: Expo dev menu
- 23Aug: [newrelic/newrelic-react-native-agent](https://github.com/newrelic/newrelic-react-native-agent) 💵
- 23Dec: [margelo/react-native-release-profiler](https://github.com/margelo/react-native-release-profiler)
- 24May: React Compiler
- 24May: [expo/atlas](https://github.com/expo/atlas)
- 24Oct: Expo dev tools (menu) plugins
- 24Oct: React Native DevTools ([docs](https://reactnative-archive-august-2025.netlify.app/docs/0.76/react-native-devtools), [Issues and Feedback](https://github.com/react-native-community/discussions-and-proposals/discussions/819))
  - [@react-native/debugger-frontend](https://github.com/facebook/react-native/tree/main/packages/debugger-frontend) ([facebook/react-native-devtools-frontend](https://github.com/facebook/react-native-devtools-frontend))
    - [@react-native/dev-middleware](https://www.npmjs.com/package/@react-native/dev-middleware)
  - [react-native/ReactCommon/jsinspector-modern](https://github.com/facebook/react-native/tree/main/packages/react-native/ReactCommon/jsinspector-modern)
  - [callstackincubator/rozenite](https://github.com/callstackincubator/rozenite)
- 24Dec: [software-mansion/radon-ide](https://github.com/software-mansion/radon-ide)
- 25Dec: RN [0.83](https://github.com/react/react-native/blob/main/CHANGELOG.md#v0830) DevTools panels (Network / [Perf](https://swmansion.com/blog/react-native-debugging-new-performance-panel-in-react-native-0-83-21ca90871f6d/))
- 26Feb: [P1sec/hermes-dec](https://github.com/P1sec/hermes-dec)
- 26Apr: [software-mansion/argent](https://github.com/software-mansion/argent)
- 26Jun: [SymbioticSec/hermes-decomp](https://github.com/SymbioticSec/hermes-decomp)
- 26Oct: [callstackincubator/codex-mobile-dev-plugin](https://github.com/callstackincubator/codex-mobile-dev-plugin)

<img alt="image" src="https://github.com/user-attachments/assets/3718e0c4-f73f-44e5-b8b9-52dec0264b05" />

https://reactnative.dev/docs/next/performance

`The Ultimate Guide to React Native Optimization 2026.pdf`

https://react.dev/reference/dev-tools/react-performance-tracks

# [No Problem](https://youtu.be/Sss9aNbtEpA)
