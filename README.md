<div align="center">

# Serverless Monorepo AWS Starter

**A starter for a full-stack serverless web app on AWS.** Cognito sign-in with mandatory TOTP MFA, four CDK stacks and a GitHub Actions pipeline that deploys through OIDC with no stored secrets. Clone it, replace two placeholders, deploy.

🧩 [Use this template](https://github.com/alazaroc/serverless-monorepo-aws-starter/generate) · 🚀 [Getting started](docs/getting-started.md) · 🤖 [Build with AI](docs/starter-prompt.md)

[![CI/CD Pipeline](https://github.com/alazaroc/serverless-monorepo-aws-starter/actions/workflows/pipeline.yml/badge.svg)](https://github.com/alazaroc/serverless-monorepo-aws-starter/actions/workflows/pipeline.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Node](https://img.shields.io/badge/node-%E2%89%A526-brightgreen)
![AWS Serverless](https://img.shields.io/badge/AWS-serverless-FF9900?logo=amazonaws&logoColor=white)
![AWS CDK](https://img.shields.io/badge/IaC-AWS%20CDK-232F3E?logo=amazonaws&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Built with Kiro](https://img.shields.io/badge/built%20with-Kiro-5A3FFF)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

> The skeleton is _commodity_: boring, stable, rarely touched. The value lives in the product you build on top. Because all your apps share the same structure, jumping between them and maintaining them is trivial.

## Try it

Click **[Use this template](https://github.com/alazaroc/serverless-monorepo-aws-starter/generate)**, replace `{{PROJECT_NAME}}` and `{{AWS_REGION}}`, and run `make deploy`. The full walkthrough is in [Getting started](docs/getting-started.md).

## What makes it different

Wiring up the scaffolding of a serverless app (auth with MFA, IaC, CI/CD, deploys, PWA, conventions) takes days or weeks before you write a line of your product. Here it is already done:

- **Real authentication**: Cognito with mandatory TOTP MFA, roles, and a complete login flow (change password, reset, TOTP setup). Not a _hello world_.
- **Infrastructure as code**: 4 CDK stacks (DynamoDB, Cognito, API Gateway HTTP API + ARM64 Lambdas, CloudFront + private S3 with OAC and security headers), reproducible across `test` and `prod`.
- **CI/CD**: GitHub Actions with OIDC (no stored secrets): `lint → test → build`, deploy to `prod` on push to `main`, `test` on demand.
- **Incremental deploys**: only redeploys what changed (hash-based fingerprint).
- **PWA frontend**: React + Vite + Tailwind, installable, with a controlled update prompt and iOS safe-area support.
- **Conventions and quality**: monorepo with shared types, ESLint/Prettier, husky, tests, and a domain pattern (ownership + sharing) ready to copy.

## How it works

![Serverless Monorepo AWS Starter architecture](docs/architecture/architecture.png)

Editable source: [architecture.drawio](docs/architecture/architecture.drawio).

- The browser loads the PWA from **CloudFront**, which reads a private **S3** bucket through OAC and adds security headers with a CloudFront Function.
- Users sign in against **Cognito** (Amplify); every API call carries the JWT, which API Gateway validates with a native authorizer.
- One **Lambda** per domain (`items`, `shares`, `users`) on Node.js 26 and ARM64, with `zod` validation and `aws-jwt-verify`.
- **DynamoDB** holds 3 on-demand tables (`users`, `items`, `shares`) with point-in-time recovery.
- The `Item` entity (+ `shares`, `users`) is a **generic example** of per-user ownership, read/write sharing, CRUD and validation. Replace it with your domain.

## Built on AWS

| Layer    | Technology                                                                                               |
| -------- | -------------------------------------------------------------------------------------------------------- |
| Frontend | React 18, Vite 8, TypeScript, Tailwind 3.4, `vite-plugin-pwa`, AWS Amplify, `react-router-dom` v7        |
| Backend  | Lambda (Node.js 26, ARM64), TypeScript ESM, AWS SDK v3, `zod` 4, `aws-jwt-verify`                        |
| Infra    | AWS CDK (`aws-cdk-lib` ^2.278): `storage`, `auth`, `api`, `frontend` stacks. Default region `eu-south-2` |
| Shared   | `@app/shared` workspace: types, constants and zod schemas used by front and back                         |
| Tooling  | Makefile, hash-based incremental deploy, GitHub Actions (OIDC), husky + lint-staged, ESLint 9, Prettier  |

```
.
├── shared/             # @app/shared: types, constants, zod schemas
├── frontend/           # React SPA (Vite + Tailwind + PWA + Amplify)
├── backend/            # Lambda handlers per domain (items, shares, users)
├── infra/cdk/          # CDK: storage + auth + api + frontend stacks
├── scripts/            # deploy.sh, create-user.sh, set-password.sh, dev-frontend.sh
├── docs/               # guides and architecture diagram
└── Makefile            # unified command interface
```

## Run it yourself

```bash
npm ci && npm run build   # Node 26 or later
make deploy ENV=test      # needs AWS credentials and `cdk bootstrap`
make create-admin EMAIL=you@email.com PASSWORD='Temp.123!' ENV=test
make dev-env && make dev  # frontend locally against the real backend
make validate             # lint + typecheck + format + tests
```

## Documentation

| Guide                                           | What it covers                                         |
| ----------------------------------------------- | ------------------------------------------------------ |
| [Getting started](docs/getting-started.md)      | Placeholders, install, first-deploy checklist          |
| [Deployment and operations](docs/deployment.md) | Deploy commands, users, CI/CD, useful `make` targets   |
| [Build with AI](docs/starter-prompt.md)         | Prompt and flow to replace `Item` with your own domain |
| [CONTRIBUTING](CONTRIBUTING.md)                 | How to contribute                                      |
| [SECURITY](SECURITY.md)                         | How to report a vulnerability                          |

## What it is not

It is a **skeleton**, not a product or a framework. It ships one generic example domain, no business logic, no UI kit and no multi-tenant billing. Changes that add product features are out of scope; the starter should stay boring and stable.

## License

MIT. See [LICENSE](LICENSE).
