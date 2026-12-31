# CLAUDE.md

## Automatización activa: paneles de noticias por estado

- **Qué hace:** el robot de GitHub Actions "Actualizar paneles" (`.github/workflows/paneles.yml`) corre `generar.py`, que lee los feeds de los medios y las búsquedas de Google News de `config/<estado>.json` y publica un panel por estado (NL, BC, Sinaloa) en GitHub Pages. Guarda los cambios en `docs/` con commits de `paneles-bot`.
- **Cuándo corre:** cada 30 minutos (minutos 7 y 37, hora UTC) y cinco corridas extra alrededor del corte de las 18:00 h CDMX (17:47, 17:57, 18:03, 18:13 y 18:23). GitHub puede retrasarlas de 15 a 55 minutos u omitir algunas, por eso dos tareas programadas de Claude también lo lanzan por `workflow_dispatch` a las 18:03 y 18:18 h CDMX todos los días. Se puede correr a mano en Actions → Actualizar paneles → Run workflow.
- **Hora del corte:** sale de `HORARIOS_DE_CORTE` en `generar.py` (18:00 h desde el 31.12.2026; 18:30 h del 11.11 al 30.12; 20:00 h antes). Si cambia, se actualizan juntos esa lista, los cron del workflow, las tareas programadas y este archivo.
- **Dónde deja el resultado:**
  - Páginas: https://strategic-north.github.io/paneles/nl/ · /bc/ · /sinaloa/
  - Notas por corte: `docs/<estado>/cortes/AAAA-MM-DD.json` (de las 18:00 h del día anterior a las 18:00 h del día; el del 31.12.2026 va del 30.12 18:30 al 31.12 18:00).
  - Estado de la última corrida y fuentes que fallaron: `docs/<estado>/estado.json`.

## Reglas para trabajar en este repo
- Antes de editar, `git pull`: el robot sube datos cada media hora.
- No editar `docs/` a mano; lo genera el robot. Los cambios van en `config/` o `generar.py`.
- Los paneles son neutrales: nada de nombres de clientes ni de actores (el repo y las páginas son públicos).
- Revisar una vez al mes que la fecha de "Actualizado automáticamente" sea reciente.

Más detalle en `README.md`.
