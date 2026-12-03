# Aomi Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE) ![Works with Claude Code · Cursor · Gemini · Copilot](https://img.shields.io/badge/Works%20with-Claude%20Code%20%C2%B7%20Cursor%20%C2%B7%20Gemini%20%C2%B7%20Copilot-6E56CF)

> Agent Skills for Aomi — open-source AI infrastructure for automating crypto. Works with Claude Code, Cursor, Gemini CLI, VS Code Copilot, and other Agent Skills–compatible tools.

## What are Aomi Skills?

Aomi Skills are drop-in Agent Skills that let any Agent Skills–compatible AI tool — Claude Code, Cursor, Gemini CLI, VS Code Copilot, and others — interact with Aomi, open-source AI infrastructure for automating crypto. The `aomi-build` skill points builders at [`package-builder`](https://github.com/aomi-labs/aomi-sdk/tree/main/.agents/skills/package-builder), the skill in aomi-labs/aomi-sdk that builds, tests and publishes Aomi packages and agents with the `aomi build` CLI. The `aomi-transact` skill drives the Aomi CLI through natural language — querying prices and balances, simulating transactions, and signing and broadcasting on-chain swaps and transfers.

## Skills

| Skill | Description |
|-------|-------------|
| [aomi-build](aomi-build/SKILL.md) | Pointer to [`package-builder`](https://github.com/aomi-labs/aomi-sdk/tree/main/.agents/skills/package-builder) (aomi-labs/aomi-sdk): build, test and publish Aomi packages and agents with the `aomi build` CLI |
| [aomi-transact](aomi-transact/SKILL.md) | Build and execute EVM transactions through a conversational AI agent via the `aomi` CLI |

## Use Cases

- **Automate transactions from your AI coding assistant** — ask Claude Code, Cursor, or Gemini CLI to swap, send, stake, or sign EIP-712 payloads via the `aomi` CLI.
- **Build an Aomi package from a protocol or API** — [`package-builder`](https://github.com/aomi-labs/aomi-sdk/tree/main/.agents/skills/package-builder) walks your agent through `aomi build init`, `onchain add`, `tool add`, `doctor`, `test` and `publish`. A package is an aomi-sdk 8 WebAssembly component or text-only; install it with `npx skills add aomi-labs/aomi-sdk --skill package-builder`.
- **Explore on-chain state without a dashboard** — query balances, prices, routes, and quotes right from your AI assistant.
- **Orchestrate multi-step DeFi flows with batch simulation** — simulate approve → swap or bridge → settle sequences before signing, catching reverts before they cost gas.

## Installation

```bash
npx skills add aomi-labs/skills
```

Works with Claude Code, Cursor, Gemini CLI, VS Code Copilot, and any [Agent Skills](https://agentskills.io)-compatible tool.

### OpenAI Codex

Add this repo as a Codex plugin marketplace, then install the `aomi` bundle:

```bash
codex plugin marketplace add aomi-labs/skills
```

The `aomi` plugin (skills: `aomi-transact`, `aomi-build`) is defined by [`.codex-plugin/plugin.json`](plugins/aomi/.codex-plugin/plugin.json) and exposed through [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json).

## Prerequisites

The transaction skill targets the standalone `@aomi-labs/cli` Commit interface.
Before installing or upgrading, follow its [availability and capability gate](aomi-transact/references/commands.md#availability).
Install `npm install -g @aomi-labs/cli@latest` and verify `aomi --version` reports
standalone CLI `0.2.0` or newer. `@aomi-labs/client` is the TypeScript SDK.
Skill installation and CLI installation are separate operations.

Published CLI `0.2.0` still defaults to the retired host. Set production explicitly
after installing (and update any `AOMI_BACKEND_URL` or `--backend-url` override):

```bash
aomi config set-backend https://aomi.chat
```

## Hosted MCP

The plugin bundle includes two OAuth servers: Agent at
`https://mcp.aomi.dev/` and Pipeline at
`https://mcp.aomi.dev/pipeline`. Authorize each exact resource separately.
For manual setup and the temporary Codex DCR workaround, see
[aomi-transact](aomi-transact/SKILL.md#hosted-mcp).

## Usage

Once installed, ask your agent:

- "Use aomi: What's the price of ETH?"
- "Swap 1 ETH for USDC on Uniswap"
- "Send 0.1 ETH to vitalik.eth"

The agent handles the full flow: chat with the backend, review pending transactions, sign and broadcast on-chain.

## Security

`aomi-transact` declares its intended file, network and shell scope in a `permissions:` manifest; enforcement depends on the host. Transaction authorization, credential handling, recovery and evidence boundaries are documented in [`aomi-transact/SECURITY.md`](aomi-transact/SECURITY.md).

The skill is scanned by four independent tools — [Cisco AI Defense skill-scanner](https://github.com/cisco-ai-defense/skill-scanner), [pors/skill-audit](https://github.com/pors/skill-audit), [NMitchem/SkillScan](https://github.com/NMitchem/SkillScan), and (when token is available) [Snyk agent-scan](https://github.com/snyk/agent-scan). Captured reports and reproducer commands live in [`.scanner-reports/`](.scanner-reports/). The CI workflow at [`.github/workflows/skill-audit.yml`](.github/workflows/skill-audit.yml) runs the offline scanners on every PR and uploads SARIF to the GitHub Security tab.

## FAQ

**Which AI coding tools support Aomi Skills?**
Any Agent Skills–compatible tool: Claude Code, Cursor, Gemini CLI, VS Code Copilot, and others. Install once with `npx skills add aomi-labs/skills` and the skills become available in whichever tool you're using.

**Do I need an Aomi account or API key?**
For the default app and most public data queries, no. For non-default apps and private flows, you'll need an `AOMI_API_KEY` — pass it with `--api-key` or set it as an environment variable. Provider-specific credentials (e.g., exchange keys, bundler keys) can be injected per-session via `aomi secret add`.

**How is this different from an MCP server?**
Agent Skills are lightweight instructions and tool references that live inside your AI tool's context. MCP servers are long-running external processes exposing a protocol. The `aomi-transact` skill drives the `aomi` CLI — each command starts, runs, and exits — so there's no server to manage. You can use Aomi Skills alongside MCP servers; they don't conflict.

**Can I use these skills without signing transactions?**
Yes. `aomi-transact` has a read-only mode — `aomi chat "what's the price of ETH?"`, `aomi tx list`, `aomi tx simulate`, balance and portfolio queries all work without any signing key. A signing key is only needed when you want to broadcast a transaction on-chain.

**Which chains does `aomi-transact` support?**
Inspect `aomi chain list` and the current runtime's prepared operation for chain
and execution support. Set an explicit chain ID for a payment and match its RPC;
a cached metadata list does not establish a deployed chain capability.

**How do I update to the latest version of the skills?**
Re-run `npx skills add aomi-labs/skills`. Re-running pulls the latest skill definitions from `main` and overwrites the local copies.

**Does that also update the `aomi` CLI?**
No — skill installation only updates instructions. Preserve a working CLI until
the exact standalone replacement is publicly available, then verify the commands
on the installed executable. See the [capability gate](aomi-transact/references/commands.md#availability).

## Resources

- [@aomi-labs/client on npm](https://www.npmjs.com/package/@aomi-labs/client)
- [Aomi](https://github.com/aomi-labs/aomi)
- [Agent Skills Spec](https://agentskills.io)

## About Aomi

Aomi Labs builds native harness around blockchains functioning like Claude Code on-chain. We specialize in executions against arbitrary protocol with non-custodial workflow, account abstraction, and full security with simulations. Aomi also host agentic applications deployed and owned by developers, companies, and agents. Aomi provides E2E integration with UI, Skills and SDKs.

**Links:**
- 🌐 Website: [aomi.dev](https://aomi.dev)
- 🤖 Agents: [aomi.dev/agents](https://aomi.dev/agents)
- 𝕏 Twitter: [x.com/aomi_labs](https://x.com/aomi_labs)
- 💻 GitHub: [github.com/aomi-labs](https://github.com/aomi-labs)
- 📦 Packages:
  - [@aomi-labs/react](https://www.npmjs.com/package/@aomi-labs/react)
  - [aomi-sdk](https://crates.io/crates/aomi-sdk)
