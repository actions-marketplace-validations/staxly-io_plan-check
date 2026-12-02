# Staxly plan check (GitHub Action)

Check a Terraform plan for known security problems (checked against CIS) before it is applied.
One step replaces three: install Node, install the CLI, run it.

```yaml
- uses: staxly-io/plan-check@v1
  with:
    plan-json: plan.json        # from `terraform show -json tfplan > plan.json`
    fail-on: high
```

Or give it the binary plan and let it run `terraform show -json` (Terraform must be on the runner):

```yaml
- uses: hashicorp/setup-terraform@v3
- run: terraform plan -out tfplan
  working-directory: infra
- uses: staxly-io/plan-check@v1
  with:
    working-directory: infra
    plan-file: tfplan
    fail-on: high
    scanner: trivy
```

Findings appear as annotations on the pull request. The evidence file is uploaded as a workflow
artifact even when the check fails, and a short summary is written to the job summary.

## Offline by default

With no `api-key` nothing is sent anywhere: no login, no network call to Staxly, the plan never leaves
the runner. To also record the verdict in your Staxly evidence ledger (never the plan), pass your own
key from a repository secret:

```yaml
    api-key: ${{ secrets.STAXLY_API_KEY }}
```

The Action holds no secret of its own.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `working-directory` | `.` | Where the plan lives. |
| `plan-json` | | Path to `terraform show -json` output. |
| `plan-file` | | Path to a binary plan; the Action converts it. Used when `plan-json` is empty. |
| `fail-on` | `high` | Fail at this severity or above: critical, high, medium, low, info. |
| `scanner` | `none` | `trivy` adds a breadth scan for resource types Staxly has no policy for. |
| `plan-checks` | `warn` | `block` also fails on Staxly live checks; `off` skips them. |
| `all-controls` | `false` | Evaluate every compiled policy, not only enforced controls. |
| `format` | `github` | `github` (annotations), `text` or `json`. |
| `api-key` | | Your Staxly API key (secret). Empty means fully offline. |
| `api-url` | | Staxly API address, only with `api-key`. |
| `environment-id` | | Attach evidence to a Staxly environment, only with `api-key`. |
| `cli-package` | `staxly-cli@0.1.2` | The pinned CLI release. Not `latest`: a check that changes without a release of ours cannot be reproduced. |
| `node-version` | `22` | Node.js to install. |
| `upload-evidence` | `true` | Upload the evidence file, also on failure. |
| `evidence-artifact-name` | `staxly-plan-check-evidence` | Artifact name. |

## Outputs

`result` (passed, failed, error), `exit-code`, `evidence-path`.

## Exit codes

| Code | Meaning | Job |
|---|---|---|
| 0 | No finding at or above `fail-on`. | Green |
| 1 | Findings at or above `fail-on`. | Red |
| 2 | The check could not run (bad plan, missing Terraform, scanner unavailable). Never reported as a pass. | Red |

## Notes

Staxly contributes evidence to your audits; it does not certify compliance.
