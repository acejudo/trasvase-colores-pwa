# Trasvase

Juego de ordenar agua de colores, sin anuncios. Táctil, niveles infinitos y siempre resolubles, y se instala como app (PWA).

**▶ Jugar: https://acejudo.github.io/trasvase-colores-pwa/**

## Instalar en el móvil

- **iPhone / iPad**: abre el enlace en Safari → Compartir → **Añadir a pantalla de inicio**.
- **Android**: abre el enlace en Chrome → ⋮ → **Instalar app**.

Después de abrirlo una vez con conexión, funciona también sin conexión.

## Publicación

Se publica con GitHub Pages desde la rama `main`, en la raíz del repositorio: cada `push` a `main` actualiza el juego en uno o dos minutos. `index.html` funciona también solo; el resto de archivos sirven para instalarlo y jugar sin conexión.

## Cómo se juega

Toca un tubo y luego otro: el agua de arriba se vierte si el destino está vacío o su color de arriba coincide y queda sitio. El nivel acaba cuando cada tubo tiene un solo color.

## Detalles

- Cada nivel se genera a partir de su número, así que el nivel 37 es siempre el mismo, y se comprueba con un solucionador antes de mostrarlo.
- Dificultad: 3 colores al principio, uno más cada 4 niveles, hasta 12. Siempre hay 2 tubos vacíos.
- Deshacer viene activado y Pista desactivada; las dos se cambian en Ajustes.
- Un gato acompaña la partida: saluda, se alegra al cerrar un bote, celebra al ganar y se duerme si lo dejas solo. Se puede quitar en Ajustes.
- Sonidos al verter (el tono sube al llenarse el bote), al cerrar un bote y al ganar, sintetizados en el propio juego. Se quitan en Ajustes.
- El progreso se guarda en el navegador. No hay anuncios, analítica ni peticiones a terceros.
- Fuente: [Baloo 2](https://github.com/EkType/Baloo2), bajo licencia SIL Open Font License 1.1 (ver `OFL-Baloo2.txt`).

## Actualizar

Antes de cada publicación ejecuta `node herramientas/preparar-publicacion.mjs`: recalcula la Content-Security-Policy (que autoriza el script y el CSS de `index.html` por hash) y sube la versión de `CACHE` en `sw.js` para que los móviles descarguen la nueva versión. Mientras desarrollas, tras cambiar el script o el CSS basta con `node herramientas/actualizar-csp.mjs`.
