# Fichas web y catálogo (repositorio mh-fichas)

Sitio público de MH Finance Costa Rica en https://www.mhfinancecr.com/ (GitHub Pages, CNAME). Desde el 17 dic 2026 es la página web oficial (diseño aprobado en Claude Design, paquete MH-web-entrega). **Todo lo que está aquí es público.**

## Qué hay
- `index.html`: **inicio** (portada con carrusel de `img/carrusel/`, buscador, destacadas, categorías, servicios, propietarios, sobre mí). Destacadas: venta = 3 de mayor precio; alquiler = 3 de mayor renta (USD con `TC = 505`); sin precio no entran.
- `propiedades/index.html`: **catálogo** con filtros (op, uso, zona, orden) y parámetros `?op= ?uso= ?zona= ?max=(USD) ?orden=`.
- `propiedades.json`: índice `{v:1, actualizado, items:[mh-data + slug + img]}` de las fichas activas «Con mis datos». Lo leen el inicio, el catálogo y «Otras propiedades» de cada ficha; si falta, revisan las carpetas con la API. **Lo mantiene MH Portadas** (al publicar, retirar o cerrar).
- Inicio y catálogo comparten el mismo código que las fichas (`MHWEB` en MH Portadas: encabezado, pie, tarjetas, `fichaPage`, `noDispPage`). Si se cambia el diseño, cambiarlo en los dos lados.
- Lo de abajo («catálogo» viejo) ya no aplica: quedó como referencia de reglas.
- `index.html`: catálogo «Propiedades disponibles». Lista las carpetas del repositorio con la API de GitHub, lee cada ficha y arma las tarjetas con filtros Todas / En venta / En alquiler.
  - No muestra carpetas que terminan en `-c` (versión para corredores).
  - No muestra fichas con `<meta name="mh-estado">` (retiradas desde MH Portadas) ni las que tienen etiqueta VENDIDO/ALQUILADO.
- Foto de cada tarjeta: primero la miniatura de `<meta name="mh-thumb">` de la ficha; si no hay, la foto principal (JPG o WebP); si no, la imagen og.
- Datos de cada ficha para la página web: `<script type="application/json" id="mh-data">` en el `<head>` de `slug/index.html` (lo genera MH Portadas desde 2.3.8; las fichas publicadas antes no lo tienen hasta que se vuelvan a publicar).
- `slug/` y `slug-c/`: cada ficha web (index.html, fotos, imagen og). Las genera y publica **MH Portadas**; no editarlas a mano.
- `rotulos.json`: asigna cada rótulo físico con QR (R-01, R-02…) a una ficha. Lo usa el Linktree del repositorio `qr`.
- `sync.dat`: archivo **cifrado** que publica MH Portadas para MH Gestión. No editar ni borrar.
- `.nojekyll`: necesario para GitHub Pages.

## Cómo trabajar
- Solo `index.html` (catálogo) se edita aquí; el resto lo maneja MH Portadas.
- Probar el catálogo en navegador antes de publicar; publicar en `main` con un mensaje claro en español.
- El usuario escribe en español de Costa Rica (voseo) y no es programador: explicar en palabras simples.

## Google Analytics
- El inicio y el catálogo llevan al principio del `<head>` Google Analytics 4 `G-7HG6DTGF34` (gtag.js, sin Tag Manager, desde 17 dic 2026) con los eventos `clic_whatsapp`, `clic_correo` y `clic_llamada` (mismo bloque `GA_TAG` de MH Portadas). Si se reconstruyen esas páginas, conservarlo. Las fichas `-c` no llevan etiqueta.
