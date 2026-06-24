# Ruta Cantabria · App

Cuaderno de viaje interactivo (9–16 agosto) con dos versiones:

- **`index.html`** — versión de **escritorio/PC** (también vale en cualquier pantalla; en móvil muestra un aviso para saltar a la versión optimizada).
- **`movil.html`** — versión **optimizada para móvil**: navegación inferior tipo app, todo a una columna y botones grandes para el dedo.

Ambas comparten los mismos datos y se enlazan entre sí.

## Archivos del repositorio (súbelos todos a la raíz)
- `index.html`, `movil.html` — las dos versiones de la app.
- `manifest.json`, `manifest-movil.json` — para instalar cada versión como app.
- `sw.js` — funcionamiento sin conexión.
- `icon.svg`, `icon-192.png`, `icon-512.png` — iconos.
- `README.md` — esto.

## Publicar en GitHub Pages
1. Sube **todos** los archivos a la raíz del repositorio.
2. **Settings → Pages → Source: Deploy from a branch → rama `main`, carpeta `/ (root)` → Save.**
3. En ~1 minuto tendrás la URL `https://TU-USUARIO.github.io/TU-REPO/`.
   - PC: esa URL (abre `index.html`).
   - Móvil: `https://TU-USUARIO.github.io/TU-REPO/movil.html` (o entra en la URL normal y pulsa el aviso de arriba).

## Instalar como app en el móvil
Abre `movil.html` en el navegador del teléfono:
- **Android (Chrome):** menú ⋮ → *Añadir a pantalla de inicio* / *Instalar app*.
- **iPhone (Safari):** *Compartir* → *Añadir a pantalla de inicio*.

Funciona sin conexión (los mapas y las tipografías necesitan internet; el resto del planner se ve igual).

## Actualizar
Si cambias algún `.html`, vuelve a subirlo y sube la versión de la caché en `sw.js` (`ruta-cantabria-v2` → `-v3`...). Eso fuerza a los móviles a descargar lo nuevo.

## Nota
Precios, valoraciones y horarios son orientativos (datos de Google, tarifas adulto de agosto). Confírmalos al reservar.
