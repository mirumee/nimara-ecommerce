---
type: "Operational Record"
title: "Stripe Payment Application Installation and Key Rotation"
description: "Runbook for installing the TypeScript Stripe payment application, configuring channel keys, rotating its Stripe webhooks, and verifying standard checkout."
tags:
  - "operations"
  - "payments"
  - "stripe"
  - "saleor-app"
  - "key-rotation"
created: "2026-07-21T00:00:00+00:00"
status: "active"
owner: "payments-engineering"
kind: "runbook"
relations:
  implementations:
    - "[Saleor Stored Payment Methods](../tech/implementation/IMP-0001%20Saleor%20Stored%20Payment%20Methods.md)"
    - "[Stripe Payment Application Multi-Tenancy](../tech/implementation/IMP-0002%20Stripe%20Payment%20Application%20Multi-Tenancy.md)"
    - "[Payment Application Configuration Storage Selection](../tech/implementation/IMP-0003%20Payment%20Application%20Configuration%20Storage%20Selection.md)"
  product_records:
    - "[Guided Storefront Checkout](../product/capabilities/CAP-0003%20Guided%20Storefront%20Checkout.md)"
    - "[Cart to Confirmed Order](../product/flows/FLOW-0001%20Cart%20to%20Confirmed%20Order.md)"
    - "[Stripe Payment Application](../product/integrations/INT-0005%20Stripe%20Payment%20Application.md)"
---

# Trigger

Use this runbook when deploying and installing the repository's TypeScript Stripe application,
adding a Saleor channel, changing Stripe public or secret keys, recovering missing Stripe webhook
subscriptions for standard storefront checkout, or reinstalling the application after its
requested permissions change.

# Preconditions

- Use separate Stripe test and live credentials and confirm which mode the Saleor environment and
  channel should use.
- No deployment-wide channel setting is required. Each installation chooses its own default channel
  in the configuration screen, so installations whose channel-slug conventions differ are each
  configurable. Only a Saleor with no channels at all has nothing to configure.
- Deploy `apps/stripe` at a stable HTTPS origin. Localhost can serve the application but the code
  deliberately skips Stripe webhook installation for local origins.
- Set `BUILD_TARGET` on every environment that builds the application, a developer machine
  included. It selects how the client bundle reaches the browser, is accepted only as `node` or
  `vercel`, and has no default: unset, empty, and unknown all throw and fail the build at its first
  step. It is read while the build configuration module loads rather than inside a build step, so
  the development server refuses to start the same way. A Vercel deployment sets
  `BUILD_TARGET=vercel`, which bakes the built assets into the server bundle, because that platform
  serves from its CDN only files that exist before the build command runs and ships into the
  function only what it can trace through imports. Under `node` the assets stay files for
  S3/CloudFront. It is declared in the application's Turbo build inputs, so a build produced under
  one target is not reused for the other, and a configuration screen that loads blank with a failed
  request for its client bundle is the first sign of a deployment built under the wrong one.
- The Vercel project builds through the application's own `vercel.json`, which selects the Hono
  framework preset and the workspace build command. That preset locates the deployable entrypoint
  by finding a file that itself imports Hono; the repository ships one at the application root that
  mounts the built server bundle. Confirm the deployed project resolves its framework and build
  command from that committed file rather than from an overriding dashboard setting.
- Set `BASE_PATH` to the path prefix the application is served under, or leave it empty to serve at
  the origin root. A prefix is one or more `/segment` pairs, as in `/stripe`. A bare `/`, a
  trailing slash, a missing leading slash, and an empty leading segment are each refused as the
  configuration loads, with a message naming the shape to use, so a mistyped prefix stops the
  deployment at startup instead of publishing addresses that never answer.
- Every address the application hands out carries `BASE_PATH`: the registration URL, the
  application URL, each advertised webhook target, and the endpoint registered with Stripe. Saleor
  and Stripe each record those addresses when they are given them, so changing the prefix
  afterwards strands an existing installation on addresses that no longer answer. Recovering means
  reinstalling and saving the channel configuration again, so fix the prefix before the first
  installation.
- `SENTRY_DSN` is optional and turns on runtime error reporting when set. Uploading source maps at
  build time additionally needs the Sentry authentication, organisation, and project values, and
  happens only when all three are present.
- Set `ALLOWED_DOMAINS` to the Saleor domains this deployment serves, as a comma-separated list
  where `*` is a wildcard, for example `nimara-*.eu.saleor.cloud,demo.nimara.store`. It has no
  default and the application fails closed: with it unset, every installation and every webhook is
  refused, including installations that already exist. Set it before deploying, not after.
- Configure `ENVIRONMENT` and a stable `CONFIG_KEY`, and leave `CONFIG_PROVIDER` at its default
  `edge` so the deployment stores configuration in the hosted Edge Config. That selection requires
  the Vercel team, access, and Edge Config database values; the runtime schema demands all three
  whenever `edge` is selected and fails at startup naming the one that is missing.
- `ENVIRONMENT` is required and has no default. It is not a label: it prefixes the application ID
  the manifest advertises, and it prefixes the key the hosted store is read from and written to.
  Changing it on a running deployment therefore offers Saleor a different application and points the
  deployment at a different stored map, so every existing installation reads as absent while the
  application starts and serves normally. Fix it before the first installation and treat it as
  immutable afterwards; a genuine change means reinstalling and reconfiguring every installation.
- Never set `CONFIG_PROVIDER=file` on a deployment. That backend keeps the configuration of every
  installation in a JSON file next to the application and exists for developer machines only. On a
  serverless deployment the filesystem is per-instance and does not survive, so installations appear
  to succeed and then vanish, and the file would hold installation tokens and provider secret keys
  as readable text. The application does not refuse the selection.
- Do not configure a Saleor API URL for the running application. It no longer reads one: each
  request names its own Saleor domain, and `NEXT_PUBLIC_SALEOR_API_URL` now only feeds code
  generation.
- The application persists installation tokens, channel keys, webhook IDs, and webhook secrets in the
  selected storage backend, keyed by Saleor domain. One deployment serves many Saleor installations,
  and all of them share a single stored value regardless of which backend holds it.
- Confirm access to the Saleor Extensions UI, the Stripe webhook dashboard, Vercel logs, and a
  low-risk checkout in the target channel.
- Record the current application ID, channel configuration, webhook endpoint IDs, and previous key
  identifiers before rotating anything. Never record secret values in the wiki or an incident log.

# Procedure

1. Verify `GET /api/saleor/manifest` returns the expected application ID, version, the
   `HANDLE_PAYMENTS` and `MANAGE_USERS` permissions, registration URL, application URL, and all
   advertised synchronous transaction and stored-payment-method webhooks.
2. Install the application from that manifest in the intended Saleor environment. Registration
   stores the installation token and application ID for the Saleor domain and refreshes signing
   keys. A domain outside `ALLOWED_DOMAINS` is refused with a message naming the domain, or naming
   the `ALLOWED_DOMAINS` setting itself when nothing is allowlisted; correct the setting and
   redeploy before retrying, because it is read at startup.
3. Compare the granted permissions of an existing installation against the manifest. Saleor grants
   permissions at install time and does not widen them when a manifest changes, so an installation
   that predates the stored-payment-method contract holds only `HANDLE_PAYMENTS` and silently
   returns no saved methods. Reinstall it to pick up `MANAGE_USERS`, then reconfigure the keys,
   because reinstallation issues a new installation token and application ID.
4. Open the installed application from Saleor so its signed application context can load the
   configuration form. Choose the default channel, then enter the Stripe public and secret key on
   it. Every other
   channel inherits them; give a channel an override only when it must settle through a different
   Stripe account, and note that an override replaces both keys rather than merging them.
5. Save once. The save action verifies the Saleor JWT, resolves each channel's Stripe account, and
   reconciles webhook endpoints against the secret keys now in use: an endpoint survives while its
   key is still configured, a newly configured key gets one, and a key no longer used has its
   endpoint removed. The endpoint count therefore follows Stripe accounts rather than channels, and
   editing one channel does not interrupt the others. Endpoints belonging to another Saleor domain
   are left alone, so two installations may share one Stripe account. Avoid saving configuration
   for two installations at the same moment: all installations share one stored value and the later
   write wins.
6. Set the storefront's `NEXT_PUBLIC_PAYMENT_APP_ID` to the installed application ID. The storefront
   holds no Stripe key: it receives the publishable key from gateway initialization. Rebuild and
   deploy the storefront because the public application ID is build-time configuration.
7. During key rotation, keep the prior credentials available until a new webhook endpoint and a
   successful test transaction are verified. Rotate one environment at a time; never mix test and
   live keys across the public and secret halves. Rotating the shared keys rotates every inheriting
   channel at once, so rotate on an override first when only one channel is meant to move.
8. The configuration screen returns secrets masked. Enter a secret key only to change it; leaving
   the field blank keeps the stored key, so a save that touches only the publishable key does not
   disturb the account or its endpoint.

# Verification

- Reload the embedded configuration and confirm the default channel holds the keys, every other
  channel reports that it inherits them, and each override names the channel intended to differ.
- In Stripe, verify exactly one intended endpoint per account and environment at
  `/api/stripe/webhooks/{saleor-domain}`, with the PaymentIntent and refund events selected by the
  app. Channels resolving to the same secret key share that endpoint; a leftover endpoint addressed
  per channel belongs to a release before this one and should be retired.
- Run a low-value test checkout. Verify gateway initialization returns the public key, transaction
  initialization creates a PaymentIntent, the Stripe event is accepted, Saleor transaction state
  advances, and the storefront reaches a real order confirmation.
- Confirm invalid Saleor and Stripe signatures are rejected and that logs contain the Saleor domain,
  channel, event type, and provider reference without exposing secrets.
- On a deployment serving more than one Saleor installation, confirm each installation still resolves
  its own channel keys and that a configuration save for one leaves the other's channel keys and
  Stripe endpoints untouched.
- As a signed-in customer, add a card from the account area and confirm it appears in the saved
  list and at checkout. An empty list after a successful save usually means the installation was
  never granted `MANAGE_USERS`.
- On an environment upgraded from a storefront-owned Stripe integration, expect existing customers
  to have no saved cards at all and to be issued a new provider customer on their next payment or
  card save. This is the intended upgrade behaviour, not an incident: the old mapping lived in
  shopper-writable metadata and is deliberately not honoured. Tell support in advance that carried
  over shoppers re-enter their card once.

# Escalation

- Saving configuration is not atomic. The action first removes the endpoints of secret keys that
  are no longer used, then installs endpoints for newly added keys, and persists the stored
  configuration only after that webhook work. Endpoints of keys that stay in use are not touched.
  If installation fails, stop checkout traffic, inspect Stripe and Vercel state, and restore a
  known-good channel configuration rather than repeatedly saving blind.
- A secret-key change to another Stripe account cannot remove endpoints from the former account;
  inspect and retire those endpoints explicitly after the new account is verified.
- Endpoints registered before the endpoint address changed still point at the per-channel address
  and answer 404. Saving configuration once per installation replaces them. Until that is done the
  provider retries and transaction reports do not arrive, so plan the re-save with the release
  rather than after an incident.
- Two installations sharing one Stripe account each receive the other's events, and each
  acknowledges what is not addressed to it. Deliveries recorded as succeeded on both endpoints are
  therefore expected, and are not evidence of double processing.
- Roll back a rotation by restoring still-valid prior keys through the signed application form,
  saving once, and verifying the newly re-created endpoint before re-enabling checkout. If the old
  secret has already been revoked, issue a fresh key pair instead of restoring it.
- Cancellation and refund requests from Saleor call Stripe directly: the application cancels the
  PaymentIntent or creates a Stripe Refund. If a refund stays pending, its final state arrives
  through the refund webhook. Check the Stripe dashboard before you repeat a refund.
- A build that stops at its first step naming `BUILD_TARGET` and the two values it accepts is an
  unset or mistyped setting on the building environment, not an application fault. A Vercel build
  that instead fails while resolving an entrypoint, reporting that none imports Hono, means the
  framework preset found no such file at the application root. That file is committed, so read it
  as an incomplete checkout, a changed root directory, or an overridden build command rather than a
  missing configuration value.
- An endpoint registered by a release that built the Stripe address from the request origin alone
  omits `BASE_PATH` and answers 404, so no transaction report arrives even though installation and
  channel configuration both reported success. Only a deployment served under a prefix was ever
  affected, and the manifest addresses of the same release carried the prefix correctly, so Saleor
  looks healthy while Stripe does not. Every address is now derived from one prefix-carrying value,
  so a current release cannot reintroduce the split. Compare the endpoint recorded in Stripe
  against the address the deployment actually serves before concluding that a secret key or signing
  secret is wrong; saving the channel configuration once replaces the stale endpoint, because
  cleanup matches on the application, environment, and Saleor domain rather than on the address.
- A deployment that refuses every installation and webhook at once is normally an unset or
  mistyped `ALLOWED_DOMAINS`, not a Saleor or Stripe fault. Check it before touching keys or
  reinstalling, and remember a wildcard pattern must cover the whole domain, including its region
  segment.
- Rolling the application back to a release that predates multi-installation support is safe only
  while exactly one Saleor installation exists. With two or more installed, the stored configuration
  cannot be read by the older code; remove the additional installations from the stored value first,
  or roll forward instead.
- Installations that succeed and are then repeatedly missing, with no configuration to load and no
  rejected write in the logs, indicate a deployment running the on-disk backend. Confirm
  `CONFIG_PROVIDER`, move it back to `edge` with the Vercel values in place, and reinstall and
  reconfigure every affected installation: nothing written to the ephemeral filesystem is
  recoverable, including the installation tokens and webhook secrets.
- A rejected read or write against the hosted store, reported as a forbidden response while the
  application starts normally, is a Vercel access, team, or database mismatch rather than a Saleor or
  Stripe fault. All three values must belong to the same Vercel team as the Edge Config they name.
- Escalate missing configuration state in the hosted store, cross-channel webhook delivery, mixed
  live/test mode, or any rotation that leaves both old and new endpoints active unexpectedly.
