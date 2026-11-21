# Arquitectura

[English](02-architecture.md) · [Diagrama del sistema](../README.es.md#arquitectura)

## Estado del cliente

Angular e Ionic construyen la interfaz web y Capacitor empaqueta la app Android. Los favoritos, las listas de compras y las traducciones de la interfaz pertenecen al cliente. La búsqueda, el detalle y los ingredientes vienen de la API.

## API de recetas

API Gateway HTTP API enruta a grupos Lambda de salud, catálogo, detalle e ingredientes. El backend normaliza recetas de Spoonacular y usa Azure Translator para traducir su contenido. MongoDB guarda recetas, caché y presupuestos compartidos de proveedores. SSM Parameter Store entrega la configuración sensible al runtime. Las credenciales de proveedores permanecen en la API.

## Recuperación

La API principal usa AWS CDK y Lambda. La implementación NestJS conserva el contrato del cliente como opción de recuperación. El cliente y la API pueden publicarse por separado mientras respeten ese contrato.
