# Which?

> Life is a matter of choices, and every choice you make makes you

- features (any feature-blocking issues?)
- RN SDK available? (devX)
- perf: multithreaded? [nightly tests](https://react-native-community.github.io/nightly-tests) against RN?
- maintained? (last updated? orphaned?)
- reactnative.directory: recommended / quality
- popularity: stars / downloads / forks / contributors
- [new arch](https://github.com/reactwg/react-native-new-architecture/discussions/6)? fabric / turbomodules, hermes compat
- lib ecosystem synergy
- customisation / extendibility
- devX?
  - docs (quality)
  - replies: issues / discussions
  - example/template? last updated / RN ver
- sponsors? [opencollective](https://opencollective.com/search?tag=react-native) / businesses

# [Security](https://github.com/leotm/react-native-template-typescript/security)

- [dependabot](https://github.com/leotm/react-native-template-typescript/security/dependabot)
- false positives from build tools annoying

# Update tool

- [Renovate](https://github.com/leotm/react-native-template-typescript/wiki/Renovate)

# Resolutions

## package.json

```json
  "resolutions": {
    "immer": "1.2.3",
    "node-fetch": "^1.2.3"
  }
```

- visible
- many to one

## Yarn selective (yarn.lock)

```sh
yarn why <dep>
yarn set resolution immer@npm:^1.10.0 <resolution>
```

- strict 1 to 1
- hidden from `package.json`

# Visualise a lib

https://npm.anvaka.com
