---
type: "QA Note"
title: "Open Documentation Questions"
description: "Places where the code and the documented intent disagree and no owner decided which one is right; documentation describes the code until a decision is made."
tags:
  - "qa"
  - "documentation"
  - "open-questions"
created: "2026-12-08T00:00:00+00:00"
---

## Content

Nimara documentation describes what the code does. Where the code differs from an earlier intent,
or two applications behave differently without a recorded reason, the difference is listed here
until an owner decides it. Each entry gives the current state, where it is documented, and the
decision that is needed. Known security defects are reported outside the repository and are not
listed here.

## Product and architecture

### D1. Empty allowlist of Saleor domains

- **Current state:** the marketplace accepts registration from any Saleor domain when
  `ALLOWED_SALEOR_DOMAINS` is empty. The Stripe payment application and the app template refuse
  every domain when `ALLOWED_DOMAINS` is empty.
- **Documented in:** `docs/06-Advanced/01-Marketplace.md`, `apps/stripe/README.md`,
  `templates/app/README.md`,
  [Stripe Payment Application](../product/integrations/INT-0005%20Stripe%20Payment%20Application.md).
- **Decision needed:** one default for all applications, or a recorded reason for the difference.

### D2. Generated GraphQL inside applications

- **Current state:** `src/graphql/generated/` is used in the marketplace and the storefront. The
  agent rules `layer-boundary-reviewer` and `nextjs-app-engineer` forbid it.
- **Documented in:** `apps/marketplace/CLAUDE.md`, `packages/codegen/CLAUDE.md`,
  `.claude/agents/layer-boundary-reviewer.md`, `.claude/agents/nextjs-app-engineer.md`.
- **Decision needed:** allow it in the agent rules, or move the generated code.

### D3. `PAYMENT_SERVICE` provider selection

- **Current state:** no code reads `PAYMENT_SERVICE`. Imports fix the payment provider. Search and
  CMS are the only providers selected by configuration.
- **Documented in:** `apps/docs/adr/0001-integration-provider-architecture.md` (status Accepted).
- **Decision needed:** implement the selection, or mark the ADR as not implemented.

### D4. `qa-testing` agent

- **Current state:** the agent describes Playwright, tells the agent to run `/pre-ship`, and
  overlaps with `unit-test-engineer` and `e2e-test-engineer`. CodeceptJS is the only end-to-end
  engine, as
  [ADR-0003](../tech/ADR/ADR-0003%20CodeceptJS%20Is%20The%20End-To-End%20Test%20Engine.md)
  records.
- **Documented in:** `.claude/agents/qa-testing.md`.
- **Decision needed:** update the agent, or remove it.

### D5. Cookie consent requirements

- **Current state:** the cookie banner and Consent Mode v2 exist in the storefront.
  [PRD-003](../prd/PRD-003%20Cookie%20Consent.md) still has status `analyzing`, and
  [PRD-002](../prd/PRD-002%20User%20Reviews.md) has open questions.
- **Documented in:** PRD-003, PRD-002, `README.md`.
- **Decision needed:** the product owner sets the PRD status and scope.

### D7. `foundation` imports higher layers

- **Current state:** `.claude/rules/architecture.md` allows `foundation` to depend only on
  `domain`. In the code, `packages/foundation` imports `@nimara/ui` (form components),
  `@nimara/i18n` (navigation), and `@nimara/infrastructure` (address).
- **Documented in:** `.claude/rules/architecture.md`, `.claude/skills/project-guidelines/SKILL.md`.
- **Decision needed:** widen the rule to match the code, or move those modules to `features`.

## Configuration (D6)

### Stripe `CONFIG_FILE_PATH`

- **Current state:** the application does not read it. The on-disk store names its file from
  `CONFIG_KEY`.
- **Documented in:** `apps/stripe/README.md`, `apps/stripe/.env.example`, `apps/stripe/turbo.json`,
  [ADR-0002](../tech/ADR/ADR-0002%20Payment%20Application%20Configuration%20Storage%20Is%20Selectable.md).
- **Decision needed:** implement the variable, or remove it from the documentation and ADR-0002.

### `NEXT_PUBLIC_ENVIRONMENT` in the Stripe task graph

- **Current state:** `apps/stripe/turbo.json` lists `NEXT_PUBLIC_ENVIRONMENT`. The application
  reads `ENVIRONMENT`.
- **Documented in:** `apps/stripe/turbo.json`.
- **Decision needed:** remove it from `turbo.json`, or record why it stays.

### `skills-lock.json`

- **Current state:** the file locks a `simple-english` skill. The repository has `simple-english`
  only as an output style.
- **Documented in:** `skills-lock.json`.
- **Decision needed:** remove the lock entry, or add the skill.

### LocalStack port 4566

- **Current state:** `docker-compose.yml` and `apps/marketplace/docker-compose.yml` both bind port
  4566, so they cannot run at the same time.
- **Documented in:** both compose files.
- **Decision needed:** one shared definition, or different ports.

### Storefront `.env.local` and `.env`

- **Current state:** the `pnpm preflight` wizard writes `apps/storefront/.env.local` by default.
  The preflight report and codegen read `apps/storefront/.env`.
- **Documented in:** `docs/04-Quickstart/02-Storefront.md`, `README.md`.
- **Decision needed:** one file name for all tools.

## Related Notes

[Quality & Testing (MOC)](Quality%20%26%20Testing%20%28MOC%29.md)
[Stripe Payment Application](../product/integrations/INT-0005%20Stripe%20Payment%20Application.md)
[ADR MOC](../tech/ADR/ADR%20MOC.md)
