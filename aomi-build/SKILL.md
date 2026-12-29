---
name: aomi-build
description: Build, brand, check, publish and try an Aomi package or agent with the `aomi build` commands. Use when someone wants a protocol, an API or a company workflow to work in Aomi chats.
license: MIT
version: "0.3.0"
risk_tier: L1
permissions:
  files:
    read: [./]
    write: [./]
    deny_write: [SOUL.md, MEMORY.md, AGENTS.md, build.rs]
  network:
    allow: [aomi.chat, aomi.build]
    deny: "*"
  shell: [aomi, cargo]
  tools: []
metadata:
  author: aomi-labs
  version: "0.3.0"
---

# Build an Aomi package

The guide ships with the Aomi CLI, so it always matches the commands you have.

```sh
npm install -g @aomi-labs/cli
aomi build skill
```

Read what the second command prints and follow it from start to finish. If the
command is unknown, the installed CLI is older than 3.2.5: update it first.

Publish, promote, archive or change secrets only for the publisher and the
releases the person asked for. Keep builder keys out of the project folder.
