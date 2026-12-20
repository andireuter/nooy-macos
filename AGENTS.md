# Feature branch workflow

Follow this workflow for every repository change.

1. Before editing, create a feature branch from the latest `origin/main` or
   continue on the feature branch for the same task. Never commit or push
   directly to `main`.
2. Run the relevant checks, commit the changes, and push the feature branch.
   Open a pull request against `main` or update the branch's existing PR.
3. Once required checks and reviews pass, squash merge the PR. Use its final
   title verbatim as the entire commit message. Leave the body empty and
   omit any automatically added PR number.
4. After confirming the merge, switch back to `main` and fast-forward it
   from `origin/main`. Delete the local feature branch and any remaining
   remote copy. Preserve any branch that has advanced since the merge.

If the merge is blocked, keep the branch and PR open and report the blocker.

# Commit messages and PR titles

Use the [conventional-commit skill](.agents/skills/conventional-commit/SKILL.md)
for formatting commit messages and pull request titles. Follow the
[repository conventions](.github/copilot-instructions.md) for both.
When asked only for a draft, skip the skill's staging and commit steps.
