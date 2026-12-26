# proyecto-plantilla

Plantilla base reutilizable para que **cualquier repositorio nuevo** nazca ya configurado tanto en tu PC como desde el móvil (**con el PC apagado**):

- **Graphify automático en GitHub Actions** (`.github/workflows/graphify.yml`): genera y actualiza `graphify-out/GRAPH_REPORT.md`, `graph.json` y `graph.html` en `main` en cada *push* con código (si el repo aún no tiene código, sale en verde sin fallos).
- **Skill unificada `mejora-ui-web`** (`.agents/skills/mejora-ui-web/`): empaqueta `taste-skill`, `impeccable` y `emilkowalski` (solo archivos Markdown ligeros, ~720 KB en total) + flujo con `figma-use` CLI y Playwright (Microsoft Edge).
- **Instrucciones para agentes** (`AGENTS.md`): indica automáticamente a los agentes en PC o en la nube que consulten primero `graphify-out/` y usen `mejora-ui-web` cuando se pida mejorar la interfaz.

## Cómo usarla en repositorios creados manualmente
1. En GitHub (PC o móvil), abre https://github.com/Ancas-Red/proyecto-plantilla.
2. Pulsa el botón verde **Use this template** → **Create a new repository**.
3. ¡Listo! El nuevo repositorio ya incluye todo desde el primer *commit*.

## Cómo usarla por CLI (`gh`)
```bash
gh repo create mi-nuevo-repo --template Ancas-Red/proyecto-plantilla --public --clone
```
