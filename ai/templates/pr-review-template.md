<!--
Pull request review template for this repository. Use it with the pr-review skill
(ai/skills/pr-review/SKILL.md). Replace the angle-bracket prompts and remove this comment.
-->

## Pull Request Review — <#number or change identifier>

### Review Summary

- Outcome: <Findings identified / No findings identified / Review incomplete>
- Change reviewed: <PR URL or local branch; base ref and SHA; head SHA>
- Working tree: <for a local review, clean or the staged, unstaged and untracked paths included; for a
  published pull request, "local changes excluded">
- Issue: <#number, or "none">

### Findings

List actionable findings from the highest to the lowest severity. Point to an exact file and line
whenever possible. If no issues were found, write **None identified**; do not invent findings.

- **<🔴 must fix | 🟡 should fix | 🟢 nit> F-001 — <short title>**
  File/line: `<path>:<line>`
  Problem: <concrete defect, missed requirement, test gap or risk>
  Expected: <required behavior>
  Recommendation: <specific correction>
  Evidence: <acceptance criterion, rule in ai/rules/, Hugo documentation, test or existing pattern>

### Open Questions

- <Question, why it affects correctness or scope, and the decision needed; or "None identified.">

### Review Coverage and Evidence

- Requirements: <acceptance criteria checked and any gaps>
- Code inspected: <templates, Sass, JavaScript, translations, params, docs and callers inspected>
- Validation: <each check with its status (passed, failed, not run), where it ran (local or CI) and for
  which commit; "No execution evidence reviewed" when none>
- Unverified areas and residual risk: <specific limits, or "None identified.">

#### Repository Rules

List each applicable rule area with its source and status (**Satisfied**, **Finding identified** with
the finding ID, **Unverified**, or **Not applicable** with a reason):

- <Rule area, for example "Hugo compatibility">, `<ai/rules/... section>`: <status and evidence>
