# Aomi — Agent Skills bundle

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Works with Claude Code · Cursor · Gemini · Codex · Copilot](https://img.shields.io/badge/Works%20with-Claude%20Code%20%C2%B7%20Cursor%20%C2%B7%20Gemini%20%C2%B7%20Codex%20%C2%B7%20Copilot-6E56CF)

> Aomi for AI agents — drive on-chain action and build Aomi packages and agents through natural-language prompts. Works with Claude Code, Cursor, Gemini CLI, OpenAI Codex, VS Code Copilot, and any [Agent Skills](https://agentskills.io)–compatible AI tool.

## What's in this bundle

| Skill | Purpose | Risk tier | Audience |
|-------|---------|-----------|----------|
| [`aomi-transact`](skills/transact/SKILL.md) | Drive the Aomi CLI to chat, simulate, and sign on-chain transactions with account-abstraction-first execution. Wraps swaps, lending, bridges, staking, perps, and CEX read across integrated EVM apps, with Solana sign-only support where unsigned transactions are returned. | **L2** (signs/broadcasts) | End-user / power-user |
| [`aomi-build`](skills/build/SKILL.md) | Pointer to [`package-builder`](https://github.com/aomi-labs/aomi-sdk/tree/main/.agents/skills/package-builder) in aomi-labs/aomi-sdk, which builds, tests and publishes Aomi packages (aomi-sdk 8 WebAssembly components or text-only) and agents with the `aomi build` CLI. Gives the six-command loop. | **L1** (writes project files, runs `aomi`/`cargo`) | Developer |

The two skills are different audiences and different risk profiles. Bundling means the agent loads only the skill whose description triggers match — there is no token bloat for installing both.

## Install

### Via Claude Code (after Anthropic listing lands)

```bash
/plugin marketplace add anthropics/claude-code
/plugin install aomi
```

### Via Self-hosted marketplace (canonical alternative)

```bash
/plugin marketplace add aomi-labs/skills
/plugin install aomi
```

### Via `gh` extension

```bash
gh extension install ai-ecoverse/gh-upskill
gh upskill aomi-labs/skills --skill aomi
```

### Via direct clone

```bash
git clone https://github.com/aomi-labs/skills
cp -r skills/plugins/aomi ~/.claude/skills/
```

## Prerequisites

```bash
# Required for aomi-transact (the on-chain CLI driver)
npm install -g @aomi-labs/cli@latest      # CLI 0.2.0 or newer
```

`aomi-build` (and [`package-builder`](https://github.com/aomi-labs/aomi-sdk/tree/main/.agents/skills/package-builder)) needs the builder CLI, which is a different npm tag:

```bash
npm install -g @aomi-labs/cli@2.0.1      # or @next; `latest` is still 0.2.0, which has no `aomi build`
rustup target add wasm32-wasip2           # Rust packages only
```

## Usage

Once installed, ask your agent in natural language. The agent picks the right skill based on the prompt:

**Triggers `aomi-transact`:**
- *"What's the price of ETH?"*
- *"Swap 1 USDC for WETH on Uniswap V3, send to my wallet."*
- *"Stake 0.01 ETH with Lido."*
- *"Bridge 50 USDC from Ethereum to Base via CCTP."*

**Triggers `aomi-build`:**
- *"Build an Aomi package for this protocol."*
- *"Add this contract to my Aomi package and write the [onchain] checks."*
- *"Publish my Aomi package with `aomi build`."*

## Bundle structure

```
aomi/
├── .claude-plugin/
│   └── plugin.json             # bundle manifest
├── README.md                   # this file
├── LICENSE                     # MIT
├── SECURITY.md                 # bundle-level OWASP AST01–AST10 walkthrough
└── skills/
    ├── transact/
    │   ├── SKILL.md            # main skill
    │   ├── agents/openai.yaml  # Codex/OpenAI host metadata
    │   ├── references/
    │   │   ├── account-abstraction.md
    │   │   ├── apps.md
    │   │   ├── drain-vectors.md
    │   │   ├── examples.md
    │   │   ├── session.md
    │   │   └── troubleshooting.md
    │   └── templates/
    │       └── aomi-workflow.sh
    └── build/
        ├── SKILL.md            # pointer to package-builder (aomi-labs/aomi-sdk)
        ├── SECURITY.md
        └── agents/openai.yaml
```

## Security posture

`aomi-transact` ships with a complete [OWASP AST03 (Over-Privileged Skills)](https://owasp.org/www-project-agentic-skills-top-10/ast03) permission manifest in its frontmatter — `risk_tier: L2`, `permissions.{files,network,shell,tools}` declarations. `aomi-build` is `risk_tier: L1` (writes project files and runs the `aomi build` CLI; no transaction side effects).

The bundle has been scanned by four independent tools: Cisco AI Defense skill-scanner, pors/skill-audit, NMitchem/SkillScan, and Snyk agent-scan. Captured reports live at [`.scanner-reports/`](https://github.com/aomi-labs/skills/tree/main/.scanner-reports) in the repo root. Per-skill OWASP AST01–AST10 walkthroughs are in [`SECURITY.md`](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).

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

The bundle includes Agent and Pipeline MCP servers. Complete OAuth separately for each exact resource; see [connection guidance](skills/transact/SKILL.md#hosted-mcp).
