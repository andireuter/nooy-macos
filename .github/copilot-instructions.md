# Commit messages and PR titles

Use the [conventional-commit skill](../.agents/skills/conventional-commit/SKILL.md)
for formatting. When asked only for a draft, skip staging and committing.

- Write a plain-text subject in the form `type(scope): description`. Use a short
  imperative description, for example `fix(editor): preserve the cursor on save`.
- Choose `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`,
  `chore`, or `revert`. Omit the scope when it adds little. Put `!` before
  the colon for a breaking change.
- For a commit, summarize the changes being committed. Separate any body or
  footers from the subject with a blank line.
- For a pull request, summarize the entire change against the base branch in
  one Conventional Commits title. Keep details in the PR description.
