- OSS
- (non)functional requirements
- no. users, team
- perf tradeoffs, data extremities
- [platforms](https://github.com/leotm/react-native-template-new-architecture/wiki/Platforms)
  - Android / iOS
  - macOS / Windows / visionOS
  - tvOS / Web / (Skia)
  - Android TV / horizonOS / VegaOS
- RN / Ignite / Nx / Expo
- RN 0.82 ([React](https://github.com/leotm/react-native-template-new-architecture/wiki/React) 19.2)
- Hermes V1 / Hermes / JSC / V8
- New arch / old arch
- Nitro / Turbo
- @lavamoat/allow-scripts
- Yarn 4 / pnpm / bun
- Metro / Re.Pack
- @lavamoat/react-native-lockdown
- StrictMode > Profiler > App
- Storybook / Cosmos / Design Mode
- @react-navigation/native-stack+(static/dynamic) / reanimated(worklets)+ / screens+ / safe-area-context
- gesture-handler+ / pager-view+ / edge-to-edge

...

UI
- components
- nav
- gestures
- animation
- etc

[FE state](https://github.com/leotm/react-native-template-new-architecture/wiki/(Micro)-State)

[BE state](https://github.com/leotm/react-native-template-new-architecture/wiki/(Server)-State-query-clients)

[offline caching](https://github.com/leotm/react-native-template-new-architecture/wiki/DBs-(caching,-offline-storage))

Testing (7)

CI/CD

Extras

---

**Priorities**

RN
- hermes
- new arch

Other
- yarn workspaces
- TS, ESLint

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
- React Query ✔️ experimental, Offline Mutation Support
- SWR ❌ Offline Caching no official support
- RTK-Query ✔️ Redux compat/interop, needs extra config
- Apollo Client ✔️ (GQL) or [other client](https://github.com/leotm/react-native-template-new-architecture/wiki/GraphQL-(GQL))

BE structure
- fetcher (axios)
- types (or interfaces)
- APIs/services
- ...

FE state
- global if: themes, languages, ...
- redux ✔️ redux-persist w RN AsyncStorage support, RTK-Query compat
- zustand ✔️ zustand/middleware persist
- [etc](https://github.com/leotm/react-native-template-new-architecture/wiki/(Micro)-State)

Offline plan
- BE/FE support

Payment
- ...

---

- CI/CD/envs/releasing
- [testing](https://github.com/leotm/react-native-template-new-architecture/wiki/Testing)

---

https://github.com/leotm/react-native-template-new-architecture/wiki/Deps-(libs)#which

---

- May18 buy Crypto on Revolut
- 2019 Fantastec minting NFTs
- Dec20 OpenSea (ETH) anyone mint for free
- Feb21 Flow NFTs coming to OpenSea
- Mar21 OpenSea plagiarism -> approval
- Sept21 new OpenSea app -> insider trading
- Jan22 Fantastec NFTs on Flow
- Apr22 pay w card (MP) on OpenSea
- 2022 buy Flow on Revolut
