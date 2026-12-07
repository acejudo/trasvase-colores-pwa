# Trasvase: contexto del proyecto

Juego web de ordenar agua de colores entre tubos ("water sort puzzle"). Es un proyecto personal **sin anuncios, sin dependencias y sin paso de compilación**. Se publica en GitHub Pages y se instala como PWA en el móvil.

## Principios (no romperlos)

- **Simple**: HTML + CSS + JS plano en un único `index.html`. Sin frameworks, sin npm, sin bundler.
- **Táctil primero**: se juega en el móvil, en vertical y con una sola pantalla sin scroll.
- **Funciona solo**: `index.html` debe funcionar aunque se abra sin el resto de archivos. El resto sirve solo para la PWA.
- **Ayudas**: Deshacer viene activado por defecto y Pista desactivada; las dos se cambian en Ajustes. Reiniciar siempre está visible y pide un segundo toque si hay movimientos.
- **Niveles deterministas**: el nivel N es siempre el mismo en cualquier dispositivo.
- Textos de la interfaz en **español**.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Todo el juego: CSP, estilos, marcado y lógica. Al final del script registra el service worker. |
| `sw.js` | Service worker: caché para jugar sin conexión. Contiene la constante `CACHE` con la versión. |
| `manifest.webmanifest` | Manifiesto PWA: nombre, colores, orientación vertical e iconos. |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Iconos. Los PNG se generaron desde el SVG. |
| `baloo2-latin.woff2`, `OFL-Baloo2.txt` | Fuente Baloo 2 (subconjunto latino, variable 400–800) alojada en el repositorio, y su licencia SIL OFL 1.1, que debe acompañarla. |
| `README.md` | Descripción pública del repositorio. |
| `herramientas/actualizar-csp.mjs` | Recalcula la CSP de `index.html` (no se publica en la caché de la PWA). |
| `herramientas/preparar-publicacion.mjs` | **Ejecutar antes de cada publicación**: comprueba LF, recalcula la CSP, verifica `FILES` y sube `CACHE` solo si hay cambios publicados y aún no se subió. |
| `.gitattributes`, `.gitignore` | Fuerzan saltos de línea LF (necesario para los hashes de la CSP) e ignoran archivos locales. |

## Seguridad: Content-Security-Policy por hash

`index.html` empieza con un `<meta http-equiv="Content-Security-Policy">` que solo permite ejecutar **el** `<script>` y **el** `<style>` cuyo hash sha256 coincide. Así se mantiene el archivo único sin permitir código inyectado.

- **Después de cualquier cambio en el `<script>` o en el `<style>`, ejecuta `node herramientas/actualizar-csp.mjs`** (y `--comprobar` antes de un commit). Si no, el navegador bloquea el código y el juego aparece vacío, también en local.
- Solo debe haber un `<script>` y un `<style>` en línea. Nada de `onclick=`, `style="…"` en el marcado ni `innerHTML` con atributos `style`: los estilos dinámicos se ponen con `el.style.x = …` o `el.style.setProperty('--var', …)`, que la CSP sí permite.
- Archivos siempre con saltos de línea LF: con CRLF los hashes cambian.
- Live Server inyecta un script de recarga automática que la CSP bloquea: el juego funciona, pero hay que recargar a mano.
- `load()` valida y reconstruye lo guardado en `localStorage` (que comparten todas las páginas de `usuario.github.io`); si algo no encaja, empieza en el nivel 1.

**Al cambiar cualquier archivo publicado, sube la versión de `CACHE` en `sw.js`** (`trasvase-v1` → `trasvase-v2`…); `node herramientas/preparar-publicacion.mjs` lo hace solo, no editarla a mano. Si no se hace, los móviles con la app instalada siguen sirviendo la versión antigua. Si se añade un archivo nuevo, inclúyelo también en la lista `FILES` de `sw.js`. La instalación descarga `FILES` con `cache: 'reload'` para saltarse la caché HTTP del navegador (GitHub Pages sirve con `max-age=600`); no quitarlo, o una versión nueva podría guardar archivos antiguos. Al activarse, `sw.js` borra solo las cachés con prefijo `trasvase-`: todas las páginas de `usuario.github.io` comparten el almacén de cachés, y borrar las demás dejaría sin modo offline a otros juegos del usuario.

## Estructura de `index.html`

El script está envuelto en un bloque `{ … }` y se organiza en secciones marcadas con comentarios `/* ---------- … ---------- */`:

1. **Constantes**: `COLORS` (12 colores en hex), `CAP = 4` (capacidad de cada tubo) y `KEY = 'trasvase-v1'` (clave de localStorage). También `RM`, que indica si el usuario prefiere movimiento reducido.
2. **Reglas**: funciones puras sobre un array de tubos.
   - `top`, `run` (cuántas unidades del mismo color hay arriba), `full1` (tubo lleno de un solo color), `done`, `won`.
   - `canPour(ts,a,b)`: el origen no está vacío ni completo, el destino tiene sitio, y el destino está vacío o su color de arriba coincide.
   - `amount`: se vierte todo el bloque superior del mismo color que quepa. `apply` devuelve un estado nuevo.
3. **Solucionador**: `solve(start, limit)` hace una búsqueda en profundidad con memoria.
   - La clave del estado ordena los tubos para tratar como iguales los estados simétricos.
   - `moves()` poda movimientos inútiles: no mueve un tubo de un solo color a uno vacío, y entre varios tubos vacíos solo prueba el primero. Además, prueba antes los vertidos sobre el mismo color que los vertidos a un tubo vacío.
   - Devuelve la lista de movimientos `[[a,b],…]` o `null`. `limit` es el número máximo de nodos que explora.
4. **Generador**: `genLevel(L)`.
   - Usa un RNG con semilla (`mulberry32`). La semilla es `L*9973 + intento*7919 + 17`.
   - Elige `colorsFor(L)` colores al azar de la paleta, baraja las unidades y las reparte en tubos llenos. Después añade **2 tubos vacíos**.
   - Descarta los repartos con un tubo ya completo o con demasiadas parejas adyacentes iguales (niveles demasiado fáciles).
   - Valida cada nivel con `solve(ts, 60000)` y reintenta hasta 80 veces.
   - ⚠️ Cambiar `COLORS`, la fórmula de la semilla o la lógica de baraja **cambia todos los niveles**: el nivel N dejaría de ser el mismo que antes.
5. **Dificultad**: `colorsFor(L) = min(12, 3 + floor((L-1)/4))`, es decir, 3 colores en los niveles 1 a 4 y uno más cada 4 niveles, hasta 12 colores a partir del nivel 37.
6. **Estado y guardado**: `S = {level, start, tubes, hist, moves, best, opts:{undo, hint, pet, sound}}`. `pet` (mascota) y `sound` (sonido) vienen activados; las partidas guardadas sin esos campos los toman como activados.
   - Se guarda en `localStorage[KEY]` tras cada acción. `hist` se limita a 300 estados.
   - `start` es el estado inicial del nivel y lo usa Reiniciar.
7. **Diseño del estante**: `layout()` prueba repartir los tubos en 1 a 4 filas y elige el reparto que da el tubo más grande sin salirse de `#rack`.
   - El resultado queda en `geo` y en las variables CSS `--tw` (ancho del tubo), `--u` (alto de una unidad) y `--th` (alto del tubo).
   - Un `ResizeObserver` vuelve a dibujar cuando cambia el tamaño.
8. **Dibujo**: `render()` reconstruye todo el estante con `createElement` (helper `div(clase)`) y `replaceChildren`; los colores van en `--c`/`--glow` con `style.setProperty`.
   - Cada `.slot` contiene un `.tube` con estas capas: `.glass`, `.liq` (con un `.unit` por unidad), `.shine`, `.lip` y `.cork`.
   - `.liq` usa `flex-direction: column-reverse`, así que el último hijo es la superficie del agua.
9. **Animación de vertido**: `pour(a,b)` es asíncrona y mientras dura `busy = true` bloquea los toques. Sigue estos pasos:
   1. El tubo origen se traslada sobre el destino y se inclina ±72°, con `transform-origin` en la boca.
   2. Aparece un `.stream` (chorro) del color.
   3. Las unidades del origen bajan su altura a 0 y en el destino se crean unidades que crecen.
   4. El tubo origen vuelve a su sitio.
   5. Se actualiza el estado, se guarda y se dibuja de nuevo.
   6. Se comprueba si el nivel está ganado o atascado.

   Los tiempos se controlan con `wait(ms)`, que se acorta si el usuario prefiere movimiento reducido.

   ⚠️ Todo lo que cambie `S` (Reiniciar, Deshacer, Pista, Ajustes, Ir al nivel, Volver al 1) debe empezar con `if(busy)return;`. Si no, al terminar `pour()` aplicaría el movimiento sobre un estado distinto y corrompería los tubos guardados.
10. **Interacción**: `tap(i)` aplica estas reglas:
    - Un primer toque selecciona y levanta el tubo.
    - Tocar un destino válido hace el vertido.
    - Tocar otro tubo con agua cambia la selección.
    - Tocar un tubo no válido lo hace temblar con la clase `.shake`.
    - Tocar fuera de los tubos quita la selección.
11. **Pista**: llama a `solve(S.tubes, 150000)` y resalta el primer movimiento, con borde dorado en el origen y discontinuo en el destino, durante 2,6 s. El par resaltado se guarda en `hint` para que sobreviva a un nuevo dibujado. Si desde el estado actual no hay solución, muestra un aviso.
12. **Victoria**: aparece una tarjeta con "Siguiente nivel" y una explosión de gotas de colores. Además, cada tubo completado muestra un corcho.
13. **Ajustes**: interruptores de Deshacer, Pista, Mascota y Sonido (al activar Sonido suena una muestra), "Ir al nivel N" y "Volver al 1". Este último pide un segundo toque para confirmar, porque no se usan `confirm()` ni `alert()`.
    - **Reiniciar** también pide confirmación si hay movimientos (está junto a Deshacer y es fácil pulsarlo sin querer): el primer toque pone el botón en rojo (clase `.arm`) y muestra un aviso; un segundo toque en 3 s reinicia. Pasado el tiempo, o al tocar cualquier otra cosa (un `pointerdown` en captura llama a `disarm()`), se cancela. Con 0 movimientos reinicia directamente.
14. **Mascota** (sección `mascota`): un gato en SVG fijo en el marcado (`#pet`, a la derecha del título: `.lvl` no crece y `.btns` lleva `margin-left:auto`) con un bocadillo `#say`.
    - La cara se elige con `data-f`: `idle`, `hello`, `happy`, `party`, `worried`, `think`, `sleep`. Cada parte variable del SVG tiene la clase `v` y una `c-…`; el CSS muestra las de cada cara. Nada se genera como HTML: el texto va con `textContent` y el color del borde del bocadillo con `style.setProperty('--say', …)`.
    - `petSay(cara, frase, ms, color)` cambia la cara y muestra la frase; vuelve a `idle` pasados `ms`. Las frases salen al azar de `PH` (con `Math.random`, que no afecta a los niveles).
    - Reacciones: saluda al arrancar y en cada nivel nuevo; se alegra al cerrar un bote (borde del color del bote; "¡Ya vas por la mitad!" con 6+ colores y "¡Solo queda uno!"); dice "¡Ya casi!" al juntar 3 del mismo color solas en un bote (no si habló en el movimiento anterior); anima cada 5–8 movimientos sin frases (`quiet`/`quietMax`, `PH.cheer`); celebra al ganar; se preocupa si no quedan movimientos, si la pista no encuentra solución o al armar Reiniciar; piensa al dar una pista; responde si se le toca; se duerme tras 40 s sin toques y se despierta con el siguiente.
    - Interruptor "Mascota" en Ajustes. Con movimiento reducido no hay animaciones (parpadeo, orejas, salto, zzz).
    - Cabecera ajustada: `fit()` (al final de `render()` y al cargar la fuente) reduce la letra del título (mín. 20 px) y de la línea de colores (mín. 10 px) si no caben en una línea, y centra el gato con la línea del título (`translateY` en `#petw`); por debajo de 375 px el gato mide 34 px. Caso más apretado: 360 px, nivel 40, Deshacer y Pista activados.
15. **Sonido** (sección `sonido`): todo sintetizado con Web Audio, sin archivos (funciona sin conexión y no afecta a la CSP).
    - El `AudioContext` solo se crea dentro de un toque (`audio(true)` en un `pointerdown` en captura); antes, `audio()` devuelve `null` y los sonidos no suenan. Así no hay avisos de autoplay si se llama a `win()` al arrancar.
    - `tone(f,{f2,t,d,type,v})`: un tono con envolvente, opcionalmente con barrido de frecuencia. Salida común `OUT` (ganancia .9). Pico medido ~0,3: sin saturar.
    - `sndPour(desde,k)`: burbujas cuyo tono sube con el nivel del bote destino (como al llenar una botella) sobre un siseo de ruido filtrado; dura lo que la animación (~0,42 s). Se llama en `pour()` cuando el líquido empieza a moverse.
    - `sndCork()` al cerrar un bote; `sndWin()` en `win()`; `sndBad()` en `shake()`; `sndMeow()` al tocar el gato (sierra con filtro que va de "i" a "au").
    - En iPhone, el modo silencio puede silenciarlo: depende del sistema.
16. **Arranque**: `start()` carga el estado guardado o genera el nivel 1.
    - Las llamadas a `window.claude?.hot` solo sirven para la vista previa en Claude. Fuera de ella no hacen nada y se pueden borrar sin problema.

## Diseño visual

- Fondo de noche índigo con brillos radiales, fijo en oscuro (`color-scheme: dark`). Los tubos son de cristal blanco y el color lo pone el agua.
- Tipografías: **Baloo 2** para títulos y números, y la fuente del sistema para el resto. Baloo 2 se sirve desde `baloo2-latin.woff2` (`@font-face` al principio del `<style>`), no desde Google Fonts, para no enviar la IP del jugador a terceros; el service worker la guarda para jugar sin conexión. Si falta el archivo se usa la fuente del sistema.
- Se permite el zoom con dos dedos (accesibilidad); `touch-action: manipulation` en `body` evita el zoom con doble toque.
- Botones redondos de 44 px y área táctil en todo el `.slot`, no solo en el tubo.
- `[hidden]{display:none!important}` es necesario: sin esta regla, los modales `.veil` (con `display:grid`) no se ocultan.
- Se respeta `prefers-reduced-motion`.

## Probar

- En local: Live Server en VS Code, o abrir `index.html` directamente. El service worker solo se registra en https, así que en local no hay modo sin conexión, y es normal.
- Comprobar siempre en tamaño de móvil (unos 390×800) y con el nivel 40 (14 tubos), que es el caso más apretado.
- Atajo para probar: Ajustes → activar Pista → pulsar Pista y seguirla resuelve cualquier nivel.
- Para empezar de cero: Ajustes → Volver al 1, o borrar `localStorage['trasvase-v1']`.

## Despliegue

Repositorio `trasvase-colores-pwa` en GitHub (carpeta local con el mismo nombre), con GitHub Pages servido desde `main`, en la raíz. Hacer `push` a `main` publica en 1 o 2 minutos, en `https://TU-USUARIO.github.io/trasvase-colores-pwa/`.

## Decisiones tomadas

- Niveles infinitos generados, en lugar de una lista fija.
- Capacidad de 4 unidades por tubo y siempre 2 tubos vacíos.
- Ayudas incluidas: Deshacer (sin límite, activado por defecto) y Pista (desactivada por defecto). Reiniciar siempre visible.
- No se incluyó la ayuda de "añadir tubo extra".
- Un solo archivo de juego en lugar de separar HTML, CSS y JS, porque es más fácil de mantener al ser una app pequeña.

## Ideas pendientes (sin implementar)

- Niveles avanzados con un solo tubo vacío, o con capacidad 5.
- Símbolos sobre los colores para daltónicos.
- Contador de mejor puntuación (menos movimientos) por nivel.
- Ayuda de "añadir tubo extra", opcional en Ajustes.
