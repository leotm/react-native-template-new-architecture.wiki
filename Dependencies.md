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
yarn set resolution immer@npm:1.10.0 ^9.0.6
```

- strict 1 to 1
- hidden from `package.json`

# Which

- RN SDK
- Features
- Team
- Perf
- Last updated
- Issues (any feature blockers)
- Downloads / stars / forks
- reactnative.directory? score
- Template? Last updated

# Visualise a lib

https://npm.anvaka.com
