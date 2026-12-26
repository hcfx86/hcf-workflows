# hcf-workflows

Reusable GitHub Actions workflows for the hcfx86 repos. Each repo keeps thin
wrappers in `.github/workflows/` that call these at a pinned tag.

| Workflow | What it does |
| --- | --- |
| `ci-title.yml` | PR title must be `feat:`, `fix:` or `chore:` (optional scope, optional `!`) |
| `ci-build.yml` | Install deps, fmt check, build, lint, test: commands passed as inputs |
| `ci-terraform.yml` | `terraform fmt -check`, `validate` in every root module (directories with a lockfile), `tflint` |
| `ci-nix.yml` | `nix flake check`, then builds the nixosConfigurations passed in |
| `cd-tag.yml` | Tags the next semver from the commits since the last tag; outputs it as `tag` |
| `cd-release.yml` | Builds the binary at `tag` and uploads it to a GitHub release |

Every workflow takes a `runner` (`ubuntu-latest` by default, `hcf-arc` for the
self-hosted runners) and jobs run in a `container_image` the caller pins. A
tag pushed with `github.token` starts no workflows, so `cd-release` runs in the
same workflow as `cd-tag`, off its output.

**Checks.** Every gating job is `check`, and each wrapper's job is named after
the wrapper (`ci-title`, `ci-build`, or `ci-validate` for a repo's other PR
gate), so required checks read `ci-title / check`.

**Versions.** PRs are squash-merged, so the PR title is the commit svu reads:
`fix:` tags a patch, `feat:` a minor, `!` a major, `chore:` nothing. This repo
tags itself the same way (`self-cd.yml`) and tests its own workflows on every
PR (`self-ci.yml`, with actionlint).

```yaml
name: ci-title

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions: {}

jobs:
  ci-title:
    uses: hcfx86/hcf-workflows/.github/workflows/ci-title.yml@v3.0.1
```
