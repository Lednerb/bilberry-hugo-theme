<!--
Ticket content template for GitHub issues in this repository. Use it with the ticket-specification
skill (ai/skills/ticket-specification/SKILL.md). Replace the angle-bracket prompts with ticket-specific
content, remove bullets that do not apply, and remove this comment from the issue body.
Preserve requirements supplied by the reporter or maintainer; do not invent missing details.
-->

### Context

<Describe the current behavior or problem and why the change is needed. Include the observed output,
Hugo version and theme version when relevant. Link related issues and pull requests. Name the existing
behavior that must be preserved.>

### Description

<State the requested change and its intended result. Name the affected parts of the theme, for example
templates in `v4/layouts/`, Sass in `v4/assets/sass/`, JavaScript, translations, theme params, the
example site, documentation or CI.>

The change must cover:

1. **<Required change>**
   - <Required behavior, affected files and concrete inputs or outputs.>
2. **<Additional change, if needed>**
   - <Required behavior and how it fits the existing theme.>

**Out of scope:** <Related behavior, files or future work that this issue excludes.>

### Acceptance Criteria

- [ ] **AC01 — <Primary outcome>**: <Observable result and the action or condition that shows it.>
- [ ] **AC02 — <Compatibility>**: <What must keep working for existing sites, for example params,
  dark mode, translations or the minimum Hugo version.>
- [ ] **AC03 — <Validation>**: <Checks and expected results, for example `npm run build-example`
  without new warnings and `./v4/tests/exampleSite/test-theme.sh` with 0 errors.>
- [ ] **AC04 — <Documentation, if applicable>**: <README, migration guide or example site updates.>

### Dev Notes

- **Repository paths and existing patterns**: <Files to change and existing patterns to follow.>
- **Theme interface**: <Params, shortcodes, content types or CSS classes that are added or changed,
  with defaults and backward compatibility.>
- **Dependencies and prerequisites**: <Required Hugo or Dart Sass versions, npm packages or other issues.>
- **Verification commands**: <Commands, working directory and expected output; manual checks with the
  pages, modes and screen sizes to inspect.>
- **Examples**: <For behavior changes, concrete success, failure and compatibility examples with the
  input, the expected result and the check that covers each AC.>
- **Design decisions**: <For a choice between approaches, the options, trade-offs and the selected one;
  or the open decision, who makes it and what it blocks.>
- **References**: <Hugo documentation, related issues, pull requests or discussions.>
- **Open questions**: <None, or each open question with the decision needed before implementation.>
