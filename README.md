# CINEBOX — películas y series gratis, estilo Netflix

Sitio estático de una sola página (`index.html`) con catálogo moderno de películas y series (incluidos estrenos), sección Anime, búsqueda unificada, filas por género, Top 10, hero destacado, ficha en modal, lista personal, reproductor integrado y preferencias de idioma y subtítulos (español por defecto).

No tiene backend ni build step. El navegador consulta metadatos públicos de Cinemeta (catálogo tipo Stremio basado en IMDb/TMDB) y TVMaze, reproduce películas y series en reproductores sin publicidad (VidLink y VidFast), el anime en español en un reproductor propio a partir de Latanime y los clásicos directamente desde Internet Archive.

- **URL pública**: https://lautarojessen59-create.github.io/cinebox/
- **Repo**: https://github.com/lautarojessen59-create/cinebox

## Cómo funciona

### Catálogo general (películas y series, incluidos estrenos)

- **Metadatos y catálogos**: API pública de Cinemeta (`https://v3-cinemeta.strem.io`, CORS `*`). Catálogos usados:
  - `/catalog/movie/top.json` — populares (paginado con `skip=50, 100, …`).
  - `/catalog/movie/year.json` — estrenos y novedades.
  - `/catalog/movie/imdbRating.json` — mejor valoradas.
  - Equivalentes `series/top`, `series/year`, `series/imdbRating`.
  - Filtro por género: `/catalog/{type}/{cat}/genre={Género}.json` (19 géneros de películas, 22 de series). Los catálogos se pueden combinar con `skip=N`.
  - Búsqueda: `/catalog/{type}/{cat}/search={q}.json` (20 resultados por catálogo; se consultan 6 catálogos y se fusionan y ordenan por coincidencia de título + rating).
- **Fichas y episodios**: `/meta/series/{id}.json` devuelve temporadas y episodios (`videos[]`) con nombre, número, sinopsis, rating y miniatura (`episodes.metahub.space`). La ficha de Cinemeta también aporta `moviedb_id` (ID de TMDB), que se guarda como `item.tmdb` para VidLink.
- **Portadas**: `images.metahub.space/poster/small/{id}/img`; fondos del hero: `images.metahub.space/background/medium/{id}/img`; logos: `metahub.space/logo/medium/{id}/img`.

### Reproductores sin publicidad (películas y series)

Solo quedan dos servidores, ambos sin publicidad, sin ventanas emergentes y sin detección de bloqueadores (no hay ningún control de adblock ni mensaje que bloquee la reproducción). Los chips "Servidor" de la ficha permiten cambiar entre ellos y "↻ Reintentar" vuelve a montar el actual.

| Servidor | Película | Serie | Notas |
|---|---|---|---|
| **VidLink** (`vidlink.pro`) — por defecto | `/movie/{tmdb}` | `/tv/{tmdb}/{s}/{e}` | Usa el ID de TMDB. Recibe `lang` y `sub` según las preferencias (por defecto `?lang=es&sub=es`). Si el título no tiene ID de TMDB, se cambia automáticamente a VidFast. |
| **VidFast** (`vidfast.vc`) | `/movie/{imdb}` | `/tv/{imdb}/{s}/{e}` | Usa el ID de IMDb. Audio original con subtítulos cuando están disponibles. |

- **Resolución de TMDB**: si el ítem no trae `tmdb`, se consulta `/meta/{type}/{id}.json` de Cinemeta una sola vez (con caché en la promesa del ítem) mientras se muestra "Preparando VidLink…". Si no hay `moviedb_id`, se abre VidFast.
- **Iframes sin `sandbox`**: VidLink y VidFast muestran "Please Disable Sandbox" si se los aísla con `sandbox`, así que el iframe va sin ese atributo; se confía en que ambos reproductores son limpios (verificado: no abren pestañas ni redirigen). Se permite `autoplay; fullscreen; encrypted-media; picture-in-picture` y `allowfullscreen`.
- **Política de referrer por servidor**: VidFast necesita `referrerpolicy="no-referrer"` (con `strict-origin-when-cross-origin` devuelve el error 555); VidLink usa `strict-origin-when-cross-origin`. El documento lleva además `<meta name="referrer" content="no-referrer">` para los recursos propios (ver Latanime), y cada iframe fija su propia política.
- **Aislamiento al cambiar**: `clearPlayer()` incrementa un token global (`playerSeq`), pausa y quita el video anterior, revoca Blob URLs y elimina iframes/videos. Los temporizadores de ocultar el aviso de carga solo actúan si siguen en el mismo token.

### Latanime (anime en español, reproductor propio)

- **Chip "Latanime (Latino)"** en fichas de anime (etiqueta `genre=Anime`, o animación de Japón).
- **Resolución del anime**: combina la búsqueda en `latanime.org` con alias de AniList (`graphql.anilist.co`), elige la coincidencia más conservadora (título, idioma latino/castellano, continuación/partes) y ubica el episodio:
  - series partidas por temporada: coincidencia directa de temporada y episodio;
  - series con numeración corrida (p. ej. One Piece): suma los episodios de las temporadas anteriores de Cinemeta para ubicar el episodio absoluto.
- **Fuentes**: la caja "Fuente Latanime" muestra los hosts disponibles como chips, ordenados por `LAT_PREFERRED_HOSTS` (primero `mp4upload`, `hexload`, luego `voe`, `uqload`, etc.). Los hosts con reproducción directa llevan `★` y la nota "reproducción propia sin anuncios"; los demás solo se intentan mediante un lector de texto sin ejecutar anuncios.
- **Reproductor nativo `<video>`**: para `mp4upload` y `hexload` el video se reproduce en un `<video controls playsinline>` propio, sin iframe ni anuncios:
  - **mp4upload**: se intenta leer la página de embed y, si no, se usa el lector `https://r.jina.ai/{embed}`; se extrae la URL directa `.mp4` con una expresión regular que no confunde el dominio `mp4upload.com` con la extensión. El `<video>` lleva `referrerpolicy="no-referrer"` porque el servidor de mp4upload responde 403 si recibe `Referer` (además del `<meta name="referrer" content="no-referrer">` global).
  - **hexload**: `POST https://hexload.com/download` con `op=download3&id={id}&ajax=1&method_free=1&dataType=json`; se lee `result.url`.
- **Fallbacks**: si el host elegido falla, se prueba automáticamente el otro host directo (`LAT_DIRECT_HOSTS`); si no hay o también falla, se muestra el aviso "No se pudo reproducir … sin anuncios" con botón "Probar …" para el otro host directo y "↻ Reintentar". Si Latanime no tiene el título o el episodio, el aviso ofrece "Probar VidLink" y "Probar VidFast".
- **Watchdog**: si el video directo no carga metadatos en 25 s, se considera fallido y se muestra el aviso con las alternativas.

### Series completas: temporadas y episodios

- **Todas las temporadas de Cinemeta**: `videoSeason()` conserva también la temporada 0; los especiales se muestran en una pestaña "Especiales" al final del selector, con la etiqueta "Especial N". La temporada inicial es la primera temporada regular (≥ 1) con episodios.
- **Episodios**: se listan todos los `videos[]` de la temporada elegida (miniaturas `w300`, rating, sinopsis), sin recortes. Al cambiar de temporada se elige el primer episodio de esa temporada.
- **Relleno con TVMaze (`api.tvmaze.com`)**: red de seguridad asíncrona (~1,4 s después de abrir la ficha, sin demorar la reproducción). Solo completa huecos numéricos cuando los títulos de los episodios existentes coinciden (≥ 0,6 de coincidencia y al menos 2 títulos de evidencia) y solo agrega temporadas faltantes si todas las existentes coinciden y la numeración es continua. No duplica episodios ni pisa datos de Cinemeta; si agrega algo, lo avisa en la ficha. Verificado con The Office: 9 temporadas + Especiales (13), 208 episodios, sin duplicados.
- **One Piece**: Cinemeta lista 24 temporadas (numeración estilo IMDb por temporada) más 63 especiales; se muestran todas las pestañas.

### Idioma de audio y subtítulos

- **Preferencias**: se abren con el botón de engranaje del encabezado (Ajustes) o con "Cambiar" en la ficha del título. Quedan guardadas en `localStorage` bajo `cinebox:prefs:v1` y se aplican al abrir cualquier ficha. Valores por defecto: audio `es` (Español) y subtítulos `es` (Español).
- **Opciones**: audio: Español, Inglés, Portugués, Francés, Italiano, Alemán, Japonés, Idioma original. Subtítulos: Español, Inglés, Portugués, Francés, Sin subtítulos.
- **Servidores embebidos (mejor esfuerzo)**:
  - VidLink recibe `lang=<código de audio>` y `sub=<código de subtítulos>` (se omite `sub` si está desactivado; "Idioma original" no agrega `lang`). La disponibilidad real de cada pista depende de la fuente; el usuario siempre puede cambiarla en los menús del reproductor.
  - VidFast no recibe parámetros: usa el audio original con subtítulos cuando están disponibles.
- **Latanime**: el anime se busca primero en versión latina y, si no existe, castellana; el audio depende de la copia que sirve Latanime.
- **Clásicos de Internet Archive**: el audio es el original de la copia. Al abrir la ficha se consulta `https://archive.org/metadata/{id}` y se buscan archivos de subtítulos (`.srt`, `.vtt`, `format` SubRip/WebVTT; hasta 6). Se descargan por el espejo CORS `https://archive.org/cors/{id}/{archivo}`, se convierten de SubRip a WebVTT en el navegador y se adjuntan como `<track kind="subtitles">` con un Blob URL. Se intenta detectar el idioma por el nombre del archivo/campo `language` (alias como `es`, `spa`, `spanish`, `latino`, `en`, `eng`, etc.). Si hay pista del idioma preferido se activa; si no, se activa la primera disponible y se avisa. Con "Sin subtítulos" quedan desactivados. Los Blob URL se revocan al cerrar el reproductor.

### Rendimiento y reintentos

- **Caché HTTP**: `fetchJSON`/`fetchText` guardan respuestas en memoria y en `sessionStorage` (prefijo `cinebox:http:v1:`, claves `j:`/`t:`, TTL 10 min por defecto; TVMaze 6 h; las entradas de más de 350 KB no se persisten), deduplican pedidos simultáneos (`httpInflight`) y usan timeout de 8,5–10 s con un reintento en errores de red o 5xx. Los 400/401/403/404 no se reintentan.
- **Preconexión**: `<link rel="preconnect">` a Cinemeta, Metahub (imágenes y episodios), VidLink, VidFast, Latanime, TVMaze y Archive.org, más `dns-prefetch` para Cinemeta, VidLink, VidFast y Metahub.
- **Miniaturas de episodios**: se piden en `w300` (reescritura de `/w780.jpg` de Metahub) y con `loading="lazy"`.
- **Reintentar**: botón "↻ Reintentar" en la barra de servidores; vuelve a montar el reproductor actual (VidLink, VidFast o Latanime) sin cerrar la ficha.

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
- **Filas (48 definidas)**: 20 de películas, 16 de series, 4 de anime y 7 del archivo, más "Mi lista" cuando hay títulos guardados (47 visibles sin lista). Carga diferida con `IntersectionObserver`; botón "Ver todo →" en las filas principales.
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
python -m http.server 8791
# abrir http://127.0.0.1:8791
```

Para probar un enlace directo hace falta recargar la página con el hash puesto (la app evalúa el hash al iniciar).

## Publicar

El sitio es estático: cualquier hosting sirve. Está publicado con GitHub Pages desde `main` (raíz del repo). Para actualizar: `git push` a `main`; Pages reconstruye solo.

- **GitHub Pages**: Settings → Pages → Deploy from branch `main` / `/`.
- **Netlify / Cloudflare Pages**: arrastrar la carpeta o conectar el repo (sin build command).

## Personalizar

En `index.html`:

- `ROWS` — filas de la portada (`type`, `cat`, `genre`, `skip`, `count`, `more`, `source:'archive'`, `top10`, `reuse`, `local`).
- `PROVIDERS` — servidores de reproducción (plantillas `movie(id)` y `tv(id, s, e)` y `tmdb: true` para VidLink). El orden define el servidor por defecto (hoy VidLink en el índice 0 y VidFast en el 1).
- `LATANIME`, `ANILIST`, `LAT_PREFERRED_HOSTS`, `LAT_DIRECT_HOSTS` — fuente de anime en español, endpoint de alias de AniList, orden de preferencia de hosts de Latanime y hosts con reproducción directa sin anuncios.
- `TVMAZE` — red de seguridad de episodios faltantes (`mergeTvmazeVideos` / `fillSeriesGaps`).
- `PREFS_KEY`, `AUDIO_LANGS`, `SUB_LANGS` — preferencias de reproducción, opciones y alias de detección de idioma.
- `MOVIE_GENRES` / `SERIES_GENRES` / `GENRE_ES` — chips de género en "Explorar" y etiquetas en español.
- `ANIME_GENRES` / `ANIME_GENRE_ALIASES` — filtros de género de la sección Anime.
- `archiveSearch()` — siempre agrega `format:(MPEG4)` salvo que la consulta ya lo incluya.
- `STORE_PREFIX` y `fetchJSON`/`fetchText` — caché en memoria y `sessionStorage`, timeouts y reintentos.

## Verificación (18/12/2026, v2.3.0, navegador real + servidor local)

- **Sintaxis**: el script inline se extrajo con `node extract-script.cjs` y pasó `node --check` (exit 0). `grep` confirma que no quedan Embed69, VidSrc, VidNest ni controles de bloqueador de anuncios en el código (solo la frase informativa "sin bloqueo por bloqueador de anuncios" del pie).
- **Portada**: 410 tarjetas y 47 filas cargadas en `http://127.0.0.1:8791/`.
- **Breaking Bad (serie, `#/ver/c:series:tt0903747`)**: resuelve TMDB 1396; VidLink abre `https://vidlink.pro/tv/1396/1/1?lang=es&sub=es` sin `sandbox`, con `referrerpolicy="strict-origin-when-cross-origin"`, controles del reproductor y reproducción real (se tocó Play y avanzó el video; 58:20 de duración). VidFast abre `https://vidfast.vc/tv/tt0903747/1/1` con `referrerpolicy="no-referrer"`, controles y reproducción; con `strict-origin` fallaba (error 555), por eso la política por proveedor. 7 episodios en T1 y 6 pestañas de temporada (incluye Especiales).
- **Inception (película, `#/ver/c:movie:tt1375666`)**: VidLink abre `https://vidlink.pro/movie/27205?lang=es&sub=es` y muestra controles y duración 2:28:08; VidFast abre `https://vidfast.vc/movie/tt1375666`, controles y duración 2:28:06. Sin pestañas nuevas (1 sola pestaña durante las pruebas).
- **Latanime en reproductor propio (Attack on Titan, `#/ver/c:series:tt2560140`)**: el chip "Latanime (Latino)" resuelve `Shingeki no Kyojin S1 Latino · Episodio 1`, fuentes `mp4upload ★, voe, uqload, ok, fembed2`; `mp4upload` resuelve por `r.jina.ai` y reproduce en `<video>` nativo (duración 1551,5 s, `readyState 4`, reproduciendo, 0 iframes). Cambiar al episodio 2 (T1 E2) resuelve el episodio 2 y reproduce (1461,5 s). Elegir el chip `voe` falla de forma limpia y muestra "No se pudo reproducir 'voe' sin anuncios. Probá la otra fuente directa." con botones "Probar mp4upload" y "↻ Reintentar"; "Probar mp4upload" vuelve a reproducir. Durante la reproducción la red solo mostró `a4.mp4upload.com:183` (sin hosts de anuncios) y 1 sola pestaña.
- **Correcciones surgidas de las pruebas**: (1) la expresión regular de `latMediaUrl` confundía `www.mp4upload.com` con un `.mp4` y extraía `https://www.mp4/`; se corrigió con `(?!\w)` tras `.mp4`; (2) mp4upload devuelve 403 si recibe `Referer`, por eso el `<video>` y el documento usan `no-referrer`; (3) el temporizador de 8 s de `attachIframe` ocultaba avisos de error de Latanime si se cambiaba de servidor antes de ese tiempo; ahora solo actúa si el token `playerSeq` no cambió.
- **Hexload**: el `POST` a `hexload.com/download` funciona desde Node/curl y devuelve `result.url` (MP4 con Range 206 y CORS `*`), pero en Chrome falla el `fetch` CORS porque el servidor responde con encabezados `Access-Control-Allow-Origin: *, *` duplicados (ver Límites conocidos). Queda como fuente directa secundaria y `mp4upload` como primera opción.
- **Referrer global**: se comprobó que con `<meta name="referrer" content="no-referrer">` VidLink y VidFast siguen cargando y reproduciendo porque cada iframe fija su propia política (`strict-origin-when-cross-origin` / `no-referrer`).

## Límites conocidos

- **VidLink depende de TMDB**: si Cinemeta no trae `moviedb_id`, se usa VidFast automáticamente. Los parámetros `lang`/`sub` son un pedido de mejor esfuerzo: si la fuente no tiene la pista pedida, reproduce la disponible; las pistas también se cambian en los menús del reproductor.
- **VidFast** usa el audio original y no recibe parámetros de idioma; los subtítulos dependen de la fuente.
- **Latanime** es un catálogo de terceros: la cantidad de episodios es la que publique (p. ej. 916 de One Piece al verificar, menos que el total de IMDb) y la resolución por temporada/absoluto es heurística y puede fallar en series con especiales o películas intermedias. La disponibilidad de hosts cambia con el tiempo.
- **Latanime, hosts sin reproducción directa**: `voe`, `uqload`, `filemoon`, `fembed2`, `lulu`, `vidply`, etc. no exponen un MP4 directo legible; se intentan con el lector de texto y, si no hay enlace, se avisa con las alternativas. No se ejecutan iframes con publicidad.
- **Hexload en navegador**: el `POST` directo funciona en Node/curl, pero Chrome rechaza la respuesta CORS por encabezados `Access-Control-Allow-Origin` duplicados del servidor. Si un episodio solo tiene `hexload`, se muestra el aviso y se ofrece VidLink/VidFast; si también está `mp4upload`, se usa ese.
- **Latanime y bloqueadores**: el sitio no detecta ni bloquea bloqueadores de anuncios; si un bloqueador del usuario bloquea `r.jina.ai`, `latanime.org` o `mp4upload.com`, la resolución de Latanime puede fallar (se avisa y se ofrecen VidLink/VidFast).
- **Completitud de series**: Cinemeta entrega la lista de episodios que tiene indexada; el relleno con TVMaze es conservador a propósito y no cubre series que no están en TVMaze ni episodios sin título. "Todas las temporadas y episodios" significa todos los que devuelven esas fuentes; no se inventan ni se scrapean otros sitios.
- **Clásicos de Internet Archive**: el audio no se cambia (es la copia original, generalmente en inglés). Solo hay subtítulos si el ítem incluye archivos `.srt`/`.vtt`; no se generan ni traducen subtítulos. La detección por nombre es heurística. El conversor SubRip→WebVTT cubre el formato estándar y no interpreta estilos ASS/SSA ni etiquetas de posición.
- **Anime**: depende de que Cinemeta etiquete los títulos con `genre=Anime` en `top`/`imdbRating`; el filtro de género es del lado del cliente sobre las páginas cargadas. Los catálogos `year` de Anime no se usan porque devuelven 0 resultados.
- **Búsqueda**: Cinemeta devuelve hasta 20 resultados por catálogo (máximo 120 fusionados); no hay corrección de errores de tipeo; para catálogo completo están "Explorar" y la sección Anime.
- **Portadas**: algunos títulos de IMDb no tienen póster y muestran la tarjeta con el título (fallback).
- **Ficha**: no incluye reparto ni tráiler.
- **Dependencias**: las APIs públicas de Cinemeta, TVMaze, AniList, Latanime, `r.jina.ai` y Archive.org pueden fallar o limitar pedidos; si fallan, las filas muestran "Reintentar", algunas tarjetas no cargan póster y la caché en `sessionStorage` evita repetir pedidos idénticos dentro de la sesión.
- **Aviso legal**: CINEBOX no aloja contenido; los metadatos son públicos y la reproducción ocurre en servidores de terceros. El uso es responsabilidad de cada usuario.

## Archivos

- `index.html` — todo el sitio (HTML + CSS + JS, sin dependencias).
- `README.md` — este documento.
- `CHANGELOG.md` — historial de versiones.
- `LAUCRAFT-ESTADO.md` — estado interno de Laucraft (ignorado por git y por el empaquetador).
