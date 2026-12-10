---
name: pr-description
description: Draft or update a Bilberry Hugo theme pull request description from the issue, the actual change and verified validation results, using the PR description template. Use for new and existing pull requests; does not create, review or merge them.
---

# Pull Request Description

Write a description that tells reviewers what changed, why, and how it was validated.

## Steps

1. Collect the evidence: the linked issue, the full diff against the base branch, the commits, and the
   checks that actually ran with their results (local runs, CI runs and deploy previews). For an existing
   pull request, also read its current title and description and keep relevant context from them.
2. Draft the description with [`pr-description-template.md`](../../templates/pr-description-template.md):
   - **Summary**: the problem, its cause when relevant and the result, in 1-3 sentences.
   - **Key Changes**: grouped by change area with the reasons that help a reviewer; name what is out of
     scope.
   - **Testing Notes**: one row per check with its status (`passed`, `failed`, `not run` or
     `not applicable`), where it ran (`local`, `CI`, `manual` or `—`) and the result. Include checks that
     did not run and say why.
3. Describe only behavior, commands and results supported by the diff or by observed output. A result
   applies only to the commit it ran on; a CI result is not a local result, and the reverse. Mark
   anything inferred or unknown.
4. Check the title against the [Git rules](../../rules/git-rules.md#pull-requests) and report a mismatch.
5. Show the draft to the user. Create or update the pull request only with the user's explicit approval,
   then read the published description back and confirm it matches.

Update the description again when later commits or check results change what it says.
