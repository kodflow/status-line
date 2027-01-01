<!-- updated: 2026-05-01T17:55:00Z -->
# Development Workflows

## Setup

Prerequisites:

- Go 1.25.5+ (toolchain 1.26)
- `make`
- Optional: `git`, `op` (1Password CLI) — used by
  adapters at runtime; missing tools are gracefully skipped.

Bootstrap:

```bash
git clone https://github.com/kodflow/status-line.git
cd status-line
make build      # → bin/status-line
make demo       # render once with sample input
```

## Development Loop

```
edit → make build → make demo (sanity check) → make test → make lint → commit on a branch and open a PR
```

| Command       | Purpose                                                              |
|---------------|----------------------------------------------------------------------|
| `make build`  | Compile to `bin/status-line` (no install)                            |
| `make test`   | `go test ./...` — all packages, race detector when CI                |
| `make lint`   | ktn-linter via `/lint` (148 rules across 8 phases)                   |
| `make demo`   | Build + pipe sample JSON to render once for visual check             |
| `make run`    | Build + demo (alias)                                                 |
| `make clean`  | Remove `bin/`                                                        |

Commit on a branch with a conventional message and open a PR (branch creation,
PR open). Pull requests go to `develop`; never commit to `develop` or `main`
directly.

## Testing Strategy

### Unit tests

Convention: `*_test.go` in the same directory as the code under test.

- **`xxx_internal_test.go`** — package `xxx` — white-box tests with
  access to unexported identifiers. Use for invariants, table-driven
  helper tests, and edge-case dispatch.
- **`xxx_external_test.go`** — package `xxx_test` — black-box tests
  against the public API. Use for end-to-end-of-package contracts and
  to prove the API surface is sufficient without leaking internals.

### Adapter tests

Adapters in `internal/adapter/*` are tested via their port interface.
Use fakes from `internal/domain/port` test doubles when exercising
`internal/application/StatusLineService`. Real CLI adapters (`git`,
`task`) get an integration test guarded by build tag if they need a
real binary.

### Render tests

`internal/presentation/renderer` works on string output. Tests assemble
a domain model, call `Render`, and compare the ANSI bytes. Snapshot
tests welcome but only with the snapshot committed and reviewed.

### Coverage target

`make test-coverage` (when present) generates `coverage.out`. Target:
≥ 80 % statement coverage on `internal/` (excluding `cmd/` which is
glue).

## Deployment

Single static binary distribution.

- **Release** — automatic. `.github/workflows/publish.yml`, on the push to
  `main` that a promotion makes, computes the next version from the commits
  since the last tag, builds `linux`, `darwin` and `windows` for `amd64` and
  `arm64`, publishes the release with checksums, and dispatches a rebuild event
  (`status-line-release`) to `kodflow/devcontainer-template`.
  A promotion that changes only `**.md`, `.devcontainer/**` or
  `.github/instructions/**` releases nothing.
  `release.yml` only rebuilds all releases, by hand.
- **Self-update** — `internal/adapter/updater` polls the GitHub
  Releases API and surfaces an update pill at the end of the line when a newer
  version is available. The user runs `status-line --update` (or the
  shipped equivalent) to swap the binary in place.

## CI/CD

Branches start from `develop` and their pull requests go to `develop`. `main`
only receives promotions of `develop`, ordered with `scripts/promote.sh` of
`kodflow/post-commit`.

| Workflow      | When                              | Summary      |
|---------------|-----------------------------------|--------------|
| `quick.yml`   | pull request to `develop`         | `ci-develop` |
| `ci.yml`      | promotion pull request to `main`  | `ci-main`    |
| `publish.yml` | push to `main`, ignored paths out |              |

All three call `checks.yml`: the tests with the race detector and the build of
the six platforms. A push to a ready pull request starts nothing: mark it draft,
then ready again.

## Skill-driven workflow

This project uses `kodflow/devcontainer-template` skills:

- `/init` — project bootstrap (run once; you ran it).
- `/feature <name>` — plan + apply a feature in one flow.
- `/fix <bug>` — same flow, scoped to a bug.
- `/lint` — ktn-linter run scoped to changed files.
- `/test` — incremental test loop scoped to changed files.
- `/review` — local multi-agent review against `main`.
- `/update` — sync `.devcontainer/` from upstream template.

CodeRabbit reviews the pull requests to `develop`, except drafts and those of
`kodflow-ci[bot]` (promotions and syncs).
