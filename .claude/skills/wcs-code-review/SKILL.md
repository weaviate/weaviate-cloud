---
name: wcs-code-review
description: Checks a finished change against this repository's own rules before its pull request. Use once, when the work on a branch is done, or when asked to review a branch or pull request in this repository.
---

# Review a change against this repository's rules

This review reads and reports. It changes no file, posts nothing and starts no other agent.

## 1. Read the change

For a branch, read everything since it left main, including work not yet committed:

```bash
git diff $(git merge-base origin/main HEAD)
git status --short
```

For a pull request, use `gh pr diff <number>`.

## 2. Read the rules

Read `CLAUDE.md` and each file in `.claude/rules/` whose `paths` match a changed file. They win over anything below.

## 3. Check the change

- **Leftovers.** Code the change made dead, unused parameters, files that do not belong, commented-out code, debug output.
- **Reuse.** For each new component, hook, helper, type or constant, search the repository for one that already does the job. Name what you searched for and what you found.
- **Sharing.** Something new that two places use belongs in the repository's shared folder. A new component or helper that knows nothing about its feature, such as a badge, a picker or a formatter, is flagged as a candidate for it even with one caller, so a person can decide.
- **Simplicity.** An abstraction with one caller, an option nobody sets, a check for a case that cannot happen.
- **Placement.** Each new file is where the rules say it goes.
- **Checklists.** If `CLAUDE.md` or a rule lists the places a change like this must touch, go through the list.
- **Settings.** A new or removed setting is also in the example file and the deployment files.
- **Words.** Comments give a reason the code cannot show. Comments, messages and interface text read as a person would say them.
- **Scope.** Anything nobody asked for.

Then run the type check, lint and tests that `CLAUDE.md` lists, in a form that rewrites nothing. If the repository's command fixes files as it goes, run the tool behind it without the fix option.

## 4. Report

One line per flag, the most serious first:

`path:line` what is wrong, the rule it breaks, and the smallest fix.

Give new components and helpers their own lines, whether or not they are a problem, so the pull request can mention them:

`New: <name> in <path>. Looked for <what>, found <what>, not used because <reason>.`

If there is nothing to flag, say so in one line. Leave out praise, summaries of the change and points the linter already reports.
