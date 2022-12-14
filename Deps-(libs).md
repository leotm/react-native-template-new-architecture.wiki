# Which

- RN SDK
- Features
- Downloads / stars / forks / reactnative.directory
- Last updated / contributors
- Dev XP / docs / discussions
- Customisation / extendibility
- - New arch / perf / size
- Issues (open/closed, any feature blockers)
- Template? Last updated
- [opencollective](https://opencollective.com/search?tag=react-native)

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
