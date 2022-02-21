_React + Promise/REST/GraphQL_

# Architecture

- caching, garbage collection
- abstract FC side effect (still calling fetch/axios)
- skip extra FC state
  - `loading: boolean`
  - onError `(error: Error) => { // handle }`
  - onSuccess `(data<T>): T[] => { // render data }`
- polling (refetching)
- pagination
- API style
  - declerative
  - on-use

# useEffect (Feb19)

- with fetch/Axios

# SWR (Nov19)

- with fetch/Axios

# React Query (May20)

- https://react-query.tanstack.com/react-native
- https://react-query.tanstack.com/comparison

---

Redux + Promise/REST/GraphQL

# RTK Query

https://redux-toolkit.js.org/rtk-query/comparison

---

[GraphQL](https://github.com/leotm/react-native-template-typescript/wiki/GraphQL)