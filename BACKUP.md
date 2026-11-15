# BACKUP - NASA

## 2026-11-14 (Mac de Belle, rama `belle`) — Tooltips y checklist de tareas de Belle

- Se puso al día `belle` y `main` local con `origin/main` (`8a4c4e5`, prototipo v0.1) y se borró la rama local suelta `NASA` (no estaba en GitHub y no tenía commits propios). Hooks activados en la Mac con `git config core.hooksPath .githooks`.
- `src/engine/catalog.ts`: nuevo campo `tooltip` en `Orbit`, `Instrument`, `PowerSystem`, `Downlink` y `LaunchVehicle`, con borrador en inglés para las 16 opciones (HANDOFF §6-B2). Sin números para no necesitar chip de fuente. Aún no se muestran en la UI: falta conectarlos (Edgar).
- `docs/BELLE-TASKS.md`: checklist con pasos recomendados para las tareas de Belle de HANDOFF §8 (copy, guion de 30 s, resumen de la página del proyecto, voz en off, playtest, subtítulos).
- `AGENTS.md`: la regla "solo `main`" se cambió a ramas + PR, como ya trabaja el equipo.
- Ninguna rama del equipo (`fix/source-chips`, `fix/go-no-go`, `feat/resource-panel`, `feat/about-screen`, apiladas en ese orden) toca `catalog.ts`, así que no hay conflicto esperado salvo en este `BACKUP.md`.
- **No verificado**: `pnpm install` no pudo bajar paquetes desde el entorno de Claude (timeout al registry de npm), así que `pnpm test` y `pnpm build` no se corrieron. Correrlos antes de commitear.
- `docs/SUBMISSION-PLAN.md`: plan de entrega para el equipo, basado en las guías oficiales (Submission, Judging & Awards, FAQs, Connect), leídas con curl porque WebFetch falla por certificado. Incluye reglas duras, campos del formulario, divulgación de SI, guion de 30 s con la estructura oficial, cronograma y checklist final.
- Los enlaces del demo y del proyecto final deben ser públicos sin login. **Belle decidió hacer público `belleavm/NASA`**. Se revisó el historial y no tiene secretos, pero los emails de los autores de los commits quedan visibles. El proyecto final se publica en el servidor GoDaddy que da Space Apps, no en Vercel.
- Revisión de Belle: R2, R4, R6 y R9 están OK. El demo es un video de 30 s más 7 diapositivas, las dos a cargo de Belle. Las referencias incluyen solo material libre o con licencia. Herramientas de SI del equipo, con lo que exige cada una: Claude, Claude Code, Claude Design, ChatGPT, HeyGen (avatar y voz) y Gemini Flow (clips). Está en la sección 4 del plan.
- Otros puntos de las guías: ahora se dice "Super Intelligence (SI)" en lugar de IA; la SI no puede usarse para idear la solución; nadie menor de 18 en el demo; los 4 miembros tienen que estar confirmados en el evento de Lima; se puede reenviar hasta las 23:59 y solo cuenta el último envío.
- `docs/DESIGN-RULES.md`: tabla con las reglas oficiales de diseño y arte (formato del demo, marca de agua de SI, marca NASA, menores, copyright, criterio Presentation), para enviar a Thais.
- Pendiente detectado: el brief de Storm Watch dice "una imagen cada pocos minutos", pero el motor usa `targetRevisitDays: 0.25` (6 h). Decidir con Edgar.

## 2026-11-14 (PC de Edgar) — Importación del prototipo "Trajectory Ladder" v0.1

- Se importó el prototipo jugable (Vite + React 19 + TS, Tailwind v4, Vitest, pnpm): `src/engine` (física, catálogo, juego, fuentes, 15 tests) y `src/App.tsx` con las pantallas Brief → Órbita → Árbol → Go/No-Go → Simulación → Scorecard.
- Se agregaron `docs/HANDOFF.md` (decisiones del equipo, fuente de verdad) y `docs/REQUIREMENTS.md` (mapa requisito del reto → pantalla, con brechas).
- `README.md`: descripción del prototipo arriba; se conservó la sección de recursos del desafío. `CLAUDE.md`: se conservaron los imports y se añadieron las reglas del proyecto. `AGENTS.md`: sección Verificar con los comandos pnpm.
- `pnpm-workspace.yaml` fija `postcss` en 8.5.32: la 8.5.33 del lockfile original se publicó el 2026-11-13 y pnpm 12 la rechaza por antigüedad mínima. Se puede quitar el override después.
- Verificado: `pnpm test` (15/15) y `pnpm build` pasan; el flujo completo se recorrió a 390 px sin desbordes.
- Este cambio va en la rama `feat/prototype-import` con PR, no directo a `main`, porque ahora trabajan cuatro personas.
- Pendiente: HANDOFF §6-B (panel de recursos, tooltips, pantalla About/Sources, dificultad); chips de fuente faltantes; el puntaje de equipo siempre da 15/15; el repo sigue privado y la entrega necesita un enlace que el jurado pueda abrir (confirmar).

## 2026-11-14 (Windows) — Ideas de juego propuestas (hackatón desde el sábado 2026-11-15, 9 a. m.)

- Se propusieron 10 conceptos: 1) chat del equipo limitado por el enlace de comunicaciones de la nave; 2) consolas por rol en el celular (QR) con eventos en vivo; 3) comité de revisión con IA siguiendo CML 1→4; 4) juego de cartas de componentes con el lanzador como límite; 5) misión de observación sobre la ciudad del jugador con globo 3D; 6) satélite mascota para público juvenil; 7) misión diaria compartible comparada con misiones reales; 8) concurso de propuestas entre equipos; 9) sonificación de subsistemas; 10) autopsia narrada de misiones fallidas.
- Recomendación: combinar 2 + 1 + 10. Stack sugerido: web React, tiempo real con Supabase o Socket.io, motor de reglas en JSON con valores de CubeSat 101.
- Pendiente: elegir la idea con el equipo; revisar criterios del jurado, formato de entrega y reglas de marca; la página de ofertas globales pide login y no se pudo leer.

## 2026-11-14 (Windows) — Registro de recursos del desafío

- Se agregó a `README.md` una sección con los recursos de la pestaña Resources del desafío: referencias NASA/JPL sobre ingeniería de misiones, GMAT, niveles CML, Mission Design Lab, Mission Viz, el juego educativo de telescopios Webb, CubeSat 101 y el desafío VR de 2023; también se incluyó el recurso educativo de la Agencia Espacial Canadiense.
- Se añadió el aviso de NASA sobre no respaldar entidades no gubernamentales de EE. UU. y respetar los parámetros de uso de datos de cada sitio externo.
- Son referencias para investigación e inspiración; no se incorporaron dependencias ni se definió todavía el stack o el alcance del juego.

## 2026-11-14 (Windows) — Definición del desafío del proyecto

- Se definió el contexto del proyecto a partir del desafío NASA Space Apps Challenge 2026, [Space Mission Design Game](https://www.spaceappschallenge.org/2026/challenges/space-mission-design-game/).
- El concepto es un juego educativo interactivo para diseñar, administrar y simular misiones espaciales, haciendo visibles las compensaciones entre objetivos científicos, diseño de la nave, instrumentos, lanzador, órbita, presupuesto, masa, energía, comunicaciones, datos y duración.
- Se documentó como posibilidad el juego individual y colaborativo de hasta cuatro participantes, con retroalimentación educativa sobre resultados. Estas posibilidades no son todavía requisitos cerrados.
- Se actualizaron `README.md` y `AGENTS.md`. El stack y el alcance de implementación siguen pendientes.

## 2026-11-14 (Windows) — Creación y estructura harness

- Carpeta local `C:\Lab\Belle\NASA` y repositorio privado `belleavm/NASA`, solo rama `main`. Antes se verificó que no existía ninguna carpeta `nasa` en `C:\Lab` ni un repo NASA en `belleavm`.
- Harness copiado de las plantillas `C:\Lab\scripts\harness\`: `AGENTS.md`, `CLAUDE.md`, `.gitattributes`, `.githooks/pre-commit` y `post-commit`, y el hook Stop `.claude/hooks/remind-backup.mjs`.
- Hooks activados en esta Windows con `git config core.hooksPath .githooks`. En la Mac hay que activarlos al clonar.
- Es un repo anidado dentro de `Belle/` (`belleavm/cosas-mias`), que lo ignora en su `.gitignore`.
- Pendiente: definir el propósito y el stack del proyecto, y completar "Verificar" en `AGENTS.md`.
