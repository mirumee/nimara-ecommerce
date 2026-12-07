---
id: stripe-integration
title: Stripe Integration
---

# Stripe Integration in Nimara

Nimara supports Stripe integration via a Saleor App. The Nimara Stripe App lives in `apps/stripe`: a **TypeScript** [Hono](https://hono.dev) server with a Vite-built React configuration screen. It deploys to Vercel (`BUILD_TARGET=vercel`) or to AWS Lambda (`BUILD_TARGET=node`).

It supports:

- Stripe Payment Intents, including cancellation and refunds requested from Saleor
- One Stripe configuration per installation, with optional per-channel overrides
- Stored payment methods
- Automatic Stripe webhook setup when the keys are saved

### Prerequisites

Before proceeding, ensure you have:

- Access to your **Stripe account** (with API keys)
- Access to your **Saleor Dashboard**
- Access to your **Vercel account** — needed only to _deploy_ to Vercel or to store
  settings in Vercel Edge Config. Running the app locally with `CONFIG_PROVIDER=file`
  does not require one; see [App Settings Storage](#app-settings-storage).

### Set Environment Variables

Copy `apps/stripe/.env.example` to `apps/stripe/.env` as a starting point (run this
from the repo root):

```bash
cp apps/stripe/.env.example apps/stripe/.env
```

:::note
Your **Stripe keys are not set here.** They are entered in the app's configuration
screen _after_ installation (see [Provide Stripe Keys](#provide-stripe-keys)) and
persisted through the configured store (see [App Settings Storage](#app-settings-storage)).
:::

For local development against your own Saleor Cloud, set at least:

```properties
BUILD_TARGET=vercel
ENVIRONMENT=LOCAL
CONFIG_PROVIDER=file
ALLOWED_DOMAINS=*
```

**`BUILD_TARGET`**

- **Description**: How the app is built and how it serves its client assets: `vercel` or `node` (AWS Lambda behind CloudFront). Required, including on a developer machine. It has no default; an unset, empty, or unknown value fails the build.
- **Example**: `vercel`

**`ENVIRONMENT`**

- **Description**: Environment name. Required, no default. It prefixes the app id in the manifest (`<ENVIRONMENT>.stripe`) and, with `CONFIG_PROVIDER=edge`, the Edge Config item key.
- **Example**: `LOCAL`, `STAGING`, `PRODUCTION`

**`ALLOWED_DOMAINS`**

- **Description**: Comma separated list of Saleor domains allowed to install the app. `*` acts as a wildcard, so a whole Saleor Cloud space can be allowed with one entry. While unset, **every** installation is refused.
- **Example**: `nimara-*.eu.saleor.cloud,demo.nimara.store`. A bare `*` allows any Saleor and belongs in local development only.

**`CONFIG_PROVIDER`**

- **Description**: Where the app persists its settings. `file` writes them to a local JSON file; `edge` uses Vercel Edge Config. Defaults to `edge`.
- **Example**: `file`

**`CONFIG_KEY`**

- **Description**: Name of the stored configuration. With `CONFIG_PROVIDER=edge` the Edge Config item key is `<ENVIRONMENT>-<CONFIG_KEY>`. With `CONFIG_PROVIDER=file` the settings are written to `.<CONFIG_KEY>.json` in the directory the app runs from.
- **Default**: `nimara-config`

**`BASE_PATH`**

- **Description**: Path prefix the app is served under, for example `/stripe` behind a gateway. Empty means the root.

**`VERCEL_TEAM_ID`**

- **Description**: The unique identifier of your Vercel team account. Required only when `CONFIG_PROVIDER=edge`.
- **How to get it**: Vercel Dashboard → **Settings** → **General** → copy the **Team ID**.

**`VERCEL_ACCESS_TOKEN`**

- **Description**: Personal Vercel API token used to read and write the Edge Config. Required only when `CONFIG_PROVIDER=edge`.
- **How to get it**: Vercel Dashboard → click your avatar and select **Account Settings** → select **Tokens** → **Create Token**.

**`VERCEL_EDGE_CONFIG_ID`**

- **Description**: ID of the Edge Config database where dynamic settings are stored. Required only when `CONFIG_PROVIDER=edge`.
- **How to get it**: Vercel Dashboard → open your project → **Storage** → click **Create Database** → select an **Edge Config** → copy its ID.

The app does not read a Saleor API URL from its environment. It is multi-tenant: every Saleor allowed by `ALLOWED_DOMAINS` installs it, and the app keys each installation by its Saleor domain. The optional `VITE_SALEOR_API_URL` and `VITE_SALEOR_APP_TOKEN` variables serve only the local configuration screen; see the [app README](https://github.com/mirumee/nimara-ecommerce/blob/main/apps/stripe/README.md#local-config-ui).

### App Settings Storage

The app stores, per installed Saleor, the Saleor auth token and the Stripe
configuration. `CONFIG_PROVIDER` selects where:

| Provider | Backing store      | Use for                                                  |
| -------- | ------------------ | -------------------------------------------------------- |
| `file`   | Local JSON file    | Local development. No Vercel account required.           |
| `edge`   | Vercel Edge Config | Any deployment. Default when `CONFIG_PROVIDER` is unset. |

:::warning
Do not deploy with `CONFIG_PROVIDER=file`. A serverless filesystem is ephemeral and
is not shared between instances, so installations would be lost between requests.
The local file holds Stripe secret keys: keep it out of version control.
:::

### Running the App Locally

Saleor pushes the payment webhooks to the app, so it has to be reachable over the
public internet — your Saleor Cloud cannot call `localhost:4000`. Start the dev
server and expose it with a tunnel:

```bash
pnpm dev:stripe
# then, in another shell, point any tunnel of your choice
# (cloudflared, ngrok, untun, …) at port 4000
```

Install the app from the tunnel's URL, and keep the tunnel running while you test:
Saleor stores the app's URL at installation time, so a new tunnel URL means
reinstalling the app.

### Configure the Nimara Storefront

To enable checkout, point the storefront at the installed app (see
`apps/storefront/.env.example`). In your Nimara storefront, update the **.env** with:

```properties
# Must match the app id from the Stripe app's manifest: `<ENVIRONMENT>.stripe`.
NEXT_PUBLIC_PAYMENT_APP_ID=LOCAL.stripe
```

:::note
The storefront holds no Stripe key. The app reports the publishable key for the
channel being paid in with every payment or card-saving session it opens, so
per-channel Stripe accounts work without rebuilding the storefront.
:::

:::note
The app id is built as `<ENVIRONMENT>.stripe` (the `stripe` part is the Stripe
app's package name). So the `LOCAL` prefix changes with the app's `ENVIRONMENT`
variable — e.g. `STAGING.stripe`, `PRODUCTION.stripe`.
:::

### Deploy the App

Deploy the app to Vercel using the Vercel CLI or dashboard, with `BUILD_TARGET=vercel`
and `CONFIG_PROVIDER=edge`. The app's `vercel.json` selects Vercel's Hono framework preset.

Once deployed, your app's manifest will be available at:

```
https://<your-app-domain>/api/saleor/manifest
```

### Install the App in Saleor

You can install the app via the manifest URL:

- From the Saleor Dashboard → **Extensions** → click **Add Extension** → select **Install From Manifest**.

The app requests `HANDLE_PAYMENTS` and `MANAGE_USERS`. It needs `MANAGE_USERS`
for [stored payment methods](https://docs.saleor.io/developer/payments/stored-payments):
it reads the customer a payment event belongs to and keeps the Saleor user ↔
Stripe customer mapping in the user's private metadata.

### Provide Stripe Keys

Once the app is installed, open it from the Saleor Dashboard, pick a **default
channel**, and enter your Stripe **secret** (`sk_...`) and **publishable**
(`pk_...`) keys on it. Every other channel uses those keys.

A channel that must settle through a different Stripe account gets an
**override** with its own key pair. An override replaces both keys, so a channel
never mixes keys from two accounts.

:::note
The Stripe webhooks are installed automatically when the keys are saved —
you do not need to configure them manually in Stripe. The app creates one
webhook endpoint per Stripe account, not per channel, and reuses it while the
secret key stays the same.
:::

After the keys are saved, make sure the storefront's `NEXT_PUBLIC_PAYMENT_APP_ID`
is set (see [Configure the Nimara Storefront](#configure-the-nimara-storefront))
and restart it.

:::note
For build targets, the local configuration screen, and the app's architecture, see
the [Nimara Stripe App README](https://github.com/mirumee/nimara-ecommerce/blob/main/apps/stripe/README.md).
:::
