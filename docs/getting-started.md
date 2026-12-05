# Getting started

## 1. Create your repo from the template

On GitHub use **"Use this template" → Create a new repository** (clean repo, no history). Alternative: `git clone`, delete `.git`, `git init`.

## 2. Replace the placeholders

There are only two tokens in the whole repo:

- `{{PROJECT_NAME}}`: your project name (lowercase slug, e.g. `my-app`). Used in AWS resource names, so it must contain only lowercase letters, digits and hyphens.
- `{{AWS_REGION}}`: your AWS region (e.g. `eu-south-2`).

```bash
# macOS
grep -rl '{{PROJECT_NAME}}' . --exclude-dir=node_modules --exclude-dir=.git \
  | xargs sed -i '' 's/{{PROJECT_NAME}}/my-app/g'
grep -rl '{{AWS_REGION}}' . --exclude-dir=node_modules --exclude-dir=.git \
  | xargs sed -i '' 's/{{AWS_REGION}}/eu-south-2/g'
```

> Internal package names use the fixed `@app/*` scope and do **not** need renaming.

> **Install with `npm ci`** (or `make install`), not `npm install`. `npm ci` rebuilds `node_modules` from the lockfile, so you never end up with a half-extracted dependency (which can surface as puzzling TypeScript errors like a missing `.send()` on an AWS SDK client). Use `npm install` only when deliberately adding or upgrading a dependency.

## 3. Checklist

- [ ] `npm ci && npm run build` is green (Node 26 or later).
- [ ] `cdk bootstrap aws://<account>/<region>` in your account (once).
- [ ] `make deploy ENV=test`: first deploy (Cognito, DynamoDB, API, CloudFront).
- [ ] `make create-admin EMAIL=you@email.com PASSWORD='Temp.123!' ENV=test`: your first user.
- [ ] `make dev-env && make dev`: run the frontend locally against the real backend.
- [ ] Log in, change the password, set up TOTP MFA. The `Item` CRUD works.
- [ ] (Optional, CI/CD) create the `AWS_ROLE_FOR_GITHUB_DEPLOYMENTS` variable and the `test` / `prod` environments in your repo.
- [ ] **Start building your product** → [Build your product with AI](starter-prompt.md).
