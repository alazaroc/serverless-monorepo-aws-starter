---
inclusion: always
---

# serverless-monorepo-aws-starter

Plantilla pública (MIT) de app serverless full-stack en AWS: monorepo con frontend React PWA, backend Lambda, 4 stacks CDK y auth Cognito con TOTP obligatorio. Se clona y se sustituyen dos placeholders. Detalle en [README.md](../../README.md) y [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Estructura

- `shared/` (`@app/shared`): tipos, constantes y schemas zod comunes. Debe compilarse antes de front y back (`make build-shared`).
- `frontend/` React + Vite + Tailwind + Amplify. `backend/src/` un handler por dominio (items, shares, users).
- `infra/cdk/lib/` stacks storage, auth, api, frontend. `scripts/` `deploy.sh`, `create-user.sh`, `set-password.sh`, `dev-frontend.sh`.
- `.github/workflows/pipeline.yml` lint → test → build → deploy.

## Stack (verificado en el código)

Node >=26 (CI usa 26). Lambdas `NODEJS_26_X`, arm64. CDK `aws-cdk-lib` ^2.278 y CLI ^2.1149. TypeScript ^5.4. Frontend: React ^18.2, Vite ^8, Vitest ^4, Tailwind ^3.4, `react-router-dom` ^7. Backend: Jest ^29. Región por defecto eu-south-2.

## Comandos (Makefile)

`make install`, `make validate` (la verja completa), `make quality-check` (sin tests), `make fix`, `make dev`, `make dev-env`, `make deploy` / `deploy-backend` / `deploy-frontend`, `make create-user`, `make logs-lambdas`, `make release`. Nombres con guion; no inventar targets.

## Gotchas

- Placeholders `{{PROJECT_NAME}}` y `{{AWS_REGION}}`: son los únicos de todo el repo y no se reemplazan en este repo, solo en los derivados. No sustituirlos aquí.
- El scope interno `@app/*` es fijo; no renombrar.
- El pipeline despliega en push a `main` (prod) y test solo manual por `workflow_dispatch`; ambos requieren `vars.AWS_ROLE_FOR_GITHUB_DEPLOYMENTS` (OIDC, sin secretos). Sin esa variable los jobs de deploy se omiten.
- El deploy es incremental por hash (`scripts/deploy.sh`): `FORCE_DEPLOY=true` lo fuerza. Es independiente de git.
- Es una plantilla: debe seguir siendo genérica y sin datos de ninguna app real (ni cuentas, ni dominios, ni IDs).

## Reglas

- Pre-commit: `npx lint-staged` (husky).
- Cambios en lógica de `shared` o handlers llevan test real.
- Repo público: sin nombres de cuentas, ARNs ni emails. No hacer commit ni push sin permiso explícito.
