# AGENTS.md — Jellyfisher App for Splunk

Repository-specific instructions for coding agents

## Commands

Run commands from the repository root. Prefer existing `make` targets and use `make help` to see the current supported workflows

- Run `make package` to create the app tarball in `dist/`.
- After packaging, run `make run` to start the Docker development environment. The target skips startup if `docker-compose.yml` is absent.
- After changing `docs/`, run `make docs-build` to generate the static documentation site and review the output for errors.

## Testing

- Run the app package checks with `make test` using Python 3.13.
- If a target prints a skip message, report that no tests ran.

## Documentation

- Document user-facing additions, changes, and removals in `docs/`, including dashboards, visualizations, and configuration options:
    - Update the existing section in `docs/readme.md` or the relevant page under `docs/`.
    - Add a dedicated section when none covers the topic.
- If `docs/readme.md` exists:
    - Preserve its "Getting Started", "Usage", and "Versions Supported" sections.
    - Follow its guidance on filling each section and subsection.
- For an updated or removed dependency:
    - Update affected guides and links.
    - Update the "Upgrade" section in `docs/readme.md`. Create it if it is missing.
    - Explain what happens to existing Splunk knowledge objects and settings during the upgrade and what actions users need to take.
- Document how to diagnose Splunk knowledge objects-specific failures in a dedicated "Troubleshooting" section.


## Git Workflow

- Commit messages: follow [Conventional Commits](https://www.conventionalcommits.org/) (feat:, fix:, chore:, docs:, etc.).
- Pre-commit hooks must pass before committing. Run `pre-commit run --all-files` to check.

## Code Style

- Use the hooks configured in `.pre-commit-config.yaml`; do not copy tool versions or hook inventories into this file.
- Do not modify `.pre-commit-config.yaml` or files it explicitly references as hook configuration.
- Files selected by a hook for validation, linting, formatting, or scanning may be edited as part of the task. Run the configured hooks, fix failures caused by your changes, and report unrelated failures.
- New and updated unit tests must use pytest. Do not introduce new `unittest.TestCase`-based tests.

## Boundaries

- Do not edit the root `Makefile`.
- `globalConfig.json` drives UCC-generated UI and input configuration; rebuild after changing it.
- Do not edit or commit files under `output/`.
- Do not commit, print, or expose values from `.env`, keys, OAuth credentials or credential-bearing environment variables.
- Do not edit `website/`, `README.md`, or `.github/` in this app repository.
- Never skip pre-commit hooks, or route around by adding `// eslint-disable`, `# noqa`, or equivalent suppressions to silence a rule you would otherwise want to disable in config.
- Never introduce a nested or lower-precedence override file (e.g. a new `eslint.config.mjs` in a subdirectory, or an eslintConfig key in `package.json`).