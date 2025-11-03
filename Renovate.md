# [Mr Robot](https://github.com/renovatebot)

[![](https://media.giphy.com/media/WiM5K1e9MtEic/giphy.gif)](https://vimeo.com/143052663)

# Config

[renovate.json](https://github.com/leotm/react-native-template-typescript/blob/master/renovate.json)

- https://docs.renovatebot.com/presets-config
- https://docs.renovatebot.com/presets-default
  - https://docs.renovatebot.com/configuration-options

renovate.json5

```shell
npx json5 renovate.json5 >/dev/null 2>&1 && echo "✓ file is valid json5" || echo "✗ file has invalid json5 syntax"
```

```shell
# https://github.com/settings/tokens
# Generate new token (classic), repo scope access only, expiration asap
docker run --rm \
  -v "$(pwd):/mnt/renovate" \
  -e RENOVATE_TOKEN=TOKEN \
  -e RENOVATE_CONFIG_FILE=/mnt/renovate/renovate.json5 \
  renovate/renovate:latest \
  --base-dir=/mnt/renovate \
  --autodiscover=false \
  --print-config=true \
  --dry-run=true \
  leotm/react-native-template-new-architecture
```

# Dashboard

<s>https://app.renovatebot.com/dashboard#github/leotm/react-native-template-typescript</s>
https://app.renovatebot.com/dashboard#github/leotm/react-native-template-new-architecture

# Dependency Dashboard

> Master Issue

https://github.com/leotm/react-native-template-new-architecture/issues/71

# Snippets

```json
"description": "Do this or these things",
```

[packageRules](https://docs.renovatebot.com/configuration-options/#packagerules)

```json
"matchDepTypes": ["dependencies", "require?", "devDependencies", "peerDependencies", "optionalDependencies", "engines", "volta", "packageManager"],
"matchLanguages": ["python"],
"matchBaseBranches": ["master"],
"matchManagers": ["npm", "dockerfile", "bundler"],
"matchDatasources": ["npm", "rubygems", "maven", "orb"],
"matchCurrentVersion": ">=1.0.0",
"matchFiles": ["package.json"],
"matchPackageNames": ["angular"],
"matchPackagePatterns": ["*", "^angular"],
"matchPackagePrefixes": ["@types/", "angular"],
"matchPaths": ["+(package.json)"],
"matchSourceUrlPrefixes": ["https://github.com/facebook/react-native", "https://github.com/renovatebot/"],
"matchSourceUrls": ["https://github.com/facebook/react"],
"matchUpdateTypes": ["major", "minor", "patch", "pin", "digest", "lockFileMaintenance", "rollback", "bump"],
```

```json
"groupName": "some monorepo",
"enabled": false,
"automerge": false,
"dependencyDashboardApproval": true,
"assignees": ["foo.bar", "mr.robot"],
```

# Icebox

```json
"prCreation": "debounce{{arg0}}"
"automerge": "debounce{{arg0}}"
```

- Where {{arg0}} is in e.g. seconds
- _A way to modify/add a delay, to ensure monorepos created/merged together in 1_
- _Seems to already work for [renovate monorepo presets](https://docs.renovatebot.com/presets-monorepo/)_
