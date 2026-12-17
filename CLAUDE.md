# Fichas web y catálogo (repositorio mh-fichas)

Sitio público de MH Finance Costa Rica en https://mhfinancecr.github.io/mh-fichas/ (GitHub Pages). **Todo lo que está aquí es público.**

## Qué hay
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
