# Reviewing changes

## Review the change

- Inspect the complete diff, including new and generated files. For docs-only
  changes, check links, anchors, command examples, and `git diff --check`.
- For behavior changes, inspect ownership, compatibility, failure paths, and the
  tests that exercise the touched contract. Fix material findings and rerun
  checks affected by the fix.
- Use a fresh independent review when compatibility, lifecycle, security, or
  unresolved uncertainty makes a change material. Use the trusted base's
  policy for that review. Carry forward unresolved findings and reassess the
  scope and evidence after about three unresolved review rounds.

## Checks by risk

- **Portable behavior.** Check execution options, capabilities, unsupported
  operations, error identity, and compatibility at the exported boundary.
  Keep Core and Wire implementation details out of the portable interfaces.
- **Outputs and resources.** Trace ownership transfer, cancellation, and close
  ordering. Distinguish absent content, present empty content, delivered
  prefixes, and terminal or cleanup errors.
- **Debugger contracts.** Check [debugger inspection](docs/debugger-inspection.md)
  for bounded pages, count presence, signed ranges, and stop-scoped references.
  Confirm that affected native and Wire consumers use the same portable contract.

## Report evidence

Record the candidate revision, review policy revision when applicable, affected
contract, exact commands and environment, and the observed outcomes. Separate
passes, failures, empty selections, skips, blocked checks, and checks that did
not run. A successful package exit cannot prove that a named test ran. For
significant performance changes, include comparable baseline and candidate
measurements. Follow the [local verification guide](docs/development.md#verification).
