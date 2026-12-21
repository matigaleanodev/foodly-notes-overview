<p align="center">
  <img src="assets/header.png" alt="Foodly Notes" width="100%">
</p>

# Foodly Notes Overview

<p align="center">
  <strong>A recipe notebook for web and Android: daily recipes, search, favorites and a shopping list, in English and Spanish.</strong>
</p>

<p align="center">
  <a href="https://foodly-notes.web.app">Web app</a> ·
  <a href="https://play.google.com/store/apps/details?id=io.matiasgaleano.foodlynotes">Google Play</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="README.es.md">Español</a>
</p>

This repository describes the complete Foodly Notes system. Application and infrastructure code live in the implementation repositories listed below.

## What it does

- Shows a daily selection of recipes and searches the recipe catalog.
- Opens each recipe with its ingredients, steps and similar recipes.
- Saves favorites and builds a shopping list from recipe ingredients, with items you can check off.
- Keeps favorites, the shopping list and the interface language on the device, with no account.
- Shows recipe content in English or Spanish, with a light and a dark theme.

<p align="center">
  <img src="assets/screens.jpg" alt="Foodly Notes screens: today's recipes, shopping list and dark theme" width="760">
</p>

## Repositories

| Repository | Responsibility | Stack |
| --- | --- | --- |
| [`foodly-notes`](https://github.com/matigaleanodev/foodly-notes) | Web and Android client: screens, bilingual interface, favorites and shopping list on the device | Angular · Ionic · Capacitor |
| [`foodly-notes-api-cloud`](https://github.com/matigaleanodev/foodly-notes-api-cloud) | Production API: recipes, search, ingredients, translation and provider quotas | Node.js 24 · TypeScript · AWS Lambda · AWS CDK |
| [`foodly-notes-api`](https://github.com/matigaleanodev/foodly-notes-api) | Alternative implementation of the same HTTP contract, kept for recovery | NestJS · MongoDB |

## How it fits together

<p align="center">
  <a href="https://matiasgaleano.dev/architecture/foodly-notes/en"><img src="diagrams/rendered/foodly-notes.architecture.en.svg" alt="Foodly Notes architecture: web and Android clients call Cloudflare, API Gateway and Lambda, which use MongoDB, Spoonacular, Azure Translator and SSM Parameter Store" width="100%"></a>
</p>

Both clients call one public API at `api.foodlynotes.app`. Cloudflare sits in front of API Gateway, which routes requests to four Lambda groups: health, catalog, detail and ingredients. The API is the only component that talks to Spoonacular and Azure Translator, so provider credentials, caching and quotas stay on the server. Favorites and the shopping list never leave the device.

[Flows, data and delivery](docs/architecture.md)

## Stack and infrastructure

- **Client:** Angular, Ionic and Capacitor, with Ionic Storage on the device. The web app runs on Firebase Hosting and the Android app is published on Google Play.
- **API:** Node.js 24 and strict TypeScript with Middy, JSON Schema validated by AJV and Mongoose, on API Gateway HTTP API and ARM64 Lambda.
- **Data and configuration:** MongoDB for recipes, translations, daily selections and quota counters. SSM Parameter Store for sensitive runtime configuration.
- **Providers:** Spoonacular for recipe data and Azure Translator for recipe translation.
- **Delivery:** GitHub Actions for both repositories, with AWS CDK and OIDC for the API.

The image opens the [interactive viewer](https://matiasgaleano.dev/architecture/foodly-notes/en). The diagram is generated with Archify from [its JSON source](diagrams/foodly-notes.architecture.en.json).
