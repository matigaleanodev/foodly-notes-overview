# Foodly Notes Platform

[Español](README.es.md)

Foodly Notes is a mobile-first recipe app. Its Angular/Ionic frontend owns favorites and shopping lists, while an AWS Lambda API handles recipe data, ingredients, translation and provider quotas.

## Repositories

- [`foodly-notes`](https://github.com/matigaleanodev/foodly-notes) — Angular/Ionic client for web and Android
- [`foodly-notes-api-cloud`](https://github.com/matigaleanodev/foodly-notes-api-cloud) — primary API on AWS CDK and Lambda
- [`foodly-notes-api`](https://github.com/matigaleanodev/foodly-notes-api) — NestJS implementation retained for recovery

## Architecture

[System overview](docs/01-overview.md) · [Flows and decisions](docs/02-architecture.md) · [Technical sources](docs/04-evidence.md)

[![System diagram](diagrams/rendered/foodly-notes-ecosystem.png)](diagrams/rendered/foodly-notes-ecosystem.html)

[Diagram sources](diagrams/README.md)
