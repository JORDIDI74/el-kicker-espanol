# El Kicker Español

Landing bilingüe de Jorge Díaz Nicolás. Es un sitio estático: GitHub Pages sirve `index.html` y los archivos de `assets/` directamente, sin compilación.

**Para trabajar en el proyecto, empieza por [`CLAUDE.md`](CLAUDE.md)**: explica la estructura, las reglas de contenido, qué hay que actualizar después de cada partido y cómo publicar. Este README guarda el historial de decisiones y la procedencia de cada foto y cada vídeo.

## Contenido actual

La portada presenta a Jorge como kicker #41 de Marshall University, en la NCAA División I FBS y la Sun Belt Conference. Los datos de 2026 (19/24 field goals, 27/28 puntos extra, 84 puntos en 12 partidos —máximo anotador de Marshall— y máximo de 54 yardas, logrado dos veces) están fechados al **28 de noviembre de 2026**, fin de la temporada regular (Marshall 7-5, 4-4 en la Sun Belt, clasificado para un bowl aún sin anunciar). Los dos últimos partidos: 28–27 a Georgia State (21-11, Senior Day; Jorge 2 de 3 en puntos extra, uno bloqueado) y 27–17 en ULM (28-11; FG de 47 y 42 yardas). El 14-11, ante App State (16–20), metió 3 de 3 (31, 54 y 24 yardas); el 31-10 firmó en Old Dominion (36–23) el récord de Marshall con 5 field goals. El liderato de la Sun Belt en field goals solo se cita como dato con fecha («líder a 3 nov. 2026», con 14 entonces): no se ha vuelto a verificar al cierre de la temporada. Según [Marshall Football en Instagram](https://www.instagram.com/herd_fb/p/DfvlmK8lJzQ/), el FG de 54 yardas ante App State es el más largo de un kicker de Marshall en la historia del Joan C. Edwards Stadium (su 54 ante Gardner-Webb, en el mismo estadio, tiene la misma distancia). La foto de la banda «Ahora» (`assets/app-54.jpg`) procede de esa publicación oficial, recortada y sin metadatos. Premio: Lou Groza Award «Stars of the Week» (3-11-2026, [nota oficial](https://herdzone.com/news/2026/11/3/football-marshall-kicker-jorge-diaz-nicolas-named-to-lou-groza-award-stars-of-the-week)). El 3-12-2026 fue elegido **mención de honor All-Sun Belt**, uno de los siete jugadores de Marshall en los equipos de la conferencia ([nota oficial](https://herdzone.com/news/2026/12/3/marshall-football-has-seven-players-named-2026-all-sbc-performers)); con sus 19 field goals queda **colíder de la Sun Belt** al cierre de la temporada regular (contrastado el 5-12-2026 con las notas de Old Dominion, Louisiana Tech y Georgia Southern y con BVM Sports, del mismo día). No se cita que sus 19 field goals sean el segundo mejor registro de Marshall en una temporada: no se ha podido verificar en una fuente oficial. Antes de actualizar estos números, comprueba las [estadísticas oficiales de Marshall](https://s3.us-east-2.amazonaws.com/sidearm.nextgen.sites/herdzone.com/stats/football/2026/pdf/cume.pdf). La [ficha oficial del jugador](https://herdzone.com/sports/football/roster/jorge-diaz-nicolas/11166) confirma equipo, dorsal y medidas.

La portada recupera la fotografía en blanco y negro de la etapa de Virginia (`assets/hero-bw.jpg`) y la composición a pantalla completa. `assets/classic-cover.css` mantiene esta presentación con el contenido actual de Marshall.

Los datos fechados aparecen en la portada, la banda de actualidad, el palmarés y la trayectoria de `index.html`.

## Fotos y vídeos

Las fotos JPG y los vídeos MP4 se sirven desde `assets/`. No existe integración con Dropbox en este repositorio. Instagram se inserta desde su servicio externo. La galería (`#galeria`) abre con dos fotos de la temporada 2026 tomadas del [Instagram de Jorge](https://www.instagram.com/p/Df5GI2skwgJ/) (18-11-2026, añadidas a petición de la familia): `assets/mu-smile-bw.jpg` y `assets/mu-kick-appstate.jpg`, redimensionadas y sin metadatos. Los botones con `data-photo` usan el visor compartido de `assets/photo-viewer.js` y `assets/photo-viewer.css`.

El montaje **Marshall–Missouri State** procede del archivo facilitado en Dropbox. La copia publicada en `assets/marshall-missouri-state-fg.mp4` conserva el audio y está optimizada a H.264/AAC, 720p y 30 fps (aprox. 20 MB frente a 75 MB del original). El vídeo usa `preload="none"` y una portada JPG para evitar una descarga automática al abrir la landing.

El vídeo **Marshall–Penn State** muestra el primer intento universitario de field goal de Jorge desde 52 yardas, el 5 de septiembre de 2026 en Beaver Stadium. [Penn State registró 108.489 espectadores](https://gopsusports.com/news/2026/09/05/no-1817-penn-state-shuts-out-marshall-45-0-in-campbells-debut-as-head-coach). `assets/marshall-penn-state-first-fg-attempt.mp4` es una copia H.264/AAC optimizada del MOV facilitado en Dropbox (aprox. 24 MB frente a 155 MB). Según la familia y el propio vídeo de FS1, el primer golpeo entró pero Penn State había pedido tiempo muerto (no cuenta); la repetición falló. También usa `preload="none"` y una portada JPG.

Para previsualizar los cambios en local, sirve la carpeta raíz con un servidor HTTP estático y abre `index.html` en el navegador.

La sección **Temporada 2026** (`#temporada`) resume el partido Marshall 36–35 Gardner-Webb (26-09-2026, FG ganador de 32 yardas a 3 s del final y FG de 54 yardas), las fichas de los 12 partidos (las 8 primeras, plegadas en un desplegable) y 11 fotos de septiembre. `assets/gw-winner.mp4` (aprox. 12 MB) es una copia H.264/AAC 720p de la grabación facilitada. Las fotos se publican sin metadatos EXIF/GPS. Fuentes: [acta oficial](https://herdzone.com/documents/download/2026/9/26/47912.PDF), [crónica oficial de Marshall](https://herdzone.com/news/2026/9/26/marshall-football-tops-gardner-webb-in-homecoming-thriller) y [WV MetroNews](https://wvmetronews.com/2026/09/26/marshall-survives-scare-nips-gardner-webb-36-35/).

`assets/ulm-fgs.mp4` (aprox. 4 MB, 960×594, 30 fps, con sonido) es el montaje de los dos field goals de Jorge en ULM (47 y 42 yardas, 28-11-2026), hecho a partir de las dos grabaciones de la retransmisión de ESPN+ guardadas en `Fotos Videos/`.

`assets/app-54-espn.mp4` (aprox. 5 MB, 720×900, 21 s, con sonido) es el vídeo oficial de Marshall Football del field goal de 54 yardas ante App State, con imágenes de la retransmisión de ESPN ([publicación original](https://www.instagram.com/herd_fb/p/DfvlmK8lJzQ/), 14-11-2026). Se añadió el 29-11-2026, delante del vídeo de la grada. El rótulo de ESPN dice «53-yard attempt»; la estadística oficial de Marshall (play-by-play: 2º cuarto, 14:58) y su publicación dicen 54, y así lo indica el pie del vídeo. Del field goal de 54 ante Gardner-Webb (1er cuarto, 6:51) no se ha encontrado ningún vídeo accesible: estaría en el resumen de ESPN, en el canal de YouTube de Marshall Athletics o en el diferido de ESPN+.

`assets/app-54-boot.mp4` (aprox. 3 MB, 960×910, con sonido) es el vídeo del field goal de 54 yardas ante App State grabado desde la grada por Tailgate Pros ([reel original](https://www.instagram.com/reel/DfxW7VIyowq/)). Se publica alojado en la web, con crédito y enlace al original (29-11-2026); sustituye a la inserción de Instagram. Su bloque en `index.html` es `<figure class="fan-clip">`.

El material bruto (`Fotos Videos/`) está excluido del repositorio en `.gitignore`.

`assets/gw-jorge.mp4` (aprox. 16 MB, 912×512, 30 fps, 1:27, con sonido) es el montaje del partido ante Gardner-Webb centrado en Jorge, con repeticiones del field goal ganador; sustituye al vídeo resumen general de Marshall. Se codifica desde el original `Jorge_con_sonido.MP4` del material bruto, sin sus primeros 8,9 segundos (jugadas en las que no aparece Jorge; corte del 29-11-2026). En `index.html` se enlaza como `gw-jorge.mp4?v=2`: al sustituir un vídeo sin cambiarle el nombre, sube ese número para que los navegadores no sirvan la copia antigua. La sección muestra los 12 partidos del más reciente al primero (los 8 primeros, plegados en un desplegable) y el próximo partido (el bowl, pendiente de anunciar): **revisar tras cada jornada**.

## Palmarés

La sección **Palmarés** (`#palmares`) va de lo más reciente a lo más antiguo, por etapas: **Marshall 2026**, **Virginia 2025** e **instituto en Maryland (2023–2024)**. El bloque de 2026 abre con una tarjeta sin foto a todo el ancho (`honor--banner`, estilo en `polish.css`) para la mención de honor All-Sun Belt (3-12-2026), seguida de cuatro tarjetas con foto ampliable, en este orden: el Lou Groza «Stars of the Week» como tarjeta ancha (3-11-2026; `assets/groza-star.jpg`), el récord de Marshall de 5 field goals en un partido (31-10-2026; `assets/odu-career-day.jpg`, de la [publicación oficial de Marshall Football](https://www.instagram.com/p/DfLAyupFGkh/), redimensionada y sin metadatos), el récord del Joan C. Edwards Stadium (54 yardas, 14-11-2026; `assets/app-54.jpg`) y el Special Teams MVP en Old Dominion (`assets/odu-mvp.jpg`). Ojo con dos cifras: los **131 años** (desde 1895) son del récord de 5 field goals en la historia del programa; el **estadio se abrió en 1991**, así que su récord cubre desde entonces. Al añadir un reconocimiento nuevo, ponlo el primero dentro de su etapa.

## Imagen al compartir el enlace

Cuando se comparte la dirección de la web (WhatsApp, X, iMessage…), la vista previa usa `assets/share-lou-groza.jpg` (1200×630, recorte del cartel oficial del Lou Groza «Star of the Week»), junto con el título y la descripción de las etiquetas `og:` y `twitter:` del `<head>` de `index.html`. Esas etiquetas necesitan la dirección completa (`https://jordidi74.github.io/el-kicker-espanol/…`): si algún día la web cambia de dominio, hay que actualizarlas, igual que `canonical`. Las apps guardan la vista previa durante días, así que un cambio de imagen no se ve al instante en enlaces ya compartidos.

## Navegación

En escritorio, el menú muestra las cinco secciones principales y un desplegable «Más» con el resto. En móvil y tableta (≤ 900 px) un botón «Menú» abre un panel con todas las secciones. El menú marca la sección que se está viendo. Al añadir una sección nueva con `id`, inclúyela en `.navlinks` (o en `.nav-more-list`) y en `.menu-grid`.

La sección «Marca y colaboraciones» se retiró de la landing el 4-11-2026 a petición de la familia.

## Revisión de noviembre de 2026

El 29-11-2026 se auditó la web (velocidad, uso en móvil, accesibilidad, buscadores y exactitud de datos) y se aplicaron estos cambios:

- **Velocidad.** Al abrir la página ya no se descarga ningún vídeo (antes, cinco vídeos que suman 25 MB empezaban a descargarse solo para leer sus datos). Todos los vídeos llevan `preload="none"` y un póster que se pide al acercarse (`data-poster`); se añadieron pósteres a los cinco que no tenían (`assets/poster-win-ot.jpg`, `poster-alabama-visit.jpg`, `poster-virginia-gameday.jpg`, `poster-marshall-fg.jpg` y `poster-marshall-indoor.jpg`). Las imágenes llevan `loading="lazy"` y el script de Instagram solo se carga al acercarse a su sección. La carga inicial queda por debajo de 1 MB.
- **Accesibilidad y móvil.** Casi todo en `assets/polish.css` (se carga la última); también hay retoques en el CSS en línea de `index.html`, en `classic-cover.css` y `landing-refresh.css`, y en los scripts del final de `index.html`: el contenido se ve aunque falle JavaScript o al imprimir, las galerías aparecen también con el móvil en horizontal, el botón «Menú» y el conmutador de idioma miden 44 px y tienen nombre para lectores de pantalla, hay enlace «Saltar al contenido», un `<main>`, encabezados sin saltos de nivel, foco de teclado visible, pies de foto con contraste suficiente y textos alternativos en inglés (`data-en`).
- **Buscadores y enlaces compartidos.** Icono de pestaña (`assets/favicon-32.png`, `icon-192.png`, `apple-touch-icon.png`), datos estructurados (`application/ld+json`, tipo `Person`) y una página `404.html`.
- **Contenido.** El liderato de la Sun Belt pasa a ser un dato con fecha; la ficha de South Alabama cuenta los dos field goals fallados (49 y 27 yardas) y la de Gardner-Webb el de 34; la historia de Catoctin se ajusta al reportaje del Frederick News-Post que la propia web reproduce (primer triunfo en playoffs desde 2019); «Versatilidad» distingue instituto y Marshall; los retos y la proyección hablan ya del bowl y de 2027.
- **Foto corregida.** `assets/ps-attendance.jpg` mostraba por error una foto del partido de Gardner-Webb con el pie «108.489 espectadores». Ahora es la foto real del marcador de Beaver Stadium (original en `Fotos Videos/`, «Foto 6-9-26, 6 02 57.jpg»).
- **Rejillas de fotos sin huecos.** Para que no queden celdas vacías, `gw-final.jpg` es alta (`g-tall`) y `hero-kick.jpg` ancha (`g-wide`). Si añades o quitas una foto, el total de celdas de cada rejilla debe seguir siendo múltiplo de 4 (una foto alta o ancha cuenta por dos). Es condición necesaria, no garantía: después del cambio, mira la rejilla a 390 px y a 1280 px.

## Créditos de fotografía

Clasificación nacional (6-12-2026): en field goals convertidos de la FBS, Jorge es 12.º empatado con otros cinco kickers (19), según [cfbstats.com](https://cfbstats.com/2026/leader/national/player/split01/category07/sort03.html) con datos a 5-12-2026. cfbstats no es una fuente oficial (las estadísticas oficiales de la NCAA clasifican por field goals por partido y su web bloquea el acceso automático); por eso la web cita la fuente y la fecha. En esa misma tabla, cuatro kickers de la Sun Belt tienen 19: Jorge, Tripp Bryant (Georgia Southern), Morgan Suarez (James Madison) y James London (App State); de ahí «colíder».

Fotos de terceros: `ps-helmet.jpg`, Wally Wimpy Sports (crédito también en su pie de foto desde el 29-11-2026); `gw-kick.jpg` y `gw-hug.jpg`, TML – Through Melissa's Lens; las fotos de acción de Penn State (`ps-kick.jpg`, `ps-bench.jpg`, `ps-setup.jpg` y `ps-stadium.jpg`), de otro fotógrafo; carteles y fotos oficiales, Marshall Athletics. El pie de página los cita. Vídeos de terceros: `app-54-boot.mp4`, Tailgate Pros (con enlace al original); `ulm-fgs.mp4`, imágenes de la retransmisión de ESPN+.

## Revisión independiente (29-11-2026)

Tres revisiones independientes del trabajo anterior (aspecto, código y textos) encontraron estos fallos, ya corregidos:

- **Banda «Ahora».** El texto junto a la foto se aplastaba entre 901 y 1199 px de ancho (tabletas en horizontal, ventanas estrechas). Ahora solo se colocan lado a lado a partir de 1200 px.
- **Saltos al usar el menú.** El vídeo vertical de «Vídeo» no reservaba su hueco antes de cargar el póster y la página se desplazaba.
- **Cifras animadas.** Se leían como 0 al imprimir; ya no se ponen a 0 al cargar.
- **Instagram.** Si el visitante lo tiene bloqueado, ya no queda un hueco en blanco.
- **Idioma.** Se decide antes de pintar la página; las hojas de estilo llevan número de versión (`?v=20261129`): súbelo cuando cambies una hoja.
- **Textos.** El bowl ya no se describe como «su primer partido de postemporada» (jugó playoffs en el instituto); la tarjeta del Lou Groza de «Temporada» dice «destacados por», no «elegidos para»; «segunda temporada como titular» en lugar de «en la FBS» (2025 fue año de redshirt en Virginia); la anécdota del patio y la línea de 2023 se ajustan al reportaje; el vídeo de ULM cita a ESPN+; las tarjetas de partido llevan el mes con punto (`28 nov.`).
- **Metadatos.** Se quitaron los datos EXIF que conservaban cinco fotos (`award-daughtridge.jpg`, `award-powerhour.jpg`, `award-ricktoms.jpg`, `g-alabama.jpg` y `g-dad-fsu.jpg`), sin recomprimir la imagen.

Las decisiones pendientes de la familia y el inventario del material bruto no están en este repositorio, que es público: se guardan en `NOTAS-PRIVADAS.md`, en la carpeta del ordenador (ese archivo está en `.gitignore`).
