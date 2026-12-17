# weaviate-cloud

`wcloud` is the Weaviate Cloud command-line tool, a thin hand-written HTTP client over the Weaviate Cloud API (`github.com/weaviate/weaviate-cloud`, MIT). It is built to be driven by coding agents: JSON output is the contract, and `wcloud guide` prints the agent guide.

This repository is public. Code, comments, commits, branch names and pull requests carry no internal hostnames or colleague names.

## Commands

Tool versions are pinned in `mise.toml`; prefix with `mise exec --` if mise is not active in your shell.

```
make build      # go build ./...
make test       # go test ./...
go test ./internal/command/cluster/...   # one package
make lint       # golangci-lint run
make mocks      # regenerate internal/factory/mocks after changing factory.APIClient
```

CI also runs `go vet ./...`, `go test -race ./...` and `go test -tags wcloud_dev ./...`. The tagged run compiles files the plain run never sees. Test execution is Linux only.

## Where things go

- A command is `internal/command/<noun>/<verb>.go` with `NewXxxCmd(f *factory.Factory)`, registered in the noun's file. The `database` command lives in `internal/command/cluster/` (the directory kept the old name; `cluster` is an alias). Copy `internal/command/region/list.go` and `render.go`.
- HTTP calls go in `internal/api/`, wire types in `internal/api/types.go`. Output goes through `output.Write` with a render function.
- Layout and import rules are in `.claude/rules/architecture.md`.

## Adding a command

1. Verb file and registration as above. A new noun gets a `doc.go` (most nouns have one), is added in `internal/cli/root.go`, and is added to the hand-written tables in `internal/cli/root_test.go` (`groupsWithoutVerb` and the argument-error cases).
2. A new API call is a method in `internal/api/<noun>.go` and a line in the `factory.APIClient` interface (`internal/factory/factory.go`). Run `make mocks` and commit the changed `internal/factory/mocks/APIClient.go`.
3. Test it with `cmdtest.NewFactory` (`internal/cmdtest/cmdtest.go`), which returns a factory wired to the generated mock.
4. If a step of the guide's flow uses the command, update `internal/guide/guide.md`. It is printed by `wcloud guide` and is the body of every installed skill, and its tests fail on a missing phrase. See `.claude/rules/guide.md` before editing it.
5. Add the command to the Commands table in `README.md`.
6. A new error code also changes `internal/errcode/codes.go` (the constant and `exitForCode`), the exit-code table in `README.md`, the exit-code line in `internal/guide/guide.md`, and its failure table if the agent should act differently.
7. A new endpoint is a backend change first. The CLI mirrors what the backend API offers.

## Forbidden

- No OpenAPI codegen, `go:generate` or auto-sync of `internal/api/`. The wire types are copied by hand.
- No `--token` flag and no API-key environment variable. Sign-in is OAuth only.
- No viper. Config is hand-written.
- The global flags are exactly `--output` and `--verbose`. Do not add `--endpoint`, `--api-version`, `--no-color` or `--yes`. `--quiet` was removed after it shipped doing nothing; do not bring it back without a defined suppression policy.
- No ports-and-adapters layers. This is a flyctl-style tool: shared dependencies come through the factory.
- `database create` passes `--name`, `--region` and `--tier` to the API unchanged. The API validates and answers with a frozen error code; the only local check there is that `--timeout` needs `--wait`.
- A code the API does not list never goes in `internal/errcode/`. The error codes are a public contract.
- The hidden `wcloud profile` command group is intentional and shipped. Do not remove it.
- No `//nolint` without an inline reason; fix the code first.
- Secrets here are the OAuth tokens in `credentials*.json` under `os.UserConfigDir()/wcloud/`, the sign-in code, the PKCE verifier and the one-time database API key. None goes into a fixture, commit, issue or pull request; tests use fake values such as `AT`.
- Do not add a commit co-author line for any AI tool, and never use `--no-verify`.

## Git

Commits are `<type>: <summary>` or `<type>(<scope>): <summary>`, lowercase, under 72 characters, no trailing period. Types are `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `ci`, and `!` marks a breaking change. The scope is optional: a component name or a GitHub issue number. Branches are `<type>/<short-description>`. Never commit directly to `main`, force-push it, or commit `.env` files. A pull request title follows the commit format, because the squash-merge uses it, and its description follows `.github/pull_request_template.md`. One pull request per change, no stacked ones.

A pushed tag that starts with `v` releases the tagged commit: it starts `.github/workflows/release.yml` and is at once a Go module version. Never create, move or push a git tag unless the person asked for that release. Decisions that cannot be undone, such as a publish, a deletion or a force-push, are the person's to make.

The changelog is generated from commit messages. A subject that starts with `docs:`, `test:` or `chore:` is left out; one with a scope or a `!` (`docs(guide):`, `chore!:`) is not.

## Go conventions

- `fmt.Errorf("...: %w", err)` adds context; do not invent fallbacks for errors that should propagate.
- Imports are grouped standard library, third party, then `github.com/weaviate/weaviate-cloud` (`goimports`, enforced by lint).
- Every outgoing HTTP call has a timeout, and response bodies are closed.
- `error.message` carries the error chain in the JSON envelope and `--verbose` prints response text, and users paste both into issues. No error or verbose line carries a token, API key, sign-in code, PKCE verifier, request form or token-endpoint success body.
- A `//nolint` carries its reason, and is not a way past a complexity limit.

## How we write code here

- The simplest change that works is the one we merge. No abstraction, option or parameter that the change does not use.
- Existing helpers, components and constants are reused. A pull request that adds a similar one names the one it found and why it did not fit.
- Code that a change makes dead goes in the same change. Unrelated files, binaries and local settings stay out.
- A comment gives a reason the code cannot show, in one plain sentence. Comments that describe the code are removed in review.
- Comments, messages and pull requests read as you would say them to a colleague. A description is two to five sentences.
- One intent per pull request, with tests sized to the nearest similar feature.
- New feature flags, OAuth scopes (`defaultScope` in `internal/auth/urls.go`) and changes to a public contract are agreed with the maintainers first; a scope added there is requested at every user's next sign-in.

## Before the pull request

The last step of a code change is the `wcs-code-review` skill. Run it yourself, once, before you report the work as done, even if some checks could not run. It changes no file and returns a list of flags: fix the ones your change caused and put the rest in your report. Skip it only if another agent reviews your work; that agent then works from `.claude/skills/wcs-code-review/SKILL.md`. For a finished change run `make lint`, `go vet ./...` and `go test -race ./...`.
