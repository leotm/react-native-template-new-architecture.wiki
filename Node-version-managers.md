* 2010 [nvm](https://github.com/nvm-sh/nvm) (Shell) 🐌
* 2014 [asdf](https://github.com/asdf-vm/asdf) (Go, Shell)
* 2015 [n](https://github.com/tj/n) (Shell)
* 2018 [fnm](https://github.com/Schniz/fnm) (Rust) ⚡
  * install
    * `brew install fnm`
    * [shell setup](https://github.com/Schniz/fnm?tab=readme-ov-file#shell-setup)
    * `fnm install --latest`
    * `corepack enable`
  * under-the-hood
    * `/opt/homebrew/bin/fnm` (binary)
    * `/Users/leo/.local/share/fnm` (Node versions storage)
    * `/Users/leo/.local/state/fnm_multishells` (shell state/paths, used for managing dynamic PATH modifications)
  * full uninstall...
    * revert `fnm env` changes...
    * revert shell config file (e.g. `.zshrc`)
    * `rm -rf $HOME/.local/state/fnm_multishells`
    * `rm -rf $HOME/.local/share/fnm`
* 2019 [volta](https://github.com/volta-cli/volta) (Rust) ⚡
  * install  
    * `brew install volta`
    * `volta setup`
    * ⚠️ [_`volta uninstall` not supported_](https://github.com/volta-cli/volta/issues/327)
    * `volta install node@latest`
    * `volta install <npm/yarn/pnpm/bun>@latest`
      * ⚠️ https://yarnpkg.com/corepack#volta
  * full uninstall...
    * `rm -rf $HOME/.volta`
    * revert e.g. `.zshenv`
    * revert e.g. `.profile`
