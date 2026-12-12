### Hey, I'm Kay van Dijk

I build small tools for the terminal and my Home Assistant setup. When I track down a bug in someone else's project, I like to [send a patch](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Akaygaaf+-user%3Akaygaaf&type=pullrequests) with a test that catches it.

One question behind [tattlr](https://github.com/kaygaaf/tattlr): what could run when I open this repo in a coding agent?

```sh
brew install kaygaaf/tap/tattlr
cd path/to/checkout
tattlr repo
```

`tattlr repo` looks for things like startup hooks without running the code. To see what an agent already did, `tattlr scan` reads its local logs. That's the check [tattlr-action](https://github.com/kaygaaf/tattlr-action) runs in CI.

A few more tools:

- [compose-env](https://github.com/kaygaaf/compose-env) lists the variables a Compose file needs without printing their values.
- [ha-yaml-kit](https://github.com/kaygaaf/ha-yaml-kit) checks Home Assistant automations for mistakes in the YAML.
- [dotenv-guard](https://github.com/kaygaaf/dotenv-guard) checks staged files for secrets before you commit.
- [busy-port](https://github.com/kaygaaf/busy-port) tells you what's listening on port 8080.

[kayorama.nl](https://kayorama.nl) · [Buy me a coffee](https://ko-fi.com/kayorama)
