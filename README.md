# hcf-workflows

Reusable Forgejo Actions workflows shared by every hcf-zone project. Each repo
keeps thin wrappers in `.forgejo/workflows/` that call these at a pinned tag;
logic that should apply everywhere lives here.

## Naming

`ci-*` workflows gate pull requests; `cd-*` workflows run after a merge. A
wrapper's file name and `name:` match the reusable workflow it calls, except
`ci-validate`: every non-code repo names its PR gate that, whatever it
checks. Every gating job is called `check`. A required status check is the
wrapper's `name:` plus the job, so branch rules differ by at most one line.

## Workflows

| Workflow | Trigger in the wrapper | What it does |
| --- | --- | --- |
| `ci-title.yml` | `pull_request` (opened, edited, synchronize, reopened) | PR title must be `feat:`, `fix:` or `chore:` (optional scope, optional `!`). |
| `ci-build.yml` | `pull_request` | Install deps, fmt check, build, lint, test -- commands passed as inputs. |
| `ci-terraform.yml` | `pull_request`, from a wrapper named `ci-validate` | `terraform fmt -check`, `init -backend=false` + `validate` in every root module, `tflint`. Never plans or applies. |
| `ci-nix.yml` | `pull_request`, from a wrapper named `ci-validate` | `nix flake check` (evaluates every nixosConfiguration, builds every check), then builds the nixosConfigurations passed in. |
| `cd-tag.yml` | `push` to `main` | Tags the next semver computed by svu from the commits since the last tag. |
| `cd-release.yml` | `push` of `v*` tags | Builds the binary at the tag and uploads it to a Forgejo release. |

## What each kind of repo runs

| Repo kind | Workflows | Required status checks on `main` |
| --- | --- | --- |
| Code (regate53) | `ci-title`, `ci-build`, `cd-tag`, `cd-release` | `ci-title / check (pull_request)`, `ci-build / check (pull_request)` |
| Terraform (hcf-terraform) | `ci-title`, `ci-validate` calling `ci-terraform.yml` | `ci-title / check (pull_request)`, `ci-validate / check (pull_request)` |
| Nix (regate53-deploy, nixos-cfg) | `ci-title`, `ci-validate` calling `ci-nix.yml` | `ci-title / check (pull_request)`, `ci-validate / check (pull_request)` |
| Other (hcf-kube-base, renovate-config) | `ci-title`, plus a `ci-validate` of their own | `ci-title / check (pull_request)`, `ci-validate / check (pull_request)` |
| Workflows (hcf-workflows) | `ci-title` and `cd-tag`, triggered directly, no wrappers | `ci-title / check (pull_request)` |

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

This repo tags itself the same way: `cd-tag.yml` also runs on its own pushes to
`main`. Renovate then opens the PRs that bump the `@vX.Y.Z` in each caller.

## Wrapper example

```yaml
name: ci-title

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

jobs:
  call:
    uses: hcf-zone/hcf-workflows/.forgejo/workflows/ci-title.yml@v2.0.0
```
