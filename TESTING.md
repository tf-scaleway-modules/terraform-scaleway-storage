# Testing

This module ships with a hermetic test suite using Terraform's native `.tftest.hcl` framework plus end-to-end validation of the example modules.

## What is tested

| File                    | What it covers                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------- |
| `tests/main.tftest.hcl` | Variable validations, count expansion in `locals.tf`, project/region/zone, tags, object lock, outputs |
| `tests/examples.tftest.hcl` | Example parity: the module calls of `examples/` create the expected buckets, ACLs, website configuration, objects, volumes and snapshots, with the keys their outputs reference; also object lock, volume zones and tags |
| `examples/minimal/`     | Smoke test: a single bucket configuration validates and plans cleanly                   |
| `examples/complete/`    | Integration target: every feature wired together (Object + Block storage)               |

The `tests/` suite uses `mock_provider` blocks so it runs without Scaleway credentials. The example modules require credentials only when run against a real account.

## Prerequisites

Tools are pinned in `mise.toml`:

```bash
mise install
```

Provides: `opentofu 1.13.10`, `terraform 1.17.2`, `terraform-docs 0.22.0`, `tflint 0.62.0`, `pre-commit 4.6`.

## Running the tests

### Native `terraform test`

```bash
# All test files in tests/
terraform init
terraform test

# Single file
terraform test -filter=tests/main.tftest.hcl

# Verbose output
terraform test -verbose
```

`tofu test` works identically.

### Examples — validate only (no credentials needed)

```bash
cd examples/minimal
terraform init -backend=false
terraform validate

cd ../complete
terraform init -backend=false
terraform validate
```

### Examples — full plan (requires credentials)

```bash
export SCW_ACCESS_KEY=...
export SCW_SECRET_KEY=...
export TF_VAR_project_id=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx   # optional

cd examples/complete
terraform init
terraform plan
```

## Pre-commit checks

`pre-commit` runs the formatting, docs, and lint hooks before every commit:

```bash
pre-commit install
pre-commit run -a
```

Hooks executed (configured in `.pre-commit-config.yaml`):

- `terraform_fmt` — canonical formatting
- `terraform_docs` — refresh README.md `BEGIN_TF_DOCS` block
- `terraform_tflint` — preset `recommended` plus the rules in `.tflint.hcl`

## CI

GitHub Actions (`.github/workflows/ci.yml`) runs these validation jobs on every pull request and push to `main`:

1. **Pre-commit** — full pre-commit run
2. **OpenTofu Validate** — `tofu init -backend=false`, `tofu validate`, `tofu fmt -check -recursive`, `tofu test`
3. **TFLint** — `tflint --recursive` with `.tflint.hcl`

The workflow also runs **OSV Scanner**, **Terraform Validate**, **Validate Examples**, **Trivy** and **OpenSpec** (`openspec validate --all --strict`) jobs. The jobs are defined in the [shared workflows](https://github.com/tf-scaleway-modules/.github#shared-workflows). On semver tags (`v*.*.*`), `release.yml` checks that `CHANGELOG.md` is up to date with `git-cliff` and creates the GitHub release. Tag a release with:

```bash
git tag v1.2.3
git push origin v1.2.3
```

Pull request titles must follow Conventional Commits (`pr-title.yml`); pull requests are squash-merged into `main`.

## Adding a test

Tests should be plan-only and use mocks unless they're explicitly integration tests. Pattern:

```hcl
mock_provider "scaleway" {
  # Computed values asserted in outputs need a mock default
  mock_resource "scaleway_object_bucket" {
    defaults = {
      endpoint     = "https://acme.s3.fr-par.scw.cloud"
      api_endpoint = "https://s3.fr-par.scw.cloud"
    }
  }
}

run "my_new_check" {
  command = plan

  variables {
    # ... module inputs ...
  }

  assert {
    condition     = local.expanded_buckets["data-1"].name == "expected"
    error_message = "explain what broke"
  }
}
```

For validation-rejection tests, use `expect_failures = [var.<name>]` instead of `assert`.
