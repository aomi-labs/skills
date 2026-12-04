---
name: package-builder
description: Build, check and publish an Aomi package or agent with the npm aomi build commands. Use for SDK 8 projects, protocol or API integrations, ABI or IDL imports, tools, onchain checks, fixture tests and release management.
license: MIT
version: "0.2.0"
risk_tier: L1
permissions:
  files:
    read: [./, ../aomi-sdk/]
    write: [./]
    deny_write: [SOUL.md, MEMORY.md, AGENTS.md, build.rs]
  network:
    allow: [aomi.chat, aomi.build]
    deny: "*"
  shell: [aomi, cargo]
  tools: []
metadata:
  author: aomi-labs
  version: "0.2.0"
---

# Package builder

A **project** has a root `aomi.toml` listing its `[[packages]]` and `[[agents]]`.
The **publisher** owns the namespace for both, for example `example/lend`.
A **package** contains instructions for the model, optional onchain facts, and
optional Rust tools. A **text-only package** has no `src/`. A Rust package
compiles to a `wasm32-wasip2` component. An **agent** is the chat persona that
uses those packages. A package and an agent each have their own numbered releases.

## Start a project

Use version 2 of the npm CLI (`@aomi-labs/cli`) for SDK 8. Check
`aomi build --help` on the installed executable. Once the SDK 8 CLI is
available on npm, install with `npm install -g @aomi-labs/cli@2`.
For Rust tools, install the component target with `rustup target add wasm32-wasip2`.

```sh
aomi build init lending-project --publisher example --name lend
cd lending-project
aomi build new package notes
aomi build new agent guide
```

Use your publisher slug in place of `example`. The root also contains `aomi.schema.json`, which the package manifest references
for editor validation. From the project root, `--package lend` selects the package by its manifest name. For commands
that take `--root`, pass the directory containing the root manifest.
Inside a package, `onchain add`, `tool add` and `gen` can infer its name.

## Describe the package and add tools

In `packages/lend/aomi.toml`, set `[package] version` (bump it for every
publish) and `engine = "^1.1"` (the display syntax below needs 1.1;
`world = 1` is the old spelling and no longer packs). Use lowercase
letters, digits and hyphens for package names. Start the description with
a verb and name the chains. Set `chains` or supply chain words in onchain
addresses, and choose `tags` from the generated schema. In the listed
`skills/*.md` file, explain when to use the package, its steps and rules.
Refer to contracts by label and to the person's address as `wallet`.

For a registry lookup, sign in with `aomi login`. Choose the command for
your chain. The third form reads an ABI from disk.

```sh
aomi build onchain add pool 0xA238Dd80C259a72e81d7e4664a9801593F98d1c5 --chain base --package lend
aomi build onchain add staking MarBmsSgKXdrN1egZf5sqe1TMai9K1rChYNDJgjq7aD --package lend
aomi build onchain add pool --file pool.json --address base=0xA238Dd80C259a72e81d7e4664a9801593F98d1c5 --package lend
```

EVM lookups take a chain word or decimal ID. For Solana, pass the program ID
alone. The command stores the trimmed ABI or IDL and writes an
`[onchain.<label>]` entry. It proposes writes and checks in comments. Enable
only the methods the package stages and verify the checks against protocol
documentation. For example, the EVM lend package binds `withdraw.to` to
`"$wallet"`. Checks cover targets, recipients, spenders and native value.
A router that needs a built-in evaluator names it with
`verify = "builtin/evm/<id>"`. If a valid
check rejects a call, fix the call.

A text-only package can use the agent's core tools. Add a Rust tool for an
off-chain API, data shaping or calldata that needs typed construction.

```sh
aomi build tool add position --package lend
aomi build gen --package lend
aomi build doctor
```

aomi-sdk 8 is not on crates.io yet. Replace the `aomi-sdk = "8"` lines
`tool add` writes in `Cargo.toml` with the reviewed git revision (`"svm"`
in place of `"evm"` for Solana; neither for a package without onchain
calls):

```toml
[dependencies]
aomi-sdk = { git = "https://github.com/aomi-labs/aomi-sdk", rev = "d17cdef371a0bebc3ff3a80cf840d71560fbfdcb", features = ["evm"] }

[dev-dependencies]
aomi-sdk = { git = "https://github.com/aomi-labs/aomi-sdk", rev = "d17cdef371a0bebc3ff3a80cf840d71560fbfdcb", features = ["evm", "testing"] }
```

Implement the generated `Tool` and keep it in `aomi_sdk::package!(...)`.
With onchain entries, compile `aomi_sdk::onchain!()` in `src/lib.rs` to
use the generated descriptor. Run `gen` before compiling a fresh checkout.
Declare the transaction or signature capabilities a tool returns. The Solana
example declares `[capabilities] transactions = ["svm"]` for its
`Outcome::stage(...).tx(...)`. Use `.then(...)` for a follow-up.
Doctor checks manifests and reports stale generated files without building.

## Titles, names and tokens

Every call the agent makes is a row in the trace (icon, title, chips). A
row's title is Aomi's own template for built-in tools, else your package's
title, else a fallback. Aomi skips a package title that names a token the
call does not touch, and an unverified package's tool title never heads a
write. Fallbacks: `Read <name>` for a read of a named contract, the model's
topic for another finished read, `Call <name>` for a declared write,
`Call contract` or `Call program` when the arguments do not decode, and a
tool's own name (`stage_stake` shows `Stage stake`). A staged transaction's
review card describes the action it signs: that write's title, or the same
`Call ...` fallback. A read has no card, and a tool title never heads one.
Rules: the docs page `build/packages/display` and `CONTRACT.md` §17 in
aomi-sdk.

A current manifest, from the solana-stake example (`aomi.toml` of
`examples/solana-stake/packages/solana-stake`):

```toml
[package]
name = "solana-stake"
display_name = "Stake SOL"
description = "Liquid staking on Solana with Marinade: SOL to mSOL and back."
version = "1.0.0"
engine = "^1.1"
chains = ["solana"]
tags = ["staking"]
skills = [{ id = "solana-stake", path = "skills/solana-stake.md", description = "Stake SOL for mSOL with Marinade, or unstake at once." }]

[capabilities]
transactions = ["svm"]

[onchain.staking]
name = "Marinade"
address = { solana = "MarBmsSgKXdrN1egZf5sqe1TMai9K1rChYNDJgjq7aD" }
write = ["deposit", "liquid_unstake"]

[onchain.staking.check]
deposit = { transfer_from = "$wallet", mint_to = { token_owner = "$wallet" } }
liquid_unstake = { get_msol_from = { token_owner = "$wallet" }, get_msol_from_authority = "$wallet", transfer_sol_to = "$wallet" }

[onchain.staking.title]
deposit = "Stake {lamports} SOL"
liquid_unstake = "Unstake {msol_amount} {msol_mint}"

[onchain.staking.amounts]
lamports = "native"
msol_amount = "msol_mint"

[onchain.state]
name = "Marinade state"
address = { solana = "8szGkuLTAux9XMgZ2vtY39jVSowEcpBfFfD8hXSEqdGC" }
account = true

[onchain.msol]
address = { solana = "mSoLzYCxHdYgdzU16g5QSh3i5K3z3KZK7ytfqcJm7So" }
token = "aomi/tokens"

[tools.stage_stake]
title = "Check Marinade staking transaction"
```

Checklist for each manifest:

1. `version` (bump it for every publish) and `engine = "^1.1"`; `chains`
   or chain words in `[onchain]` addresses. Long contract or token lists go
   in `[package] onchain = "onchain.toml"` (same schema; a label in both
   files is refused).
2. Name every contract: `name = "Aave V3 Pool"` (at most 32 characters).
   One label per address per chain. Solana markets or states the agent
   reads without an IDL: `account = true` with `name`.
3. Title every write, every read a skill names (EVM view functions,
   Solana IDL account types) and every model tool:
   `[onchain.<label>.title] supply = "Supply {amount} {asset}"`,
   `getReserveData = "Check {asset} reserve"`, `Reserve = "Check lending reserve"`,
   `[tools.<name>] title = "Quote {from_token} for {to_token}"`.
   An overloaded EVM function is keyed by its quoted full signature, as in
   `write` and `check`: `"supply(address,uint256,address,uint16)" = "Supply {amount} {asset}"`.
   One line, starts with a letter or digit, at most 48 wide with each
   placeholder counted as 6 (`Swap {amountIn} {tokenIn} for {tokenOut}` is 29).
4. Placeholders name **inputs** (arguments by name, `{0}` by position,
   `{params.loanToken}` members, Solana accounts) or **outputs**
   (`{result.<out>}`: reads, account types and data tools only; never
   writes or tools with `writes = true`). `{x.name}` is a vouched token's
   full name; `{chain}` the call's chain. A title renders only when every
   value resolves (missing or blank means fallback), so name only values
   the call always has. Ordinary untyped strings, bools, bytes and unbound
   integers cannot be placeholders; a tool's string field typed
   `#[aomi(token)]` or `#[aomi(wallet)]` can (step 9).
5. Addresses resolve: the person's wallet, else a token Aomi vouches for,
   else a contract a package names, else a short address. The called
   contract is never a chip; other named contracts become counterparty chips.
6. Bind unsigned integers to tokens in `[onchain.<label>.amounts]`:
   `amount = "asset"`, `"result.balance" = "asset"`, `amount = "native"`,
   arrays `"amounts[]" = "coins[]"`, `"swaps[].fromAmount" = "swaps[].sendingAssetId"`,
   a pool's `tokens = ["dai", "usdc", "usdt"]` with `"amounts[]" = "tokens[]"`
   or `dx = "tokens[i]"`. A signed integer is never an amount; the index
   `i` may be signed and must not sit inside an array. Fixed-length arrays
   (and the `tokens` list) pair only when equally long. `tokens[]` means
   the list only when no top-level input, account or output is named
   `tokens`. An operator checks the list's order against the pool at
   approval; the automated checks cover token deployments and decimals. A
   binding that applies nowhere is refused.
7. Do not bind amounts of tokens whose decimals do not give the quantity
   (Solana Scaled UI Amount or interest-bearing Token-2022 mints, share
   tokens with a multiplier such as tokenized stocks, or any tool or
   instruction taking arbitrary mints): title the token only,
   `Swap {tokenIn} for {tokenOut}`.
8. Tokens: shared ones (USDC, WETH, WSOL, mSOL, ...) are
   `token = "aomi/tokens"`. The address must be in the live verified
   `aomi/tokens` release; ask Aomi to add a missing one, never copy it as
   your own. Native SOL is no mint: bind SOL amounts as `amount = "native"`.
   Always reference a registry token. The validator also accepts an owned
   row at a registry address when its symbol, name and decimals equal the
   registry's exactly, but that gains nothing. Tokens your protocol issues
   (aTokens, shares, receipts, governance) are
   `token = { symbol, name, decimals, icon, underlying }`: ASCII symbol
   of 1 to 16 `[A-Za-z0-9._+$-]`, name at most 40, decimals 0 to 36 (one
   number or one per chain), `icon` and `underlying` optional; never
   reading like a registry ticker, name or native coin. An entry with only
   `name` is a named contract, not a ticker.
9. Tools: type the fields a title names with `#[aomi(chain)]`,
   `#[aomi(token)]` (or `token = "<chain field>"`),
   `#[aomi(amount = "<token field>")]` (whole tokens),
   `#[aomi(amount_raw = "<token field>")]` (base units) or `#[aomi(wallet)]`
   under `#[aomi_sdk::fields]`, top-level fields only. Amounts are strings
   or integers, never floats. `{result.<field>}` needs `Tool::result_schema`.
   Two chain fields: each token names its chain; no `{chain}`, wallet or
   native amount. `group = "<arg>"` folds reads only: three or more
   successful calls in one burst that differ only in that arg. Trace rows
   show the package icon even when a tool declares `icon`.
10. Icons (package, contract, token, tool): square monochrome SVG,
    static shapes only (no animation, filter, text or script; `mask` and
    `clip-path` only `url(#id)`), a faithful mark not an invented glyph,
    token icons at most 8 KB, others 32 KB. Unsure: leave `icon` out.
11. Verification covers the contract and token entries, names, the
    `tokens` order and the bytes of icons a contract or owned-token entry
    references; changing one of those icon files needs approval again.

Token entries are checked against the live verified `aomi/tokens` release.
`aomi build check`, `pack`, `test` and `publish` fetch it from Build
(`GET /api/build/tokens`) once per run with the builder key
(`AOMI_BUILDER_KEY` or `--key-file <path>`). Offline, pass
`--tokens <aomi/tokens bundle or folder>`. A package without token entries
fetches nothing. With no live release, Build answers `no_token_registry`.

Done when both hold:

- `aomi build doctor` shows no `no title:` warning. It does not build, so
  it cannot see Rust tools.
- `aomi build pack --package <name> --out dist` prints `Titles  all titled`.
  It checks the compiled component, so every model tool counts. Otherwise
  it prints `Titles  no title: ...` with each gap; as JSON,
  `aomi build check dist/<name>.tar --json` lists them in `untitled`.

`check`, `pack` and `publish` print the `Titles` line; `test` does not.
`aomi build check <folder>` suits a text-only package. A Rust folder needs
`--wasm <component>`, or it is refused (`component_missing`).

## Run the same fixtures twice

Put one case per `fixtures/<case>.json` in the package. Each names a tool,
its args, recorded host replies as needed and the expected result. For
example, the EVM lend tool's missing-wallet case is:

```json
{"tool":"position","args":{},"expect":{"error":"no_wallet"}}
```

Enable the SDK's `testing` feature under `[dev-dependencies]` and add this
test in the package's `src/lib.rs`. Run `cargo test` from the crate directory
to exercise tool logic against the native mock host.

```rust
#[cfg(test)]
#[test]
fn fixtures() {
    aomi_sdk::testing::run_fixtures!("fixtures");
}
```

Then run the compiled component in the local sandbox. From an SDK checkout, run either example.

```sh
aomi build test --root examples/evm-lend
aomi build test --root examples/solana-stake --case stake-ready
```

The solana-stake package has an `aomi/tokens` entry (mSOL), so its test
fetches the registry: set `AOMI_BUILDER_KEY` or pass `--key-file <path>`,
or run offline with `--tokens <aomi/tokens bundle or folder>`.

The CLI builds, packs and checks the package, then runs the selected cases in the sandbox.
An unexpected host request or unused recorded reply fails the case. Read the
per-transaction checks and any legs marked `host`, which need checks at
publish or staging time. Run `aomi build test` from your own project root for
the full suite. Use `aomi build pack --out dist` to keep checked bundles locally.

- [evm-lend](https://github.com/aomi-labs/aomi-sdk/tree/d17cdef371a0bebc3ff3a80cf840d71560fbfdcb/examples/evm-lend) reads an Aave position on Base using a recorded RPC reply and checks supply and withdrawal recipients.
- [solana-stake](https://github.com/aomi-labs/aomi-sdk/tree/d17cdef371a0bebc3ff3a80cf840d71560fbfdcb/examples/solana-stake) checks the fee payer and programs in an unsigned staking transaction, then stages Marinade instructions.

## Extend the main agent

`aomi build new agent guide` creates a voice file and a root `[[agents]]`
entry listing the project's packages. Edit that entry to choose what the agent
inherits. This entry adds the lending package to Aomi’s main agent.

```toml
[[agents]]
name = "guide"
display_name = "Lending guide"
voice = "agents/guide.md"
chains = ["base"]
extends = "aomi/main"
packages = ["example/lend"]
model_cost = "builder"
audience = "public"
```

`aomi/main` is Aomi's main agent. Publishing resolves its live release
and records the parent release number. To select a specific parent, use
`aomi/main@<number>`. The child inherits the parent's packages and defaults.
Use `packages` for packages that stay on, `defaults` for packages a person
can turn off, and `exclude` to remove matches. See the [complete agent project](https://github.com/aomi-labs/aomi-sdk/tree/d17cdef371a0bebc3ff3a80cf840d71560fbfdcb/examples/agent-project).

## Publish, promote and manage secrets

Use a builder key from Build for the target publisher. Supply it through
`AOMI_BUILDER_KEY` or pass `--key-file <path>` to each Build identity, release
or secret command. Check the publisher and key capabilities with
`aomi build whoami`. Keep keys outside the project. Rust dependency build
scripts can read the build environment, so review and pin dependencies and
scope CI keys to the required publisher operations.

For a requested release, select what to upload. With no selectors, publish
processes every package and agent in the project. A release is immutable.
Promotion makes an explicit release live. Promote the package before
publishing an agent that needs it. Replace each placeholder below with the release number you want from the list.

```text
aomi build publish --package lend
aomi build releases package lend
aomi build promote package lend <number>
aomi build publish --agent guide
aomi build releases agent guide
aomi build promote agent guide <number>
```

Use `--promote` on publish when the new release should go live immediately.
To roll back, promote an earlier release number. For a private package,
`aomi build codes create lend` issues an activation code.

Declare secret slots in the package manifest under `[[secrets]]`. For a
builder-owned slot named `API_TOKEN`, inspect status, set the value from a
hidden prompt or stdin, and clear it when requested.

```sh
aomi build secret list lend
aomi build secret set lend API_TOKEN
aomi build secret clear lend API_TOKEN
```

Setting and clearing require `package:secrets`. Each person supplies their own
person-owned secret. Keep slot values out of command arguments and fixtures.
