---
name: mejora-ui-web
description: >-
  Flujo unificado de diseño web profesional (taste-skill + impeccable +
  emilkowalski + figma-use CLI + Playwright con Microsoft Edge). Se activa
  siempre que el usuario pida mejorar, rediseñar, pulir, auditar o crear la
  UI/interfaz de una página o app web (p. ej. "mejora la UI/interfaz de esta
  página", "diseño profesional", "quita el aspecto genérico de IA", "mejora
  animaciones", "audita el diseño").
---

# Mejora de UI Web — Flujo Unificado (Zero-MCP Overhead)

Usa este flujo de **5 etapas** con **carga progresiva**: lee **únicamente** los
archivos de `./references/` necesarios para la etapa actual (no cargues toda la
carpeta de golpe).

## Flujo de trabajo en 5 etapas

### 1. Dirección de arte y estructura (`taste-skill`)
- Lee `./references/taste-skill/taste-skill.md` (y solo si hace falta algún
  archivo auxiliar de `./references/taste-skill/`).
- Define una dirección visual coherente y diferenciada (evita plantillas
  genéricas de «AI slop»: tarjetas iguales con degradados morado-azul,
  tipografía por defecto sin jerarquía, héroes clonados).
- Prioriza fotografías reales de archivos abiertos cuando la web necesite
  imágenes.

### 2. Vocabulario de diseño, auditoría y refinamiento (`impeccable`)
- Empieza siempre por:
  - `./references/impeccable/impeccable-core.md`
  - `./references/impeccable/craft-floor.md`
- Carga **solo** las guías específicas que necesite el encargo:
  - Estructura / espaciado: `./references/impeccable/layout.md`
  - Tipografía: `./references/impeccable/typeset.md`
  - Color y contraste: `./references/impeccable/colorize.md`
  - Diagnóstico heurístico UX: `./references/impeccable/critique.md`
  - Auditoría técnica (accesibilidad, rendimiento, responsive): `./references/impeccable/audit.md`
  - Pulido final: `./references/impeccable/polish.md`
  - Más carácter visual / más sobriedad: `./references/impeccable/bolder.md` o `./references/impeccable/quieter.md`

### 3. Micro-interacciones, animaciones y resiliencia (`emilkowalski`)
- Carga según la necesidad:
  - Base rápida: `./references/emilkowalski/ui-cheatsheet.md` y `./references/emilkowalski/emil-design-eng.md`
  - Crear animaciones: `./references/emilkowalski/animate.md` (curvas `ease-out`, `< 300ms`, nunca animar desde `scale(0)`, popovers con origen en el disparador)
  - Auditar animaciones existentes: `./references/emilkowalski/review-animations.md`
  - Eliminar saltos de layout (CLS): `./references/emilkowalski/fix-layout-shift.md`
  - Pruebas con datos extremos: `./references/emilkowalski/break-ui.md`
  - Rendimiento: `./references/emilkowalski/performance-cheatsheet.md`

### 4. Integración con Figma vía CLI (`figma-use`, sin MCP)
- **Nunca instales ni uses el servidor MCP de Figma** si `figma-use` cubre la tarea.
- Si el usuario aporta un diseño o archivo en Figma (app de escritorio abierta con DevTools en puerto `9222`), ejecuta `figma-use`:
  ```powershell
  figma-use status
  figma-use query "//FRAME"
  figma-use export ...
  figma-use render ...
  ```
- Consulta `figma-use --help` o `figma-use <subcomando> --help` para ver los argumentos exactos antes de ejecutar.

### 5. Verificación visual real en navegador (`Playwright` + Microsoft Edge)
- **Obligatorio (Regla 14):** abre la página renderizada con **Microsoft Edge**
  (`--browser msedge`, `PLAYWRIGHT_MCP_BROWSER=msedge`) mediante el servidor MCP
  `playwright` (nunca Google Chrome).
- Revisa escritorio y móvil (desbordamientos, jerarquía, contraste, saltos de
  layout, estados *hover/focus* y errores de consola).
- Toma captura de comprobación, corrige cualquier defecto detectado y vuelve a
  verificar antes de entregar el resultado.

## Reglas rápidas de calidad
- Mantén siempre buen contraste y accesibilidad por teclado.
- Prefiere cambios mínimos y limpios cuando el usuario pida mejorar una interfaz existente.
- Si trabajas en un proyecto grande, consulta primero `graphify-out/GRAPH_REPORT.md` antes de abrir todos los componentes fuente.
