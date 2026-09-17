- principles
- PRD
  - (non)functional requirements
  - milestones
  - users, team, time, budget
  - OSS / priv
  - perf tradeoffs, data extremities
  - [platforms](https://github.com/leotm/react-native-template-new-architecture/wiki/Platforms)
    - Android / iOS
    - macOS / Windows / visionOS
    - tvOS / Web / (Skia)
    - Android TV / horizonOS / VegaOS
  - validation contract
- RFC
- ADR
- @lavamoat/allow-scripts
- Yarn 4 / pnpm / bun / npm + (workspaces) + (Turborepo)
- TypeScript, RN (Ignite / Nx / other) / Expo
- RN @latest ([React](https://github.com/leotm/react-native-template-new-architecture/wiki/React) 19.2, unofficial 19.3)
- ~~JSC~~ / ~~V8~~ / ~~Hermes~~ / Hermes V1 / (Static Hermes)
- ~~old arch~~ / new arch ([libs](https://github.com/reactwg/react-native-new-architecture/discussions/6))
- Turbo / Nitro
- Metro / (Re.Pack) / (rn-esbuild)
- @lavamoat/rn-lockdown
- StrictMode > Profiler > App
- Storybook(+~~loki~~/sherlo) / Cosmos / Design Mode
- @react-navigation/native-stack+(static/dynamic), rn-reanimated(worklets)+, rn-screens+, rn-safe-area-context
  - rn-gesture-handler+, rn-pager-view+, rn-edge-to-edge, rive-rn+, {rn-nitro,expo}-haptics
- View / ScrollView, SectionList / FlatList, FlashList / LegendList / (ShadowList)
- fetch+/Axios+, rn-keychain+/expo-secure-store+, rn-app-auth+/expo-auth-session+
- RTK(Query), redux-persist, rn-mmkv+ / Zustand, tanstack query / Zustand, apollo / urql
- REST / GQL, sockets / HLS / RTC(p2p) / ~~RTMP~~, [RPC(t/o/g/json/ocap)]
- @rn-async-storage / rn-mmkv+, SQLite / WatermelonDB, MongoDB Realm / PouchDB
- rn-fast-image+ / expo-image+
- {rn,expo}-video+(rn-video-cache)
- {rn,expo}-fs+
- ~~rn-i18n~~ / rn-localize / expo-localization, I18n-js / react-intl / react-i18next
- @rn-firebase / OneSignal, invertase/notifee / wix/rn-notifications
- @stripe/stripe-rn+ / rn-iap+
- Linking / Branch.io / AppsFlyer
- rn-vision-camera+
- langchain / TanStack AI (Vercel AI SDK) / callstackincubator/ai+
- sentry-rn
- oblador/rn-perf / reassure / shopify/rn-perf
- GHA, BitRise / (fastlane)
- tsc, eslint(stylistic)+prettier / biome / oxc, lint-staged, husky
- jest, maestro / detox / appium, rn-owl
- ~~dependabot~~ / renovate(pin), ~~depcheck~~ / knip / dependency-cruiser, @lavamoat/git-safe-dependencies
- SonarQube, CodeRabbit / Greptile
- ~~CodePush~~ / Expo EAS (billed per user) / Hot Updater (self-hosted) / Codemagic Patch (self-hosted)
- ~~GitHub Copilot~~ / Pi / Claude Code / OpenAI Codex / Cursor / [other](https://github.com/leotm/react-native-template-new-architecture/wiki/AI-CLI-agents), NVIDIA/SkillSpector
- ADR

[Navigation](https://github.com/leotm/react-native-template-new-architecture/wiki/Navigation-(routing))

[UI Components](https://github.com/leotm/react-native-template-new-architecture/wiki/UI)

[Which lib?](https://github.com/leotm/react-native-template-new-architecture/wiki/Deps-(libs)#which)

[Dev machine setup](https://github.com/leotm/react-native-template-new-architecture/wiki/Apple-Silicon-setup)

[Performance](https://github.com/leotm/react-native-template-new-architecture/wiki/Performance)

[AI-CLI-agents](https://github.com/leotm/react-native-template-new-architecture/wiki/AI-CLI-agents)
