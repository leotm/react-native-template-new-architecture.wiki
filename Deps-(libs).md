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
- Docs
- Perf / size
- Last updated
- Issues (open/closed, any feature blockers)
- Downloads / stars / forks
- Template? Last updated
- reactnative.directory? score
- [opencollective](https://opencollective.com/search?tag=react-native)

# Visualise a lib

https://npm.anvaka.com
