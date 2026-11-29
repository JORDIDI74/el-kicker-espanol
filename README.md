# El Kicker Español

Landing bilingüe de Jorge Díaz Nicolás. Es un sitio estático: GitHub Pages sirve `index.html` y los archivos de `assets/` directamente, sin compilación.

## Contenido actual

La portada presenta a Jorge como kicker #41 de Marshall University, en la NCAA División I FBS y la Sun Belt Conference. Los datos de 2026 (19/24 field goals, 27/28 puntos extra, 84 puntos en 12 partidos —máximo anotador de Marshall— y máximo de 54 yardas, logrado dos veces) están fechados al **28 de noviembre de 2026**, fin de la temporada regular (Marshall 7-5, 4-4 en la Sun Belt, clasificado para un bowl aún sin anunciar). Los dos últimos partidos: 28–27 a Georgia State (21-11, Senior Day; Jorge 2 de 3 en puntos extra, uno bloqueado) y 27–17 en ULM (28-11; FG de 47 y 42 yardas). El 14-11, ante App State (16–20), metió 3 de 3 (31, 54 y 24 yardas); el 31-10 firmó en Old Dominion (36–23) el récord de Marshall con 5 field goals. El «nº 1 de la Sun Belt en field goals» solo se cita con su fecha (3-11-2026): no se ha vuelto a verificar. Según [Marshall Football en Instagram](https://www.instagram.com/herd_fb/p/DfvlmK8lJzQ/), el FG de 54 yardas ante App State es el más largo de un kicker de Marshall en la historia del Joan C. Edwards Stadium (su 54 ante Gardner-Webb, en el mismo estadio, tiene la misma distancia). La foto de la banda «Ahora» (`assets/app-54.jpg`) procede de esa publicación oficial, recortada y sin metadatos; Premio: Lou Groza Award «Stars of the Week» (3-11-2026, [nota oficial](https://herdzone.com/news/2026/11/3/football-marshall-kicker-jorge-diaz-nicolas-named-to-lou-groza-award-stars-of-the-week)). Antes de actualizar estos números, comprueba las [estadísticas oficiales de Marshall](https://s3.us-east-2.amazonaws.com/sidearm.nextgen.sites/herdzone.com/stats/football/2026/pdf/cume.pdf). La [ficha oficial del jugador](https://herdzone.com/sports/football/roster/jorge-diaz-nicolas/11166) confirma equipo, dorsal y medidas.

La portada recupera la fotografía en blanco y negro de la etapa de Virginia (`assets/hero-bw.jpg`) y la composición a pantalla completa. `assets/classic-cover.css` mantiene esta presentación con el contenido actual de Marshall.

Los datos fechados aparecen en la portada, la banda de actualidad, el palmarés y la trayectoria de `index.html`.

## Fotos y vídeos

Las fotos JPG y los vídeos MP4 se sirven desde `assets/`. No existe integración con Dropbox en este repositorio. Instagram se inserta desde su servicio externo. La galería (`#galeria`) abre con dos fotos de la temporada 2026 tomadas del [Instagram de Jorge](https://www.instagram.com/p/Df5GI2skwgJ/) (18-11-2026, añadidas a petición de la familia): `assets/mu-smile-bw.jpg` y `assets/mu-kick-appstate.jpg`, redimensionadas y sin metadatos. Los botones con `data-photo` usan el visor compartido de `assets/photo-viewer.js` y `assets/photo-viewer.css`.

El montaje **Marshall–Missouri State** procede del archivo facilitado en Dropbox. La copia publicada en `assets/marshall-missouri-state-fg.mp4` conserva el audio y está optimizada a H.264/AAC, 720p y 30 fps (aprox. 20 MB frente a 75 MB del original). El vídeo usa `preload="none"` y una portada JPG para evitar una descarga automática al abrir la landing.

El vídeo **Marshall–Penn State** muestra el primer intento universitario de field goal de Jorge desde 52 yardas, el 5 de septiembre de 2026 en Beaver Stadium. [Penn State registró 108.489 espectadores](https://gopsusports.com/news/2026/09/05/no-1817-penn-state-shuts-out-marshall-45-0-in-campbells-debut-as-head-coach). `assets/marshall-penn-state-first-fg-attempt.mp4` es una copia H.264/AAC optimizada del MOV facilitado en Dropbox (aprox. 24 MB frente a 155 MB). Según la familia y el propio vídeo de FS1, el primer golpeo entró pero Penn State había pedido tiempo muerto (no cuenta); la repetición falló. También usa `preload="none"` y una portada JPG.

Para previsualizar los cambios en local, sirve la carpeta raíz con un servidor HTTP estático y abre `index.html` en el navegador.

La sección **Temporada 2026** (`#temporada`) resume el partido Marshall 36–35 Gardner-Webb (26-09-2026, FG ganador de 32 yardas a 3 s del final y FG de 54 yardas), las fichas de los cuatro primeros partidos y 10 fotos de septiembre. `assets/gw-winner.mp4` (aprox. 12 MB) es una copia H.264/AAC 720p de la grabación facilitada. Las fotos se publican sin metadatos EXIF/GPS. Fuentes: [acta oficial](https://herdzone.com/documents/download/2026/9/26/47912.PDF), [crónica oficial de Marshall](https://herdzone.com/news/2026/9/26/marshall-football-tops-gardner-webb-in-homecoming-thriller) y [WV MetroNews](https://wvmetronews.com/2026/09/26/marshall-survives-scare-nips-gardner-webb-36-35/).

`assets/ulm-fgs.mp4` (aprox. 4 MB, 960×594, 30 fps, con sonido) es el montaje de los dos field goals de Jorge en ULM (47 y 42 yardas, 28-11-2026), hecho a partir de las dos grabaciones de la retransmisión de ESPN+ guardadas en `Fotos Videos/`.

`assets/app-54-boot.mp4` (aprox. 3 MB, 960×910, con su música) es el vídeo del field goal de 54 yardas ante App State grabado desde la grada por Tailgate Pros ([reel original](https://www.instagram.com/reel/DfxW7VIyowq/)). Procede de la grabación de pantalla facilitada por la familia, sin los dos primeros segundos (se veían los iconos de Instagram). Se publica alojado en la web, con crédito y enlace al original, por decisión de la familia (29-11-2026); sustituye a la inserción de Instagram. Si alguna vez llega una reclamación de derechos por el vídeo o por la música, basta con borrar ese archivo y su bloque en `index.html`.

El material bruto (`Fotos Videos/`) está excluido del repositorio en `.gitignore`.

`assets/gw-jorge.mp4` (aprox. 16 MB, 912×512, 30 fps, 1:27, con sonido) es el montaje del partido ante Gardner-Webb centrado en Jorge, con repeticiones del field goal ganador; sustituye al vídeo resumen general de Marshall. Se codifica desde el original `Jorge_con_sonido.MP4` del material bruto, sin sus primeros 8,9 segundos (jugadas en las que no aparece Jorge; corte del 29-11-2026). En `index.html` se enlaza como `gw-jorge.mp4?v=2`: al sustituir un vídeo sin cambiarle el nombre, sube ese número para que los navegadores no sirvan la copia antigua. La sección muestra los 12 partidos del más reciente al primero (los 8 primeros, plegados en un desplegable) y el próximo partido (el bowl, pendiente de anunciar): **revisar tras cada jornada**.

## Palmarés

La sección **Palmarés** (`#palmares`) va de lo más reciente a lo más antiguo, por etapas: **Marshall 2026**, **Virginia 2025** e **instituto en Maryland (2023–2024)**. El bloque de 2026 abre con cuatro tarjetas con foto ampliable: el récord de Marshall de 5 field goals en un partido (31-10-2026; `assets/odu-career-day.jpg`, de la [publicación oficial de Marshall Football](https://www.instagram.com/p/DfLAyupFGkh/), redimensionada y sin metadatos), el récord del Joan C. Edwards Stadium (54 yardas, 14-11-2026; `assets/app-54.jpg`), el Special Teams MVP en Old Dominion (`assets/odu-mvp.jpg`) y el Lou Groza «Stars of the Week» (3-11-2026; `assets/groza-star.jpg`). El Lou Groza abre el bloque como tarjeta ancha. Ojo con dos cifras: los **131 años** (desde 1895) son del récord de 5 field goals en la historia del programa; el **estadio se abrió en 1991**, así que su récord cubre desde entonces. Al añadir un reconocimiento nuevo, ponlo el primero dentro de su etapa.

## Imagen al compartir el enlace

Cuando se comparte la dirección de la web (WhatsApp, X, iMessage…), la vista previa usa `assets/share-lou-groza.jpg` (1200×630, recorte del cartel oficial del Lou Groza «Star of the Week»), junto con el título y la descripción de las etiquetas `og:` y `twitter:` del `<head>` de `index.html`. Esas etiquetas necesitan la dirección completa (`https://jordidi74.github.io/el-kicker-espanol/…`): si algún día la web cambia de dominio, hay que actualizarlas, igual que `canonical`. Las apps guardan la vista previa durante días, así que un cambio de imagen no se ve al instante en enlaces ya compartidos.

## Navegación

En escritorio, el menú muestra las cinco secciones principales y un desplegable «Más» con el resto. En móvil y tableta (≤ 900 px) un botón «Menú» abre un panel con todas las secciones. El menú marca la sección que se está viendo. Al añadir una sección nueva con `id`, inclúyela en `.navlinks` (o en `.nav-more-list`) y en `.menu-grid`.

La sección «Marca y colaboraciones» se retiró de la landing el 4-11-2026 a petición de la familia.
