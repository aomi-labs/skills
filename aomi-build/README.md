# aomi-build (retired)

The Aomi builder skill is now **`package-builder`**, maintained in
[aomi-labs/aomi-sdk](https://github.com/aomi-labs/aomi-sdk/tree/main/.agents/skills/package-builder)
next to the SDK it documents. This folder keeps the `aomi-build` name so that
existing installs and the `aomi` plugin bundle still resolve; its `SKILL.md`
points at package-builder and gives the short loop.

Aomi runs **packages** (an aomi-sdk 8 `wasm32-wasip2` component, or text-only
skills with `[onchain]` contract facts) and **agents** that bundle them. You
build, test and publish them with the `aomi build` CLI.

## Install

```bash
npx skills add aomi-labs/aomi-sdk --skill package-builder
npm install -g @aomi-labs/cli@2.0.1     # or @next; npm `latest` is still 0.2.0
rustup target add wasm32-wasip2         # Rust packages only
```

## License

MIT. See [LICENSE](LICENSE).

Companion skill: [aomi-transact](../aomi-transact) — drive the Aomi CLI from natural language.
