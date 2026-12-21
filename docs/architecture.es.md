# Arquitectura

[English](architecture.md) · [Volver al resumen](../README.es.md)

## Responsabilidades

| Componente | Se ocupa de | No se ocupa de |
| --- | --- | --- |
| Cliente ([`foodly-notes`](https://github.com/matigaleanodev/foodly-notes)) | Pantallas, textos de la interfaz en ES/EN, preferencia de idioma, favoritos y progreso de la lista de compras en Ionic Storage | Datos de recetas, traducción del contenido, acceso a proveedores |
| API ([`foodly-notes-api-cloud`](https://github.com/matigaleanodev/foodly-notes-api-cloud)) | Catálogo, selección diaria, búsqueda, detalle, recetas similares, ingredientes por lote, traducción, caché y cuotas | Estado del usuario: no hay cuentas y no se guarda nada del dispositivo |

El cliente y la API se publican por separado y comparten un contrato HTTP. La API genera su documento OpenAPI a partir de los mismos contratos que valida.

## Recorrido de una solicitud

1. El cliente llama a `https://api.foodlynotes.app/api`.
2. Cloudflare actúa como proxy del host y agrega un encabezado de origen. La API acepta tráfico público solo por ese host, desde direcciones de Cloudflare y con ese encabezado.
3. API Gateway (HTTP API) resuelve CORS, preflight y throttling, y enruta cada ruta a un grupo Lambda.
4. El grupo Lambda valida la entrada con JSON Schema y AJV, aplica las cuotas y responde desde MongoDB o desde los proveedores.

| Grupo Lambda | Rutas |
| --- | --- |
| health | `GET /api/health` |
| catalog | `GET /api/recipes`, `GET /api/recipes/daily`, `GET /api/recipes/search` |
| detail | `GET /api/recipes/{id}`, `GET /api/recipes/{id}/similar` |
| ingredients | `POST /api/recipes/ingredients` |

Las recetas están disponibles en `en` y `es`. El [README de la API](https://github.com/matigaleanodev/foodly-notes-api-cloud/blob/main/README.es.md) documenta respuestas y límites.

## Datos y proveedores

- **Spoonacular** provee los datos de recetas. La API normaliza cada registro antes de guardarlo o devolverlo.
- **Azure Translator** traduce el contenido de las recetas al español. Las traducciones se guardan y se reutilizan.
- **MongoDB** guarda recetas normalizadas, selecciones diarias, traducciones y contadores de cuotas hasheados.
- El uso de proveedores tiene presupuestos diarios globales y un tope diario por cliente, para que un solo visitante no agote el presupuesto compartido. Al superar el límite, la API responde `429` con `Retry-After`.

## Configuración y secretos

Los valores sensibles de runtime (conexiones a la base y credenciales de proveedores) son parámetros SecureString en SSM Parameter Store. Un workflow manual los escribe a partir de secrets de GitHub, y cada rol de Lambda solo puede leer los parámetros que necesita. Ningún secreto forma parte del código, de los artefactos ni de esta documentación.

## Entrega

- **Cliente:** cada merge a `main` compila la app web, la despliega en Firebase Hosting y publica el bundle de Android en Google Play desde GitHub Actions.
- **API:** cada merge a `main` valida y empaqueta los dos ZIP de Lambda, aplica un change set de AWS CDK mediante OIDC de GitHub, verifica `/api/health` y recién entonces publica el tag y el release.

## Implementación de recuperación

[`foodly-notes-api`](https://github.com/matigaleanodev/foodly-notes-api) implementa el mismo contrato HTTP con NestJS y MongoDB. No atiende tráfico de producción y se conserva como alternativa que los mismos clientes pueden usar.
