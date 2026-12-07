---
id: running-locally
title: Running Locally
---

# Running Locally

You can run the storefront without any backend. A Saleor instance is optional and only needed for real catalog, cart, checkout and account data.

## Prerequisites

- Node.js 24 (pinned in `.nvmrc`, run `nvm use`)
- pnpm 9

## Install and start

From the repository root:

```bash
pnpm i
pnpm dev:storefront
```

The storefront runs at `http://localhost:3000`.

## What you see without configuration

With no environment variables, search, CMS pages and menus show sample data from the built-in `dummy` provider. Cart and account stay empty, and checkout is hidden. When `NEXT_PUBLIC_ENVIRONMENT=PRODUCTION`, the sample data is turned off.

## Connect Saleor (optional)

Use a free developer account at [Saleor Cloud](https://docs.saleor.io/cloud/overview), or run [Saleor locally](https://docs.saleor.io/quickstart/running-locally) with Docker. Then create an env file in one of these ways:

- Run `pnpm preflight` in a terminal. The wizard asks which providers and features you want and writes `apps/storefront/.env.local`.
- Copy the template and fill it in by hand:

  ```bash
  cp apps/storefront/.env.example apps/storefront/.env
  ```

Run `pnpm preflight --report` to see which features are on. The report and `pnpm codegen` read only `apps/storefront/.env`, so put `NEXT_PUBLIC_SALEOR_API_URL` there before you generate GraphQL types.

## Next steps

- [Storefront](/Quickstart/storefront): full setup and deployment
- [Environment variables](/Quickstart/environment-variables): every variable and its default
