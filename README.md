# proyecto-plantilla

Plantilla base reutilizable para que **cualquier repositorio nuevo** nazca ya configurado tanto en tu PC como desde el móvil (**con el PC apagado**):

- **Graphify automático en GitHub Actions** (`.github/workflows/graphify.yml`): genera y actualiza `graphify-out/GRAPH_REPORT.md`, `graph.json` y `graph.html` en `main` en cada *push* con código (si el repo aún no tiene código, sale en verde sin fallos).
- **SkillSpector automático en GitHub Actions** (`.github/workflows/skillspector.yml`): escanea `.agents/skills/` con `--no-llm` (sin API ni coste) cada vez que cambian las *skills* y guarda el informe JSON como *artifact*.
- **Agent Reach bajo demanda en GitHub Actions** (`.github/workflows/agent-reach.yml`): workflow manual (`workflow_dispatch`) para leer URLs públicas o comprobar canales en JSON con el PC apagado (se instala desde el *release* oficial de GitHub, no de PyPI).
- **Skill unificada `mejora-ui-web`** (`.agents/skills/mejora-ui-web/`): empaqueta `taste-skill`, `impeccable` y `emilkowalski` (solo archivos Markdown ligeros, ~720 KB en total) + flujo con `figma-use` CLI (solo local) y Playwright (Microsoft Edge).
- **Skills de código mínimo `ponytail`** (`.agents/skills/ponytail*/`, 29,2 KB en total): las 7 *skills* (`ponytail`, `review`, `audit`, `debt`, `gain`, `task-to-pr`, `help`) para evitar sobreingeniería manteniendo seguridad, validación y accesibilidad.
- **Instrucciones para agentes** (`AGENTS.md`): indica automáticamente a los agentes en PC o en la nube que consulten primero `graphify-out/`, usen `mejora-ui-web` en diseño web y `ponytail` para código mínimo.

## Cómo usarla en repositorios creados manualmente
1. En GitHub (PC o móvil), abre https://github.com/Ancas-Red/proyecto-plantilla.
2. Pulsa el botón verde **Use this template** → **Create a new repository**.
3. ¡Listo! El nuevo repositorio ya incluye todo desde el primer *commit*.

## Cómo usarla por CLI (`gh`)
```bash
gh repo create mi-nuevo-repo --template Ancas-Red/proyecto-plantilla --public --clone
```
