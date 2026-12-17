---
paths:
  - "internal/guide/**"
  - "internal/command/skill/**"
---

# The built-in guide and the skill installer

`internal/guide/guide.md` is three things at once: the text `wcloud guide` prints, the body of every installed skill (`internal/command/skill/render.go` puts it after the skill's frontmatter), and the text agents act on. Edit it with `internal/guide/guide_test.go` open.

- It stays at or under 2200 words (`wordCap`).
- A command, URL or download for software this project does not publish, added or changed there, names a fixed version or commit, and its test changes with it.
- It must contain every phrase in the `required` list of `TestGuideRequiredPhrases`, character for character. Changing a sentence and its test is one change.
- It must not contain any phrase in the `rejected` list, matched case-insensitively. That list refuses `wcloud cluster ` (the command is `wcloud database`), em dashes, en dashes and arrows, and several words that were removed on purpose.
- The hosts, sandbox file names and `### A suspended database` heading in the `once` list appear exactly once. The suspended-database passage names no number.
- The Handover section comes before Continuation, and agent skills come before MCP inside it.

When a command, flag or error code changes, its sentence in the guide changes in the same pull request.

The list of supported agent harnesses is a table in code: `internal/command/skill/targets.go` and `detect_agent.go`. Adding one also changes their tests, the harness list in `README.md`, and the skill folder lines in `guide.md`, which are required phrases in the test.
