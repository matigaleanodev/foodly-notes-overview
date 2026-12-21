# Architecture

[Español](architecture.es.md) · [Back to the overview](../README.md)

## Responsibilities

| Component | Owns | Does not own |
| --- | --- | --- |
| Client ([`foodly-notes`](https://github.com/matigaleanodev/foodly-notes)) | Screens, ES/EN interface texts, language preference, favorites and shopping list progress in Ionic Storage | Recipe data, translation of recipe content, provider access |
| API ([`foodly-notes-api-cloud`](https://github.com/matigaleanodev/foodly-notes-api-cloud)) | Recipe catalog, daily selection, search, detail, similar recipes, ingredient batches, translation, caching and quotas | User state: there are no accounts and nothing from the device is stored |

The client and the API are released independently and share one HTTP contract. The API generates its OpenAPI document from the same contracts it validates.

## Request path

1. The client calls `https://api.foodlynotes.app/api`.
2. Cloudflare proxies the host and adds an origin header. The API accepts public traffic only through that host, from Cloudflare addresses and with that header.
3. API Gateway (HTTP API) handles CORS, preflight and throttling, and routes each path to one Lambda group.
4. The Lambda group validates the input with JSON Schema and AJV, applies quotas and answers from MongoDB or from the providers.

| Lambda group | Routes |
| --- | --- |
| health | `GET /api/health` |
| catalog | `GET /api/recipes`, `GET /api/recipes/daily`, `GET /api/recipes/search` |
| detail | `GET /api/recipes/{id}`, `GET /api/recipes/{id}/similar` |
| ingredients | `POST /api/recipes/ingredients` |

Recipes are available in `en` and `es`. The [API README](https://github.com/matigaleanodev/foodly-notes-api-cloud#endpoints) documents responses and limits.

## Data and providers

- **Spoonacular** supplies recipe data. The API normalizes each record before storing or returning it.
- **Azure Translator** translates recipe content into Spanish. Translations are stored and reused.
- **MongoDB** keeps normalized recipes, daily selections, translations and hashed quota counters.
- Provider usage has global daily budgets and a daily cap per client, so one visitor cannot exhaust the shared budget. Over the limit, the API answers `429` with `Retry-After`.

## Configuration and secrets

Sensitive runtime values (database connections and provider credentials) are SecureString parameters in SSM Parameter Store. A manual workflow writes them from GitHub secrets, and each Lambda role can read only the parameters it needs. No secret is part of the code, the build artifacts or this documentation.

## Delivery

- **Client:** every merge into `main` builds the web app, deploys it to Firebase Hosting and publishes the Android bundle to Google Play from GitHub Actions.
- **API:** every merge into `main` validates and packages the two Lambda ZIPs, applies an AWS CDK change set through GitHub OIDC, checks `/api/health` and only then publishes the tag and release.

## Recovery implementation

[`foodly-notes-api`](https://github.com/matigaleanodev/foodly-notes-api) implements the same HTTP contract with NestJS and MongoDB. It does not serve production traffic and is kept as an alternative that the same clients can use.
