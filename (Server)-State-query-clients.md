_React + Promise/REST/GraphQL_

# Architecture

- [fetcher](https://github.com/leotm/react-native-template-new-architecture/wiki/Fetcher)
- pagination
- `loading: boolean`
- onError `(error: Error) => { // handle }`
- onSuccess `(data<T>): T[] => { // render data }`
- live/offline caching, garbage collection
- retrying
- polling
- API style declarative/on-use
- React Suspense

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

# React Query (May20)

- [React Native](https://react-query.tanstack.com/react-native)
- [Comparison | React Query vs SWR vs Apollo vs RTK Query](https://react-query.tanstack.com/comparison)

---

_Redux + Promise/REST/GraphQL_

# RTK Query (Dec20)

- [Comparison with Other Tools](https://redux-toolkit.js.org/rtk-query/comparison)

---

[GraphQL](https://github.com/leotm/react-native-template-new-architecture/wiki/GraphQL-(GQL))