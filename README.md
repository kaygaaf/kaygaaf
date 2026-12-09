### hey, I'm Kay van Dijk

I tinker with automation, home setups, and small tools. I also send [patches upstream](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Akaygaaf+-user%3Akaygaaf&type=pullrequests) when something I use is wrong.

Main thing right now is [tattlr](https://github.com/kaygaaf/tattlr). It reads the logs your coding agents leave behind and gives you a rap sheet of what they actually did. It can plant trap creds, and block bad calls live. Nothing leaves the machine.

```
brew install kaygaaf/tap/tattlr
tattlr scan
```

[v0.4.0](https://github.com/kaygaaf/tattlr/releases/tag/v0.4.0) adds checks for GitHub workflows and local checkouts. Get it from the [Homebrew tap](https://github.com/kaygaaf/homebrew-tap) or GitHub Releases. npm is still on 0.3.0. [tattlr-action](https://github.com/kaygaaf/tattlr-action) runs the same check in CI and has a [v1.0.0 release](https://github.com/kaygaaf/tattlr-action/releases/tag/v1.0.0).

A few other small tools:

- [dotenv-guard](https://github.com/kaygaaf/dotenv-guard): pre-commit hook that stops `.env` files and obvious secrets from getting committed
- [compose-env](https://github.com/kaygaaf/compose-env): which `${VARS}` a compose file needs, without printing values
- [busy-port](https://github.com/kaygaaf/busy-port): what's sitting on port 8080?
- [ha-yaml-kit](https://github.com/kaygaaf/ha-yaml-kit): checks for Home Assistant automation YAML

If something here helps you out, coffee's always welcome:

**[Support on Ko-fi](https://ko-fi.com/kayorama)**

Site: [kayorama.nl](https://kayorama.nl)
