![Capture](https://media0.giphy.com/media/zrj0yPfw3kGTS/giphy.gif?cid=790b76110284837d0e9cf403a2c90bea5d59c50039fb95af&rid=giphy.gif&ct=g)

> Most formulae need a compiler, a few need a full [Xcode](https://github.com/leotm/react-native-template-new-architecture/wiki/Apple:-iOS,-Xcode,-macOS#xcode-beta) install

- _formula_: pkg def .rb (source code compiled, managed by brew)
- _cask_: app binary (can incl. GUI)

# Formulae

https://github.com/Homebrew/homebrew-core/tree/master/Formula

e.g. `yarn`

# Allow alternate casks

```sh
brew tap homebrew/cask-versions
```

# Casks

- https://formulae.brew.sh/cask
  - https://github.com/Homebrew/homebrew-cask/tree/master/Casks
- https://github.com/Homebrew/homebrew-cask-versions/tree/master/Casks

# Custom

```sh
# Extract

# Remote
brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/86a44a0a552c673a05f11018459c9f5faae3becc/Formula/python@2.rb
# Local
brew install leo/python2/python@2.7.17
# or
brew install /opt/homebrew/Library/Taps/<user>/homebrew-python2/Formula/python@2.7.17.rb
# or
brew install /usr/local/Homebrew/Library/Taps/<user>/homebrew-python2/Formula/python@2.7.17.rb
```

## Remove

```sh
brew untap <user>/python2
```

## Deps

```sh
leo@Leos-MacBook-Pro ~ % brew deps --tree --installed folly
Warning: `brew deps` is not the actual runtime dependencies because --tree was passed!
This means dependencies may differ from a formula's declared dependencies.
Hide these hints with `HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
folly
├── boost
│   ├── icu4c@78
│   ├── xz
│   └── zstd
│       ├── lz4
│       └── xz
├── double-conversion
├── fmt
├── gflags
├── glog
│   └── gflags
├── libevent
│   └── openssl@3
│       └── ca-certificates
├── libsodium
├── lz4
├── openssl@3
│   └── ca-certificates
├── snappy
├── xz
└── zstd
    ├── lz4
    └── xz
```

---

_[Blog](https://brew.sh/blog)_