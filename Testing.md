# Static Analysis

- type (TypeScript, Flow)
- rules (ESLint > Lint Staged)
- format (Prettier)
- enforce: Git hooks (Husky)
- cov: 100%
  - 1 error: fail
  - warnings: pass
  - ignored: -cov

# Tests

- E2E (Detox) native runtime
- components ([RNTL](https://github.com/vanGalilea/react-native-testing))
- units (Jest, Mocha, Chai)
- UI regressions (react-native-owl, Reg Suit, Loki, Jest snapshots)
- cov: `<target>`%

# Test reports

- screens (Loki, Detox)
- vids (Detox, scrcpy)
- cov map +/-
- Maestro: mobile.dev
- Appium?

# Compat

- [Release Tester Matrix](https://github.com/facebook/react-native/wiki/Release-Tester-Matrix) (+ Fabric, static frameworks)

---

- https://reactnative.dev/docs/testing-overview
- https://github.com/facebook/react-native/wiki/Tests
