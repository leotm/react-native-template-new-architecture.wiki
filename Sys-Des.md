### plan
- _Qs_
- priorities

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

RN
- hermes ❌
- new arch ❌

TS, ESLint

React Navigation
- bottom tabs
- ...
- or [other](https://github.com/leotm/react-native-template-new-architecture/wiki/Navigation-(routing))

Components
- assumed: design system
- vanilla or [other](https://github.com/leotm/react-native-template-new-architecture/wiki/UI)

BE
- SWR ❌ Offline Caching no official support
- RTK-Query ✔️ needs extra config
- Apollo Client ✔️
- React Query ✔️ experimental, Offline Mutation Support

BE structure
- fetcher (axios)
- types/interfaces
- APIs/services
- ...

FE state
- global if: themes, languages, ...
- redux or [other](https://github.com/leotm/react-native-template-new-architecture/wiki/(Micro)-State)

Offline plan
- BE/FE supports
- requirements?

---

https://github.com/leotm/react-native-template-new-architecture/wiki/Deps-(libs)#which
