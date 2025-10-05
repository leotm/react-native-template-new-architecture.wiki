# Problems
- no boot
- slow tti
- crash
- freeze
- hanging
- slow response
- slow rtt
- stutter (fps)
- error (un)handled
- tearing (fps/hz)
- wrong data
- abnormal ui
- high battery (cpu)
- fat binary/bundle
- high/leaky ram

# Causes
- source js
  - js lib
- backend
- starvation
  - low battery
  - power save mode
- user agent
  - blue light filter
  - magnification
- [threads]
  - hogging main
  - deadlock
  - livelock
  - race condition

# Metrics
- release
  - adoption
  - crash-free sessions
  - new/retained/resurrected/inactive users
  - reviews/rating
- tti
- errors
  - (un)handled
  - stacktrace (sourcemaps)
  - events (analytics)
- fps (js/native)
  - stutter (tearing)
  - rerenders
  - nested views
- cpu
- ram (js/native)
- network downtime/rtt e2e (be<->fe)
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

_App: `__DEV__` off - Release perf optimisations on_

- Debug menu > Perf Monitor
- Hermes sampling profile
- ~~Flipper~~ RN Debugger
  - breakpoints
  - Chrome profiler > React DevTools > Flame graph
- iOS: Xcode > Instruments
- Android: Studio Profiler
  - ~~Systrace~~ Perfetto

# Libs

- 18: https://rnfirebase.io/perf/usage
- Dec18: https://github.com/welldone-software/why-did-you-render
- Feb21: https://github.com/oblador/react-native-performance
- Mar21: https://github.com/getsentry/sentry-react-native
- Mar21: https://github.com/DataDog/dd-sdk-reactnative
- Jun22: https://github.com/Shopify/react-native-performance
- Jul22: https://github.com/callstack/reassure
- Sep22: https://github.com/bamlab/android-performance-profiler

---

# [No Problem](https://youtu.be/Sss9aNbtEpA)
