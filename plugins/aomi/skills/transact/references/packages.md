# Discover packages for an agent

Use the npm CLI that exposes `aomi library --help` for SDK 8 package
discovery. The Library lists packages by `publisher/name`. An agent such
as `aomi/main` has its own set of enabled packages. A package can supply
instructions, tools, or both.

```sh
aomi library list --search lending --chain base
aomi library list --agent aomi/main
aomi library show aomi/aave --instructions
```

Choose an ID from the current results. The package details show its
capabilities, checks and secret slots. To inspect the tools and instructions
in the context of a particular agent, use
`aomi library show <publisher/name> --agent <publisher/agent> --instructions`.
To ask that agent a question, use `aomi chat --agent <publisher/agent> "Which lending packages can I use?"`.

For a new integration, use the [package-builder coding-assistant skill](https://github.com/aomi-labs/skills/tree/main/package-builder).
