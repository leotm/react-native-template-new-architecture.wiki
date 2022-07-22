### plan
- _Qs_
- priorities (fn, non-fn)

### deep dives / tradeoffs

- _limits: internet, battery, memory, etc_
- _considerations: new arch, no. users_

[arch, patterns](https://github.com/leotm/react-native-template-new-architecture/wiki/JS)

_extremities: huge list perf_

UI
- components
- nav
- gestures
- etc

[FE state](https://github.com/leotm/react-native-template-new-architecture/wiki/(Micro)-State)

[BE state](https://github.com/leotm/react-native-template-new-architecture/wiki/(Server)-State)

[offline caching](https://github.com/leotm/react-native-template-new-architecture/wiki/DBs-(caching,-offline-storage))

Testing (7)

CI/CD

Extras

---

- 2017 OpenSea
- May18 Revolut - Crypto
- 2019 Fantastec - NFTs
- Feb21 OpenSea building Flow support
- Jan22 Fantastec on Flow

---

Priorities/Qs

RN
- hermes ❌
- new arch ❌

Other
- yarn workspaces ❌
- TS, ESLint ✔️

React Navigation
- public/private stack
- bottom tabs
- consider deep links
- or [other lib](https://github.com/leotm/react-native-template-new-architecture/wiki/Navigation-(routing))

Components
- assumed: design system
- vanilla or [other](https://github.com/leotm/react-native-template-new-architecture/wiki/UI)

BE
- all below w Cache Persistence
- SWR ❌ Offline Caching no official support
- RTK-Query ✔️ needs extra config, Redux compat
- Apollo Client ✔️
- React Query ✔️ experimental, Offline Mutation Support

BE structure
- fetcher (axios)
- types/interfaces
- APIs/services
- ...

FE state
- global if: themes, languages, ...
- redux ✔️ redux-persist w RN AsyncStorage support, RTK-Query compat
- zustand ✔️ zustand/middleware persist
- [etc](https://github.com/leotm/react-native-template-new-architecture/wiki/(Micro)-State)

Offline plan
- BE/FE supports
- requirements?

Payment
- ...
- requirements?

Extras
- CI/CD testing(7)/release pipeline (envs)
- ...

---

https://github.com/leotm/react-native-template-new-architecture/wiki/Deps-(libs)#which
