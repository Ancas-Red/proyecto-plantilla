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
