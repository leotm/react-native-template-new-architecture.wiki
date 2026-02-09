# New machine

* [beta.apple.com > Guide for Beta Software > macOS](https://beta.apple.com/en-GB/guide)
  * [beta.apple.com > Enrol Your Devices > macOS](https://beta.apple.com/en-GB/enroll-your-devices#macos)
  * [macOS Tahoe 26 Developer Beta](https://github.com/user-attachments/assets/725ee5d3-2165-4fb7-bd38-8ee1510a594b) (17 GB) ⚠️🔥
    * `softwareupdate -l`
    * `softwareupdate -ia`
* [brew](https://brew.sh/) 
  - _adds `eval "$(/opt/homebrew/bin/brew shellenv)"` to shell config file_
    - i.e. shell setup prepending `$HOMEBREW_PREFIX/{bin,sbin}` to `$PATH` before
      - `/usr/local/bin`
      - `/System/Cryptexes/App/usr/bin`
      - `/usr/{bin,sbin}`
      - `/{bin,sbin}`
      - `/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/local/bin`
      - `/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/bin`
      - `/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/appleinternal/bin`
      - `/Library/Apple/usr/bin`
  > You are using macOS 26.0.
  > We do not provide support for this pre-release version.
  > This installation may not succeed.
  > After installation, you will encounter build failures with some formulae.
  > Please create pull requests instead of asking for help on Homebrew's GitHub,
  > Twitter or any other official channels. You are responsible for resolving any
  > issues you experience while you are running this pre-release version.
* choose your [shell](https://github.com/leotm/react-native-template-new-architecture/wiki/Shells) e.g. Z shell (default)
  * `brew install zsh`
  * `echo "$(brew --prefix)/bin/zsh" | sudo tee -a /etc/shells`
  * `chsh -s /opt/homebrew/bin/zsh` (or via GUI [System Settings](https://discussions.apple.com/docs/DOC-250004607))
  * choose framework or plugin manager
* choose your [terminal](https://github.com/leotm/react-native-template-new-architecture/wiki/Terminals)
* choose your [window manager](https://github.com/leotm/react-native-template-new-architecture/wiki/Window-managers)
* choose your [node manager](https://github.com/leotm/react-native-template-new-architecture/wiki/Node-version-managers)
* choose your [package manager](https://github.com/leotm/react-native-template-new-architecture/wiki/Package-Managers)
* choose your [ruby manager](https://github.com/leotm/react-native-template-new-architecture/wiki/Ruby) (e.g. [rbenv](https://github.com/facebook/react-native/issues/35807#issuecomment-1378831502))
  * use project ruby version
  * per project ~~`gem install cocoapods`~~ `bundle install && bundle exec pod install`
    * avoid modifying macOS system version with `sudo`
    * avoid project Gemfile conflicts with brew system version
* `brew install --cask zulu` ⚠️🔥
  * `open /opt/homebrew/Caskroom/zulu/<ver>,<ver>` install [JDK](https://github.com/leotm/react-native-template-new-architecture/wiki/Android#jdk)
* choose your java manager e.g. jenv
  * `jenv add /Library/Java/JavaVirtualMachines/zulu-25.jdk/Contents/Home`
  * `jenv versions`
  * `jenv local 25`
* choose your [AI CLI agent](https://github.com/leotm/react-native-template-new-architecture/wiki/AI-CLI-agents)
* android-studio-preview@canary ⚠️🔥
  * _android-studio-2025.1.4.4-mac_arm.dmg (1.43GB)_
  * _if boot fails, revert/downgrade to prev canary_
* [Xcode (stable/rc/beta)](https://github.com/leotm/react-native-template-new-architecture/wiki/Apple:-iOS,-Xcode,-macOS#xcode-beta) ⚠️🔥 _most Homebrew formulae need a compiler, a few need a full Xcode install_
  * `xcodebuild -version && lipo -archs $(which xcodebuild)`
  * `sudo xcode-select --switch /Applications/Xcode-beta.app`
  * `xcode-select --install` (CLI tools)
    * `/Library/Developer/CommandLineTools/usr/bin/` e.g. git, clang, gcc, make, xcrun
    * `/usr/bin/` lightweight shims calling `xcrun`
  * `sudo xcodebuild -license accept`
  * `xcodebuild -runFirstLaunch` (then e.g. user biometric auth)
    * _2025-12-04 11:12:50.746 simctl[96714:1357866] CoreSimulator detected version change.  Framework version (1051.17.7) does not match existing job version (1051.9.4).  Attempting to remove the stale service in order to add the expected version._
  * `xcrun simctl --version`
  * `xcodebuild -downloadPlatform iOS`
    * _iOS 26.1 Simulator (23B5059e) (arm64): 8.72 GB_
    * _iOS 26.2 Simulator (23C52/23C54) (arm64): 8.39 GB_
* [Setting up the development environment](https://reactnative.dev/docs/next/set-up-your-environment) @next ⚠️🔥 per Target OS 

###### +

* night shift / (flux)
* [vpn](https://docs.google.com/spreadsheets/d/1ijfqfLrJWLUVBfJZ_YalVpstWsjw-JGzkvMd6u2jqEk)
* git, github, gh
* docker (requires macOS Rosetta 2 for Intel emu)
* act
  * `act --container-architecture linux/amd64 -l`
  * `act --container-architecture linux/amd64 -P ubuntu-latest=catthehacker/ubuntu:js-latest -j test`
* visual-studio-code@insiders ⚠️🔥
  * `git config --global core.editor "code-insiders --wait"`
  * [_iteration plan_](https://github.com/microsoft/vscode/issues?utf8=✓&q=is%3Aissue+label%3Aiteration-plan+)

###### ++

* brave-browser@nightly ⚠️🔥
  * `open -a 'Brave Browser Nightly'`
* [ccache](https://github.com/reactwg/react-native-releases/discussions/21#discussioncomment-2883944)
* negative
* reactotron
* fastlane
* scrcpy / vysor
* OpenMTP/LocalSend/MacDroid
  * `brew install --cask <openmtp/localsend/macdroid>`
  * device: Settings>About>BuildNo (tap 7x)
  * device: Settings>System>DevOps>USBdebugging
  * `adb devices`

---

# Backing up
  - macOS > Time Machine
  - Carbon Copy Cloner

# Erasing

- [What to do before you sell, give away, or trade in your Mac
](https://support.apple.com/en-us/HT201065)
  - [8 Use Disk Utility to erase a Mac with Apple silicon](https://support.apple.com/en-us/HT212030)
    - [Erase all content and settings on Mac
](https://support.apple.com/en-gb/HT212749)

---

```shell
> uname -v # M2 Pro
# Darwin Kernel Version 25.0.0: Thu Aug 14 22:03:32 PDT 2025; root:xnu-12377.1.8~5/RELEASE_ARM64_T6020
# WTF is XNU? https://github.com/apple-oss-distributions/xnu

> sw_vers
# ProductName:		macOS
# ProductVersion:		26.0
# BuildVersion:		25A5349a

> ruby -v
# ruby 2.6.10p210 (2022-04-12 revision 67958) [universal.arm64e-darwin25]
```

```shell
# Default bins
ls -l /usr/bin /bin /usr/sbin /sbin /usr/libexec
```

```shell
# Default $PATH
/usr/local/bin:/System/Cryptexes/App/usr/bin:/usr/bin:/bin:/usr/sbin:/sbin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/local/bin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/bin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/appleinternal/bin
```

```shell
> sfltool dumpbtm # SharedFileList BackgroundTaskManagement i.e. login items

# /Library/Launch{Daemons,Agents}
# /System/Library/Launch{Daemons,Agents}

> launchctl list
PID	Status	Label
-	0	com.apple.SafariHistoryServiceAgent
# ...
```

`npx clear-npx-cache` [nb](https://github.com/npm/cli/issues/4108#issuecomment-1003217893)

`adb reverse tcp:8081 tcp:8081` Metro <-> Android

`brew update && brew outdated --greedy && brew upgrade --greedy && brew cleanup` 🔥

`whereis` ignores `$PATH`
