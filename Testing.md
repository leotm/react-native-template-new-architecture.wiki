# Static Analysis

- type (TypeScript, <s>Flow</s>)
- rules (ESLint > Lint Staged)
- format (Prettier)
- local: Git hooks (Husky)
- prod: warnings as errors

# Tests

- e2e (Detox) native runtime
  - smoke (main)
  - regression (nightly)
- components ([RNTL](https://github.com/vanGalilea/react-native-testing))
- units (Jest, Mocha, Chai)
  - fn props
- UI regressions (react-native-owl, Reg Suit, Loki, Jest snapshots)
- mutations (src code)
- cov: `<target>`%
  - CLI included for checking locally?
- env: QA / prod

# Reporting

- screens (Loki, Detox)
- vids (Detox, scrcpy)
- cov map +/-
- Maestro: mobile.dev
- [Appium](https://github.com/leotm/react-native-template-new-architecture/wiki/E2E#appium)

# Compat

- [Release Tester Matrix](https://github.com/facebook/react-native/wiki/Release-Tester-Matrix) (+ Fabric, static frameworks)

---

- [Docs > Testing overview](https://reactnative.dev/docs/next/testing-overview)
- [Contributing > How to Run and Write Tests](https://reactnative.dev/contributing/how-to-run-and-write-tests)
