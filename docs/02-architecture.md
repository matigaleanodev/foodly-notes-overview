# Architecture

[Español](02-architecture.es.md) · [System diagram](../README.md#architecture)

## Client state

Angular and Ionic provide the web interface, and Capacitor packages the Android app. Favorites, shopping lists and interface translations belong to the client. Recipe search, details and ingredients come from the API.

## Recipe API

API Gateway HTTP API routes to Lambda groups for health, catalog, detail and ingredients. The backend normalizes recipe records from Spoonacular and uses Azure Translator for recipe content. MongoDB stores recipe data, caches and shared provider budgets. SSM Parameter Store supplies sensitive runtime configuration. Provider credentials stay within the API boundary.

## Recovery

The primary API uses AWS CDK and Lambda. The NestJS implementation preserves the client-facing contract as a recovery option. The client and API can be released independently while they preserve that contract.
