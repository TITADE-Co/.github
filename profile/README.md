# TITADE-Co

Organization home for Titade's products and infrastructure.

This `.github` repository hosts:

- Org-wide reusable GitHub Actions workflows (see `.github/workflows/`).
- This public profile readme.

## Reusable workflows

| Workflow | Purpose | File |
|---|---|---|
| `vercel-deploy.yml` | Deploy a repository to Vercel via the Vercel CLI, with an optional pre-deploy verify gate (typecheck / lint / build). | [`.github/workflows/vercel-deploy.yml`](./.github/workflows/vercel-deploy.yml) |

### How to call `vercel-deploy.yml`

Minimal caller (skips the verify gate):

```yaml
name: Deploy to Vercel
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  deploy:
    uses: TITADE-Co/.github/.github/workflows/vercel-deploy.yml@main
    secrets: inherit
```

Caller with verify gate enabled:

```yaml
jobs:
  deploy:
    uses: TITADE-Co/.github/.github/workflows/vercel-deploy.yml@main
    with:
      node-version: '22'
      verify-install: 'npm ci --no-audit --no-fund'
      verify-command: 'npm run check'
    secrets: inherit
```

For a monorepo with verify scoped to a subdirectory:

```yaml
jobs:
  deploy:
    uses: TITADE-Co/.github/.github/workflows/vercel-deploy.yml@main
    with:
      node-version: '22'
      verify-working-directory: 'medremind-web'
      verify-install: 'npm ci --no-audit --no-fund'
      verify-command: 'npm run lint'
    secrets: inherit
```

### Required secrets (from the caller, via `secrets: inherit`)

- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`

See the caller repo's README / `DEPLOYMENTS.md` for how these are set.
