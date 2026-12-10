---
author: cris.flores
branch: harness-demo-cristhianflores
status: in-progress
---

# FTD: Tarea 1.1 con contenido de OmniOrders

## Intent
Tarea 1.1 adaptada a pedido del usuario: en vez de las cards del ecosistema extendido,
documentar el módulo Orders real de OMNIO (repo omniov2) en una página del dashboard,
con cards pequeñas al estilo de la 1.1, enlazada desde /omnio.

## Scope
- Cambio: sección "Módulos de OMNIO" (formato 1.1: cards pequeñas con icono, nombre, ruta y descripción) en `src/pages/omnio.astro`, debajo de "Conceptos Clave". Decidido con el usuario el 2026-12-10: formato de la 1.1, contenido OmniOrders, dentro de /omnio (no en la portada; `index.astro` sin cambios).
- Cambio: `src/components/ProductPage.astro`, slot con nombre `after-concepts` (las demás páginas no cambian).
- La card Orders enlaza a `/omnio/orders`; se quitó el enlace suelto "Documentación por módulo".
- Nuevo: `src/pages/omnio/orders.astro`.
- Cambio: `src/pages/omnio.astro` (enlace "Documentación por módulo").
- Fuera: cambios en omniov2; cifras no presentes en el código o en PRODUCT.md.

## Checklist
- [x] Sección "Módulos de OMNIO" en /omnio con 6 cards verificadas contra omniov2. Prueba: grep + captura.
- [x] Contenido verificado contra omniov2 (rutas, estados, matriz de acciones, canales, tests). Prueba: grep sobre el código fuente.
- [x] `npm run build` sin errores. Prueba: salida del build.
- [x] Render correcto en desktop y móvil. Prueba: captura con impeccable shot.
- [x] Detector de impeccable sin hallazgos bloqueantes. Prueba: `impeccable detect --changed`.

## Evidence
- 2026-12-10, sección movida a /omnio: `git checkout` de index.astro (el diff era solo la sección); curl / sin "omnio-modules". Build "Complete!". Capturas /omnio a 1440 y 390 px correctas (2 columnas y 1). Detector: solo avisos de tamaño de fuente (advisory).
- 2026-12-10, sección 1.1: descripciones de Returns, Inventory, Purchase Orders, Transfers y Rules comprobadas en omniov2 (enum `Returns` en constants/status.ts; triggers en constants/flow/triggerTypes.ts; `featureGuard('automation_rules')` en router; cards committed/backordered en Inventory/DashboardCards.vue). Build "Complete!". Capturas 1440, 900 y 390 px correctas (grid 3+3, 2 y 1 columnas). Detector sobre index.astro: 7 avisos de tamaño de fuente, advisory.
- 2026-12-10. grep en omniov2: rutas en `router/tenant.ts` (/orders, /orders/create, /orders/edit/:id); enum `Orders` en `constants/status.ts` (draft, on hold, open, closed, error, cancelled); reglas `disabled` en `OrderOptions.vue` L146-226 coinciden con la matriz; 10 canales activos en `ChannelSelector.vue`; 63 tests en `test/views/tenant/Orders`.
- `npm run build`: "Complete!".
- impeccable shot 1440x900 y 390x844: render correcto tras arreglar el grid de "Cómo entra una orden" (los <strong>/<code> se volvían celdas).
- `impeccable detect --changed`: 11 avisos `design-system-font-size` (advisory), mismos tamaños que ProductPage.astro; se mantienen por coherencia.

## Next
Commit en harness-demo-cristhianflores, PR a altacrest/main, y log en rsc/knowledge (02-DOCS/wiki/logs/cristhianflores.md).
