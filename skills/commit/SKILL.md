---
name: commit
description: Draft or refine concise Git commit messages from diffs or supplied changes, and create local Git commits when requested. Use for pesan commit, commit message, or committing staged changes.
---

# Commit

For a message request, return only one copyable line per logical change, without quotes, fences, labels or commentary. A bare `$commit` previews the message.

## Identify the change

- Use the supplied diff or description when provided. Otherwise inspect `git status --short` and `git diff --cached`. Default to staged content only, even for partially staged files.
- With an empty index of changes, preview the working diff and relevant untracked files. Respect explicit file or revision selections. If evidence is missing, ask for the diff or intended change.
- Group related implementation, tests and docs under the primary outcome. For unrelated changes, suggest separate subjects. If executing and the grouping is unclear, clarify before changing the index.

## Write the subject

Use `type(module): short description` with exactly one space after the colon.

- Choose the type by intent. Use `feat` for new capabilities, `fix` for corrected behavior, `perf` for improved performance, and `refactor` for restructuring that preserves behavior. Use `docs`, `test`, `style`, `build`, `ci`, `chore` or `revert` when that is the primary change.
- Use the narrowest shared module supported by the diff. Prefer established scopes from commitlint or recent subjects for the affected paths. Otherwise use a lowercase kebab-case domain or package name. Avoid generic scopes like `misc`.
- Default to English unless the user or project specifies another language. Start with an imperative verb, name the affected behavior and include the distinguishing condition when useful. Aim for 72 characters or fewer, without a trailing period. Omit unsupported claims, secrets and filler.
- Check that the subject describes what the patch actually changes. For example, a guard against repeated checkout submissions plus a regression test yields `fix(checkout): prevent duplicate orders on double click`. Adding a CSV export yields `feat(reports): export monthly sales as CSV`.

## Execute only when requested

Create a local commit only when the user asks to commit. Stage only authorized changes, preserve unrelated staged work and review the exact patch before committing. Stop if scope is ambiguous or the patch contains suspected secrets. Keep hooks enabled. Verify the resulting hash and subject with `git log -1 --format="%h %s"` and check remaining changes. Report the result or failure. Amend or push only on explicit request.
