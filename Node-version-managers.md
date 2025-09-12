* 2010 NVM (Shell)
  * `brew install volta`
    * ⚠️ [_`volta uninstall` not supported_](https://github.com/volta-cli/volta/issues/327)
    * `volta install node@latest`
    * `volta install <pnpm/yarn/bun>@latest`
      * ⚠️ https://yarnpkg.com/corepack#volta
* 2018 FNVM (Rust)
  * install
    * `brew install fnm`
    * [shell setup](https://github.com/Schniz/fnm?tab=readme-ov-file#shell-setup)
    * `fnm install --latest`
    * `corepack enable` (for yarn/npm/pnpm)
  * full uninstall
    * revert `fnm env` changes...
    * revert shell config file (e.g. `.zshrc`)
    * `rm -rf $HOME/.local/state/fnm_multishells`
    * `rm -rf $HOME/.local/share/fnm`
* 2019 Volta (Rust)
* 2021 Corepack (JS)
