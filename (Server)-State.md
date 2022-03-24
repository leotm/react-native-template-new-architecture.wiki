_React + Promise/REST/GraphQL_

# Architecture

- still fetch with e.g. fetch/Axios/Relay
- pagination
- `loading: boolean`
- onError `(error: Error) => { // handle }`
- onSuccess `(data<T>): T[] => { // render data }`
- live/offline caching, garbage collection
- refetching
- polling
- API style declarative/on-use
- _React Suspense (experimental) support_

# Example

```ts
interface Product {
  // ...
}

const getProducts = async () => {
  const res = await fetch('http://localhost:1337/products')
  const json: Product[] = await res.json()
  return json
}
```

# useEffect (Feb19)

```tsx
const [products, setProducts] = useState<Product[]>([])

useEffect(() => {
  const doEffect = async () => {
    setProducts(await getProducts())
  }
  doEffect()
}, [])
```

# SWR (Nov19)

https://swr.vercel.app/docs/advanced/react-native

```tsx
// SWRConfig global context broken with React Native
const SwrApp = (
  <SWRConfig>
    <App />
  </SWRConfig>
)
```

<details>

![Simulator Screen Shot - iPhone 13 - 2022-02-21 at 22 41 00](https://user-images.githubusercontent.com/1881059/155326486-f9156768-7a64-4f1f-acb7-ec6aaf2ee460.png)

</details>

```tsx
// But useSWR fine with React Native
const { data, error } = useSWR('app_products', getProducts)
```

Add React Native + React Navigation compatibility: [@nandorojo/swr-react-native](https://github.com/nandorojo/swr-react-native)

# React Concurrent Mode and Suspense (Nov19) _Experimental_

+ [Introducing React 18](https://github.com/reactwg/react-18/discussions/4)
- [Building Great User Experiences with Concurrent Mode and Suspense](https://reactjs.org/blog/2019/11/06/building-great-user-experiences-with-concurrent-mode-and-suspense.html)
- [Introducing Concurrent Mode (Experimental)](https://reactjs.org/docs/concurrent-mode-intro.html)
- [Suspense for Data Fetching (Experimental)](https://reactjs.org/docs/concurrent-mode-suspense.html)
- [Concurrent UI Patterns (Experimental)](https://reactjs.org/docs/concurrent-mode-patterns.html)
- [Adopting Concurrent Mode (Experimental)](https://reactjs.org/docs/concurrent-mode-adoption.html)
- [Concurrent Mode API Reference (Experimental)](https://reactjs.org/docs/concurrent-mode-reference.html)
+ [Progressive Hydration](https://www.patterns.dev/posts/progressive-hydration)

# React Query (May20)

- [React Native](https://react-query.tanstack.com/react-native)
- [Comparison | React Query vs SWR vs Apollo vs RTK Query](https://react-query.tanstack.com/comparison)

---

_Redux + Promise/REST/GraphQL_

# RTK Query

- [Comparison with Other Tools](https://redux-toolkit.js.org/rtk-query/comparison)

---

[GraphQL](https://github.com/leotm/react-native-template-typescript/wiki/GraphQL)