![Capture](https://media3.giphy.com/media/W944IrZMzq9Gwfm3gH/giphy.gif?cid=ecf05e47xybbusfxe9b67qkf4n0sk6hqbiqcnr0a25lknmp3&rid=giphy.gif&ct=g)

# Architecture

- Comparison algo's
- Re-rendering
- Pub-sub store-components
- React lifecycle methods
- Structure

# useState

- CRU
- consider 1st a [Server State]( https://github.com/leotm/react-native-template-typescript/wiki/Server-State) lib

# useReducer

- CRUD
- complex logic, multiple sub-values, nextState depends on prevState

```tsx
const init = {count: 0}

const reducer = (state, action) => {
  switch (action.type) {
    case 'increment':
      return {count: state.count + 1}
    case 'decrement':
      return {count: state.count - 1}
    default:
      throw new Error()
  }
}

const Counter = () => {
  const [state, dispatch] = useReducer(reducer, init)
  return (
    <>
      Count: {state.count}
      <button onClick={() => dispatch({type: 'decrement'})}>-</button>
      <button onClick={() => dispatch({type: 'increment'})}>+</button>
    </>
  )
}
```

# Context

- some data, needs sharing, to many components, at various nesting levels
- only for compound components (e.g. List > Item)
- sub to re-render changes
- ignores _shouldComponentUpdate_
- e.g. user, theme, locale
- consider 1st
  - `{children}`
  - inversion of control (JSX props)
- perf problem: extra consumer re-renders when provider's parent re-renders (comparing obj ref id using _Object.is_), unless Context.Provider value added from `useState`

```tsx
// App
export const ContextA = createContext({}/string)
<ContextA.Provider>...<App>...
// Component
import { ContextA } from App
useContext(ContextA) // read/consume and sub
```

# useReducer + Context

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

# Zustand

https://github.com/pmndrs/zustand

# Jotai

https://github.com/pmndrs/jotai

# Valtio

https://github.com/pmndrs/valtio

# MST (MobX)

https://github.com/infinitered/ignite/blob/master/docs/MobX-State-Tree.md

# Recoil

https://github.com/pmndrs/valtio

# RTK (Redux)

https://redux-toolkit.js.org

# Akita

https://datorama.github.io/akita
