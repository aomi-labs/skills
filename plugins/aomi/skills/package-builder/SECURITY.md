# Package builder security

Local scaffolding writes the project manifest, package sources and generated
files. Rust builds run dependency build scripts. Fixtures run with recorded
host replies in the native mock host and the component sandbox.

Registry lookup uses the signed-in account. Publishing, promotion, activation
codes and builder secret changes use a publisher-scoped builder key.
Use these operations only for the publisher and releases the user requested.
Keep builder keys in CI secrets or a protected key file outside the source
tree. Pass package secret values through stdin or the hidden prompt.

Report a security issue through a [private advisory](https://github.com/aomi-labs/skills/security/advisories/new).
