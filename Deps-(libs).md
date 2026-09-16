# Which?

- features matching requirements (any feature-blocking issues?)
- Lindy effect (stable > transitioning > weak)
- RN SDK available? (devX)
- [perf](https://github.com/leotm/react-native-template-new-architecture/wiki/Performance): optimised? multithreaded? [nightly tests](https://react-native-community.github.io/nightly-tests) against RN?
- maintained? (last updated? orphaned?)
- [reactnative.directory](https://reactnative.directory/): recommended / quality
- popularity: stars / downloads / forks / contributors
- [new arch](https://github.com/reactwg/react-native-new-architecture/discussions/6)? nitromodules?
- lib ecosystem synergy
- customisation / extendibility
- devX?
  - docs: quality? issues? discussions?
  - up-to-date example?
- sponsors? [opencollective](https://opencollective.com/search?tag=react-native) / businesses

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
- Yarn v1 (classic)

## Yarn selective (yarn.lock)

```sh
yarn why <dep>
yarn set resolution immer@npm:^1.10.0 <resolution>
```

- strict 1 to 1
- lost if you delete/regen lockfile (e.g. renovate lockfile maintenance)
- Yarn v2+ (berry)

# Patches

## Yarn v2+ (berry)

`yarn patch <lib>` stored in `.yarn/patches`

# Visualise dependencies

- https://npm.anvaka.com
- https://github.com/LavaMoat/LavaMoat/tree/lavamoat-viz
- `npm list <dep>`
- `yarn why <dep>`
