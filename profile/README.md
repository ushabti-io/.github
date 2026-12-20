<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ushabti-header-dark-1280x320.png">
  <img alt="Ushabti: AI tools that do the work, and show their work." src="assets/ushabti-header-light-1280x320.png" width="100%">
</picture>

**AI tools that do the work, and show their work.**

Ushabti is a small engineering studio for AI applications and developer tools. Each project does one job
and is built so a person can check what it did.

## Projects

| Project | What it does | Status |
|---|---|---|
| [ushabti](https://github.com/ushabti-io/ushabti) | DevOps agents that watch infrastructure and act only through a safety gate. | Pre-release, `0.1.0.dev4` on [PyPI](https://pypi.org/project/ushabti/) |
| [locus](https://github.com/ushabti-io/locus) | Hierarchical Markdown memory for AI agents, served over MCP. | `0.10.0` on [PyPI](https://pypi.org/project/locus-mcp/) as `locus-mcp` |
| [systemone-gateway](https://github.com/ushabti-io/systemone-gateway) | One local endpoint for decision models. | `0.1.0` |
| [writ](https://github.com/ushabti-io/writ) | Writes the docs a coding agent works from, then reviews its work against them. | Pre-release; Stage 0 in progress |
| [ammit](https://github.com/ushabti-io/ammit) | Pull request review with a model that runs on your own machine. | `0.1.0` |
| [deben](https://github.com/ushabti-io/deben) | Benchmarks local models on your own tasks before they get real work. | Pre-release |
| sigil | Stream Deck plugins for your dev environment, cloud and AI agents. | Coming soon |

## How we build

- **Safe by default.** Anything that can change a system starts in dry run and passes a check before it acts.
- **A record of every action.** Decisions and actions are written down where a person can read them later.
- **No secrets in files.** Tokens come from the environment, not from config, code or logs.
- **Open source.** Every project here is public, under the MIT or Apache 2.0 license.

## Contact

- Website: [ushabti.io](https://ushabti.io)
- Contract work: [edkarlsson.github.io](https://edkarlsson.github.io/)
