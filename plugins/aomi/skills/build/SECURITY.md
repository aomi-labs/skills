# aomi-build: security posture

`aomi-build` is retired. Its `SKILL.md` is a pointer to the `package-builder`
skill in [aomi-labs/aomi-sdk](https://github.com/aomi-labs/aomi-sdk/tree/main/.agents/skills/package-builder),
plus the six-command `aomi build` loop. It ships no scripts and no references.

| | |
|---|---|
| Risk tier | **L1**: the loop writes files in the user's project and runs `aomi`, `cargo` and `rustup` |
| Network | none of its own; `aomi build publish` talks to `aomi.build` (or `AOMI_BUILD_URL`) with the user's builder key |
| Secrets | `AOMI_BUILDER_KEY` is the user's. `aomi build publish` compiles locally, so dependency build scripts can read it: use a key scoped to publish and promote, and pin dependencies |
| Funds | none: building and publishing a package never signs or moves funds |

The full builder guidance and its rules live in `package-builder`. The
AST01-AST10 walkthrough that used to be here described the aomi-sdk 3
scaffolder (cargo `aomi-build`, native plugins), which no longer exists.
