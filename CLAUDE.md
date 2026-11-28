# Repository guidance

WerkPilot is the public product name. `OmniFlow` remains the internal solution,
project and namespace prefix; do not rename it merely to match documentation.

Start with [README.md](README.md), [docs/architecture.md](docs/architecture.md)
and [docs/review-guide.md](docs/review-guide.md). Verify behavior against the
current source before adding feature, security, test-count or readiness claims.
Keep implemented behavior separate from stored configuration and planned work.

The repository is a proprietary portfolio project. Preserve the limited
evaluation scope in [LICENSE](LICENSE), and do not add real credentials to
configuration examples. Public demo defaults are intentional and documented.

## Optional local code graph

`graphify-out/` is generated locally and ignored by Git; it is not required to
build, run or review the project. Do not assume a fresh clone contains it.

If `graphify` is installed and `graphify-out/graph.json` exists, a scoped
`graphify query "<question>"`, `graphify path "<A>" "<B>"` or
`graphify explain "<concept>"` can help navigate the code. Use the generated
wiki index if present; consult the larger graph report only when needed.
Confirm graph findings against source because generated data can be stale.
After source changes, refresh an existing graph with `graphify update .`.
