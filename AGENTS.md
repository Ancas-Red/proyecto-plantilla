# Instrucciones para agentes (PC y móvil con PC apagada)

Este repositorio nace de `Ancas-Red/proyecto-plantilla` e incluye dos flujos automáticos sin coste de MCP:

## 1. Grafo de conocimiento (Graphify vía GitHub Actions)
- `.github/workflows/graphify.yml` mantiene actualizado `graphify-out/` en `main` automáticamente en cada *push* con código (usando `[skip ci]` y `paths-ignore` para evitar bucles).
- Antes de leer muchos archivos fuente en proyectos medianos o grandes:
  1. Lee primero `graphify-out/GRAPH_REPORT.md`.
  2. Si necesitas relaciones exactas, consulta `graphify-out/graph.json`.
  3. Abre solo los archivos fuente relevantes.

## 2. Flujo unificado de diseño web (`mejora-ui-web`)
- Cuando el usuario pida *"mejora la UI/interfaz de esta página"*, rediseñar, pulir, auditar o crear una interfaz web, lee y sigue `.agents/skills/mejora-ui-web/SKILL.md` (carga progresiva: solo los archivos necesarios de `references/`).
- Incluye dirección de arte (`taste-skill`), vocabulario/auditoría/pulido (`impeccable`), animaciones/resiliencia (`emilkowalski`), Figma por CLI (`figma-use`, sin MCP) y verificación visual con Playwright usando **Microsoft Edge**.

## 3. Código mínimo y sin sobreingeniería (`ponytail`)
- Cuando el usuario pida usar **`ponytail`**, escribir código mínimo, revisar un *diff* o reducir deuda técnica, lee y sigue la *skill* correspondiente en `.agents/skills/`:
  - `.agents/skills/ponytail/SKILL.md` (reglas `lite` / `full` / `ultra`)
  - `.agents/skills/ponytail-review/SKILL.md` (revisar *diffs* como dev senior)
  - `.agents/skills/ponytail-audit/SKILL.md` (auditar sobreingeniería)
  - `.agents/skills/ponytail-debt/SKILL.md` (deuda técnica)
  - `.agents/skills/ponytail-gain/SKILL.md` (ahorro estimado)
  - `.agents/skills/ponytail-task-to-pr/SKILL.md` (tarea → PR mínimo)
  - `.agents/skills/ponytail-help/SKILL.md` (guía rápida)

## 4. Seguridad de *skills* (`skillspector`) y lectura web pública (`agent-reach`) en la nube
- **SkillSpector (`.github/workflows/skillspector.yml`)**: se ejecuta automáticamente al añadir o modificar archivos en `.agents/skills/**` usando `--no-llm` (gratis) y sube `skillspector-report.json` como *artifact*. En local: `skillspector scan .agents/skills --recursive --no-llm`.
- **Agent Reach (`.github/workflows/agent-reach.yml`)**: workflow manual (`workflow_dispatch`) que permite leer URLs públicas (`mode=read`, `--backend public-web`), comprobar canales (`mode=check`) o listarlos (`mode=channels`) desde PC o móvil con el PC apagado. Ejemplo por CLI: `gh workflow run agent-reach.yml -f mode=read -f url="https://..."`.
- **`figma-use`**: herramienta **solo local** (requiere token personal y archivo/puente de Figma); no está incluida como workflow automático en esta plantilla.
