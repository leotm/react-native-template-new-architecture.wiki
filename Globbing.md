Apache Ant-style patterns

## Brace expansion

```sh
# dependencies: [ '**/deep/*.prefix.{ts,tsx}' ]
```

## Extended globbing

```sh
shopt -s extglob # enable in shell
```

```sh
# dependencies: [ '**/deep/*.prefix.?(ts|tsx)' ]
```
