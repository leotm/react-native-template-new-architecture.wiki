![Capture](https://media3.giphy.com/media/W944IrZMzq9Gwfm3gH/giphy.gif?cid=ecf05e47xybbusfxe9b67qkf4n0sk6hqbiqcnr0a25lknmp3&rid=giphy.gif&ct=g)

_aka client/UI state_

see also:
- [(Server)-State-query-clients](https://github.com/leotm/react-native-template-new-architecture/wiki/(Server)-State-query-clients)
- [Micro-Frontends](https://github.com/leotm/react-native-template-new-architecture/wiki/Micro-Frontends)
- [React](https://github.com/leotm/react-native-template-new-architecture/wiki/React)
- [GraphQL](https://github.com/leotm/react-native-template-new-architecture/wiki/GraphQL-(GQL))

# Architecture

- Pub-sub
  - store (shared/global)
  - components (immutable React/JSX.element attribs/children)
- Reactive / unidirectional (top-down, bottom-up) / bidirectional
- Persistence (offline)
- Mutability
- Memoising / React DOM re-rendering/updating
  - Comparison/Reconciliation
- (Skipped) React lifecycle
- Code Structure
- Project size/spec

# <s>this.setState (13)</s>

- Read-Update's
- classy 🎩 old skool

# Redux (15)

- top-down
- central store
- predictable (restrictive) state mutations
- [immutable](https://redux.js.org/faq/immutable-data) state (emit actions of pure fn reducers)
- low boilerplate (RTK 18)
  - [Dec17 sample f8app pre-RTK](https://github.com/fbsamples/f8app/tree/main/js)
- redux-observable for RxJS

[How well does Redux “scale” in terms of performance and architecture?​](https://redux.js.org/faq/performance#how-well-does-redux-scale-in-terms-of-performance-and-architecture)

- while no single answer, most of the time shouldn't be a concern
- heavily optimised to cut down unnecessary re-renders
- not as efficient OOTB compared to other libs
- for max rendering perf in a React, minimising overall rendering needed
  - store state normalised
  - many individual components should be connected to the store instead of just a few
  - connected list components should pass item IDs to their connected child list items (allowing the list items to look up their own data by ID)
- memoised selector fn's also an important perf consideration

> for scale, we have ~500 action types, ~400 reducer cases, ~150 components, 5 middlewares, ~200 actions, ~2300 tests

[Do I have to deep-clone my state in a reducer? Isn't copying my state going to be slow?](https://redux.js.org/faq/performance#do-i-have-to-deep-clone-my-state-in-a-reducer-isnt-copying-my-state-going-to-be-slow)

[How can I reduce the number of store update events?](https://redux.js.org/faq/performance#how-can-i-reduce-the-number-of-store-update-events)

> `batch` public API is available to help minimize the number of React re-renders when dispatching actions outside of React event handlers. It wraps React's unstable_batchedUpdate() API, allows any React updates in an event loop tick to be batched together into a single render pass. React already uses this internally for its own event handler callbacks. This API is actually part of the renderer packages like ReactDOM and React Native, not the React core itself

> Since React-Redux needs to work in both ReactDOM and React Native environments, we've taken care of importing this API from the correct renderer at build time for our own use

```tsx
import { batch } from 'react-redux'

function myThunk() {
  return (dispatch, getState) => {
    // should only result in one combined re-render, not two
    batch(() => {
      dispatch(increment())
      dispatch(increment())
    })
  }
}
```

# RxJS (15)

> Lodash for events

- reactive
- easier async/cb-based code
- observe (data streams), sub (cb), unsub (cb)
- _not_ a state manager
- [RN sensors example](https://github.com/react-native-sensors/react-native-sensors/blob/master/examples/KeepTheBallGame/Game.js)

# MobX (16)

- reactive
- mutable state
- observe (data values)
- data model close to view
- [Why MobX-State-Tree?](https://github.com/infinitered/ignite/blob/master/docs/MobX-State-Tree.md#why-mobx-state-tree)

# React Easy State (17)

https://github.com/RisingStack/react-easy-state

# <s>Recompose (18)</s>

# Context (18)

- deep Read-Update's
- <b>some data changes rarely (e.g. user/auth, theme, locale) needs sharing to many deeply/shallow nested components</b>
- subscribe to re-render changes (ignoring _shouldComponentUpdate_)
- consider 1st `{children}` and inversion of control (JSX props)
- all consumers re-render 💥 (comparing {} ref id w _Object.is_), split into **small contexts of compound components** (e.g. List > Item), or React.memo / useMemo / react-tracked / lifting value to parent state

# Effector (18)

> ez business logic

- reactive
- immutable state

# Akita (18)

- reactive
- OOP

```tsx

const ContextA = createContext({ something: 'initValue' })

export const Root = () =>
  <ContextA.Provider value={{ something: 'newValue' }}>
    <App />
  </ContextA.Provider>

const DeepChild = () => {
  const { something } = useContext(ContextA) // subscribe to consume (read)
  return (
    <Text>
      { something }
    </Text>
  )
}

```

# useState (19)

- Read-Update's
- component UI state, render initial state/props and changes
- use a [Server State](https://github.com/leotm/react-native-template-new-architecture/wiki/(Server)-State-query-clients) lib instead for fetching/loading/error state or GraphQL client or React 19 (ErrorBoundary>Suspense>Component, use(promise), useTransition())

```tsx
const Counter = ({ initialCount }) => {
  const [count, setCount] = useState(initialCount)
  return (
    <>
      Count: {count}
      <Button onPress={() => setCount(initialCount)}>Reset</button>
      <Button onPress={() => setCount(prevCount => prevCount - 1)}>-</button>
      <Button onPress={() => setCount(prevCount => prevCount + 1)}>+</button>
    </>
  )
}
```

# useReducer (19)

- complex logic, multiple sub-values, nextState depends on prevState

```tsx
const initialState = { count: 0 }

const reducer = (state, action) => {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 }
    case 'decrement':
      return { count: state.count - 1 }
    default:
      throw new Error()
  }
}

const Counter = () => {
  const [state, dispatch] = useReducer(reducer, initialState)
  return (
    <>
      Count: { state.count }
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
    </>
  )
}
```

# useReducer + Context (19)

- large component trees

```tsx
const TodosDispatch = createContext(null)

const TodosApp = () => {
  // `dispatch` unchanged between re-renders
  const [todos, dispatch] = useReducer(todosReducer)
  return (
    <TodosDispatch.Provider value={dispatch}>
      <DeepTree todos={todos} />
    </TodosDispatch.Provider>
  )
}

const DeepChild = (props) => {
  const dispatch = useContext(TodosDispatch)
  return (
    <button onClick={dispatch({ type: 'add', text: 'hello' })}>Add todo</button>
  )
}
```

# Zustand (19)

- top-down
- multiple stores
- store/update outside React
- immutable state
- Redux devtools
- https://jotai.org/docs/basics/comparison#how-is-jotai-different-from-zustand
- https://github.com/pmndrs/zustand/wiki/Difference-between-zustand-and-valtio
- React 18 ✔️

```tsx
import React from 'react'
import create from 'zustand'
import CodePreview from './components/CodePreview'
import Backdrop from './components/Backdrop'
import Details from './components/Details'
import code from './resources/code'

const useStore = create((set) => ({
  count: 1,
  inc: () => set((state) => ({ count: state.count + 1 })),
}))

function Counter() {
  const { count, inc } = useStore()
  return (
    <div className="counter">
      <span>{count}</span>
      <button onClick={inc}>one up</button>
    </div>
  )
}

export default function App() {
  return (
    <>
      <Backdrop />
      <div className="main">
        <div className="code">
          <div className="code-container">
            <CodePreview code={code} />
            <Counter />
          </div>
        </div>
        <Details />
      </div>
    </>
  )
}
```

# Jotai (20)

- bottom-up (atomic)
- within React, useState+useContext alternative
- if like Zustand
- if wanna try to create new lib
- code splitting
- React 18 ✔️

https://jotai.org/docs/basics/comparison

# Recoil (20)

- bottom-up (atomic)
- <b>experimental</b>
- full featured for big apps
- for apps heavily requiring state serialization (storing state in storage, server, or URL)
- https://jotai.org/docs/basics/comparison#how-is-jotai-different-from-recoil

# Valtio (21)

- bidirectional
- mutable state
- https://github.com/pmndrs/zustand/wiki/Difference-between-zustand-and-valtio
- https://github.com/pmndrs/eslint-plugin-valtio

# useSelectedContext (21)

https://github.com/dai-shi/use-context-selector

# Legend-State (22)

- reactive 
- 3kb, fast, ez
- global/local (1 store or atoms)
- persist

---

# XState/fsm (19)

- React 18 ✔️
- [XState in React Native - How I finally managed to keep my views lean and my logic clean - March 2023](https://www.youtube.com/watch?v=AjaIE49e8aw)

https://github.com/statelyai/xstate

https://github.com/boneskull/xstate-audition

# Enums (15)
