<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Contributing to Bilberry Hugo Theme](#contributing-to-bilberry-hugo-theme)
  - [Prerequisites](#prerequisites)
  - [Third-party Dependencies](#third-party-dependencies)
  - [Example Site](#example-site)
  - [Tests](#tests)
  - [Upgrading Hugo](#upgrading-hugo)
  - [Submitting Changes](#submitting-changes)
  - [AI-Assisted Development](#ai-assisted-development)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Contributing to Bilberry Hugo Theme

Thank you for your interest in improving the Bilberry Hugo theme! This guide explains how to set up
a local development environment, work with the theme's dependencies and example site, run the tests,
and submit your changes.

The theme's source code lives in the [`v4`](v4) folder; run all commands below from that folder
unless stated otherwise.

## Prerequisites

- **Hugo** (version >= 0.171.2 **extended**), see this installation [guide](https://gohugo.io/getting-started/installing/).
  The `npm` scripts described below use the Hugo binary installed by the `hugo-extended` package, so a
  separate Hugo installation is needed only to run `hugo` directly, for example, the theme tests.
- **Dart Sass**, required by Hugo to compile the theme's Sass files, see this installation
  [guide](https://gohugo.io/functions/css/sass/#dart-sass). Hugo 0.171.2 no longer includes LibSass, so the
  site build fails with `Dart Sass not found` if Dart Sass is not on your `PATH`.
- **Git**, see this installation [guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
- **Go** (version >= 1.25.7), see this installation [guide](https://go.dev/doc/install).
- **Node.js** (version >= v23.6.1) with **npm** (version >= 10.9.2), see this
  installation [guide](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).

## Third-party Dependencies

Third-party dependencies are managed using `npm` and listed in the `devDependencies` block of the
[`v4/package.json`](v4/package.json) file.

- To install or update dependencies, adjust the version numbers in the `devDependencies` block if needed
  and execute the following command:

  ```bash
  npm run update-deps
  ```

  The command installs the `node_modules` and copies the vendor CSS and JavaScript files into the
  `v4/assets/sass/_vendor` and `v4/assets/js/_vendor` folders.

- To add a new dependency:
  1. Add it to the `devDependencies` block and execute the `npm run update-deps` command.
  2. Locate the new dependency's CSS and JavaScript files in the `v4/node_modules` folder.
  3. Update the `v4/scripts/update-node-deps.sh` script to copy those files to the `v4/assets/sass/_vendor`
     and `v4/assets/js/_vendor` folders, respectively, and execute the `npm run update-deps` command again.
  4. Include the copied files in the `v4/assets/sass/theme.scss` and `v4/layouts/partials/js.html` files so that
     Hugo Pipes picks them up.
  5. Commit the changes, including the updated vendor files.

## Example Site

- To build the example site, execute the `npm run build-example` command. Then, examine the content of
  the `v4/tests/local/exampleSite/public` folder.

- To run the example site, execute the `npm run serve-example` command. The example site will be available
  at http://localhost:1313/.

- To stop all instances of the Hugo server running in your local development environment, execute the
  `npm run stop-hugo` command.

Both commands recreate the example site in the `v4/tests/local` folder from [`v4/exampleSite`](v4/exampleSite),
so any local changes made to `v4/tests/local` are overwritten.

## Tests

The [Test Theme v4](.github/workflows/test-theme-v4.yml) GitHub Actions workflow runs on every push and pull
request that changes files in the `v4` folder. It builds a test site with the theme, checks the generated
content and verifies that repeated builds produce identical output.

To run the same tests locally, make sure that Hugo and Dart Sass are on your `PATH` and execute the following
command from the repository root:

```bash
./v4/tests/exampleSite/test-theme.sh
```

The script finishes with `Tests finished with 0 errors` and exits with a non-zero status if any check fails.

## Upgrading Hugo

When upgrading the Hugo version used by the theme, update it consistently in the following places:

- the `hugo-extended` version in [`v4/package.json`](v4/package.json), followed by `npm run update-deps`;
- the minimum version in `module.hugoVersion.min` of [`v4/config.toml`](v4/config.toml);
- the `hugo-version` setting in the [`test-theme-v4.yml`](.github/workflows/test-theme-v4.yml) and
  [`update-demo-page.yml`](.github/workflows/update-demo-page.yml) workflows;
- the Hugo version badge and the requirements in [`v4/README.md`](v4/README.md), the prerequisites in this guide,
  and, for changes that require action from users, the [migration guide](v4/v4-migration-guide.md).

Then build and test the example site to catch removed or deprecated Hugo features, which Hugo reports as
`ERROR deprecated` or `WARN deprecated` messages.

## Submitting Changes

1. Fork the repository and create a branch from `master`.
2. Make your changes in the `v4` folder and update the documentation if the change affects users.
3. Build the example site and run the tests as described above.
4. Write commit messages following [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/),
   for example, `fix: rss literal in footer` or `feat: update taxonomy templates`.
5. Open a pull request against `master`, describe the change and how you tested it, and make sure the
   Test Theme v4 workflow passes.

If you want to integrate a new commenting engine, check the criteria listed in the
[Comments](v4/README.md#comments) section of the README first.

For questions and ideas, see the [Support and Discussions](v4/README.md#support-and-discussions) section of the README.

## AI-Assisted Development

You may use AI coding agents, such as Claude Code or Codex, to contribute to this repository. You remain
responsible for every change you submit: review the generated code, run the checks described above and
make sure your pull request describes the change and its validation accurately.

The repository contains instructions that AI agents load automatically. They apply only to work done
with AI; contributors who do not use AI can ignore them.

- [`AGENTS.md`](AGENTS.md): the entry point for AI agents. Codex reads it directly, and Claude Code
  imports it through [`CLAUDE.md`](CLAUDE.md).
- [`ai/rules/`](ai/rules): the rules agents follow, for Git (branches, commits, pull requests and
  merges) and for Hugo development in `v4`, including the legacy patterns that must stay as they are.
- [`ai/templates/`](ai/templates): templates for issue specifications, pull request descriptions and
  pull request reviews.
- [`ai/skills/`](ai/skills): the `ticket-specification`, `pr-description` and `pr-review` workflows
  that use these templates. [`.claude/skills/`](.claude/skills) and [`.agents/skills/`](.agents/skills)
  contain thin adapters that make them available in Claude Code and Codex.

Ask your agent, for example, to "draft the description for this pull request" or to "review pull
request #123"; it uses the matching skill and template. The instructions tell the agent to ask for
your approval before it commits, pushes, or changes anything on GitHub, but they cannot enforce it:
check what your agent is allowed to do in its own settings.

When you change these instructions, keep `AGENTS.md`, the rules, the templates, the skills and both sets
of adapters consistent, and keep the adapters' `name` and `description` identical to the skill's.
