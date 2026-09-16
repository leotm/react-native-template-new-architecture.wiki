https://github.com/leotm/react-native-template-new-architecture/wiki/Codemods
- https://github.com/reactjs/react-codemod
- https://github.com/eps1lon/types-react-codemod

---

# React 16 (RN 0.50)
+ ~~[React v16.0](https://legacy.reactjs.org/blog/2017/09/26/react-v16.0.html)~~
- use{State,Effect,Context,Reducer,Callback,Memo,Ref,ImperativeHandle,LayoutEffect}
- [Fragment](https://legacy.reactjs.org/docs/fragments.html), [Suspense](https://reactjs.org/docs/react-api.html#reactsuspense), [StrictMode](https://legacy.reactjs.org/docs/strict-mode.html), [Profiler](https://legacy.reactjs.org/docs/profiler.html)
- ErrorBoundary(react-error-boundary)
  - Async code, Event handlers (e.g. Button onPress), Timers: `const { showBoundary } = useErrorBoundary()`; `try { ... } catch (error) { showBoundary(error) }`
  - nb: try/catch: promise, !res.ok: http (e.g. 404)
- ~~[Stack](https://legacy.reactjs.org/docs/implementation-notes.html)~~ [Fiber](https://legacy.reactjs.org/docs/codebase-overview.html#fiber-reconciler)  Reconciler
- [Portals](https://legacy.reactjs.org/docs/portals.html)
- [lazy](https://legacy.reactjs.org/docs/react-api.html#reactlazy)

# React 17 (RN 0.64)
+ ~~[React v17.0](https://legacy.reactjs.org/blog/2020/10/20/react-v17.html)~~
- Progressive updates
- _~~[Adopting Concurrent Mode (Experimental)](https://17.reactjs.org/docs/concurrent-mode-adoption.html)~~_
- _~~[Introducing Concurrent Mode (Experimental)](https://reactjs.org/docs/concurrent-mode-intro.html)~~__
- _~~[Suspense for Data Fetching (Experimental)](https://reactjs.org/docs/concurrent-mode-suspense.html)~~_
- _~~[Concurrent UI Patterns (Experimental)](https://reactjs.org/docs/concurrent-mode-patterns.html)~~_
- _~~[Concurrent Mode API Reference (Experimental)](https://reactjs.org/docs/concurrent-mode-reference.html)~~_

# React 18 (RN 0.69)
+ [React v18.0](https://reactjs.org/blog/2022/03/29/react-v18.html)
- Concurrent rendering (default)
  - Suspense wait for children
    - `<ErrorBoundary fallback={<p>RIP</p>}> <Suspense fallback={<Loading />}> <Component /> </...> </...>`
  - [startTransition](https://reactjs.org/docs/react-api.html#starttransition), [useTransition](https://reactjs.org/docs/hooks-reference.html#usetransition) (background/non-blocking update, old ui still visiable/interactive)
    - `const [isPending, startTransition] = useTransition()`
    - `<button disabled={pending} onClick={() => { startTransition(async () => { await fetchData() }) }} >`
    - wrap w ErrorBoundary>Suspense>Component as usual
  - [useDeferredValue](https://reactjs.org/docs/hooks-reference.html#usedeferredvalue)
  - [useSyncExternalStore](https://legacy.reactjs.org/docs/hooks-reference.html#usesyncexternalstore)
    - `const todos = useSyncExternalStore(todosStore.subscribe, todosStore.getSnapshot)`
  - [useInsertionEffect](https://legacy.reactjs.org/docs/hooks-reference.html#useinsertioneffect)
  - [useId](https://legacy.reactjs.org/docs/hooks-reference.html#useid) (SSR)
- Auto batching

---

React Native New Architecture (RN 0.76) ✨

---

# React 19 (RN 0.78)
+ [React v19](https://react.dev/blog/2024/12/05/react-19)
- ~~useEffect+useState~~ use(fetchData), ~~useContext~~ use(Context)
  - wrap w ErrorBoundary>Suspense>Component as usual
- Actions: useActionState, useFormStatus, useOptimistic
- Server Components
- background [Activity](https://react.dev/reference/react/Activity)
  - ~~`{isShowingSidebar && (<Sidebar />)}`~~
  - `<Activity mode={isShowingSidebar ? "visible" : "hidden"}> <Sidebar /> </Activity>`
- ~~React Forget~~ [React Compiler](https://react.dev/blog/2025/10/07/react-compiler-1) ([discussions](https://github.com/reactwg/react-compiler/discussions))
  - auto useCallback/useMemo (+inferred dep arrays)
  - can still `"use no memo"`
- useEffectEvent
- [ViewTransition](https://react.dev/blog/2025/04/23/react-labs-view-transitions-activity-and-more#view-transitions) 🧪
- DevTools: TS support, perf (re-render) insights, perf tracks (scheduler), debug react 19 hooks, Server Components, Suspense, Activity, cleaner errors
- eslint-plugin-react-hooks upg
+ [19.3](https://react.dev/blog/2026/09/09/react-19-3)
- [ViewTransition](https://react.dev/blog/2026/09/09/react-19-3#view-transition) (RN [WIP](https://react.dev/reference/react/ViewTransition#caveats) 🚧)
- Fragment [ref](https://react.dev/blog/2026/09/09/react-19-3#fragment-refs)
- DOM: [browser](https://react.dev/blog/2026/09/09/react-19-3#browser), [Trusted Types](https://react.dev/blog/2026/09/09/react-19-3#trusted-types-support)
- [RSC `<Context>`](https://react.dev/blog/2026/09/09/react-19-3#context-can-be-rendered-directly-in-server-components)

# React Experimental 🧪
- [React Labs: View Transitions, Activity, and more](https://react.dev/blog/2025/04/23/react-labs-view-transitions-activity-and-more)

---

- _[React Patterns](https://www.patterns.dev/react)_
- _[Glossary + ELI5](https://github.com/reactwg/react-18/discussions/46)_
- ~~[React Lifecycle Methods diagram](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)~~
