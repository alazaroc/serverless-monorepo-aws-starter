# Build your product with AI

The architecture is already solved. From here you only define your **business domain** and let an AI agent (Kiro, etc.) generate code following the existing patterns. `Item` + `shares` + `users` is a **reference template**: the agent must imitate that pattern, not invent a new one.

## Recommended flow

1. Open your personalized repo with your AI agent.
2. Give it the prompt below, filling in your idea and entities.
3. Have it **propose the data model and API routes first**, and review before it writes code.
4. After each batch of changes, require `npm run build` and `npm run validate` to stay green.

## Starter prompt (copy it and fill in the `<...>`)

```text
You are working on the serverless-monorepo-aws-starter. Do NOT change the architecture
or tooling; imitate the existing patterns. Mandatory reference: the example entity `Item`
(+ `shares` + `users` management).

Architecture:
- shared/  (@app/shared): shared types, constants, and zod schemas.
- backend/ (Lambda TS ESM, AWS SDK v3, zod, aws-jwt-verify): one handler per domain in
  src/handlers/, utilities in src/lib/ (ownership + shares auth, response, dynamo).
- infra/cdk/: storage-stack (DynamoDB), auth-stack (Cognito MFA), api-stack (HTTP API + ARM64
  Node 26 Lambdas), frontend-stack (S3 + CloudFront). Naming: {project}-{domain}-{env}.
- frontend/ (React 18 + Vite + Tailwind + Amplify): pages in src/pages/, client in src/lib/api.ts,
  session in src/context/AuthContext.tsx.

MY PRODUCT: <describe in 2-3 sentences what your web app does>.
DOMAIN ENTITIES: <list your entities and fields, e.g. "Project{name,status,date}, Task{...}">.
RELATIONSHIPS / OWNERSHIP: <who owns what, what is shared, what is public>.
ROLES: <e.g. ADMIN / USER, or your own>.

Tasks (in this order, asking me for OK between step 1 and 2):
1. Propose the data model (DynamoDB tables, PK/SK, GSIs) and the API routes. Wait for my approval.
2. In shared/: replace `Item` with my entities (types + constants + zod schemas).
3. In backend/src/handlers/: create the CRUD handlers following the items.ts and shares.ts pattern
   (zod validation, ownership/shares authorization, responses from lib/response).
4. In infra/cdk/: declare the tables in storage-stack.ts and the routes/Lambdas in api-stack.ts
   (with their IAM grants and GSIs, as in the example).
5. In frontend/src/pages/: create the pages using lib/api.ts and AuthContext; add routes in App.tsx.
6. Remove the `Item` example once it's no longer used.

Rules:
- Keep `npm run build` and `npm run validate` green after each batch.
- Do not add new libraries without justifying them.
- Respect the existing code style and file structure.
```

> Tip: start with ONE entity and its full-stack CRUD (shared → backend → infra → frontend), deploy it, confirm it works, and only then add the next one. Iterating vertically avoids ending up with half a backend and no UI.
