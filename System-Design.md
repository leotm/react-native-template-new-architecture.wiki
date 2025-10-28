- OSS / priv
- (non)functional requirements
- users, team
- perf tradeoffs, data extremities
- [platforms](https://github.com/leotm/react-native-template-new-architecture/wiki/Platforms)
  - Android / iOS
  - macOS / Windows / visionOS
  - tvOS / Web / (Skia)
  - Android TV / horizonOS / VegaOS
- @lavamoat/allow-scripts
- Yarn 4 / pnpm / bun / npm + (workspaces) + (Turborepo)
- RN / Ignite / Nx / Expo
- RN 0.82 ([React](https://github.com/leotm/react-native-template-new-architecture/wiki/React) 19.2)
- Hermes V1 / Hermes / JSC / V8
- New arch / old arch
- Nitro / Turbo
- Metro / Re.Pack
- @lavamoat/react-native-lockdown
- StrictMode > Profiler > App
- Storybook / Cosmos / Design Mode
- @react-navigation/native-stack+(static/dynamic), rn-reanimated(worklets)+, rn-screens+, rn-safe-area-context
  - rn-gesture-handler+, rn-pager-view+, rn-edge-to-edge
- ScrollView / FlatList / FlashList
- fetch+/Axios+, rn-keychain+/expo-secure-store+, rn-app-auth+/expo-auth-session+
- RTK(Query), r-persist, rn-mmkv+ / Zustand, react-query / (apollo/urql) / WebSocket/socket.io-client / react-native-webrtc+
- react-native-fast-image+ / expo-image+
- react-native-video+(react-native-video-cache) / expo-video+
- react-native-fs+ / expo-file-system+
- react-native-vision-camera+
- langchain / callstackincubator/ai+
- OpenAI Codex / Claude Code
- decision records

React Navigation
- public/private stack
- bottom tabs
- deep links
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

- CI/CD/envs/releasing

https://github.com/leotm/react-native-template-new-architecture/wiki/Deps-(libs)#which

- May18 buy Crypto on Revolut
- 2019 Fantastec minting NFTs
- Dec20 OpenSea (ETH) anyone mint for free
- Feb21 Flow NFTs coming to OpenSea
- Mar21 OpenSea plagiarism -> approval
- Sept21 new OpenSea app -> insider trading
- Jan22 Fantastec NFTs on Flow
- Apr22 pay w card (MP) on OpenSea
- 2022 buy Flow on Revolut
