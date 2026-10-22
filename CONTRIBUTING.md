# Contributing

These defaults apply to every repository in the organisation that does not carry its own
`CONTRIBUTING.md`. A repository's own file adds project specifics (presets, tests, translations).

## Branches

`develop` is the shared trunk and the default branch. Work happens on short-lived branches
named `feature/`, `bugfix/`, `docs/`, `chore/` or `agent/` followed by lower-case words joined
with `-`. Open a pull request against `develop`; it merges through the merge queue with a
squash. `main` holds published releases only and is moved by the release workflow.

## Before you push

Run `python3 tools/ci/precheck.py`. It runs the checks the pull request runs, in seconds:
branch name, commit text, preprocessor policy, action pinning, changelog fragment, REUSE,
formatting, and it prints what CI will build for your diff.

## Commits and pull requests

- Subject in the imperative, 72 characters or fewer; the body says why.
- Sign off each commit (`git commit -s`). The Developer Certificate of Origin applies to every
  contribution. `Signed-off-by` is the only trailer the checks accept.
- One logical change per pull request. Open it as a draft; mark it ready when `precheck.py` is clean.
- A change a user would notice adds one `changelog.d/<slug>.<type>.md` file (types: `added`,
  `changed`, `deprecated`, `removed`, `fixed`, `security`), or carries the `no-changelog` label.
  Never edit `CHANGELOG.md` directly.

## Code

Each repository documents its style in `.clang-format` and `.clang-tidy`; CI enforces both.
New files start with an SPDX header (`GPL-3.0-or-later`). Platform-specific code lives in
`src/platform/<os>/`; project code has no preprocessor conditionals on platform or compiler.

## Licence

GPL-3.0-or-later. By contributing you agree your work is licensed that way. For repositories
that ship in the Apple App Store, the repository's `CONTRIBUTING.md` states the additional
terms that apply to outside contributions.
