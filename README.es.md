<p align="center">
  <img src="assets/header.png" alt="Foodly Notes" width="100%">
</p>

# Foodly Notes · Visión general

<p align="center">
  <strong>Un recetario para web y Android: recetas del día, búsqueda, favoritos y lista de compras, en español e inglés.</strong>
</p>

<p align="center">
  <a href="https://foodly-notes.web.app">App web</a> ·
  <a href="https://play.google.com/store/apps/details?id=io.matiasgaleano.foodlynotes">Google Play</a> ·
  <a href="docs/architecture.es.md">Arquitectura</a> ·
  <a href="README.md">English</a>
</p>

Este repositorio describe el sistema completo de Foodly Notes. El código de la aplicación y de la infraestructura vive en los repositorios de implementación que figuran más abajo.

## Qué hace

- Muestra una selección diaria de recetas y permite buscar en el catálogo.
- Abre cada receta con sus ingredientes, pasos y recetas similares.
- Guarda favoritos y arma una lista de compras con los ingredientes de las recetas, para ir marcando lo que ya tenés.
- Conserva favoritos, lista de compras e idioma de la interfaz en el dispositivo, sin cuenta de usuario.
- Muestra el contenido de las recetas en español o en inglés, con tema claro y oscuro.

<p align="center">
  <img src="assets/screens.jpg" alt="Pantallas de Foodly Notes: recetas del día, lista de compras y tema oscuro" width="760">
</p>

## Repositorios

| Repositorio | Responsabilidad | Stack |
| --- | --- | --- |
| [`foodly-notes`](https://github.com/matigaleanodev/foodly-notes) | Cliente web y Android: pantallas, interfaz bilingüe, favoritos y lista de compras en el dispositivo | Angular · Ionic · Capacitor |
| [`foodly-notes-api-cloud`](https://github.com/matigaleanodev/foodly-notes-api-cloud) | API de producción: recetas, búsqueda, ingredientes, traducción y cuotas de proveedores | Node.js 24 · TypeScript · AWS Lambda · AWS CDK |
| [`foodly-notes-api`](https://github.com/matigaleanodev/foodly-notes-api) | Implementación alternativa del mismo contrato HTTP, conservada para recuperación | NestJS · MongoDB |

## Cómo se relacionan

<p align="center">
  <a href="https://matiasgaleano.dev/architecture/foodly-notes/es"><img src="diagrams/rendered/foodly-notes.architecture.es.svg" alt="Arquitectura de Foodly Notes: los clientes web y Android llaman a Cloudflare, API Gateway y Lambda, que usan MongoDB, Spoonacular, Azure Translator y SSM Parameter Store" width="100%"></a>
</p>

Los dos clientes consumen una única API pública en `api.foodlynotes.app`. Cloudflare está delante de API Gateway, que enruta las solicitudes a cuatro grupos Lambda: health, catalog, detail e ingredients. La API es el único componente que habla con Spoonacular y Azure Translator, así que las credenciales, la caché y las cuotas de los proveedores quedan del lado del servidor. Favoritos y lista de compras nunca salen del dispositivo.

[Flujos, datos y entrega](docs/architecture.es.md)

## Stack e infraestructura

- **Cliente:** Angular, Ionic y Capacitor, con Ionic Storage en el dispositivo. La app web corre en Firebase Hosting y la app Android se publica en Google Play.
- **API:** Node.js 24 y TypeScript estricto con Middy, JSON Schema validado con AJV y Mongoose, sobre API Gateway HTTP API y Lambda ARM64.
- **Datos y configuración:** MongoDB para recetas, traducciones, selecciones diarias y contadores de cuotas. SSM Parameter Store para la configuración sensible de runtime.
- **Proveedores:** Spoonacular para los datos de recetas y Azure Translator para traducirlas.
- **Entrega:** GitHub Actions en ambos repositorios, con AWS CDK y OIDC para la API.

La imagen abre el [visor interactivo](https://matiasgaleano.dev/architecture/foodly-notes/es). El diagrama se genera con Archify a partir de [su fuente JSON](diagrams/foodly-notes.architecture.es.json).
