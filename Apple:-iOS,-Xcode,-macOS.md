⚠️ _Disclaimer: [Artistic](https://www.reddit.com/r/MacOSBeta/comments/qwcbq6/this_is_really_bad_bug/)_ 🐛s ⚠️

---

# macOS Public Beta Access Utility

_Enrol in Apple Developer Seed Programme_

https://beta.apple.com/sp/download/1013338

# macOS beta

https://beta.apple.com/sp/betaprogram/guide#macos

# iOS beta/rc

https://beta.apple.com/sp/betaprogram/guide#ios

---

# XCode beta

> This is the complete Xcode developer toolset for Apple Watch, Apple TV, iPhone, iPad, and Mac. It includes the Xcode IDE, iOS Simulator, and all required tools and frameworks for building iOS, watchOS, tvOS, and macOS apps.

- https://developer.apple.com/download/all/?q=xcode (Apple silicon 2.05 GB)
- https://xcodereleases.com (Universal 2.60 GB)
  - _Apple silicon + older Intel-based Macs_
- https://developer.apple.com/documentation/xcode-release-notes

https://gist.github.com/leotm/94061a20d952d70e8381663af3ce9827

# CL Tools for Xcode

> The Command Line Tools enable UNIX-style development via Terminal by installing command line developer tools, as well as macOS SDK frameworks and headers. Many useful tools are included, such as the Apple LLVM compiler, linker, and Make. If you use Xcode, these tools are also embedded within the Xcode IDE.

## xcodebuild

```sh
xcodebuild -workspace <MyApp>.xcworkspace -configuration <Debug/Release> -scheme <MyApp> -destination id=<id>
```

_On destination device, codesign forced w signing identity `-`_

## xcrun

### log

```sh
xcrun simctl spawn 'iPhone 12 Pro' log stream --help
```

```sh
xcrun simctl spawn 'iPhone 12 Pro' log stream --level debug --style compact --process <Process>
```

### dark

```sh
xcrun simctl ui booted appearance dark
```

## sim X

```sh
--simulator='iPhone SE (3rd generation)'
```

## xctrace

## (ios-deploy)

## (pod-install)

# Security updates

https://support.apple.com/en-gb/HT201222

---

## 🐛 Upgrading -50

![-50](https://user-images.githubusercontent.com/1881059/152799680-1dbb2232-e8cf-4898-87ec-664c29119174.png)

"Your request could not be completed because of an error. Try again later." (VPN)

## 🐛 CL Tools

<img width="734" alt="Screenshot 2022-11-08 at 12 42 02" src="https://user-images.githubusercontent.com/1881059/202173072-292cb432-90ac-444e-a435-32470221dbf8.png">

## 🐛 Apple ID "(null)"

<img width="697" alt="Screenshot 2022-12-13 at 10 57 56" src="https://user-images.githubusercontent.com/1881059/207300045-9b04ccd2-2885-4f87-904f-7dce6e407662.png">
