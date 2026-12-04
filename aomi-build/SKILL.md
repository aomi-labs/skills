---
name: aomi-build
description: >
  Retired pointer. The Aomi builder skill is now `package-builder` in
  aomi-labs/aomi-sdk (`.agents/skills/package-builder`). Use when the user
  wants to build, scaffold, test or publish an Aomi package or agent (an
  aomi-sdk 8 WebAssembly component, or text-only) with the `aomi build` CLI:
  read this pointer, install package-builder, and follow it.
license: MIT
version: "0.2.0"
author: 'aomi-labs <hello@aomi.dev>'
allowed-tools: 'Bash(aomi:*), Bash(cargo:*), Bash(rustup:*), Read, Write, Edit, Grep'
metadata:
  author: 'aomi-labs <hello@aomi.dev>'
  version: "0.2.0"
  repository: aomi-labs/skills
  homepage: https://github.com/aomi-labs/skills/tree/main/aomi-build

# OWASP AST03 permission manifest. This file only points at package-builder;
# the loop below writes a project's own files and runs the aomi CLI, cargo
# and rustup.
permissions:
  files:
    read:
      - ./
    write:
      - ./
    deny_write:
      - SOUL.md
      - MEMORY.md
      - AGENTS.md
  network:
    allow: []
    deny: "*"
  shell:
    - aomi
    - cargo
    - rustup
  tools: []

risk_tier: L1

requires:
  binaries: [aomi, cargo]
---

# aomi-build (retired: use package-builder)

This skill used to teach aomi-sdk 3 (`aomi-build` cargo binary, `DynAomiTool`,
`dyn_aomi_app!`, routed returns, native `.so` plugins, `apps/` in an aomi-sdk
checkout). None of that exists in aomi-sdk 8. Aomi now runs **packages** (a
`wasm32-wasip2` component or text-only skills, plus `[onchain]` contract facts)
and **agents** that bundle them, built and published with the `aomi build` CLI.

The current builder skill is **`package-builder`**, maintained next to the SDK:
<https://github.com/aomi-labs/aomi-sdk/tree/main/.agents/skills/package-builder>.
Read it before doing anything else.

## Install package-builder

```bash
npx skills add aomi-labs/aomi-sdk --skill package-builder
npm install -g @aomi-labs/cli@2.0.1     # or @next; npm `latest` is still 0.2.0, which has no `aomi build`
rustup target add wasm32-wasip2         # Rust packages only
```

aomi-sdk 8 is not on crates.io: pin
`aomi-sdk = { git = "https://github.com/aomi-labs/aomi-sdk", rev = "6bbd16f855dca1c257696fed220833951246138d" }`.

## The loop

```bash
aomi build init <dir> --publisher <your GitHub login>              # root aomi.toml + first package
aomi build onchain add <label> <address> --chain <chain> --package <pkg>
aomi build tool add <name> --package <pkg> && aomi build gen --package <pkg>   # only if text is not enough
aomi build doctor
aomi build test                                                    # fixtures/<case>.json in the sandbox
aomi build publish --promote                                       # AOMI_BUILDER_KEY from aomi.build -> Keys
```

A new package is unlisted: share it with `aomi build codes create <pkg>`;
Aomi reviews it before listing. Details, rules and CI are in package-builder.
