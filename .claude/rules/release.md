---
paths:
  - ".github/workflows/release.yml"
  - ".goreleaser.yaml"
  - "scripts/npm-publish.sh"
  - "npm/**"
---

# How a release happens

A pushed tag that starts with `v`, for example `v0.2.0`, releases the tagged commit: it starts `.github/workflows/release.yml` and is at once a Go module version. Never create, move or push one unless the person asked for that release.

The workflow, in order:

1. GoReleaser builds the binaries (version stamped through `-ldflags` into `internal/cli.Version`, which defaults to `0.1.0-dev`), signs the checksums with cosign, and creates a draft GitHub release. The changelog comes from commit messages; a subject starting `docs:`, `test:` or `chore:` is left out, but a scoped one (`docs(guide):`) or a `!` one is not.
2. `scripts/npm-publish.sh <tag> stage` publishes the npm platform packages. A tag with a hyphen in it, such as `v0.2.0-rc.1`, is a prerelease and publishes under the `next` dist-tag; any other tag publishes under `latest`.
3. The flip step publishes the main npm package, makes the GitHub release public, and for a final tag, when the tap credentials are configured, auto-merges the Homebrew formula pull request that GoReleaser opened in the tap repository.

Each part of the flip skips work that already succeeded, so a failed flip is fixed by re-running the job. The npm publish cannot be repeated for a version, which is why the main package is published before the GitHub release goes public.

`internal/guide/guide.md` and `README.md` ship inside the binary and the archive. Both must be right before the tag is pushed.
