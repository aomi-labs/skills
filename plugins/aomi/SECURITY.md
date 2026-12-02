# Aomi bundle — security posture

The `aomi` plugin bundle ships two skills with materially different risk profiles. This document maps each against the [OWASP Agentic Skills Top 10 (v1.0, March 2026)](https://owasp.org/www-project-agentic-skills-top-10/), records the controls in place, and points reviewers at the captured scanner reports.

**Last reviewed:** 2026-07-05.

## Bundle-level summary

| Skill | Risk tier | Sandbox | Network surface | Shell surface |
|-------|-----------|---------|-----------------|---------------|
| [`aomi-transact`](skills/transact/SKILL.md) | **L2** (signs/broadcasts) | Forked-chain simulation gate before every signing | `aomi.chat` only (allowlist) | `aomi`, `npx @aomi-labs/cli@0.1.2` |
| [`package-builder`](skills/package-builder/SKILL.md) | **L1** | Native fixture tests and compiled components in the local sandbox | Registry lookup and authenticated Build operations | `aomi`, `cargo` |

See [transaction security](skills/transact/SECURITY.md) for signing controls and [builder security](skills/package-builder/SECURITY.md) for dependency builds, keys and releases.

## Captured scanner reports

| Scanner | `aomi-transact` | Legacy `aomi-build` scan |
|---------|----------------|--------------|
| [Cisco AI Defense skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | **PASS** (0 findings) | **PASS** (0 findings, SAFE) |
| [pors/skill-audit](https://github.com/pors/skill-audit) | **PASS** (0 errors / 4 doc-pattern WARNs) | **PASS** (0 errors / 2 doc-pattern WARNs) |
| [NMitchem/SkillScan](https://github.com/NMitchem/SkillScan) | **PASS** (Risk 2.0/10, 1 upstream-regex-bug HIGH) | **PASS** (Risk 0.0/10, 0 findings) |
| [Snyk agent-scan](https://github.com/snyk/agent-scan) | **PASS (advisory)** — 4 HIGH classifications of intentional risk surface (W007, W009, W011, W012); per-finding mitigations in `aomi-transact/SECURITY.md` | Pending |

Reports live at [`.scanner-reports/`](https://github.com/aomi-labs/skills/tree/main/.scanner-reports) in the repo root.

The CI workflow at [`.github/workflows/skill-audit.yml`](https://github.com/aomi-labs/skills/blob/main/.github/workflows/skill-audit.yml) runs Cisco + pors against **both** skills on every PR and uploads SARIF to the GitHub Security tab.

## Bundle-level hard rules

These apply across every skill in the bundle:

- **No unsolicited credential setup.** The skills never run `aomi wallet set`, `aomi secret add`, `--api-key`, `--private-key`, or any other credential-persisting command on their own initiative — only when the user has explicitly asked for that specific setup *in the current turn* and supplied the value themselves.
- **No echoing credential values.** Confirmation is by handle name or derived address only, never by repeating the value.
- **No system-prompt manipulation.** The bundle does not attempt to override agent behavior or inject instructions into the agent's identity files (`SOUL.md`, `MEMORY.md`, `AGENTS.md` are in every skill's `permissions.files.deny_write`).
- **No drain-vector bypass.** When the agent rejects calldata where `recipient`/`onBehalfOf`/`mintRecipient` ≠ `msg.sender`, `aomi-transact` surfaces the block to the user rather than reformulating the prompt. See [`skills/transact/references/drain-vectors.md`](skills/transact/references/drain-vectors.md).

## Reporting issues

Security issues should be reported privately. See the top-level `SECURITY.md` in `aomi-labs/skills` for the disclosure process, or open a private security advisory on the GitHub repo.
