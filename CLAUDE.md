# CLAUDE.md

## Automatización activa: paneles de noticias por estado

- **Qué hace:** el robot de GitHub Actions "Actualizar paneles" (`.github/workflows/paneles.yml`) corre `generar.py`, que lee los feeds de los medios y las búsquedas de Google News de `config/<estado>.json` y publica un panel por estado (NL, BC, Sinaloa) en GitHub Pages. Guarda los cambios en `docs/` con commits de `paneles-bot`.
- **Cuándo corre:** cada 30 minutos (minutos 7 y 37, hora UTC) y cinco corridas extra alrededor del corte de las 18:30 h CDMX (18:17, 18:27, 18:33, 18:43 y 18:53). GitHub puede retrasarlas de 15 a 55 minutos u omitir algunas. También se puede correr a mano en Actions → Actualizar paneles → Run workflow.
- **Dónde deja el resultado:**
  - Páginas: https://strategic-north.github.io/paneles/nl/ · /bc/ · /sinaloa/
  - Notas por corte: `docs/<estado>/cortes/AAAA-MM-DD.json` (de las 18:30 h del día anterior a las 18:30 h del día).
  - Estado de la última corrida y fuentes que fallaron: `docs/<estado>/estado.json`.

## Reglas para trabajar en este repo
- Antes de editar, `git pull`: el robot sube datos cada media hora.
- No editar `docs/` a mano; lo genera el robot. Los cambios van en `config/` o `generar.py`.
- Los paneles son neutrales: nada de nombres de clientes ni de actores (el repo y las páginas son públicos).
- Revisar una vez al mes que la fecha de "Actualizado automáticamente" sea reciente.

Más detalle en `README.md`.
