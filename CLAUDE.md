# Fichas web y catálogo (repositorio mh-fichas)

Sitio público de MH Finance Costa Rica en https://www.mhfinancecr.com/ (GitHub Pages, CNAME). Desde el 17 dic 2026 es la página web oficial (diseño aprobado en Claude Design, paquete MH-web-entrega). **Todo lo que está aquí es público.**

## Qué hay
- `index.html`: **inicio** (portada con carrusel de `img/carrusel/`, buscador, destacadas, categorías, servicios, propietarios, sobre mí). Destacadas: venta = 3 de mayor precio; alquiler = 3 de mayor renta (USD con `TC = 505`); sin precio no entran.
- `propiedades/index.html`: **catálogo** con filtros (op, uso, zona, orden) y parámetros `?op= ?uso= ?zona= ?max=(USD) ?orden=`.
- `propiedades.json`: índice `{v:1, actualizado, items:[mh-data + slug + img]}` de las fichas activas «Con mis datos». Lo leen el inicio, el catálogo y «Otras propiedades» de cada ficha; si falta, revisan las carpetas con la API. **Lo mantiene MH Portadas** (al publicar, retirar o cerrar).
- `colocadas.json` (desde 23 dic 2026): `{v:1,actualizado,items:[{slug,op,uso,tipo,zona,habitaciones,banos,parqueos,construccion,img,fecha,og}]}` con todos los negocios cerrados, sin vencimiento. También `base:{n,at}` (negocios cerrados confirmados por Mario) y `sumados:{"<4 últimos del id>.<ciclo>":ms}` (cierres; cuentan los posteriores a `base.at`): la página muestra el total de 10 en 10 hacia abajo y, sin `base`, no muestra nada. **Quien reescriba el archivo debe conservar esos campos.** Las carpetas `colocada-<clave>/` son cierres anteriores a la página, escogidos en MH Gestión. **Lo mantiene MH Portadas** (ver «Colocadas y reactivar» en su CLAUDE.md). Lo leen el bloque `#colocadas` del inicio (dentro de la sección de propietarios: azul arriba, blanco abajo, «Su propiedad puede ser la próxima en colocarse»; 3 variadas con `coV`, una por clase; si no hay ninguna, no aparece; «Ver todas» desde 4) y `colocadas/index.html`. Si se reconstruye el inicio, conservar la sección y su código.
- `colocadas/index.html`: página «Propiedades colocadas» (filtro Todas / Vendidas / Alquiladas, foto en blanco y negro, etiqueta «Casa vendida», zona y año del cierre; el total va sin año; sin precio, dirección ni nombre). El enlace del menú se llama «Vendidas y alquiladas» y aparece solo con 4 o más (`COLO_NAV`, el mismo código en inicio, catálogo, esta página y las fichas nuevas).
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
- Solo `index.html`, `propiedades/index.html` y `colocadas/index.html` se editan aquí; el resto lo maneja MH Portadas.
- Probar el catálogo en navegador antes de publicar; publicar en `main` con un mensaje claro en español.
- El usuario escribe en español de Costa Rica (voseo) y no es programador: explicar en palabras simples.

## Google Analytics
- El inicio y el catálogo llevan al principio del `<head>` Google Analytics 4 `G-7HG6DTGF34` (gtag.js, sin Tag Manager, desde 17 dic 2026) con los eventos `clic_whatsapp`, `clic_correo` y `clic_llamada` (mismo bloque `GA_TAG` de MH Portadas). Si se reconstruyen esas páginas, conservarlo. Las fichas `-c` no llevan etiqueta.
- `/no-contar/` (desde 25 dic 2026): al abrirla, ese navegador queda marcado (localStorage `mh_no_contar`) y Analytics no cuenta sus visitas; es para los aparatos de Mario. El trozo que lo revisa va justo antes de `gtag("js"…)` en todas las páginas con Analytics: conservarlo.

## Formulario para propietarios (inicio, desde 23 dic 2026)
- Sección `#propietarios` del inicio: botón rojo «Quiero vender o alquilar mi propiedad» (`[data-pr]`) abre el formulario `#prm`/`#prf` (mismas clases `.svm/.svb/.sbt` que «Solicitar visita»: en celular sube desde abajo, en computadora centrado). Debajo, «Escribirme por WhatsApp» (translúcido) y «O escríbame a mario.herrera@mhfinancecr.com» (mailto). Si la dirección termina en `#propietario`, el formulario se abre solo.
- El enlace «mario.herrera@mhfinancecr.com» también abre el formulario (`data-pr`; el mailto queda de respaldo).
- **No publica nada**: dos botones de envío (`data-via`): «Enviar por WhatsApp» abre `https://wa.me/50660401917?text=…` con el formato fijo de abajo; «Enviar por correo» abre `mailto:mario.herrera@mhfinancecr.com` con asunto «Solicitud de propietario: {Venta|Alquiler} · {tipo} · {zona}» y el mismo contenido en texto simple (líneas «- Nombre:», «- Operación:», «- Tipo:», «- Zona:», «- Precio esperado:», «- Disponible:», cierre «(Solicitud de propietario enviada desde www.mhfinancecr.com)»). La página no guarda nada.
- Campos: nombre*, qué desea hacer* (Vender/Alquilar), tipo* (Casa, Apartamento, Casa en condominio, Lote, Local comercial, Oficina, Bodega, Otro), zona*, moneda ($/₡) y precio (opcional; etiqueta «Alquiler mensual esperado» si es alquiler), disponibilidad (Ya está disponible / En 1 mes / En 2 o 3 meses / Más adelante).
- Eventos GA: `abrir_solicitud_propietario` {pagina} y `solicitud_propietario` {operacion: venta|alquiler, tipo, canal: whatsapp|correo}. Sin datos personales.
- El código vive en el armador fuera del repo (`blk_prop.html` + `propietario_patch.py`): si se reconstruye el inicio, conservarlo.
- **Formato FIJO del mensaje** (lo leerá MH Gestión; no cambiarlo sin actualizar Gestión). Viñetas solo «•» (♦️ y los emojis llegan dañados en WhatsApp de Mac).
```
*MH FINANCE COSTA RICA*
_Solicitud de propietario_
━━━━━━━━━━━━━━━

Hola Mario, quiero *{vender|alquilar}* mi propiedad. Le comparto los datos:

• *Nombre:* {nombre}
• *Operación:* {Venta|Alquiler}
• *Tipo:* {tipo}
• *Zona:* {zona}
• *Precio esperado:* {$|₡}{monto con puntos de miles}{« al mes» si es alquiler} | Por definir
• *Disponible:* {opción}

━━━━━━━━━━━━━━━
_Enviado desde_ https://www.mhfinancecr.com/{vender|alquilar}/
```
- `vender/` y `alquilar/` (desde 24 dic 2026): páginas solo para la vista previa del mensaje (portada «Quiero vender/alquilar mi propiedad», `portada.jpg`); al abrirlas llevan al formulario `/#propietario`. No son fichas ni salen en el catálogo. El enlace va fuera de la cursiva para que el guion bajo no lo dañe.

## «¿No encontró la propiedad que busca?» (desde 24 dic 2026)
- Sección `#busco` en el inicio (después de las categorías), al final del catálogo y al final de `/colocadas/`: botones `[data-busco=comprar|alquilar]` que abren el formulario, y enlace a «Vendidas y alquiladas». Conservarla si se reconstruyen esas páginas, junto con `<script src="/busco.js" defer>`.
- `busco.js` lo genera `MHWEB.buscoJS()` de MH Portadas: no editarlo a mano.
- `busco-comprar/` y `busco-alquilar/`: páginas solo para la vista previa del mensaje en WhatsApp; al abrirlas llevan a `/#busco-comprar` o `/#busco-alquilar`, que abre el formulario. Eventos GA: `abrir_busqueda`, `solicitud_busqueda` {operacion, tipo}. La página no guarda nada.

## Filtros, datos para Google y opiniones (desde 24 dic 2026)
- Catálogo: filtros «Habitaciones» (`?hab=1..5`) y «Precio máximo» (`?max=` en USD; lista `TOP` por operación, con el equivalente en colones según `TC`; siempre activa: con «Todas» sale en dos grupos y al escoger un precio se marca sola la operación). «Quitar filtros» (`#f-lim`). La lista de precios del buscador del inicio es la misma.
- Filtros «Acepta mascotas» y «Amueblado»: se probaron el 26 dic 2026 y Mario los quitó el mismo día. No volver a proponerlos.
- Datos para Google (schema.org, JSON-LD): en cada ficha activa «Con mis datos» justo después del `canonical` (lo genera `MHWEB.ldFicha` de MH Portadas) y en el inicio (`ldNegocio` + sitio). Nunca en las `-c`. Sin dirección de Mario. No poner ahí las opiniones (Google no lo permite para el propio negocio).
- `opiniones.json` = `{v:1,actualizado,items:[{id,nombre,rol,zona,fecha:'AAAA-MM',texto}]}`: lo escribe MH Portadas (Ajustes → Opiniones de clientes). Sección `#opiniones` del inicio, antes de «Sobre mí»; sin opiniones no aparece. **Solo reales y con permiso del cliente; nunca inventar ejemplos.**
- `opinion/` (desde 25 dic 2026): formulario para que el cliente deje su opinión. **No publica ni guarda nada**: abre WhatsApp con el formato fijo de abajo, y Mario la revisa y la publica desde MH Portadas («Pegar opinión recibida»). Si dice que no la publique, la app no la carga. Lleva `mh-estado` para no salir en el catálogo. Eventos GA: `abrir_opinion`, `opinion_enviada` {permiso}. No cambiar el formato sin actualizar `opLee` en MH Portadas.
```
*MH FINANCE COSTA RICA*
_Opinión de cliente_
━━━━━━━━━━━━━━━

Hola Mario, le comparto mi opinión:

• *Nombre:* {nombre}
• *Qué hizo:* Compré una propiedad | Vendí mi propiedad | Alquilé mi propiedad a un inquilino | Encontré un alquiler
• *Zona:* {zona, solo si la escribe}
• *Permiso:* Sí, puede publicarla en su página con ese nombre | No, es solo para usted

*MI OPINIÓN*
{texto en un solo párrafo, hasta 400 letras}

━━━━━━━━━━━━━━━
_Enviado desde_ https://www.mhfinancecr.com/opinion/
```
- `slug/visita/` (desde 24 dic 2026): vista previa del mensaje de «Solicitar visita» / «Agendar visita» con la foto de esa propiedad. La publica y la borra MH Portadas junto con la ficha.

## Video de cada ficha (desde 24 dic 2026)
- `.github/workflows/videos.yml` corre cuando cambia `propiedades.json` (publicar, cambiar o cerrar una propiedad), cada madrugada y a mano («Run workflow»). Usa `video/video.py` de mh-portadas: hace el video que falta o cambió, lo pone de primero en la ficha y quita los de propiedades que ya no están.
- Si existe `slug/video/recorrido.json` (lo sube Mario desde MH Portadas junto con `recorrido.mp4`/`.webm`), el video se arma con ese recorrido en vez de las fotos. No borrarlos: hacen falta para rehacerlo si cambia el precio.
- Archivos: `slug/video/{video.mp4,portada.jpg}` y `videos.json` (`{v:1,items:{slug:{k,t,d,p}}}`; lo lee MH Portadas al publicar). No editarlos a mano. En las fichas, el bloque va entre `<!--mhv-->` y `<!--/mhv-->`.
- El de historias y estados **no está en la página** (desde 25 dic 2026, para no llegar al límite de 1 GB): vive en la rama `redes` de este repositorio, `<slug>.<sello>.mp4`, y `videos.json` lo anota en `rb` (con `rk` y `rt`). Lo sube y lo limpia `video.py`; la rama no tiene historial. No borrarla ni juntarla con `main`.
- Tarda cerca de 1 minuto por video, más 1 o 2 de preparación. `video.py` además pide la actualización de GitHub Pages por si no arranca sola. Cada video pesa de 6 a 16 MB: si el sitio se acerca a 1 GB (límite de GitHub Pages), subir `-crf` en `video.py`.
- Solo datos públicos. Las `-c` no llevan video (muestra el teléfono de Mario).

## Fotos nítidas (desde 24 dic 2026)
- El mismo flujo de los videos mejora primero las fotos publicadas (`mejora_fotos`, explicación en el CLAUDE.md de mh-portadas): mismo nombre, sin recortar, 2048 px de lado largo. `nitidas.json` (`{v:1,fotos:{ruta:huella}}`) dice cuáles ya están; no editarlo a mano.

## Imágenes para compartir (desde 24 dic 2026)
- Catálogo: `og-propiedades-2.jpg`. Vendidas y alquiladas: `og-colocadas.jpg` (fotos reales de cierres, en blanco y negro). Inicio: `og-inicio-3.jpg`. El Linktree (repo `qr`) lleva una de la misma familia. Si se cambia una, ponerle **nombre nuevo**: WhatsApp guarda la anterior.
- `enlaces/`: desde el 31 dic 2026 es la página de contacto y redes (el Linktree) con dirección propia; antes solo llevaba a mhfinancecr.github.io/qr/. Misma página que el `index.html` del repo `qr`, que sigue atendiendo los QR de rótulos (`?r=`). `portada-3.jpg` es su vista previa. Lleva `mh-estado` para no salir en el catálogo.

## Etiquetas automáticas (desde 24 dic 2026)
- `propiedades.json` lleva `desde` y `baja` (los escribe MH Portadas): «Recién publicada» 7 días y «Rebajado» 30. Explicación en el CLAUDE.md de mh-portadas.

## Distribución o plano (desde 24 dic 2026)
- Botón «Ver distribución» en la ficha y en su `-c`, entre `<!--mhp-->` y `<!--/mhp-->` (lo pone `MHWEB.ponPlano` de MH Portadas). El dibujo es `slug/plano-<sello>.{svg|webp|jpg}`; `planos.json` = `{v:1,items:{slug:{f,n}}}` dice cuál es y su nota. No editarlos a mano: los maneja la app.
- `planos/lista.json` + `planos/cipreses/*.svg`: dibujos listos por condominio para escoger por número en la app (`{v:1,grupos:[{busca,nombre,n,items:[{id,f,patio?}]}]}`). Cipreses: 1=5, 2=6, 3=7, 4=8 (mismo dibujo; los otros son espejo). Medidas de dormitorios sin clóset, dadas por Mario. Nunca publicar el plano original del condominio ni el número de apartamento.

## Sección nueva de las fichas (desde 25 dic 2026)
- Condiciones, «Cómo se paga el ingreso», «Tome en cuenta», amenidades y «La zona» las arma `MHWEB.CX` de MH Portadas (explicación en su CLAUDE.md). `slug/zona-<sello>.jpg` es solo la zona aproximada. Nunca poner aquí coordenadas, dirección exacta ni notas privadas. `<script id="mh-texto">` guarda el texto original para recuperar la propiedad en la app: no quitarlo.

## Imágenes de la firma de correo (desde 25 dic 2026)
- `img/firma/firma-m4.png` y `firma-icq-{instagram,facebook,whatsapp}.png` (azul #1D1F3F, WhatsApp más pequeño; `firma-icr-*` = los mismos en rojo #B3132E; los íconos van en columna entre los datos y el logo: idea de Mario; las demás de esa carpeta son versiones anteriores): las usa la firma de los correos de Mario (Gmail no muestra SVG ni imágenes `data:`). **No borrarlas, moverlas ni cambiarles el nombre**: se romperían también en los correos ya enviados. Aquí solo van las imágenes; el texto de la firma no se sube.

## Venta y alquiler a la vez (desde 27 dic 2026)
- Un ítem de `propiedades.json` con `op:'venta'` puede traer `tambien:{op:'alquiler',precio,moneda,periodo:'mes',precioTexto}` (lo escribe MH Portadas). `RT.como` lo muestra como alquiler al filtrar «En alquiler» (catálogo) y en las destacadas de alquiler (inicio); `RT.card` agrega la píldora «También en alquiler · …». Si se reconstruyen las páginas, conservarlo (mismo código que `MHWEB` en MH Portadas).

## Enlaces cortos de las fichas (desde 28 dic 2026)
- Carpetas de 4 números (`8913/`, `4459/`…): los últimos 4 del slug de cada ficha activa. Son páginas que solo llevan a la ficha (`location.replace`), con su propia vista previa (og) y `noindex`. `?f`, `?i` y `?w` agregan `utm_source=facebook|instagram|whatsapp&utm_medium=social` (los lee el resumen semanal). Las arma MH Portadas en cada publicación (`cortoFile`, dentro de `idxFiles`): no editarlas a mano. No llevan `mh-estado` ni `mh-data`.

## Logo (desde 30 dic 2026, aprobado por Mario y su diseñador)
- Trazos nuevos en `LOGO_PATH` y `MHP` (`M` = la M con FINANCE, `H`, `WHITE` = M + espacio + H), con `viewBox="0 0 677 727"` y `translate(0,727) scale(0.1,-0.1)`. No redibujarlos, no quitarle las patas a la M ni redondear las puntas de la H.
- Colores exactos: M y FINANCE `#21234C`, H `#6E1C1E`; en blanco, todo `#FFFFFF`. Nada dorado en el logo ni en los íconos.
- El monograma va **siempre con FINANCE**. Única excepción: `favicon.svg` (pestaña del navegador).
- Las fichas para corredores (`-c`) no llevan marca.
- Imágenes para compartir con el logo nuevo (30 dic 2026): `og-inicio-4.jpg`, `og-propiedades-3.jpg`, `og-colocadas-2.jpg` y `portada-2.jpg` en `vender/`, `alquilar/`, `busco-comprar/`, `busco-alquilar/`, `opinion/` y `enlaces/`. Las anteriores se dejaron porque hay enlaces ya compartidos que las usan.
- `opinion/` (30 dic 2026): título «¿Cómo calificaría mi servicio como corredor?», pregunta «¿En qué le acompañé?» (las opciones y el formato del mensaje no cambian), permiso «¿Me autoriza a publicar su comentario en mi página web?». Imagen para compartir `opinion/portada-3.jpg`. `?vendio|compro|alquilo|inquilino` escoge la opción sola.

## Página del QR del gafete (desde 31 dic 2026)
- `gafete/01/index.html`: la abre el QR del reverso del gafete de Mario para que un guarda o un banco confirme quién es. **No enlazarla desde ninguna parte del sitio** (menú, inicio, catálogo, sitemap): decisión de Mario. Lleva `noindex` y `mh-estado`. Mismo estilo de la página y de las portadas de WhatsApp; el verde solo se usa en «Gafete vigente».
- La cédula personal de Mario **no va** (ni parcial): decisión suya. La cédula jurídica sí.
- Las dos versiones: `gafete/vigente.txt` y `gafete/no-vigente.html`. **MH Portadas** (Ajustes → Mi gafete) copia una u otra encima de `gafete/01/index.html` y anota `gafete/estado.json` = `{v:1,items:{"01":{e:'vigente'|'perdido'|'cambiado',f:'AAAA-MM-DD'}}}`. Si se cambia el diseño, cambiar la versión y también `01/index.html` (si está vigente).
- Cada gafete impreso nuevo lleva su número (`02`, `03`…) y su propio QR: nunca repetir un número, porque el perdido volvería a salir vigente.
- `gafete/foto.jpg` (900 px de ancho; para cambiarla, mismo nombre), `holograma.png` y `portada-2.jpg` (vista previa del enlace, con el gafete en miniatura).

- El estado va siempre como `<strong>Gafete vigente</strong>` / `<strong>Gafete no vigente</strong>`: MH Portadas busca ese texto exacto para confirmar el cambio.
- Sin botón de llamar (decisión de Mario, 31 dic 2026): el contacto es por WhatsApp.
- Diseño nuevo (31 dic 2026, pedido por Mario): portada con la piscina como el inicio, nombre grande a la izquierda y tarjeta inclinada con la foto a la derecha (en celular, la foto arriba); franja blanca con WhatsApp / Correo / Enviármelo o compartirlo; cuatro tarjetas de datos y un cierre azul hacia propiedades y propietarios. Usa `/img/carrusel/01-piscina-*.webp`.

## «Sobre mí» sin holograma (31 dic 2026; decisión de Mario)
- Se probó `img/holograma.png` en la tarjeta `#sobre` y fijo de fondo en toda la página: Mario **descartó los dos** (se veía cortado). No volver a ponerlo en el fondo de la página ni de una tarjeta completa.
- Pendiente, cuando llegue su foto profesional: recuadro inclinado con la foto (como en la página del gafete), con el holograma pequeño solo en la esquina de ese recuadro. El nombre y el cargo van solo en el recuadro y se quitan de arriba, para no repetirlos.

## Imágenes para compartir con la piscina de fondo (desde 31 dic 2026; aprobado por Mario)
- Todas llevan de fondo la primera foto del carrusel (`01-piscina`) con capa azul, franja roja en diagonal, logo horizontal y, a la derecha, un recuadro inclinado con el holograma. **Holograma solo en el recuadro, nunca en el fondo** (Mario: hacía ruido). Archivos: `portada-3.jpg` (enlaces, vender, alquilar, busco-*), `opinion/portada-4.jpg`, `og-inicio-5`, `og-propiedades-4`, `og-colocadas-3`. Contacto (`enlaces/`, Linktree) y `gafete/portada-2.jpg` llevan el gafete en miniatura con la foto de Mario: **si cambia la foto del gafete, rehacerlas con nombre nuevo**. `gafete/portada-no.jpg` (gafete no vigente) va sin foto ni nombre.
- `slug/visita/` y `colocada-*/`: las arma `coloCanvas` de MH Portadas con el mismo fondo. El `?v=3` en su `og:image` es para que WhatsApp no use la imagen vieja.
- La imagen de cada ficha sigue siendo la foto de esa propiedad: no ponerle la piscina.
