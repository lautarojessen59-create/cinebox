# CINEBOX — películas y series gratis, estilo Netflix

Sitio estático de una sola página (`index.html`) con catálogo moderno de películas y series (incluidos estrenos), sección Anime, búsqueda unificada, filas por género, Top 10, hero destacado, ficha en modal, lista personal, reproductor integrado y preferencias de idioma y subtítulos (español por defecto). El reproductor prioriza audio en español latino: Embed69 por defecto y, en anime, Latanime como fuente alternativa.

No tiene backend ni build step: el navegador consulta metadatos públicos de Cinemeta (catálogo tipo Stremio basado en IMDb/TMDB) y TVMaze, reproduce desde servidores de embed de terceros (Embed69, VidFast, VidSrc, VidNest, VidSrc 2 y Latanime) y, para clásicos, directamente desde Internet Archive.

- **URL pública**: https://lautarojessen59-create.github.io/cinebox/
- **Repo**: https://github.com/lautarojessen59-create/cinebox

## Cómo funciona

### Catálogo general (películas y series, incluidos estrenos)

- **Metadatos y catálogos**: API pública de Cinemeta (`https://v3-cinemeta.strem.io`, CORS `*`). Catálogos usados:
  - `/catalog/movie/top.json` — populares (paginado con `skip=50, 100, …`).
  - `/catalog/movie/year.json` — estrenos y novedades.
  - `/catalog/movie/imdbRating.json` — mejor valoradas.
  - Equivalentes `series/top`, `series/year`, `series/imdbRating`.
  - Filtro por género: `/catalog/{type}/{cat}/genre={Género}.json` (19 géneros de películas, 22 de series). Los catálogos se pueden combinar con `skip=N` (p. ej. `series/top/genre=Sci-Fi&skip=50.json`).
  - Búsqueda: `/catalog/{type}/{cat}/search={q}.json` (20 resultados por catálogo; se consultan 6 catálogos y se fusionan y ordenan por coincidencia de título + rating).
- **Fichas y episodios**: `/meta/series/{id}.json` devuelve temporadas y episodios (`videos[]`) con nombre, número, sinopsis, rating y miniatura (`episodes.metahub.space`).
- **Portadas**: `images.metahub.space/poster/small/{id}/img`; fondos del hero: `images.metahub.space/background/medium/{id}/img`; logos: `metahub.space/logo/medium/{id}/img`.
- **Reproducción**: iframe embebido con 5 servidores intercambiables (chips "Servidor" en la ficha), más el chip "Latanime (Latino)" en fichas de anime y el botón "↻ Reintentar" para volver a montar el reproductor actual. Orden actual:

  | Servidor | Película | Serie | Idioma / notas |
  |---|---|---|---|
  | **Embed69** (`embed69.org`) — por defecto | `/f/{imdb}/` | `/f/{imdb}-{temporada}x{episodio}/` | Página propia con selector interno de audio/subtítulos/servidores; al cargar queda en LAT (latino) y muestra "Play". No usa parámetros `lang`/`sub` (verificado con Breaking Bad T1E1: "LAT • Online • 3 Servidores"). Puede devolver 404 o 522 en títulos puntuales; ahí se prueba otro servidor. |
  | VidFast (`vidfast.vc`) | `/movie/{id}` | `/tv/{id}/{s}/{e}` | Recibe `lang`/`sub`; película y serie OK. |
  | VidSrc (`vidsrc.sh`) | `/embed/movie?imdb={id}` | `/embed/tv?imdb={id}&season={s}&episode={e}` | Recibe `ds_lang`; requiere tocar el play del póster. |
  | VidNest (`vidnest.fun`) | `/movie/{id}` | `/tv/{id}/{s}/{e}` | Recibe `lang`/`sub`; carga lento, respaldo. |
  | VidSrc 2 (`vidsrc.to`) | `/embed/movie/{id}` | `/embed/tv/{id}/{s}/{e}` | Recibe `ds_lang`; muestra un aviso publicitario antes de reproducir. |

  Se quitó VidLink (`vidlink.pro`): la serie devolvía error 500 en las pruebas. Descartados antes: 2Embed (captcha), VidBinge (pantalla negra), `vidsrc.net` (negro), Videasy (página en blanco), `vidsrc.xyz`/`vidsrc.pro`/`vidsrc.in`/`vidsrc.icu`/`embed.su`/`moviesapi.club`/`111movies.com` (HTTP 502).

### Sección Anime

- **Acceso**: pestaña "Anime" en la barra de navegación y botones "Ver todo ›" en las filas de anime de la portada.
- **Catálogo**: Cinemeta con `genre=Anime` (solo `top` e `imdbRating`; `year` devuelve 0 resultados para Anime). Series y películas se piden en páginas de 50 con `skip=50, 100, …` y se intercalan.
- **Filtros**: tipo (Todo / Series / Películas), orden (Tendencias / Mejor valoradas) y género (15 géneros: Acción, Aventura, Comedia, Drama, Fantasía, Ciencia ficción, Romance, Terror, Misterio, Suspenso, Crimen, Deporte, Música, Historia, Familia).
- **Género en el cliente**: Cinemeta devuelve `genres[]` en cada ítem; como el filtro por género no está disponible por separado para Anime, el género elegido se aplica en el navegador sobre las páginas cargadas (con alias: Acción/Aventura incluyen `Action & Adventure`, Fantasía/Ciencia ficción incluyen `Sci-Fi & Fantasy`, Ciencia ficción incluye `Science Fiction`).
- **Carga**: botón "Cargar más" + scroll infinito (sentinela con `IntersectionObserver`). Cada lote agrega hasta ~24 títulos nuevos, deduplica y muestra un aviso cuando el catálogo o el filtro se agotan. Si un filtro de género no aparece en las páginas exploradas, el aviso lo indica y "Cargar más" continúa desde la página siguiente.
- **Filas en la portada**: Anime popular, Películas de anime, Anime mejor valorado y Películas de anime mejor valoradas.

### Audio en español latino: Embed69 y Latanime

- **Embed69 (por defecto)**: `https://embed69.org/f/{imdb}/` para películas y `https://embed69.org/f/{imdb}-{temporada}x{episodio}/` para episodios (temporada y episodio sin relleno; p. ej. `tt0903747-1x01`). Es una página propia con reproductor y selector interno de idioma/audio, subtítulos y servidores; al abrir queda en **LAT** (latino) cuando el título lo tiene y muestra el botón Play. Verificado con Breaking Bad T1E1 ("LAT • Online • 3 Servidores"). No se le agregan parámetros `lang`/`sub` porque no los usa; si un título no tiene versión latina, su propio menú permite elegir otra pista.
- **Latanime (chip "Latanime (Latino)", solo anime)**: aparece en fichas de anime (etiqueta `genre=Anime`, o animación de Japón). Resuelve la serie en `latanime.org` combinando la búsqueda por título con alias de AniList (`graphql.anilist.co`), elige la coincidencia más conservadora (título, idioma latino/castellano, continuación/partes) y busca el episodio:
  - series partidas por temporada: coincidencia directa de temporada y episodio;
  - series con numeración corrida (p. ej. One Piece): suma los episodios de las temporadas anteriores de Cinemeta para ubicar el "episodio absoluto".
  - La caja "Fuente Latanime" muestra los hosts disponibles como chips, ordenados por `LAT_PREFERRED_HOSTS` (`mp4upload`, `doodstream`, `uqload`, `mixdrop`, `mxdrop`, `yourupload`, `ok`, `mega`, …, y al final `voe`, `filemoon`, `fembed2`, que suelen dar 404). Si una fuente falla, se cambia de chip o se toca "↻ Reintentar"; si Latanime no tiene el episodio, el aviso ofrece "Probar con Embed69".
  - Verificado en navegador real: AoT T1E1/T2E1 (`shingeki-no-kyojin-latino` / `shingeki-no-kyojin-s2-latino`), Dragon Ball Daima (`dragon-ball-daima-latino`, episodio absoluto 1) y One Piece T1E1→absoluto 1, T2E1→absoluto 9. La ficha de Latanime lista 25/12/22/30 episodios de AoT y 916 de One Piece. Los reproductores pueden mostrar anuncios o un botón "Play"/"Close and play" antes del video.

### Series completas: temporadas y episodios

- **Todas las temporadas de Cinemeta**: `videoSeason()` conserva también la temporada 0 (antes se perdía o se confundía con la 1); los especiales se muestran en una pestaña "Especiales" al final del selector, con la etiqueta "Especial N" en la lista. La temporada inicial es la primera temporada regular (≥ 1) con episodios.
- **Episodios**: se listan todos los `videos[]` de la temporada elegida (miniaturas `w300`, rating, sinopsis), sin recortes. Al cambiar de temporada se elige el primer episodio de esa temporada.
- **Relleno con TVMaze (`api.tvmaze.com`)**: red de seguridad asíncrona (~1,4 s después de abrir la ficha, sin demorar la reproducción). Solo completa huecos numéricos cuando los títulos de los episodios existentes coinciden (≥ 0,6 de coincidencia y al menos 2 títulos de evidencia) y solo agrega temporadas faltantes si todas las existentes coinciden y la numeración es continua. No duplica episodios ni pisa datos de Cinemeta; si agrega algo, lo avisa en la ficha. Verificado con The Office: 9 temporadas + Especiales (13), 208 episodios, sin duplicados.
- **One Piece**: Cinemeta lista 24 temporadas (numeración estilo IMDb por temporada) más 63 especiales; se muestran todas las pestañas.

### Idioma de audio y subtítulos

- **Preferencias**: se abren con el botón de engranaje del encabezado (Ajustes) o con "Cambiar" en la ficha del título. Quedan guardadas en `localStorage` bajo `cinebox:prefs:v1` y se aplican al abrir cualquier ficha. Valores por defecto: audio `es` (Español) y subtítulos `es` (Español).
- **Opciones**: audio: Español, Inglés, Portugués, Francés, Italiano, Alemán, Japonés, Idioma original. Subtítulos: Español, Inglés, Portugués, Francés, Sin subtítulos.
- **Servidores embebidos (mejor esfuerzo)**: al montar el iframe se agregan parámetros según el servidor:
  - Embed69 (por defecto): es `ownLang`, no recibe parámetros; su página abre en LAT (español latino) y trae su propio selector de audio, subtítulos y servidores. Cambiar la preferencia en CINEBOX no cambia el idioma de Embed69; se elige dentro del reproductor.
  - VidFast y VidNest: `lang=<código>&sub=<código>` (se omite `sub` si está desactivado o si la opción no tiene código; "Idioma original" no agrega `lang`).
  - VidSrc (`vidsrc.sh`) y VidSrc 2 (`vidsrc.to`): `ds_lang=<código>`.
  - La ficha muestra el idioma elegido y aclara qué hace cada servidor. Los servidores que no tienen la pista pedida reproducen la disponible; el usuario siempre puede cambiarla en los menús de audio/CC del propio reproductor.
- **Clásicos de Internet Archive**: el audio es el original de la copia. Al abrir la ficha se consulta `https://archive.org/metadata/{id}` y se buscan archivos de subtítulos (`.srt`, `.vtt`, `format` SubRip/WebVTT; hasta 6). Se descargan por el espejo CORS `https://archive.org/cors/{id}/{archivo}`, se convierten de SubRip a WebVTT en el navegador y se adjuntan como `<track kind="subtitles">` con un Blob URL. Se intenta detectar el idioma por el nombre del archivo/campo `language` (alias como `es`, `spa`, `spanish`, `latino`, `en`, `eng`, etc.). Si hay pista del idioma preferido se activa; si no, se activa la primera disponible y se avisa. Con "Sin subtítulos" quedan desactivados. Los Blob URL se revocan al cerrar el reproductor.
- **Nota**: la sección "Límites conocidos" explica qué está garantizado y qué depende de cada servidor o copia.

### Rendimiento y reintentos

- **Caché HTTP**: `fetchJSON`/`fetchText` guardan respuestas en memoria y en `sessionStorage` (prefijo `cinebox:http:v1:`, claves `j:`/`t:`, TTL 10 min por defecto; TVMaze 6 h; las entradas de más de 350 KB no se persisten), deduplican pedidos simultáneos (`httpInflight`) y usan timeout de 8,5–10 s con un reintento en errores de red o 5xx. Los 400/401/403/404 no se reintentan.
- **Preconexión**: `<link rel="preconnect">` a Cinemeta, Metahub (imágenes y episodios), Embed69, Latanime, TVMaze y Archive.org, más `dns-prefetch` para Cinemeta, Embed69 y Metahub.
- **Miniaturas de episodios**: se piden en `w300` (reescritura de `/w780.jpg` de Metahub) y con `loading="lazy"`.
- **Reintentar**: botón "↻ Reintentar" en la barra de servidores; vuelve a montar el reproductor actual (Embed69, otro servidor o Latanime) sin cerrar la ficha.

### Clásicos gratis (Internet Archive)

- **Búsqueda**: `https://archive.org/advancedsearch.php` (JSON, CORS `*`). Todas las consultas agregan `format:(MPEG4)` para excluir ítems sin video reproducible: de 30.717 películas de `feature_films` quedan 22.487 reproducibles.
- **Ficha y video**: `https://archive.org/metadata/{id}`; se elige el mejor video (prioridad MP4 h.264 → MP4 → M4V → WebM → OGV) y se arma `https://archive.org/download/{id}/{archivo}`.
- **Multiparte**: copias con `1of5`, `part1`, etc. se encadenan como playlist con badge "Parte X de N".
- **Subtítulos**: archivos `.srt`/`.vtt` del ítem, conversión y activación descriptas arriba (`https://archive.org/cors/{id}/{archivo}`). No todos los clásicos tienen subtítulos.
- **Búsqueda del archivo**: al buscar desde el header se consulta `title:("texto") AND mediatype:movies` (coincidencia por título, no texto completo) y `format:(MPEG4)` se agrega siempre salvo que la consulta ya lo incluya.
- **Clásicos destacados**: la fila principal filtra `avg_rating:[3.5 TO 5]` (3.111 títulos) para evitar basura; las filas por género usan `subject:`.
- **Series de TV clásicas**: `collection:classic_tv AND mediatype:movies AND format:(MPEG4)` (7.651 ítems reproducibles).

### Interfaz

- **Hero**: película destacada de `movie/top` con fondo desenfocado, logo, año, rating, duración y sinopsis.
- **Navegación**: Inicio, Películas, Series, Anime, Clásicos, Mi lista; enlace activo resaltado; en mobile se abre como menú hamburguesa. "Películas" y "Series" llevan a la vista Explorar con el tipo correspondiente.
- **Filas (48 definidas)**: 20 de películas (tendencias, Top 10, estrenos, mejor valoradas, 14 de géneros y 2 de joyas ocultas), 16 de series, 4 de anime y 7 del archivo, más "Mi lista" cuando hay títulos guardados (47 visibles sin lista). Carga diferida con `IntersectionObserver`; botón "Ver todo ›" en las filas principales de películas, series y anime.
- **Filas ocultas / descubrimiento**: "Joyas ocultas" y "Aclamadas que quizás no viste" usan `skip` (150 en `top`, 100 en `imdbRating`) para mostrar títulos fuera del primer tramo; "Ciencia ficción" de series usa 50 ítems para incluir títulos como Westworld.
- **Explorar**: vista dedicada con filtros de tipo (Películas/Series), orden (Tendencias/Estrenos/Mejor valoradas) y género; scroll infinito de a 50 títulos (`skip`) mientras la API siga devolviendo resultados.
- **Búsqueda**: un solo buscador para catálogo general (6 catálogos Cinemeta fusionados; ordena por coincidencia exacta de título —ignorando artículo inicial como "The"— y rating) + clásicos del archivo (18 por página, "Ver más clásicos").
- **Mi lista**: `localStorage` (`cinebox:list:v2`), migra la lista vieja (`cinebox:list`).
- **Enlaces directos**: `#/ver/c:movie:tt0133093`, `#/ver/c:series:tt0903747`, `#/ver/a:{identifier}` abren la ficha al cargar.
- **Teclado**: `Esc` cierra los ajustes si están abiertos y, si no, el modal; `/` enfoca la búsqueda (no se dispara con los ajustes abiertos).
- **Mobile**: menú hamburguesa, grilla adaptable (3 columnas de pósters en 390 px), modal a pantalla completa, barra de preferencias con ajuste "Cambiar" y panel de ajustes dentro del viewport.

## Probar local

Doble clic en `index.html` alcanza (las APIs permiten CORS desde cualquier origen). Si preferís servidor:

```powershell
cd <carpeta-del-proyecto>
python -m http.server 8765
# abrir http://127.0.0.1:8765
```

## Publicar

El sitio es estático: cualquier hosting sirve. Está publicado con GitHub Pages desde `main` (raíz del repo). Para actualizar: `git push` a `main`; Pages reconstruye solo.

- **GitHub Pages**: Settings → Pages → Deploy from branch `main` / `/`.
- **Netlify / Cloudflare Pages**: arrastrar la carpeta o conectar el repo (sin build command).

## Personalizar

En `index.html`:

- `ROWS` — filas de la portada. Cada una:
  - `{ id, title, type:'movie'|'series', cat:'top'|'year'|'imdbRating', genre, skip, count, more:'movie'|'series'|'anime' }` para Cinemeta. `skip` pide el catálogo desde ese offset; `more` muestra el botón "Ver todo ›".
  - `{ id, title, source:'archive', q, sort, count }` para Internet Archive.
  - `top10: true` + `reuse:'cine-trending'` para numerar el Top 10.
  - `local: true` para "Mi lista".
- `PROVIDERS` — servidores de reproducción (plantillas `movie(id)` y `tv(id, s, e)`). El orden define el servidor por defecto (hoy Embed69 en el índice 0). `ownLang: true` indica que el servidor maneja su propio idioma y `applyLangParams()` no le agrega parámetros; el resto recibe `lang`/`sub` o `ds_lang` según su `id`.
- `LATANIME`, `ANILIST`, `LAT_PREFERRED_HOSTS` — fuente de anime en latino, endpoint de alias de AniList y orden de preferencia de hosts de Latanime.
- `TVMAZE` — red de seguridad de episodios faltantes (`mergeTvmazeVideos` / `fillSeriesGaps`).
- `PREFS_KEY`, `AUDIO_LANGS`, `SUB_LANGS` — preferencias de reproducción, opciones y alias de detección de idioma.
- `MOVIE_GENRES` / `SERIES_GENRES` / `GENRE_ES` — chips de género en "Explorar" y etiquetas en español.
- `ANIME_GENRES` / `ANIME_GENRE_ALIASES` — filtros de género de la sección Anime.
- `archiveSearch()` — siempre agrega `format:(MPEG4)` salvo que la consulta ya lo incluya.
- `STORE_PREFIX` y `fetchJSON`/`fetchText` — caché en memoria y `sessionStorage`, timeouts y reintentos.

## Verificación (17/12/2026, v2.2.0)

- **Portada**: 410 tarjetas cargadas, 0 imágenes rotas, sin errores propios de JavaScript en consola; `DOMContentLoaded` en ~77 ms en la prueba local.
- **Embed69 por defecto**: Breaking Bad (`tt0903747`) abre con iframe `https://embed69.org/f/tt0903747-1x01/`, muestra T1–T5 + Especiales al final, 7 episodios en T1 y 5 especiales etiquetados "Especial N"; el reproductor de Embed69 cargó en LAT con botón Play. Cambiar a VidFast agrega `?lang=es&sub=es` y volver a Embed69 quita los parámetros. "↻ Reintentar" remonta el mismo `src`. Con audio en Inglés, Embed69 mantiene su URL y VidFast recibe `lang=en&sub=es`; "Restablecer (Español)" vuelve a `lang=es&sub=es`. `Esc` cierra la ficha.
- **The Office**: 9 temporadas + Especiales (13), 208 episodios en total, sin duplicados; TVMaze no agregó nada (0 cambios, sin aviso).
- **Series con especiales**: AoT (`tt2560140`) y One Piece (`tt0388629`) muestran Temporadas + Especiales; One Piece lista 24 temporadas (T1 8 eps, T2 22, …, T23 25) + 63 especiales.
- **Latanime (anime)**: en AoT, el chip "Latanime (Latino)" resuelve S1E1 como `shingeki-no-kyojin-latino · Episodio 1` y S2E1 como `shingeki-no-kyojin-s2-latino · Episodio 1` (directo); el host `mp4upload` mostró reproductor HTML5 real con controles ("Pause", "Seek", volumen, pantalla completa) tras el botón "Close and play". En Dragon Ball Daima (`tt29485149`) resuelve `dragon-ball-daima-latino · Episodio absoluto 1`. En One Piece, S1E1 → absoluto 1 y S2E1 → absoluto 9 (coincide con el título del episodio 9). El detalle de Latanime lista 916 episodios de One Piece.
- **Orden de hosts de Latanime**: tras las pruebas se reordenó `LAT_PREFERRED_HOSTS` para que `mp4upload`, `doodstream`, `uqload`, `mixdrop`, … queden antes que `voe`, `filemoon` y `fembed2` (que devolvían 404 o pantalla vacía); verificado con `node --check` y con un sondeo Node sobre las páginas en vivo: AoT S1E1 (`mp4upload, uqload, ok, voe, fembed2`), AoT S2E1 (`mp4upload, doodstream, mixdrop, yourupload, ok, filemoon`) y Daima E1 (`mp4upload, mxdrop, mega, voe, filemoon, listeamed, lulu, vidply`) quedan con `mp4upload` como host por defecto. La prueba en navegador tras la reordenación no se repitió (la extensión de automatización se desconectó al final de la sesión); `mp4upload` ya estaba verificado como reproductor HTML5 funcional.
- **Búsqueda "attack on titan"**: 29 resultados (10 series y 19 películas); abre la ficha de AoT con 4 temporadas + Especiales, Embed69 y chip de Latanime; `Esc` cierra.
- **Mobile (390×844, iframe mismo origen)**: `scrollWidth` 390 sin desborde horizontal en la ficha; el modal mide 375 px; la barra de servidores y la caja de hosts de Latanime envuelven; las pestañas de temporada hacen scroll horizontal; solo `.hero-bg` excede el ancho, recortado por `.hero { overflow: hidden }`.
- **v2.1.0 (referencia)**: preferencias de audio/subtítulos en `localStorage`, subtítulos SRT→WebVTT en clásicos de Archive, sección Anime con filtros y scroll infinito, 48 filas, búsqueda "westworld", mobile 390×844.

## Límites conocidos

- **Idioma en servidores embebidos**: el iframe es de otro origen y CINEBOX no puede inspeccionar ni forzar sus pistas. Embed69 abre en LAT cuando el título lo tiene, pero la preferencia de CINEBOX no lo cambia (se elige en su propio menú). En VidFast, VidNest, VidSrc y VidSrc 2 los parámetros `lang`/`sub`/`ds_lang` son un pedido de mejor esfuerzo y la respuesta depende del servidor. Si el título no tiene doblaje ni subtítulos en el idioma pedido, el reproductor usa lo disponible; para cambiar de pista hay que usar los menús del reproductor.
- **Embed69**: puede devolver 404 o 522 (timeout de origen) en títulos puntuales (observados en pruebas sobre algunos episodios de One Piece u otros); en ese caso se prueba "↻ Reintentar" o se cambia de servidor. La primera visita puede mostrar un tutorial propio ("Omitir"/"Siguiente").
- **Latanime**: es un catálogo de terceros con anuncios y botones de "Play"/"Close and play"; algunas fuentes (`voe`, `filemoon`, `fembed2`, `lulu`, `vidply`, etc.) pueden dar 404, pantalla vacía o requerir VPN/registro. El orden de hosts prioriza los que funcionaron en las pruebas, pero la disponibilidad cambia con el tiempo: si una fuente no carga, se prueba otra. La cantidad de episodios es la que publique Latanime (p. ej. 916 de One Piece al verificar, con la serie aún en emisión y menos que el total de IMDb); la resolución de episodios por temporada/absoluto es heurística y puede fallar en series con especiales o películas intermedias. Si Latanime falla o no tiene el episodio, se ofrece volver a Embed69.
- **Completitud de series**: Cinemeta entrega la lista de episodios que tiene indexada; el relleno con TVMaze es conservador a propósito (solo con títulos coincidentes) y no cubre series que no estén en TVMaze ni episodios sin título. "Todas las temporadas y episodios" significa todos los que devuelven esas fuentes; no se inventan ni se scrapean otros sitios. En One Piece, Latanime tiene menos episodios que el listado de Cinemeta.
- **Clásicos de Internet Archive**: el audio no se cambia (es la copia original, generalmente en inglés). Solo hay subtítulos si el ítem incluye archivos `.srt`/`.vtt`; no se generan ni traducen subtítulos. Algunos archivos no declaran idioma (se etiqueta "Subtítulos" y se avisa) y la detección por nombre es heurística. El conversor SubRip→WebVTT cubre el formato estándar (incluye milisegundos de 1–3 dígitos) y no interpreta estilos ASS/SSA ni etiquetas de posición.
- **Anime**: depende de que Cinemeta etiquete los títulos con `genre=Anime` en `top`/`imdbRating`; el filtro de género es del lado del cliente sobre las páginas cargadas, por lo que un género poco frecuente puede requerir varios toques en "Cargar más" antes de encontrar resultados. Los catálogos `year` de Anime no se usan porque devuelven 0 resultados.
- **Servidores de embed**: son de terceros; pueden caer, cambiar de dominio, mostrar publicidad o abrir pestañas; por eso hay 5 alternativas, Latanime en anime y "↻ Reintentar", y se puede cambiar sin salir de la ficha. No hay forma de detectar desde el navegador si un iframe cargó un video o un error (política de mismo origen), así que la detección es visual.
- **Búsqueda**: Cinemeta devuelve hasta 20 resultados por catálogo (máximo 120 fusionados); no hay corrección de errores de tipeo (p. ej. "westword" no encuentra "Westworld"); para catálogo completo está "Explorar" y la sección Anime.
- **Portadas**: algunos títulos de IMDb no tienen póster y muestran la tarjeta con el título (fallback).
- **Archive.org**: las portadas son miniaturas de ~180 px; las copias pueden ser de baja calidad; la disponibilidad y velocidad dependen del archivo.
- **Ficha**: no incluye reparto ni tráiler (no se muestran en la interfaz).
- **Dependencias**: las APIs públicas de Cinemeta, TVMaze, AniList, Latanime y Archive.org pueden fallar o limitar pedidos; si fallan, las filas muestran "Reintentar", algunas tarjetas no cargan póster y el resumen en caché de `sessionStorage` evita repetir pedidos idénticos dentro de la sesión.
- **Aviso legal**: CINEBOX no aloja contenido; los metadatos son públicos y la reproducción ocurre en servidores de terceros. El uso es responsabilidad de cada usuario.

## Archivos

- `index.html` — todo el sitio (HTML + CSS + JS, sin dependencias).
- `README.md` — este documento.
- `CHANGELOG.md` — historial de versiones.
- `LAUCRAFT-ESTADO.md` — estado interno de Laucraft (ignorado por git y por el empaquetador).
