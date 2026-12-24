---
'@relayprotocol/relay-kit-ui': minor
---

ENS names entered as a custom recipient address now resolve through the current ENS Universal Resolver, which ENSv2 names require. The minimum `viem` peer dependency is raised from `2.26.0` to `2.35.0`, because earlier versions call the previous resolver, which does not support ENSv2. If your app is on an older `viem`, upgrade it to `2.35.0` or later.
