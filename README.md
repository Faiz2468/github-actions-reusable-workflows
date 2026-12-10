# github-actions-reusable-workflows

Reusable GitHub Actions workflows shared across my projects, so CI logic lives in one place and each repo only declares what it needs.

## Workflows

| Workflow | Purpose |
| --- | --- |
| `terraform-ci.yml` | Terraform format check, init, validate and optional `terraform test` runs |
| `container-build-scan-push.yml` | Build a Docker image, scan it with Trivy, then push to GHCR only if the scan passes |
| `terraform-docs-check.yml` | Fail CI when a module README is out of date with its terraform-docs output |

## Usage

### terraform-ci

```yaml
jobs:
  terraform:
    uses: Faiz2468/github-actions-reusable-workflows/.github/workflows/terraform-ci.yml@main
    with:
      working-directory: terraform/environments/dev
      fmt-directory: terraform
      terraform-version: "~> 1.10"
      test-directories: |
        terraform/modules/networking
        terraform/modules/compute
```

| Input | Default | Description |
| --- | --- | --- |
| `working-directory` | `.` | Configuration to init and validate |
| `fmt-directory` | `.` | Directory checked recursively with `terraform fmt` |
| `terraform-version` | `1.7.5` | Version or constraint |
| `test-directories` | empty | Newline-separated module directories to run `terraform test` in |

### container-build-scan-push

```yaml
jobs:
  image:
    uses: Faiz2468/github-actions-reusable-workflows/.github/workflows/container-build-scan-push.yml@main
    permissions:
      contents: read
      packages: write
    with:
      image-name: ghcr.io/faiz2468/my-app
      context: ./app
      dockerfile: app/Dockerfile
      push: ${{ github.event_name == 'push' }}
```

| Input | Default | Description |
| --- | --- | --- |
| `image-name` | `ghcr.io/<owner>/<repo>` | Full image name |
| `context` | `.` | Docker build context |
| `dockerfile` | `Dockerfile` | Dockerfile path, relative to the repo root (not the context) |
| `severity` | `HIGH,CRITICAL` | Trivy severities that fail the run (fixable only) |
| `push` | `true` | Push to GHCR after a clean scan |

### terraform-docs-check

```yaml
jobs:
  docs:
    uses: Faiz2468/github-actions-reusable-workflows/.github/workflows/terraform-docs-check.yml@main
    with:
      module-directories: |
        terraform/modules/networking
        terraform/modules/compute
```

| Input | Default | Description |
| --- | --- | --- |
| `module-directories` | required | Newline-separated module directories to check |
| `config-file` | `.terraform-docs.yml` | terraform-docs config, relative to the repo root |
| `terraform-docs-version` | `0.19.0` | terraform-docs release to install |

## Design notes

- The image is built locally and scanned before it is pushed, so a vulnerable image never reaches the registry.
- The Trivy action is pinned to `0.35.0`, a release the maintainers confirmed as safe after the March 2026 tag-hijacking incident.
- Callers reference `@main` for simplicity; a production setup would pin a release tag or commit SHA.

## Used by

- [aws-three-tier-terraform](https://github.com/Faiz2468/aws-three-tier-terraform) (`terraform-ci`)
- [loki-grafana-logging](https://github.com/Faiz2468/loki-grafana-logging) (`container-build-scan-push`)