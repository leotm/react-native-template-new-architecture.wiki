# Static Analysis

- types (TypeScript / Flow)
- rules (ESLint > Lint Staged)
- formatting (Prettier)
- enforce: Git hooks (Husky)
- coverage: 100%
  - 1 error = fail
  - warnings = pass
  - ignored: -cov

# Tests

- E2E (Detox) native runtime
- components ([RNTL](https://github.com/vanGalilea/react-native-testing))
- units (Jest, Mocha, Chai)
- UI regressions (react-native-owl, Reg Suit, Loki, Jest snapshots)

# Test data

- screens (Loki, Detox)
- vids (Detox)

# Compat

- [Release Tester Matrix](https://github.com/facebook/react-native/wiki/Release-Tester-Matrix) (+ Fabric, static frameworks)

---

- https://reactnative.dev/docs/testing-overview
- https://github.com/facebook/react-native/wiki/Tests
