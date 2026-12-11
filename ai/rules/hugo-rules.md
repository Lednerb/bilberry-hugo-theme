<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Hugo Rules](#hugo-rules)
  - [Compatibility](#compatibility)
  - [Templates](#templates)
  - [Sass and JavaScript](#sass-and-javascript)
  - [Legacy Exceptions](#legacy-exceptions)
  - [Example Site and Content](#example-site-and-content)
  - [Validation](#validation)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Hugo Rules

Apply these rules to every change in [`v4/`](../../v4). The v3 theme at the repository root is
discontinued; change it only when a task explicitly asks for it.

The theme is several years old and contains patterns that current Hugo or Sass guidance would write
differently. Consistency with the existing theme and compatibility for existing sites come first:
follow the patterns already used in `v4/`, and modernize code only when a task asks for it.

## Compatibility

- Support the minimum Hugo version in `module.hugoVersion.min` of [`v4/config.toml`](../../v4/config.toml).
  Do not use functions, methods or configuration that are newer than that version.
- Do not use functions, methods or configuration keys that Hugo reports as deprecated. Treat a new
  `deprecated` message in the build output as a defect of the change.
- When the minimum Hugo version changes, follow the **Upgrading Hugo** checklist in
  [`CONTRIBUTING.md`](../../CONTRIBUTING.md#upgrading-hugo) and update every place it lists.
- Treat theme params, shortcodes, archetypes, content types, the hook partials in
  `v4/layouts/partials/hooks/` and CSS classes used by JavaScript as the theme's public interface. Do
  not rename or remove them without a migration guide entry in [`v4/v4-migration-guide.md`](../../v4/v4-migration-guide.md).

## Templates

- Put templates in the existing structure of `v4/layouts/`: `_default/` for base and generic list or
  single templates, `<type>/` (for example `archive/` or `link/`) for templates of one content type,
  `taxonomy/` for taxonomy term pages, `_default/_markup/` for render hooks, `partials/` for reusable
  parts, `partials/content-type/` for the content types, `partials/hooks/` for the comment-only
  extension points that sites override, and `shortcodes/` for shortcodes.
- Read theme params through `.Site.Params` with a `default` where a missing value must not break the
  site, as the existing templates do.
- Make new optional features and third-party integrations (comments, analytics, search, external
  scripts or fonts) opt-in through params, so a site that does not enable them loads nothing new from
  third parties. Existing defaults are listed under [Legacy Exceptions](#legacy-exceptions).
  New commenting engines must meet the criteria in the README's **Comments** section.
- Do not hardcode user-visible text. Use `i18n` with a key in `v4/i18n/en.toml`, and add the key to the
  other language files. Use the English text when no translation is available and say so in the pull
  request.
- Escape user-provided values by default. Use `safeHTML`, `safeURL`, `safeJS` or similar only for values
  the site owner controls, as in the existing templates.

## Sass and JavaScript

- Compile Sass through the existing pipeline: `v4/assets/sass/theme.scss` is processed with
  `resources.ExecuteAsTemplate` and `toCSS` in `v4/layouts/partials/css.html`. Add new styles to the
  matching partial in `v4/assets/sass/` and color values as params in `theme.scss`, with a dark-mode
  (`dk*`) counterpart and a variable in `_theme-variables.scss`.
- Use the Sass module system: `@use` and `meta.load-css()` instead of `@import`, and module functions
  such as `color.adjust()` instead of global functions such as `darken()`. Component partials load the
  variables with `@use 'theme-variables' as *;` and wrap their rules in a `styles` mixin, because
  `theme.scss` includes the styles twice: with the light colors and, after assigning the `dk*` colors,
  inside `.dark-mode`.
- Bundle JavaScript through `v4/layouts/partials/js.html`. Add theme code to `v4/assets/js/`.
- Do not edit files in `v4/assets/sass/_vendor/` or `v4/assets/js/_vendor/` by hand. They are copied by
  `v4/scripts/update-node-deps.sh`; follow the **Third-party Dependencies** section of
  [`CONTRIBUTING.md`](../../CONTRIBUTING.md#third-party-dependencies).

## Legacy Exceptions

These patterns are known and intentional for now. Keep them as they are unless the task, or the issue
it implements, asks for the change:

| Pattern | Where | Reason |
| --- | --- | --- |
| `layouts/partials/` and `layouts/_default/` instead of the newer `_partials/` layout | `v4/layouts/` | Hugo still supports the older structure, and sites may override these paths. |
| Concatenated, non-module JavaScript and jQuery | `v4/assets/js/`, `js.html` | Existing behavior and vendor libraries depend on it. |
| Default avatar from Libravatar and default social-card image from Gravatar | `partials/header.html`, `_default/baseof.html` | Existing sites rely on these defaults when no custom avatar or image is set. |
| v3 theme files | repository root | Discontinued; kept for existing sites. |

## Example Site and Content

- [`v4/exampleSite/`](../../v4/exampleSite) is the starting point that users copy. Keep it generic and
  working, add every new param there with a short comment, and never put secrets, real API keys or
  personal data in it.
- Document new params and features in [`v4/README.md`](../../v4/README.md).

## Validation

Run from `v4/` unless stated otherwise, with Hugo at the minimum version or later and Dart Sass on `PATH`:

1. `npm run build-example`: the build succeeds without new errors or deprecation warnings. Compare the
   output with `master` when the change should not affect existing pages.
2. `./v4/tests/exampleSite/test-theme.sh` from the repository root: finishes with
   `Tests finished with 0 errors`. The Test Theme v4 workflow runs the same script in CI.
3. For visual changes, `npm run serve-example` and check the affected pages in light and dark mode and at
   mobile width. Say in the pull request which pages were checked.

Report the result of each check in the pull request description, including checks that did not run.
