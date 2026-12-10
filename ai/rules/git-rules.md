<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Git Rules](#git-rules)
  - [Branch Names](#branch-names)
  - [Commit Messages](#commit-messages)
  - [Commit Content](#commit-content)
  - [Pull Requests](#pull-requests)
  - [Merging](#merging)
  - [Working Tree and History Safety](#working-tree-and-history-safety)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Git Rules

Apply these rules when creating a branch, committing, opening or updating a pull request, merging, or
managing the working tree. They follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
specification, which the repository history already uses.

## Branch Names

Choose the type that matches the branch's primary purpose:

- `feat`: a new feature
- `fix`: a bug fix
- `docs`: documentation-only changes
- `style`: formatting or other changes that do not affect behavior
- `refactor`: a code change that neither fixes a bug nor adds a feature
- `perf`: a performance improvement
- `test`: additions or corrections to tests
- `chore`: build, CI, dependency or other maintenance work

Use one of these formats:

```text
<type>/issue-<number>-<description>
<type>/<description>
```

- Include `issue-<number>` when the branch implements a GitHub issue.
- Write the description in lowercase ASCII letters, digits and hyphens, preferably five words or fewer.
- Branch from `master` unless the task names another base, and give each branch one purpose.
- Do not reuse or rename an existing branch. If the name is taken, choose another one.

Examples: `fix/issue-738-site-languages-deprecation`, `docs/add-contributing-guide`,
`chore/update-github-actions`.

## Commit Messages

Use one of these forms:

```text
<type>: <description>
<type>(<scope>): <description>
<type>: [issue-<number>] <description>
<type>!: <description>
```

- Use one of the branch types above. Add a lowercase scope when it helps, for example `ci` or `deps`.
- Add `[issue-<number>]` when the commit relates to a GitHub issue. It provides traceability; use
  `Fixes #<number>` in the pull request description only when the change completes the issue.
- Write the description in the imperative mood and lowercase, without a final period. Keep the case of
  names and identifiers such as `Hugo`, `README` or `.Site.Languages`.
- Use `!` only for a breaking change and explain the required migration in the commit body. Raising the
  minimum Hugo version is documented in the migration guide and does not by itself require `!`.
- Explain the reason for the change in the body when the subject does not make it obvious.
- Keep the attribution trailer that the AI tool adds, for example `Co-Authored-By`. Do not add
  co-authors who did not contribute.

Examples: `fix: replace removed .Site.Languages check in language choosers`,
`chore(ci): update GitHub Actions to latest major versions`, `docs: [issue-801] document Sass migration`.

## Commit Content

- Make each commit one coherent, reviewable change with its related documentation and tests.
- Before committing, inspect `git status --short`, `git diff --staged --stat`, `git diff --staged` and
  `git diff --staged --check`.
- Stage explicit paths. Do not include unrelated changes just because they are in the working tree.
- Do not commit generated output such as `public/`, `resources/_gen/`, `v4/tests/local/` or
  `node_modules/`. Commit the vendor files under `v4/assets/*/_vendor` only when
  `npm run update-deps` regenerated them for the change.

## Pull Requests

- Open pull requests against `master` unless the task names another base.
- Title the pull request like a commit subject that summarizes the whole pull request, and always
  append ` - PR<n>`, where `<n>` is the pull request's planned sequence number within its issue. Use
  ` - PR1` also when a single pull request delivers the issue and for ad hoc changes without an issue.
  Example: `chore(ci): update GitHub Actions to latest major versions - PR1`.
- Write the description with the [`pr-description`](../skills/pr-description/SKILL.md) skill.
- Update the description when the scope or validation results change, so it never claims a result that
  did not happen.
- Do not push to Dependabot branches. Comment `@dependabot rebase` or open a separate pull request instead.

## Merging

Merge only when the user asks for it. Before merging:

1. Read the pull request's current head commit from GitHub and confirm that it is the reviewed commit.
2. Confirm that required checks pass, or report which checks did not run and why.
3. Use a squash merge. Set the subject to the exact pull request title followed by ` (#<number>)`, and
   the body to one `* <commit subject>` line per commit, in order, separated by blank lines.
4. After the merge, read back the merge commit and confirm its subject and body.

After a confirmed merge:

- Retarget any pull request that was based on the merged branch to `master` before the branch is deleted,
  and check that its diff no longer contains the merged changes.
- Delete the merged remote branch only when the user asked for it and the branch still points to the
  merged head commit. Never delete `master`, other people's branches or local branches as part of a merge.

## Working Tree and History Safety

- Check the repository status before editing. Preserve staged, unstaged and untracked work you did not
  create; do not discard, stash, unstage or commit it without the user's approval.
- Do not rewrite shared history. Force-push only with explicit approval for that branch, and use
  `--force-with-lease`.
- Approval to commit does not include approval to push, and approval to push does not include approval
  to merge.
- Never commit credentials, tokens, private keys or other secrets, and keep them out of commit messages
  and pull request text.
