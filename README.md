# Asomatic Forge

[![Forge CI](https://github.com/narongdetpyou-ux/asomatic-forge/actions/workflows/main.yml/badge.svg)](https://github.com/narongdetpyou-ux/asomatic-forge/actions/workflows/main.yml)

An agent harness project for [Physical-Engineering’s Last Exam](https://ple-bench.com/competition). Repository setup is underway. No benchmark scores have been measured.

## Development

Use a feature branch and review Forge CI before merging. CI runs on pull requests, pushes to main and manual dispatch. The checkout uses the public repository URL. If visibility changes, review authentication first.

CI checks Python syntax outside artifacts, rejects symlinks and common credential filenames, checks the 95 MiB per-artifact limit and runs standard-library unittest discovery when tests/ exists. Keep credentials, raw inputs and local caches outside Git. The filename check cannot detect embedded secrets.

## Competition readiness

- Verify commit format before submission. This repository uses SHA-256 (64 hex digits). The [Kaggle instructions](https://www.kaggle.com/competitions/physical-engineerings-last-exam) request 40 digits. Resolve this with the organizers or prepare a compatible submission repository. Never truncate a SHA-256 identifier.
- Choose a license and implement the harness using the [submission guide](https://ple-bench.com/competition/guide).
- Record model, judge, budget, failures and code revision for each run. Separate development scores from hidden evaluation.
- Use the [official kit](https://github.com/google-research/ple) to check the build and validate generated artifacts for all 29 public tasks. Forge CI does not perform this evaluation.
