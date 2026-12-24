# neomcps Homebrew tap

The official [Homebrew](https://brew.sh) tap for **`neomcps`**, the command line for
[neo](https://neomcps.com). neo makes a business work for AI agents: it scans a site for agent readiness, generates
an MCP server from its API, and serves an agent address. `neomcps` lets you and your coding agents do that from a
terminal.

## Install

```sh
brew install neomcps-devs/tap/neomcps
```

That taps this repository and installs the latest release. It works on macOS and Linux, on Apple silicon, Intel and
arm64.

```sh
neomcps login          # sign in with your browser (or --device for a code)
neomcps auth status    # who you are, the organization and domains you gave access to
neomcps domains list
```

## Upgrade and remove

```sh
brew upgrade neomcps
brew uninstall neomcps
brew untap neomcps-devs/tap
```

## What is here

| Path | What it is |
| --- | --- |
| `Casks/neomcps.rb` | The cask of the latest release: download URLs and SHA-256 checksums of the release archives |

Each release of [Neomcps-Devs/neomcps-tools](https://github.com/Neomcps-Devs/neomcps-tools) writes the cask with
GoReleaser. Please do not edit it by hand; changes belong in the tools repository.

## Other ways to install

- npm: `npm install -g @neomcps/cli`, or run it once with `npx @neomcps/cli`
- Release archives: [GitHub releases](https://github.com/Neomcps-Devs/neomcps-tools/releases), with `checksums.txt`

## Links

- neo: [neomcps.com](https://neomcps.com)
- Using the CLI, the SDK and the API: [Connecting apps and agents](https://neomcps.com/docs/connecting-apps-and-agents/)
- Source, issues and the Node SDK: [Neomcps-Devs/neomcps-tools](https://github.com/Neomcps-Devs/neomcps-tools)

## License

[MIT](LICENSE)
