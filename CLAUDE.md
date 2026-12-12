# AGENTS.md

This is `release-foundry`: a Go binary (`cmd/release-foundry/`) that collects
merged PRs from one or more GitHub repositories (single repo, list via config
file, or discovered by topic), filters by label, and renders structured JSON +
Markdown: GitHub release bodies (used by the org's `github-release-notes`
workflow) and a feed for LLM-written social media content.

**Reusable GitHub Actions workflows now live in [`bluefunda/.github`](https://github.com/bluefunda/.github)**
(`uses: bluefunda/.github/.github/workflows/<name>.yml@main`). The copies in
this repo's `.github/workflows/` (`go-ci`, `go-binary-release`,
`release-please`, `docker-deploy`, `github-release-notes`) are thin forwarders
to them, kept so existing callers keep working; they keep release-foundry's
inputs and defaults and are removed once no repo calls them
([bluefunda/.github#32](https://github.com/bluefunda/.github/issues/32)).
Don't add workflow logic here.

## The PR feed binary

### Running the binary

```bash
make build

# Single repo — last 7 days
./release-foundry -owner bluefunda -repo myrepo -days 7 -render github-release -out ./out

# Single repo — since a specific release date
./release-foundry -owner bluefunda -repo myrepo -since 2024-04-01T00:00:00Z \
  -render github-release -out ./out

# Multi-repo batch
./release-foundry -config repos.yml -days 7

# Topic discovery
./release-foundry -topic active -owner bluefunda -render github-release -out ./out

# Print version
./release-foundry version
```

### Generating social / blog content

```bash
./release-foundry -owner bluefunda -repo myrepo -since <date> -render github-release -out ./out
claude -p "Given these release notes, write: (1) a LinkedIn post, (2) a tweet thread,
(3) a blog intro. $(cat ./out/*-github-release.md)"
```

### Output renderers

The `github-release` renderer writes `<owner>-<repo>-github-release.md` to the
output directory. New formats go in `internal/renderers/` — implement the
`Renderer` interface and register via `init()`. No changes to `main.go` needed.

### Pipeline position

```
Release created → github-release-notes.yml → binary runs → GitHub release body updated
```

## Internal packages

| Package | Role |
|---|---|
| `internal/config` | Multi-repo batch config loader |
| `internal/domain` | Types, label rules, PR classification |
| `internal/github` | GitHub REST API client (paginated, rate-limit aware) |
| `internal/renderers` | Pluggable output renderers + registry |
| `internal/service` | Collect → filter → render orchestration |

## Go style

- Standard library patterns preferred: accept interfaces, return concrete types
- Small, single-method interfaces over large "god interfaces"
- `context.Context` as first argument on all IO-bound functions
- Errors wrapped with `%w`; sentinel errors for expected failure cases
- Table-driven tests; prefer real implementations over mocks

## Conventions

- Conventional Commits for all commit messages and PR titles (`feat:`, `fix:`, `chore:`, etc.)
- Release Please manages versioning and CHANGELOG — do not manually edit CHANGELOG.md
- `repos.yml` (gitignored) configures multi-repo batch runs; `repos.example.yml` is the committed template
- Reusable workflows belong in `bluefunda/.github`; the forwarders here only pass through to it
- Use `/go-review` to run a full idiomatic Go audit of this repo

## CI

- `go test -race ./...` must pass before merging
- `golangci-lint` runs on every PR
