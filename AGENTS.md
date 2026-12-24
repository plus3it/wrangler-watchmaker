# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

wrangler-watchmaker manages the public S3 bucket content that Watchmaker uses in its default configuration, such as the installers and yum repository definitions listed in `dev/` and `release/`. It is a set of Terragrunt configurations with a `dev` pipeline (`dev/`) and a `release` pipeline (`release/`). The Terraform code comes from `plus3it/terraform-aws-wrangler` and `plus3it/salt-reposync`, pinned by `ref=` in each `terragrunt.hcl`, and from `release/bucket-list/main.tf`.

This repository is not a reusable module, so the conventions for Plus3 IT's Terraform module repositories (README table generation, mockstack tests) do not apply. `.github/workflows/deploy.yml` applies the configurations to real AWS resources.

### What not to run

These targets run `terragrunt` against real AWS and need AWS credentials. Do not run them:

- `make deploy/dev` and `make deploy/release`: they run `apply -auto-approve`, then `aws cloudfront create-invalidation`.
- `make plan/release`: despite the name, it also runs `apply -auto-approve` for `release/bucket-list`.
- `make plan/dev`: it only plans, but it reads remote state and the AWS account.

A person runs these, or `.github/workflows/deploy.yml` does. List any such step in your final report.

### Checks you can run

- `make lint`: the tardigrade-ci lint targets.
- `make help`: lists the targets.

### Files

- `dev/files-repo/` — Terragrunt configuration; `uri_map` in `terraform.tfvars` maps source URIs to bucket paths
- `dev/salt-repo/` — Terragrunt configuration using `plus3it/salt-reposync`; `repos` in `terraform.tfvars` sets the Salt versions; depends on `../files-repo`
- `release/bucket-list/` — local Terraform module (`main.tf`) that lists the objects in the dev bucket (`DEV_BUCKET`)
- `release/copy-bucket/` — builds its `uri_map` from the objects listed by `bucket-list`
- `release/salt-yum-defs/` — uses the `modules/defs` module of `plus3it/salt-reposync`; `repos` in `terraform.tfvars` sets the Salt versions
- `migrations.tf` (in `dev/salt-repo/` and `release/salt-yum-defs/`) — `moved` and `removed` blocks for earlier resource addresses
- `terragrunt-root.hcl` — shared S3 remote-state backend, configured from `WRANGLER_BUCKET`, `WRANGLER_DDB_TABLE`, and `AWS_DEFAULT_REGION`
- `Pipfile` and `requirements.txt` — `requirements.txt` installs `pipenv`; the `Pipfile` packages are used through `pipenv run` in the make targets

### Testing

There are no tests an agent can run: no workflow or make target tests this repository, and the plan and deploy targets need AWS. Run `make lint`. On pull requests, `deploy.yml` also runs `make plan/dev` in CI.

### CI/CD

- `.github/workflows/lint.yml` ("Run lint and static analysis checks"): on `pull_request`, calls `plus3it/actions-workflows/.github/workflows/lint.yml`, pinned to a commit. That workflow runs `make docker/run target=lint` and `actionlint`.
- `.github/workflows/deploy.yml` ("Validate, deploy, and release"): runs on `workflow_dispatch`, on `pull_request` and `push` to `master`, and when a release is `released`. The `deploy` job installs the tools, assumes an AWS role (OIDC), then:
  - On `pull_request`: runs `make plan/dev`.
  - On `push` to `master` and `workflow_dispatch`: runs `make deploy/dev`, then `make plan/release`.
  - On a `released` release: runs `make deploy/release`, using the release bucket, repository, and distribution variables.
- The `release` job in `deploy.yml` runs after `deploy`, on `push` to `master` and `workflow_dispatch` only. It calls `plus3it/actions-workflows/.github/workflows/release.yml`, pinned to a commit, with `mockstacktest-enable: false`.

### Releases

`.bumpversion.cfg` sets `commit = True` and `tag = False`, lists no extra files, and the repository has no `CHANGELOG.md`. Skip the changelog step in "Before you finish". Run `make bumpversion/patch` (or `minor` or `major`); it commits the version change and does not tag.

When a version bump reaches `master`, the `release` job in `deploy.yml` runs after the `deploy` job. It compares `current_version` in `.bumpversion.cfg` with the latest git tag, and if they differ it creates a GitHub release and a tag named exactly the version (for example `1.4.3`, with no `v`), with generated release notes. Creating the release (`released`) then triggers `deploy.yml` again, which runs `make deploy/release`.
