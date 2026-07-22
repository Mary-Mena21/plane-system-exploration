# Phase: conventions — `api` service

## Automated linting tools found

### Ruff

- **Tool:** [Ruff](https://docs.astral.sh/ruff/) `0.9.7` (pinned in `apps/api/requirements/local.txt:5`; installed unpinned via `pip install ruff` in CI)
- **Command to run it:** `ruff check apps/api` (CI additionally passes `--fix`: `ruff check --fix apps/api`)
- **Configuration file:** `apps/api/pyproject.toml`, under `[tool.ruff]` and its sub-tables (`[tool.ruff.lint]`, `[tool.ruff.format]`, `[tool.ruff.lint.pep8-naming]`, `[tool.ruff.lint.mccabe]`, `[tool.ruff.lint.isort]`, `[tool.ruff.lint.flake8-tidy-imports]`, `[tool.ruff.lint.pycodestyle]`, `[tool.ruff.lint.pydocstyle]`, `[tool.ruff.lint.pylint]`)
- **Rule categories enforced:** Only `select = ["E", "F"]` is actually active — **pycodestyle (`E`)** (e.g. `E402` module-level import not at top of file) and **Pyflakes (`F`)** (e.g. `F401` unused import, `F811` redefinition). `ignore = []` — nothing is explicitly suppressed at the top level.
  - `line-length = 120`, `indent-width = 4`, double-quote string style, auto line endings (via `[tool.ruff.format]`, Black-compatible formatter settings).
  - `fixable = ["ALL"]` — every enabled rule that has an autofix may be corrected with `--fix`.
  - Per-file ignores: `tests/*` skips `E402`, `F401`, `F811`; every `__init__.py` skips `F401` (unused re-exports are expected there).
  - `dummy-variable-rgx` allows underscore-prefixed unused variables to pass without an `F841` warning.
- **Rules explicitly disabled and what they'd flag:** none disabled globally (`ignore = []`), but see the surprising finding below — several plugin sub-tables are configured yet **not enabled**, so their rules never fire.

## Linting

- **Tool:** Ruff `0.9.7` (a combined linter + formatter, replacing the historical Flake8/isort/Black/pylint stack for this codebase).
- **Config files:** `apps/api/pyproject.toml` — all Ruff settings live under `[tool.ruff]`.
- **Rules in force:** Only `E` (pycodestyle) and `F` (Pyflakes) codes are selected. Configured-but-inert sub-tables include `pep8-naming` (naming conventions, e.g. `N801` class-name casing), `mccabe` (`max-complexity = 10`, cyclomatic complexity via `C90` codes), `isort` (import ordering/grouping via `I` codes), `flake8-tidy-imports` (`TID` — bans relative imports from parent packages), `pydocstyle` (Google-style docstrings via `D` codes), and `pylint`-style limits (`max-args = 8`, `max-statements = 50`, via `PL` codes) — **none of these codes are in `select`, so none of this configuration is currently enforced.** This looks like scaffolding for rules the team intends to turn on later.
- **Severity levels:** Ruff has no separate warn/error split by default — every matched rule is reported as a lint violation (exit code 1 if any remain). There is no `--exit-zero` flag used, so any unfixed `E`/`F` violation fails the check. Warnings are not distinguished from errors in this setup; there is no "warnings as errors" escalation because there's only one severity tier here.
- **When it runs:** **CI only**, via `.github/workflows/pull-request-build-lint-api.yml` — triggered on PRs targeting `preview` that touch `apps/api/**`, and only once the PR is out of draft and has a requested reviewer. It is **not** run in the local pre-commit hook: `.husky/pre-commit` only runs `pnpm lint-staged`, and the root `package.json`'s `lint-staged` config only covers JS/TS/CSS/MD files (via `oxfmt`/`oxlint`) — Python files are untouched locally unless a developer's editor is configured to run Ruff itself.
- **Consequences of non-compliance:** The `Lint API` GitHub Actions job fails, which blocks the PR's checks from passing (advisory to reviewers/branch protection, not a local commit/push blocker). Nothing prevents committing or pushing non-compliant Python code locally — the only enforcement point is the CI check on the PR.
- **Where to learn more:** [Ruff documentation](https://docs.astral.sh/ruff/) and the [Ruff rule index](https://docs.astral.sh/ruff/rules/) (look up a code like `E402` or `F401` directly in that index); run `ruff check --show-settings apps/api` to see the fully resolved configuration, or `ruff rule <CODE>` for a specific rule's explanation.

## Most surprising finding

Several Ruff plugin configuration blocks (`pep8-naming`, `mccabe`, `isort`, `flake8-tidy-imports`, `pydocstyle`, `pylint`) are fully configured in `pyproject.toml` but have **no effect**, because `[tool.ruff.lint].select` only includes `E` and `F`. A developer skimming the config would reasonably assume naming conventions, import ordering, docstring style, and complexity limits are all enforced — none of them currently are.
