# Development guidance

## Verification

Run from the repository root. Use the Go version declared by `go.mod` and the
[CI workflow](../.github/workflows/ci.yml) for the supported OS and toolchain
matrix. Prepare module dependencies before an offline run.

| Scope | Existing checks |
| --- | --- |
| Focused debugger contract | `go test -count=1 -v ./debugger -run '^TestVariablePageRejectsInvalidRangesAndFilters$'` |
| Ordinary pre-PR | `go test -count=1 ./...`. Add `go vet ./...` for source changes. |
| Compatibility, ownership, or concurrent use | `go test -race -count=1 ./...` and `go build ./...`. Use `go mod tidy -diff` when module metadata changes. Use CI for the supported OS and Go matrix and its formatting and lint checks. |
| Cross-runtime contract | Run affected Core adapter and Wire native/integration cases. See [API #5](https://github.com/MontFerret/api/issues/5) and the [debugger downstream acceptance guide](debugger-inspection.md#downstream-acceptance). |

For a focused Go check, confirm the selected test ran and passed in the output.
Use `-json` in place of `-v` when collecting Go events. A filter that matches
nothing can exit successfully. Race tests require a supported platform and
working CGO toolchain. Record the environment and evidence using
[REVIEW.md](../REVIEW.md).
