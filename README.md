# hcf-workflows

Reusable GitHub Actions workflows shared by every hcfx86 project. Each repo
keeps thin wrappers in `.github/workflows/` that call these at a pinned tag;
logic that should apply everywhere lives here.

## Naming

`ci-*` workflows gate pull requests; `cd-*` workflows run after a merge. A
wrapper's file name, `name:` and job id match the reusable workflow it calls,
except `ci-validate`: every non-code repo names its PR gate that, whatever it
checks. Every gating job is called `check`, so a required status check is
`<wrapper job> / check` (e.g. `ci-title / check`). A wrapper with its own job
instead of a call names that job `ci-validate / check` to match.

## Runners

Every workflow takes a `runner` input. Public repos use GitHub-hosted
`ubuntu-latest`, which is free for them and keeps fork PRs off our hardware.
Private repos use `hcf-arc`: an ARC runner set in hcf-kube-base's `build`
namespace, one per repo, since personal accounts can't share runners. Jobs run
in the `container_image` passed in, so a toolchain is pinned in the caller.

## Workflows

| Workflow | Trigger in the wrapper | What it does |
| --- | --- | --- |
| `ci-title.yml` | `pull_request` (opened, edited, synchronize, reopened) | PR title must be `feat:`, `fix:` or `chore:` (optional scope, optional `!`). |
| `ci-build.yml` | `pull_request` | Install deps, fmt check, build, lint, test -- commands passed as inputs. Optional `actions/cache`. |
| `ci-terraform.yml` | `pull_request`, from a wrapper named `ci-validate` | `terraform fmt -check`, `init -backend=false` + `validate` in every root module, `tflint`. Never plans or applies. |
| `ci-nix.yml` | `pull_request`, from a wrapper named `ci-validate` | `nix flake check` (evaluates every nixosConfiguration, builds every check), then builds the nixosConfigurations passed in. |
| `cd-tag.yml` | `push` to `main` | Tags the next semver computed by svu from the commits since the last tag; outputs it as `tag`. |
| `cd-release.yml` | Same run, after `cd-tag.yml`, when its `tag` is non-empty | Builds the binary at the tag and uploads it to a GitHub release. |

A tag pushed with `github.token` starts no workflows, which is why the release
chains off `cd-tag.yml`'s output instead of triggering on `push: tags`.

## What each kind of repo runs

| Repo kind | Workflows | Required status checks on `main` |
| --- | --- | --- |
| Code (regate53) | `ci-title`, `ci-build`, `cd-release` (calls `cd-tag.yml`, then `cd-release.yml`) | `ci-title / check`, `ci-build / check` |
| Terraform (hcf-terraform) | `ci-title`, `ci-validate` calling `ci-terraform.yml` | `ci-title / check`, `ci-validate / check` |
| Nix (regate53-deploy, nixos-cfg) | `ci-title`, `ci-validate` calling `ci-nix.yml` | `ci-title / check`, `ci-validate / check` |
| Other (hcf-kube-base, home-assistant, renovate-config) | `ci-title`, plus a `ci-validate` of their own | `ci-title / check`, `ci-validate / check` |
| Workflows (hcf-workflows) | `self-ci` and `self-cd`, calling this repo's own workflows from the checkout | `ci-title / check`, `actionlint` |

## Versioning and releases

PRs are squash-merged, so the PR title becomes the commit that svu reads:

| Title | Next tag |
| --- | --- |
| `fix: ...` | patch |
| `feat: ...` | minor |
| `feat!: ...` / `fix!: ...` | major |
| `chore: ...` | none -- no tag, no release |

A dependency update that changes a shipped binary should be titled `fix(deps):`
so it gets released; regate53's Renovate config does this for crates, and this
repo's does it for every update, since each of its pins runs in every caller.

This repo tags itself the same way, through `self-cd.yml`. Renovate then opens
the PRs that bump the `@vX.Y.Z` in each caller.

## Wrapper examples

```yaml
name: ci-title

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions: {}

jobs:
  ci-title:
    uses: hcfx86/hcf-workflows/.github/workflows/ci-title.yml@v3.0.0
    with:
      runner: hcf-arc
```

```yaml
name: cd-release

on:
  push:
    branches: [main]

permissions: {}

jobs:
  cd-tag:
    uses: hcfx86/hcf-workflows/.github/workflows/cd-tag.yml@v3.0.0
    permissions:
      contents: write

  cd-release:
    needs: cd-tag
    if: needs.cd-tag.outputs.tag != ''
    uses: hcfx86/hcf-workflows/.github/workflows/cd-release.yml@v3.0.0
    permissions:
      contents: write
    with:
      tag: ${{ needs.cd-tag.outputs.tag }}
      # renovate-image
      container_image: "rust:1.99.1-trixie"
      build_command: cargo build --release --locked
      binary_path: target/release/myproject
```
