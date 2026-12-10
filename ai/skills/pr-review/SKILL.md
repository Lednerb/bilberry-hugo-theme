---
name: pr-review
description: Review a Bilberry Hugo theme pull request or local change against its issue, the repository rules and the recorded validation, using the PR review template. Use for read-only reviews; does not fix, approve or merge.
---

# Pull Request Review

Produce an evidence-based, read-only review of a pull request or a local change.

## Steps

1. Identify the change under review:
   - For a pull request, read its base and head commits from GitHub, fetch both and review that exact
     revision. Exclude local uncommitted work from the review.
   - For a local change, review the branch diff against its base plus staged, unstaged and relevant
     untracked files, and list them in the review.
2. Read the linked issue and its acceptance criteria, the pull request description, the applicable rules
   in [`ai/rules/`](../../rules) and the changed files with enough surrounding code to understand their
   behavior.
3. Check, as far as they apply:
   - each acceptance criterion against the change;
   - compatibility with the minimum Hugo version, deprecated Hugo features and the theme's public
     interface (params, shortcodes, content types, CSS classes);
   - translations, light and dark mode, the example site and documentation;
   - security and privacy: escaping, `safe*` functions, third-party requests and secrets;
   - the [Git rules](../../rules/git-rules.md) for branch, commits and pull request text.
4. Check the validation evidence. A result counts only for the commit it ran on; a plan or an older
   result is not a pass. Do not run checks just to fill gaps in the evidence; report them as unverified.
5. Write the review with [`pr-review-template.md`](../../templates/pr-review-template.md). Order findings
   by severity, give each a file and line, and separate confirmed defects from open questions. Report no
   findings when there are none.
6. Show the review to the user. Post it on GitHub only with the user's explicit approval.

Do not edit files, commit, approve, merge or close anything during a review.
