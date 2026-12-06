# El Kicker Español — guía de trabajo

Landing bilingüe (español e inglés) de **Jorge Díaz Nicolás**, kicker #41 de Marshall (NCAA División I FBS, Sun Belt).
Es un sitio estático, sin compilación: GitHub Pages publica la rama `main` tal cual en
<https://jordidi74.github.io/el-kicker-espanol/> (tarda alrededor de un minuto).

El dueño del proyecto no es desarrollador. Explícale las cosas en español llano, empieza por lo importante
y no des nada por hecho sin haberlo comprobado. `README.md` guarda el historial de decisiones y la procedencia
de cada foto y cada vídeo: léelo antes de tocar contenido y actualízalo cuando cambie algo.

**Este repositorio es público**, y GitHub Pages sirve también estos documentos (`README.md` y `CLAUDE.md`) en la dirección de la web.
No escribas en ellos rutas del ordenador, datos personales ni asuntos internos de la familia. Eso va en `NOTAS-PRIVADAS.md`,
un archivo que vive solo en la carpeta del ordenador (está en `.gitignore`). Si existe, léelo: guarda el inventario del material bruto
y las decisiones pendientes.

## Estructura

- `index.html`: todo el contenido, el CSS principal (en línea) y los scripts (al final).
- `assets/`: imágenes, vídeos y estas hojas, que se cargan en este orden: `landing-refresh.css`,
  `classic-cover.css` (portada) y `polish.css`. **Los ajustes nuevos van en `polish.css`**, que al ser la última
  gana a las demás. `photo-viewer.js` y `photo-viewer.css` son el visor de fotos.
- `Fotos Videos/`: material bruto (originales), una subcarpeta por partido con el formato `AAAA-MM-DD Rival` (por ejemplo, `2026-11-28 ULM`).
  Las copias repetidas van a `_duplicados (revisar antes de borrar)/`; no se borra nada sin permiso de la familia.
  No se sube a GitHub (`.gitignore`); su única copia de seguridad es Dropbox.
- Secciones, por su `id`: `top` (portada), banda «Ahora», `temporada`, `historia`, `video`, `palmares`, `scouting`,
  `prensa`, `trayectoria`, `galeria`, `keyart`, `sueno`, `instagram`, `contacto`.
  Si añades una sección, añádela también al menú de escritorio (`.navlinks` o `.nav-more-list`) y al de móvil (`.menu-grid`).

## Dos idiomas, siempre

- Todo texto visible va en pareja: `<span class="l-es">…</span><span class="l-en">…</span>`.
- Los textos que no se ven (`alt` de las imágenes, `aria-label`) llevan el español en el atributo y el inglés en `data-en="…"`.
- Las fechas se escriben distinto en cada idioma (`31 oct. 2026` / `Oct 31, 2026`). Nunca `05.09.2026` a secas: en EE. UU. se lee 9 de mayo.
  En las tarjetas de partido la fecha va sin año (`28 nov.` / `Nov 28`). Los marcadores llevan raya (`36–35`); los balances, guion (`7-5`).

## Reglas de contenido

1. **Cifras solo de fuentes oficiales y con su fecha**: el [PDF acumulado de Marshall](https://s3.us-east-2.amazonaws.com/sidearm.nextgen.sites/herdzone.com/stats/football/2026/pdf/cume.pdf),
   las crónicas de herdzone.com y las publicaciones oficiales de Marshall (`@herd_fb`).
   Excepción aceptada por la familia: las clasificaciones de [cfbstats.com](https://cfbstats.com) (puesto nacional o de conferencia),
   siempre con enlace, la etiqueta «estadística no oficial» y la fecha de los datos.
2. **No presentes como actual lo que no hayas verificado hoy.** El «nº 1 de la Sun Belt en field goals» solo se cita con su fecha (3-11-2026).
3. **Lou Groza**: Jorge fue «Star of the Week» (uno de los tres kickers destacados esa semana). No ha ganado el premio; no lo escribas así.
4. **Los 131 años** (desde 1895) son del récord de 5 field goals en la historia del programa. El **estadio** Joan C. Edwards se abrió en 1991,
   y su field goal de 54 yardas ante App State iguala el que él mismo metió allí ante Gardner-Webb: es récord del estadio, no «nuevo récord».
5. **Material de terceros**: siempre con crédito y, si lo hay, enlace al original (también las imágenes de una retransmisión: «imágenes de ESPN+»).
   Si alguien reclama por un archivo, se retiran ese archivo y su bloque.
6. **Privacidad**: nada de documentos, direcciones ni datos personales. La sección «Marca y colaboraciones» se retiró a petición de la familia.
7. **Fotos**: redimensionadas (1600 px de lado mayor como máximo), JPG de calidad 80–84 y sin metadatos (EXIF/GPS).

## Requisitos en el Mac (una sola vez)

```bash
git --version && python3 --version
```

Si alguna de las dos falla, instala las herramientas de Apple:

```bash
xcode-select --install
```

Para leer el PDF de estadísticas y preparar vídeos hacen falta `pdftotext` y `ffmpeg`, que se instalan con [Homebrew](https://brew.sh):

```bash
brew install poppler ffmpeg
```

## Después de cada partido

1. Descarga el PDF acumulado y pásalo a texto (fuera de la carpeta del proyecto, para no subirlo por error):

```bash
curl -L -o ~/Downloads/cume.pdf "https://s3.us-east-2.amazonaws.com/sidearm.nextgen.sites/herdzone.com/stats/football/2026/pdf/cume.pdf" && pdftotext -layout ~/Downloads/cume.pdf ~/Downloads/cume.txt
```

   Mira la línea «Diaz Nicolas, Jorge» (field goals, puntos extra, puntos), el bloque «FG Sequence» (distancias; entre paréntesis,
   los convertidos) y el calendario con resultados y asistencia.
2. Lee la crónica oficial del partido en herdzone.com (marcador por cuartos y contexto).
3. Mira `@herd_fb` y `@jorge__diiazz` en Instagram por si hay un gráfico o una foto oficial.
4. Actualiza **todos** estos sitios (las mismas cifras se repiten):
   - `<head>`: `meta description`, `og:description`, `twitter:description`.
   - Portada: párrafo, las tres cifras (`.hero-mini`) y la fecha del enlace a las estadísticas.
   - Banda «Ahora»: titular, párrafo y las tres cifras (`.now-facts`).
   - Temporada: entradilla (el balance «7-5»), bloque «Premios y récords 2026» (la tarjeta del liderato dice «Cerró la temporada regular con 19»),
     cifras (`.kpis`) y su línea «datos a…», rótulo «Partido a partido · 7-5 (4-4 en la Sun Belt)», tarjeta del partido (la nueva va la primera;
     se ven las cuatro más recientes: pasa la cuarta al desplegable y corrige su rótulo «Ver los 8 partidos anteriores (5 sep. – 31 oct.)») y «Próximo partido».
   - Historia: último párrafo de la etapa 03 («19 field goals y 84 puntos»).
   - Palmarés: fecha del enlace a las estadísticas, bloque de 2026 (cifras oficiales) y, si hay un premio nuevo, su tarjeta la primera de su etapa.
   - Scouting: fortalezas («19 al cierre de la temporada regular», «2 kickoffs en 2026»), retos («79% en 2026», el «2 de 4» de 50+ yardas, el bowl)
     y «Proyección general».
   - Trayectoria (2026), «El sueño» (el «siguiente paso»), pie de página (fecha de las estadísticas) y `README.md`.
   - Para no dejarte ninguno, busca en `index.html`: `19/24`, `19 de 24`, `19 field goals`, `84`, `79`, `7-5`, `28 nov` y `Nov 28`.
5. Comprueba antes de publicar (ver abajo).

## Comprobar antes de publicar

```bash
python3 -m http.server 8000
```

Abre <http://localhost:8000> y revisa, en español y en inglés, a 390 px (móvil) y 1280 px (ordenador):
que nada se salga de la pantalla, que el menú abre y cierra, que las fotos se amplían y que la consola no da errores.
Los vídeos deben seguir con `preload="none"`: al abrir la página no se descarga ninguno.

## Vídeos

- Formato: H.264 + AAC, `yuv420p`, 30 fps, `-movflags +faststart`, sin metadatos y, a ser posible, menos de 20 MB.
  Ejemplo (recorta entre dos tiempos y deja 960 px de ancho):

```bash
ffmpeg -ss 4.4 -to 15.5 -i original.mov -vf "fps=30,scale=960:-2" -c:v libx264 -preset slow -crf 24 -pix_fmt yuv420p -c:a aac -b:a 128k -movflags +faststart -map_metadata -1 assets/nombre.mp4
```

- En la página: `<video controls playsinline preload="none" data-poster="assets/poster-nombre.jpg" aria-label="Vídeo: …" data-en="Video: …">`.
  El póster es un JPG pequeño de un fotograma; se carga solo al acercarse.
- Si sustituyes un vídeo sin cambiarle el nombre, sube el número del enlace (`nombre.mp4?v=2`) para que los navegadores no sirvan la copia antigua.
- GitHub rechaza archivos de más de 100 MB: los originales nunca van al repositorio.

## Publicar

```bash
git pull origin main
```

```bash
git add index.html README.md assets/archivo-nuevo.jpg
```

```bash
git commit -m "Qué cambia y por qué"
```

```bash
git push origin main
```

- Añade siempre archivos concretos, nunca `git add -A`: al lado hay material bruto que no debe subirse.
- Después de publicar, comprueba en GitHub (pestaña Actions, «pages build and deployment») que el despliegue termina bien y abre la web.
  Si no ves el cambio, fuerza la recarga (Cmd+Shift+R en Chrome o Firefox; Opción+Cmd+R en Safari): el navegador guarda la página hasta diez minutos.
