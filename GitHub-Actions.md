# Local testing

```sh
brew install --cask docker # run
brew install act
```

```sh
act workflow_dispatch
act -j <job>
```

_Hangs @_

```
| ➤ YN0000: ┌ Link step
[CI/lint]   ❓  ::group::Link step
```

# Secrets

https://docs.github.com/en/actions/security-guides/encrypted-secrets#using-encrypted-secrets-in-a-workflow