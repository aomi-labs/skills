# Third-party Codex marketplace — update existing Aomi Transact listing

Edit the existing listing through the owning publisher account.

- Source: https://github.com/aomi-labs/skills/tree/main/aomi-transact
- Version: 0.15.0
- Author: Aomi Labs
- Homepage: https://aomi.dev
- License: MIT

## Description

Use Aomi through the CLI or the hosted Aomi MCP server to prepare
EVM transactions, review Commit artifacts and simulations, and execute with
explicit user authorization. The Aomi bundle also includes aomi-build for
scaffolding Rust integrations from API specifications.

## Connection details

Website: https://aomi.dev
Chat and sign-in: https://aomi.chat
Aomi MCP: https://mcp.aomi.dev/
CLI: npm install -g @aomi-labs/cli@latest
CLI production configuration: aomi config set-backend https://aomi.chat

Use the root MCP URL for discovery and sign in for account tools. Review the returned
Commit and simulation results before an explicitly authorized signing/submission
step. The TypeScript SDK is @aomi-labs/client; it is not the CLI package.

The bundle includes `.mcp.json`; preserve it when packaging or importing.
