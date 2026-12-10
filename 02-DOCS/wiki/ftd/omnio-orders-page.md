---
author: cris.flores
branch: harness-demo-cristhianflores
status: in-progress
---

# FTD: página /omnio/orders (Tarea 1.1 adaptada)

## Intent
Tarea 1.1 adaptada a pedido del usuario: en vez de las cards del ecosistema extendido,
documentar el módulo Orders real de OMNIO (repo omniov2) en una página del dashboard,
con cards pequeñas al estilo de la 1.1, enlazada desde /omnio.

## Scope
- Nuevo: `src/pages/omnio/orders.astro`.
- Cambio: `src/pages/omnio.astro` (enlace "Documentación por módulo").
- Fuera: cambios en omniov2; cifras no presentes en el código o en PRODUCT.md.

## Checklist
- [x] Contenido verificado contra omniov2 (rutas, estados, matriz de acciones, canales, tests). Prueba: grep sobre el código fuente.
- [x] `npm run build` sin errores. Prueba: salida del build.
- [x] Render correcto en desktop y móvil. Prueba: captura con impeccable shot.
- [x] Detector de impeccable sin hallazgos bloqueantes. Prueba: `impeccable detect --changed`.

## Evidence
- 2026-12-10. grep en omniov2: rutas en `router/tenant.ts` (/orders, /orders/create, /orders/edit/:id); enum `Orders` en `constants/status.ts` (draft, on hold, open, closed, error, cancelled); reglas `disabled` en `OrderOptions.vue` L146-226 coinciden con la matriz; 10 canales activos en `ChannelSelector.vue`; 63 tests en `test/views/tenant/Orders`.
- `npm run build`: "Complete!".
- impeccable shot 1440x900 y 390x844: render correcto tras arreglar el grid de "Cómo entra una orden" (los <strong>/<code> se volvían celdas).
- `impeccable detect --changed`: 11 avisos `design-system-font-size` (advisory), mismos tamaños que ProductPage.astro; se mantienen por coherencia.

## Next
Commit en harness-demo-cristhianflores, PR a altacrest/main, y log en rsc/knowledge (02-DOCS/wiki/logs/cristhianflores.md).
