# Ruta Cantabria · App

Cuaderno de viaje interactivo (9–16 agosto). Es una app web de un solo archivo (`index.html`) que funciona en móvil, tablet y ordenador, y se puede instalar en la pantalla de inicio.

## Archivos
- `index.html` — la app.
- `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png` — para que se instale como app y funcione sin conexión.

## Publicarla en GitHub Pages (gratis)
1. En GitHub, crea un repositorio nuevo (por ejemplo `ruta-cantabria`). Público.
2. Sube **todos** estos archivos a la raíz del repositorio (botón *Add file → Upload files*, arrástralos y *Commit changes*).
3. Ve a **Settings → Pages**.
4. En *Build and deployment*, *Source*: **Deploy from a branch**. Branch: **main** (o `master`), carpeta **/ (root)**. Guarda.
5. Espera ~1 minuto. GitHub te dará una URL del tipo:
   `https://TU-USUARIO.github.io/ruta-cantabria/`
6. Abre esa URL. ¡Listo! Compártela con el grupo.

## Instalarla como app en el móvil
- **Android (Chrome):** abre la URL → menú ⋮ → *Añadir a pantalla de inicio* / *Instalar app*.
- **iPhone (Safari):** abre la URL → botón *Compartir* → *Añadir a pantalla de inicio*.

Una vez instalada, se abre a pantalla completa como una app normal y funciona sin conexión (los mapas y las fuentes necesitan internet, pero el resto del planner se ve igualmente).

## Actualizar la app
Si cambias `index.html`, vuelve a subirlo y edita una línea en `sw.js`: cambia `ruta-cantabria-v1` por `ruta-cantabria-v2` (y así sucesivamente). Eso fuerza a que los móviles descarguen la versión nueva.

## Nota
Los precios, valoraciones y horarios son orientativos (datos de Google, tarifas adulto de agosto). Conviene confirmarlos al reservar.
