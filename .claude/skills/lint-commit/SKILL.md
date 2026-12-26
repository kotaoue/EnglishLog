---
name: lint-commit
description: Run make lint, fix the reported issues, and commit each changed file with a user-specified date. Use when asked to lint and make dated, file-by-file commits.
argument-hint: "[YYYY-MM-DD]"
---

# Lint and commit by file

1. Check the current branch and `git status --short`. If there are existing
   staged or unstaged changes, ask the user how to handle them before editing
   or committing; do not include unrelated changes.
2. Obtain the commit date from `$ARGUMENTS` or the user's request. If the date
   or year is ambiguous, ask. Use 12:00:00 in the user's local time zone unless
   they specify a time or time zone.
3. Run `make lint`. Fix the reported spelling and Markdown issues without
   changing the intended content. If spelling errors stop `make lint` before
   Markdown lint runs, fix them and run `make lint` again. Repeat until it
   passes; report any issue that cannot be resolved rather than hiding it.
4. Review the diff and run `make lint` again after the final changes. If there
   are no changes, report that and do not create an empty commit.
5. Commit each changed file separately. Stage only that file, check the staged
   diff, and set both `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` to the chosen
   date and time for each commit. Use a descriptive message such as
   `Fix lint in path/to/file.md`. Preserve any required commit trailers.
6. Verify the commit dates, file boundaries, and final Git status. Report the
   results and any remaining issues. Do not amend or rewrite existing commits
   unless the user explicitly requests it.

If the user also requests a pull request, use a separate branch and create the
pull request after validation and commits.
