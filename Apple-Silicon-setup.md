# New machine

* [beta.apple.com > Guide for Beta Software > macOS](https://beta.apple.com/en-GB/guide)
* [beta.apple.com > Enrol Your Devices > macOS](https://beta.apple.com/en-GB/guide)
* [macOS Tahoe 26 Developer Beta](https://github.com/user-attachments/assets/725ee5d3-2165-4fb7-bd38-8ee1510a594b) ⚠️🔥 (17 GB)
  * `softwareupdate -l`
* `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
  * _prepends to `$PATH`_
  * _updates `.zprofile`_
  > You are using macOS 26.0.
  > We do not provide support for this pre-release version.
  > This installation may not succeed.
  > After installation, you will encounter build failures with some formulae.
  > Please create pull requests instead of asking for help on Homebrew's GitHub,
  > Twitter or any other official channels. You are responsible for resolving any
  > issues you experience while you are running this pre-release version.
* choose your [shell](https://github.com/leotm/react-native-template-new-architecture/wiki/Shells)
  * `brew install zsh`
  * e.g. `echo "$(brew --prefix)/bin/zsh" | sudo tee -a /etc/shells`
  * `chsh -s /opt/homebrew/bin/zsh` (or via GUI [System Settings](https://discussions.apple.com/docs/DOC-250004607))
  * choose framework or plugin manager
* choose your [terminal](https://github.com/leotm/react-native-template-new-architecture/wiki/Terminals)
* choose your [window manager](https://github.com/leotm/react-native-template-new-architecture/wiki/Window-managers)
* choose your [package manager](https://github.com/leotm/react-native-template-new-architecture/wiki/Package-Managers) get yarn, then set version berry, yarn set version canary
* choose your [AI CLI agent](https://github.com/leotm/react-native-template-new-architecture/wiki/AI-CLI-agents)
* [Xcode (stable/rc/beta)](https://github.com/leotm/react-native-template-new-architecture/wiki/Apple:-iOS,-Xcode,-macOS#xcode-beta) _most Homebrew formulae need a compiler, a few need a full Xcode install_
  * `sudo xcode-select --switch /Applications/Xcode-beta.app`
  * `xcode-select --install` (CLI tools)
  * `sudo xcodebuild -license accept`
  * `xcodebuild -runFirstLaunch`
  * `xcodebuild -downloadPlatform iOS`
    * _iOS 26.0 Simulator (23A5326a) (arm64): (7.85 GB)_
* android-studio-preview-canary _if boot fail, revert/downgrade to prev canary_
  * `brew install --cask android-studio-preview@canary`
    * _android-studio-2025.1.4.4-mac_arm.dmg (1.43GB)_
* [Setting up the development environment](https://reactnative.dev/docs/next/set-up-your-environment) per OS ([rbenv](https://github.com/facebook/react-native/issues/35807#issuecomment-1378831502), [JDK](https://github.com/leotm/react-native-template-new-architecture/wiki/Android#jdk))
  * `curl https://get.volta.sh | bash`
    * _installs via brew, creates ~/.volta/bin, updates .zshenv_
    * ⚠️ [_`volta uninstall` not supported_](https://github.com/volta-cli/volta/issues/327)
    * `volta install node@latest`
    * `volta install yarn@latest`
      * ⚠️ https://yarnpkg.com/corepack#volta
  * OR `curl -fsSL https://fnm.vercel.app/install | bash`
    * _installs via brew, [shell setup](https://github.com/Schniz/fnm?tab=readme-ov-file#shell-setup)_
    * `fnm install --latest`
    * `corepack enable`
  * ⚠️🔥 `brew install --cask zulu`
    * `open /opt/homebrew/Caskroom/zulu/24.0.2,24.32.13/Double-Click\ to\ Install\ Azul\ Zulu\ JDK\ 24.pkg`

###### +

* vpn
* flux / night shift
* get brave-browser-nightly, `open -a 'Brave Browser Nightly'` _then verify Apple auth_
* fastlane
* scrcpy / vysor
* [ccache](https://github.com/reactwg/react-native-releases/discussions/21#discussioncomment-2883944)
* negative
* github
* reactotron
* jenv
* act
* OpenMTP/LocalSend/MacDroid
  * `brew install --cask <openmtp/localsend/macdroid>`
  * device: Settings>About>BuildNo (tap 7x)
  * device: Settings>System>DevOps>USBdebugging
  * `adb devices`

---

# Erasing

- [What to do before you sell, give away, or trade in your Mac
](https://support.apple.com/en-us/HT201065)
  - [8 Use Disk Utility to erase a Mac with Apple silicon](https://support.apple.com/en-us/HT212030)
    - [Erase all content and settings on Mac
](https://support.apple.com/en-gb/HT212749)

---

`npx clear-npx-cache` 🔫 [⚠️](https://github.com/npm/cli/issues/4108#issuecomment-1003217893)

`adb reverse tcp:8081 tcp:8081` Metro <-> Android

`brew update && brew outdated --greedy && brew upgrade --greedy && brew cleanup` 🔥

```
# Default $PATH
/usr/local/bin:/System/Cryptexes/App/usr/bin:/usr/bin:/bin:/usr/sbin:/sbin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/local/bin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/bin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/appleinternal/bin
```

```
# System default bins
ls -l /usr/bin /bin /usr/sbin /sbin /usr/libexec
```

`whereis` ignores `$PATH`
