# AGENTS.md

This repository owns the portable Universal Ferret API. Implementations and
language semantics belong to Ferret Core. The Wire repository owns
transport, protocol encoding, and negotiation.

Preserve exported contracts, capability errors, error identity, and resource
ownership unless the task explicitly changes them. Use the exported Go
declarations and contract tests for behavior, `go.mod` for the Go version and
dependencies, and the [CI workflow](.github/workflows/ci.yml) for hosted checks.

- Read the [runtime and output contracts](README.md#execution-and-ownership) for
  execution, options, streaming output, and lifetimes.
- Read [debugger inspection](docs/debugger-inspection.md) for references,
  frame scope, value pages, count presence, and downstream compatibility.
- Use the [development guide](docs/development.md#verification) to select
  checks and [REVIEW.md](REVIEW.md) to review the complete diff.

Put behavioral coverage at the public API boundary. Check affected
implementations and consumers when changing a portable contract. Report named
verification results and limitations at handoff.
