# 🎯 Tareas — AI Harness Demo

**Repo:** https://github.com/altacrest/ai_harness_demo
**Dashboard:** https://harnessdemo.vercel.app/ (requiere VPN)

---

## 📘 Cómo trabajar — Paso a Paso

### Paso 1 — Haz fork del repo
1. Ve a https://github.com/altacrest/ai_harness_demo
2. Click en **"Fork"** (arriba a la derecha)
3. Selecciona tu cuenta personal como destino
4. Deja marcado "Copy the `main` branch only"
5. Click **"Create fork"**

### Paso 2 — Clona tu fork
```bash
# Reemplaza TU-USUARIO con tu usuario de GitHub
git clone https://github.com/TU-USUARIO/ai_harness_demo.git
cd ai_harness_demo
npm install
```

### Paso 3 — Configura el upstream (repo original)
```bash
git remote add upstream https://github.com/altacrest/ai_harness_demo.git
git fetch upstream
```
Ahora tienes:
- `origin` → tu fork (donde pusheas)
- `upstream` → el repo de altacrest (de donde jalas actualizaciones)

### Paso 4 — Crea tu branch de trabajo
```bash
# Formato: harness-demo-(tu-nombre)
git checkout -b harness-demo-juanperez
```

### Paso 5 — Trabaja en tu tarea
```bash
# Levanta el servidor de desarrollo
npm run dev
# Abre http://localhost:4321

# Edita los archivos según tu tarea
# Verifica que todo se vea bien en el navegador
```

> [!TIP]
> Antes de empezar a codear, lee `DESIGN.md` y `PRODUCT.md` — son las reglas del proyecto que debes seguir.

### Paso 6 — Haz commit y push
```bash
git add .
git commit -m "[Tarea 1.1] Agregar módulos del ecosistema extendido"
git push origin feat/tarea-1.1-juanperez
```

### Paso 7 — Abre tu Pull Request
1. Ve a tu fork en GitHub
2. Aparecerá un banner: **"Compare & pull request"** — click ahí
3. Asegúrate de que el target sea: `altacrest/ai_harness_demo` → `main`
4. Título: `[Tarea X.Y] Descripción corta`
5. En el body escribe:
   - Qué hiciste
   - Screenshots del resultado
   - Archivos que tocaste
6. Click **"Create pull request"**

### Paso 8 — Sincroniza si hay cambios nuevos
Si alguien más pusheó cambios al repo original mientras trabajabas:
```bash
git fetch upstream
git merge upstream/main
# Resuelve conflictos si los hay
git push origin feat/tarea-1.1-juanperez
```

---

## 📚 Cómo documentar tu trabajo en `rsc/knowledge`

La rama `rsc/knowledge` es la **wiki del proyecto** — ahí se documenta todo: decisiones, aprendizajes y logs de trabajo.

Además del PR con tu código, debes abrir un **segundo PR** con la documentación de lo que hiciste.

### Cómo hacerlo:

```bash
# 1. Trae la rama rsc/knowledge
git fetch upstream rsc/knowledge
git checkout -b rsc/knowledge-tunombre upstream/rsc/knowledge

# 2. Crea tu archivo de documentación
mkdir -p 02-DOCS/wiki/logs
```

Crea el archivo `02-DOCS/wiki/logs/tunombre.md` con este formato:

```markdown
# Log de trabajo — [Tu Nombre]

## Tarea asignada
- **Número:** 1.1
- **Título:** Agregar módulos del ecosistema extendido
- **Nivel:** 🟢 Fácil

## Decisiones tomadas
- (Explica POR QUÉ hiciste las cosas de cierta forma)
- Ejemplo: "Usé grid con auto-fill en vez de flexbox porque..."
- Ejemplo: "Elegí el color #XX porque el DESIGN.md indica que..."

## Archivos modificados
- `src/pages/index.astro` — Agregué sección de ecosistema extendido
- `src/components/MiniCard.astro` — Nuevo componente para cards pequeñas

## Aprendizajes
- ¿Qué aprendiste?
- ¿Qué te costó más?
- ¿Qué harías diferente?

## Screenshots
- (Describe o adjunta cómo se ve el resultado)

## Referencia a PR
- PR #XX en altacrest/ai_harness_demo
```

Luego commitea y pushea:

```bash
# 3. Commit y push
git add 02-DOCS/wiki/logs/tunombre.md
git commit -m "docs: log de trabajo de [Tu Nombre] - Tarea 1.1"
git push origin rsc/knowledge-tunombre

# 4. Abre PR hacia rsc/knowledge (NO hacia main)
#    Target: altacrest/ai_harness_demo → rsc/knowledge
```

> [!IMPORTANT]
> La documentación va en un **PR separado** hacia la rama `rsc/knowledge`, NO hacia `main`.
> Son **2 PRs**: uno con tu código → `main`, otro con tu documentación → `rsc/knowledge`.

### Estructura de la wiki
```
02-DOCS/
├── wiki/
│   ├── index.md              ← índice general
│   ├── log.md                ← log del proyecto
│   ├── gaps.md               ← gaps identificados
│   ├── scores.json           ← scores del harness
│   ├── harness/
│   │   ├── decisions.md      ← decisiones técnicas
│   │   └── installation-plan.md
│   └── logs/                 ← 👈 cada persona crea su archivo aquí
│       ├── juanperez.md
│       ├── mariagarcia.md
│       └── ...
```

---

## 🟢 Nivel 1 — Fácil (UI / Contenido)

### Tarea 1.1 — Agregar módulos del ecosistema extendido
El ecosistema NOVACREST tiene más productos además de los 6 principales. En `public/logos/` ya existen logos de:
- **Shelfter** (`shelfter.svg`)
- **TemplateMakr** (`templatemakr.svg`)
- **EndZone** (`endzone.svg`)
- **OmniVende** (`omnivende.svg`)
- **Fluacy** (`fluacy.svg`)
- **Proximity** (`proximity.svg`)

**Qué hacer:**
1. Investiga qué hace cada producto en [novacrest.ai](https://novacrest.ai)
2. Crea una nueva sección en `index.astro` debajo de la grid principal llamada "Ecosistema Extendido"
3. Muestra cards más pequeñas con logo, nombre y una descripción corta
4. Respeta el `DESIGN.md` (colores, tipografía, tema oscuro)

**Archivos a tocar:** `src/pages/index.astro`
**Referencia:** `DESIGN.md` (components, colors)

---

### Tarea 1.2 — Responsive y mobile
El dashboard se ve bien en desktop pero necesita atención en móvil.

**Qué hacer:**
1. Prueba el sitio en móvil (Chrome DevTools → Toggle device toolbar)
2. Arregla el navbar para que funcione bien en pantallas < 480px (hamburger menu o stacking)
3. Revisa que los concept cards y la about page se vean correctos en móvil
4. Que el logo de NOVACREST en el navbar no se corte

**Archivos a tocar:** `src/layouts/BaseLayout.astro`, posiblemente componentes
**Referencia:** `DESIGN.md` (layout section)

---

### Tarea 1.3 — Mejorar la página About
La página About es básica. Enriquécela.

**Qué hacer:**
1. Agrega una sección "Tecnologías" que muestre el stack técnico del ecosistema (Go, Dragonfly, Node.js, Python, etc.)
2. Agrega una sección "Certificaciones" (ISO 27001 ya está mencionada)
3. Agrega las métricas que faltan: `50+ carriers (XENVIO)`, `10+ productos integrados`
4. Sigue el design system: cifras en JetBrains Mono, fondo oscuro, paneles Panel Slate

**Archivos a tocar:** `src/pages/about.astro`
**Referencia:** `PRODUCT.md` (Evidence on Hand), `DESIGN.md`

---

### Tarea 1.4 — Tema alternativo (toggle)
> [!WARNING]
> El `DESIGN.md` dice explícitamente "Solo existe el tema oscuro" (The Night Shift Rule). Esta tarea es un **desafío intencionado**: debes proponer un tema alternativo que NO sea "claro" sino una variación oscura (ej: modo "midnight blue" o "warm dark"). Respeta el espíritu del design system.

**Qué hacer:**
1. Crea un theme toggle en el navbar
2. Implementa un segundo tema oscuro alternativo (no claro)
3. Persiste la preferencia en `localStorage`
4. Actualiza las CSS variables en `:root`

**Archivos a tocar:** `src/layouts/BaseLayout.astro`

---

## 🟡 Nivel 2 — Intermedio (Componentes / Funcionalidad)

### Tarea 2.1 — Búsqueda de módulos
Agrega un buscador/filtro en el dashboard principal.

**Qué hacer:**
1. Agrega un input de búsqueda arriba de la grid de productos
2. Filtra las cards por nombre, descripción o tags en tiempo real (client-side JS)
3. Estilo consistente con el design system (fondo Panel Slate, borde Hairline, texto Console Ink)
4. Muestra un estado vacío si no hay resultados

**Archivos a tocar:** `src/pages/index.astro` (agregar script de búsqueda)
**Referencia:** `DESIGN.md` (colors, typography)

---

### Tarea 2.2 — Animaciones de entrada
Las cards aparecen de golpe. Agrega animaciones suaves.

**Qué hacer:**
1. Implementa animación de fade-in + slide-up al hacer scroll (Intersection Observer)
2. Stagger las cards para que entren una tras otra (con delay progresivo)
3. Anima los números del hero (counter up animation)
4. Respeta la curva `cubic-bezier(0.4, 0, 0.2, 1)` del design system
5. No uses librerías externas — vanilla JS + CSS

**Archivos a tocar:** `src/pages/index.astro`, `src/components/ProductCard.astro`

---

### Tarea 2.3 — Componente de comparación de módulos
Crea una página nueva `/compare` que permita comparar 2 módulos lado a lado.

**Qué hacer:**
1. Crea `src/pages/compare.astro`
2. Dos dropdowns para seleccionar módulos
3. Muestra lado a lado: nombre, descripción, conceptos clave, tags
4. Usa los colores de acento de cada módulo
5. Agrega link en el navbar ("Comparar")

**Archivos a tocar:** nuevo `src/pages/compare.astro`, `src/layouts/BaseLayout.astro` (navbar)

---

### Tarea 2.4 — Breadcrumbs y navegación mejorada
Mejora la navegación entre páginas.

**Qué hacer:**
1. Crea un componente `Breadcrumb.astro` reutilizable
2. Impleméntalo en las páginas de detalle de módulo (ej: Dashboard > CORE > Shipedge)
3. Agrega navegación "anterior/siguiente módulo" al final de cada página de detalle
4. Mantén el estilo del design system

**Archivos a tocar:** nuevo `src/components/Breadcrumb.astro`, `src/components/ProductPage.astro`

---

## 🔴 Nivel 3 — Avanzado (Arquitectura)

### Tarea 3.1 — Sistema de Content Collections
Migra el contenido hardcoded a Astro Content Collections.

**Qué hacer:**
1. Crea `src/content/modules/` con un archivo `.md` o `.json` por módulo (core.md, omnio.md, etc.)
2. Define un schema con Zod en `src/content.config.ts`
3. Refactoriza `index.astro` y las páginas de módulo para leer desde las collections
4. Genera las páginas de módulo dinámicamente con `[...slug].astro`
5. El contenido actual NO debe cambiar — solo moverlo a collections

**Archivos a tocar:** nuevo `src/content/`, refactor de todas las pages
**Referencia:** [Astro Content Collections](https://docs.astro.build/en/guides/content-collections/)

---

### Tarea 3.2 — API endpoint de módulos
Crea un endpoint REST que devuelva la info de los módulos en JSON.

**Qué hacer:**
1. Crea `src/pages/api/modules.json.ts` que retorne todos los módulos
2. Crea `src/pages/api/modules/[slug].json.ts` que retorne un módulo específico
3. Incluye: nombre, descripción, conceptos, takeaways, tags, color, relatedModules
4. Maneja 404 si el slug no existe
5. Documenta el endpoint en un archivo `API.md`

**Archivos a tocar:** nuevos en `src/pages/api/`
**Referencia:** [Astro Endpoints](https://docs.astro.build/en/guides/endpoints/)

---

### Tarea 3.3 — Tests con Vitest
Agrega tests al proyecto.

**Qué hacer:**
1. Instala y configura Vitest
2. Escribe tests para:
   - Que todos los módulos tengan los campos requeridos (name, slug, description, concepts, etc.)
   - Que las rutas `/core`, `/omnio`, etc. existan y devuelvan 200
   - Que el middleware de IP funcione correctamente (mock de headers)
3. Agrega script `npm test` al `package.json`
4. Mínimo 5 tests

**Archivos a tocar:** nuevo `vitest.config.ts`, nuevos en `tests/`

---

## ⚡ Nivel 4 — Software Factory (Fábrica de Software con AI)

> Este nivel está basado en el concepto de **Software Factory**: ya no se trata de programar con un agente como asistente, sino de **orquestar múltiples agentes especializados** que diseñan, verifican y documentan de forma estructurada. El proyecto ya tiene un harness RSC con 30+ skills y la skill `impeccable` instalada.

### Tarea 4.1 — Critique: que el agente audite tu trabajo
En una Software Factory, el código no se mergea sin pasar por un agente revisor. Usa `impeccable critique` para que un agente evalúe un componente existente del dashboard y aplica las correcciones.

**Qué hacer:**
1. Lee `AGENTS.md` y `CLAUDE.md` para entender cómo está configurado el harness
2. Lee `.rsc.json` para ver las skills disponibles (hay 30+: `analyze`, `review`, `verify`, `debug`, `security-audit`, etc.)
3. Elige un componente a auditar: `ProductCard.astro`, `ProductPage.astro` o una página completa
4. Ejecuta la skill `impeccable critique` contra ese componente usando tu agente (Claude, Gemini, Antigravity o Cursor — todos están configurados en `.rsc.json`)
5. El agente te dará un informe con hallazgos de diseño, accesibilidad, UX copy, responsive, etc.
6. Aplica al menos 3 de los hallazgos como correcciones en el código
7. Documenta: qué hallazgos encontró, cuáles aplicaste, cuáles descartaste y por qué

**Archivos a tocar:** el componente que elijas + `HARNESS-LOG.md` (nuevo)
**Referencia:** `.claude/skills/impeccable/SKILL.md` (sección Commands), `DESIGN.md`, `PRODUCT.md`

**Comandos clave de impeccable:**
| Comando | Qué hace |
|---------|----------|
| `critique` | Auditoría completa de un componente (diseño, UX, accesibilidad) |
| `audit` | Revisión de accesibilidad (WCAG) |
| `polish` | Pulido final de calidad antes de shipping |
| `adapt` | Revisa responsive y diferentes dispositivos |
| `clarify` | Mejora UX copy, labels y mensajes de error |

---

### Tarea 4.2 — Pipeline multi-agente: diseño → código → verificación
En una fábrica de software real, los agentes trabajan en pipeline: uno diseña, otro implementa, otro verifica. Simula este flujo creando una nueva página o componente.

**Qué hacer:**
1. **Fase 1 — Diseño:** Usa `impeccable` con el comando que mejor aplique (`init`, `critique`, o pide una recomendación al agente) para que el agente te proponga el diseño de una nueva sección o página (ej: una página `/roadmap`, una sección de "Integraciones", o un componente de "Timeline")
2. **Fase 2 — Implementación:** Implementa lo que el agente diseñó, respetando `DESIGN.md` y `PRODUCT.md`
3. **Fase 3 — Verificación:** Usa otra skill del RSC para verificar tu implementación:
   - `review` — revisión general del código
   - `verify` — verificación de que cumple los requisitos
   - `security-audit` — auditoría de seguridad
4. **Fase 4 — Documentación:** Registra el flujo completo en la wiki (`02-DOCS/wiki/`)
5. Crea un archivo `PIPELINE-LOG.md` con las 3 fases documentadas: qué pidió cada agente, qué generó, y qué corrigió el siguiente

**Archivos a tocar:** nuevo componente/página + `PIPELINE-LOG.md`
**Referencia:** `.rsc.json` (lista de skills), `AGENTS.md`

> [!TIP]
> El punto NO es solo que el código funcione — es que documentes cómo cada agente cumplió un rol diferente en el pipeline. Eso es lo que diferencia "usar un agente" de "tener una Software Factory".

---

### Tarea 4.3 — Wiki protocol: memoria estructurada del proyecto
En una Software Factory, los agentes no empiezan de cero cada sesión. El proyecto tiene un **wiki protocol** en `02-DOCS/` que sirve como memoria compartida. Tu tarea es contribuir a esa base de conocimiento.

**Qué hacer:**
1. Cambia a la rama `rsc/knowledge`:
   ```bash
   git fetch upstream rsc/knowledge
   git checkout -b rsc/knowledge-wiki upstream/rsc/knowledge
   ```
2. Lee la estructura existente: `02-DOCS/wiki/index.md`, `log.md`, `gaps.md`, `harness/decisions.md`
3. Identifica un **gap** (vacío de conocimiento) en `gaps.md` o agrega uno nuevo
4. Escribe un artículo en la wiki que llene ese gap. Ejemplos:
   - `02-DOCS/wiki/modules/core-architecture.md` — Documentación técnica de cómo funciona CORE
   - `02-DOCS/wiki/design/color-system.md` — Explicación del sistema de colores y por qué se eligieron
   - `02-DOCS/wiki/harness/impeccable-guide.md` — Guía práctica de cómo usar impeccable en este proyecto
5. Actualiza `02-DOCS/wiki/index.md` con tu nuevo artículo
6. Actualiza `02-DOCS/wiki/log.md` con una entrada del tipo: `[fecha] Agregado artículo sobre X`

**Archivos a tocar:** nuevos en `02-DOCS/wiki/`, actualizar `index.md` y `log.md`
**Target del PR:** `rsc/knowledge` (NO `main`)

> [!IMPORTANT]
> Esta tarea es solo documentación. No toques código. El PR va a `rsc/knowledge`, no a `main`. Solo necesitas 1 PR para esta tarea.

---

### Tarea 4.4 — Auditoría de Design System con agente
El `DESIGN.md` define reglas estrictas (The Night Shift Rule, The Instrument Readout Rule, The Flat-At-Rest Rule, etc.). Usa un agente para auditar si el código actual las cumple todas.

**Qué hacer:**
1. Lee `DESIGN.md` completo — identifica todas las "Named Rules" y "Do's and Don'ts"
2. Usa `impeccable audit` o `impeccable critique` para que el agente revise **cada página** del dashboard contra esas reglas
3. Crea un reporte con formato de tabla:

   | Regla | Página | ¿Cumple? | Detalle |
   |-------|--------|----------|---------|
   | The Night Shift Rule | index.astro | ✅ | Solo tema oscuro |
   | The Instrument Readout Rule | about.astro | ❌ | Métricas en Inter, no JetBrains Mono |
   | ... | ... | ... | ... |

4. Corrige al menos 3 violaciones que encuentres
5. Documenta todo en `AUDIT-LOG.md`

**Archivos a tocar:** páginas con violaciones + `AUDIT-LOG.md` (nuevo)
**Referencia:** `DESIGN.md` (secciones Named Rules, Do's and Don'ts)


---

## 📋 Formato de entrega

Debes entregar **2 Pull Requests**:

### PR 1 — Código (hacia `main`)
| Campo | Valor |
|-------|-------|
| **Branch** | `harness-demo-(tu-nombre)` |
| **PR title** | `[Tarea X.Y] Descripción corta` |
| **PR body** | Qué hiciste, screenshots, archivos tocados |
| **Target** | `altacrest/ai_harness_demo` → `main` |

### PR 2 — Documentación (hacia `rsc/knowledge`)
| Campo | Valor |
|-------|-------|
| **Branch** | `rsc/knowledge-tunombre` |
| **PR title** | `docs: log de trabajo de [Tu Nombre] - Tarea X.Y` |
| **PR body** | Resumen de decisiones y aprendizajes |
| **Target** | `altacrest/ai_harness_demo` → `rsc/knowledge` |

> [!IMPORTANT]
> - Respeta `DESIGN.md` y `PRODUCT.md` en todo momento
> - No inventes métricas ni datos — usa solo los confirmados en `PRODUCT.md`
> - Nombres de producto siempre en MAYÚSCULAS: CORE, OMNIO, XENVIO, ION, EDGE, AI
> - Todo texto nuevo en español, terminología técnica en inglés
> - Prueba localmente con `npm run dev` antes de hacer PR
> - Son **2 PRs**: uno de código a `main`, otro de documentación a `rsc/knowledge`
