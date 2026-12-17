---
paths:
  - "cmd/**"
  - "internal/**"
---

# Architecture

## Layout

```
cmd/wcloud/main.go     wiring, the error-envelope writer and os.Exit
internal/
  cli/                 root cobra command, global flags, `version` and `guide`
  factory/             shared dependencies (IOStreams, Auth, NewAPIClient, Now, NewRequestID, OutputFormat) and the APIClient interface
  iostreams/           stdin, stdout, stderr and TTY detection (build-tagged per platform)
  api/                 hand-written HTTP client and the wire types
  auth/                OAuth authorization code with PKCE, loopback callback, credential file
  allowlist/           which destinations a token may be sent to
  config/              profiles.json parser and environment-variable resolver
  output/              JSON envelope, Table and KeyValue renderers, Write dispatch
  errcode/             frozen error codes and their exit codes
  guide/               guide.md and its embed accessor
  cmdtest/             test harness that builds a fully wired root command
  command/<noun>/      one directory per noun, one file per verb
```

The nouns are `auth`, `cluster` (the `database` command), `region`, `skill` and `profile`. The user-facing noun for clusters is `database`; the directory and the Go package kept the name `cluster`, and `cluster` still works as an alias.

`internal/cmdtest/` imports `cli`, `auth` and `config`, so no non-test package may import it: that would be an import cycle. Test files in other packages do import it. `internal/allowlist/` has `loopback_dev.go` and `loopback_release.go`, chosen by the `wcloud_dev` build tag. OAuth tokens go only over https to the API or sign-in host: `allowlist.Policy.Check` runs on the URL and on every redirect, as in `internal/api/client.go`, and a new call that carries a credential does the same. `NewPermissiveForTesting` is for tests only; never silence its `forbidigo` rule in `.golangci.yml`, and never ship a `wcloud_dev` build.

## Pattern

The layout follows flyctl and the GitHub CLI: a factory carries shared dependencies into each cobra command, each noun is a directory and each verb a file. It is not hexagonal. One HTTP client, one auth provider and one credential file do not earn an adapter layer.

## Dependency rules

- `cmd/wcloud/main.go` wires the factory and the root command and holds no business logic.
- `internal/command/<noun>/` depends on `factory`, `output` and `errcode`. Commands reach the API and auth through `f.NewAPIClient` and `f.Auth` and never build clients themselves.
- `internal/api/` knows nothing about cobra or output formatting.
- `internal/auth/` has no cobra imports. It implements the authorization-code flow with PKCE; do not describe it as a device flow.
- `internal/allowlist/`, `output/`, `errcode/` and `guide/` are leaf packages and import nothing from `internal/command/`.
- A command package does not import another one. The one existing exception is `cluster/create.go` importing `command/skill` for `skill.IsAgentDriven()`. Before adding another, move the shared helper into a leaf package.

## Output and errors

A command returns an `output.Envelope[T]` on success or an `*errcode.Error` on failure. `wcloud guide` is the exception: it writes raw Markdown and ignores `--output`. Cobra's help text is not enveloped either. The root error handler writes the error envelope and exits with the mapped code, so commands never call `os.Exit`. Prompts and `--verbose` logs go to stderr.

`--output auto` gives text only when stdout is a terminal, `CI` is empty and `TERM` is not `dumb`; otherwise JSON. JSON is the machine contract and its envelope does not change. Text uses `output.Table` and `output.KeyValue`, and API types carry no formatting. There is no colour.

The format is resolved once into `f.OutputFormat` in the root `PersistentPreRunE`. Cobra does not chain persistent pre-runs, so a subcommand that defines its own `PreRunE` or `PersistentPreRunE` must call the root's hook, or `f.OutputFormat` stays unset.

## Configuration

Each setting resolves in this order: environment variable (`WCLOUD_ENDPOINT`, `WCLOUD_AUTH_BASE_URL`, `WCLOUD_AUTH_CLIENT_ID`), then the active profile in `profiles.json` under `os.UserConfigDir()/wcloud/`, then the built-in default. The active profile also scopes the credentials file. `wcloud profile` is a hidden command group (`list`, `create`, `use`, `delete`, `show`), and there is no `--profile` flag.

A `profiles.json` that does not parse fails the command with `validation_failed` (exit 2) and names the file; it never falls back to the defaults. `needsConfig` in `cmd/wcloud/main.go` exempts `guide` and `version`, so they still run in that state.
