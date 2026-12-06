# Scripts

Scripts, shell profiles, and settings Ryan Spletzer collected for various terminals, shells, and IDEs.
Most of the content dates from 2016 to 2023 and is kept for reference.

## Layout

- `src/Bash/`: setup scripts and profiles for Ubuntu 16.04, WSL, and macOS.
- `src/PowerShell/`: cmdlets, Lability lab configurations, and profiles.

## Checks

CI runs two linters; run them locally before pushing.

```bash
npx --yes markdownlint-cli2 "**/*.md"
actionlint
```

## Contribution policy

This repository is closed to outside contributions.
`.github/workflows/close-outside-contributions.yml` is an unmodified copy of the repo-baseline template;
do not edit it here.

## House-rule exceptions

- No `shellcheck` or `PSScriptAnalyzer` job in CI (2026-12-06):
  the scripts are legacy reference material,
  and linting them would mean rewriting code that is no longer run.
