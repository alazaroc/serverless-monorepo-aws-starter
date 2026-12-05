# Deployment and operations

Requirements: AWS CLI configured and `cdk bootstrap` run in your account and region.

## Deploy

```bash
make deploy ENV=test               # infra + frontend to test
make deploy ENV=prod               # to prod
make deploy-backend ENV=test       # CDK only
make deploy-frontend ENV=test      # frontend only (build + S3 sync + CloudFront invalidation)
FORCE_DEPLOY=true make deploy      # ignore the incremental hash cache
```

`scripts/deploy.sh` fingerprints the version-controlled files and skips any component that has not changed. The stacks deploy in this order: storage and auth, then api, then frontend.

## Users (Cognito, invite-only)

```bash
make create-admin EMAIL=you@email.com PASSWORD='Temp.123!' ENV=test
make create-user  EMAIL=x@email.com   PASSWORD='Temp.123!' ROLE=USER ENV=test
make set-password EMAIL=x@email.com   PASSWORD='New.Secure123!' ENV=test
```

On first login Cognito requires changing the password and setting up TOTP MFA.

## CI/CD

`.github/workflows/pipeline.yml` runs `lint → test → build` (including a `cdk synth` validation) on pushes to `main`, `develop` and `feature/**`, and on pull requests to `main` and `develop`.

| Deploy target | Trigger                                   |
| ------------- | ----------------------------------------- |
| `test`        | Manual only (`workflow_dispatch`, `test`) |
| `prod`        | Push to `main`, or manual run from `main` |

Both use OIDC, with no stored secrets. Configure the `AWS_ROLE_FOR_GITHUB_DEPLOYMENTS` variable (an IAM role trusting GitHub OIDC) and the `test` and `prod` environments in your repo. Until that variable is set, the deploy jobs are **skipped** (not failed), so CI stays green on a fresh clone.

## Useful commands

```bash
make help              # list all targets
make build             # build shared + backend + frontend
make validate          # quality-check (lint + css + typecheck + format) + tests
make fix               # auto-fix lint + css + formatting
make logs-lambdas ENV=test TYPE=errors
make aws-credentials   # copy AWS_ACCESS_KEY_ID/SECRET/TOKEN from the env into a profile
make release           # validate + bump version + commit + tag + push
make clean             # remove build artifacts
```
