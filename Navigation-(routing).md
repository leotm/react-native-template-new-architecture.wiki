_RN has no default [Navigator](https://developer.mozilla.org/en-US/docs/Web/API/Navigator) like web_

# React Navigation

> If you are getting started with navigation, you will probably want to use [React Navigation](https://reactnavigation.org). React Navigation provides a straightforward navigation solution, with the ability to present common stack navigation and tabbed navigation patterns on both Android and iOS.

_[~~react-native-router-flux~~](https://github.com/aksonov/react-native-router-flux): this library is based on React Navigation but provides you with a different API to interact with it._

> The first declarative React Native router

_[react-native-navigation (Wix)](https://github.com/wix/react-native-navigation): uses the underlying native APIs on iOS and Android, similar to [createNativeStackNavigator](https://reactnavigation.org/docs/native-stack-navigator). This is a popular alternative to React Navigation and may be a better fit for you if you are trying to integrate React Native into an existing large native app._

> If you're integrating React Native into an app that already manages navigation natively, or looking for an alternative to React Navigation, the following library provides native navigation on both platforms: [react-native-navigation](https://github.com/wix/react-native-navigation)

[React Navigation 6.x, freshly baked out the oven](https://www.youtube.com/watch?v=xKOkILSLs0Q&t=10210s)

- Jan15 NavigatorIOS, native, smooth, limited styling
- Mar15 (RN Android launch) Navigator, JS, customisable
- Feb16 NavigationExperimental (fb), low level, customisable, hard
- Mar16 [React Native Navigation (Wix)](https://github.com/wix/react-native-navigation), screens separate registered upfront, JS + some native, not everything pos
- Jun16 <s>[Ex-Navigation (Expo)](https://github.com/expo/ex-navigation)</s> JS, tabs/drawer/etc, customisable
- Sep16 <s>[Native Navigation (airbnb) beta](https://github.com/airbnb/native-navigation)</s> Easier brownfield integration, screens registered upfront
- Jan17 React Navigation 4 (community/fb/expo) JS, customisable, screens static API
- Feb20 React Navigation 5 (community/fb/expo) dynamic API, component-based, hard migration
-    21 React Navigation 6, screen props, @react-navigation/elements for any app, easier transitions, easier headers, transparent modals, easier nav from outside components (redux), flat nav tree for less nesting (TS, perf, etc), Stack.Group (config, not fragments, good perf, no nesting), renders header by default, Native navigation - native primitives (perf), some default type checking, declare root type (declaration merging), Flipper - React Navigation (Redux Devtools not flexible) and not using Chrome Debugger, migration guide (breaking changes, deprecations, mix v5/v6 pkgs), GitHub Discussions

[Example](https://github.com/react-navigation/react-navigation/tree/main/example)

# [~~React Router Native~~](https://github.com/remix-run/react-router/tree/main/packages/react-router-native)

> Declarative routing for React

> The team mentioned on Discord that react-router-native is going to be removed and not supported anymore. The community never used RR on native and went with other routes that leverage native routes, so the team will focus on the web only.
> 
> With RSC coming to RN that may be a solution for data loading in RN apps.

# [Navigation](https://github.com/grahammendick/navigation)

> Scene-Based Navigation for React and React Native

# <s>[React Nonav](https://github.com/tpucci/react-nonav)</s>

> Experimental React Native declarative navigation
