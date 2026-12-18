# CINEBOX — películas y series gratis, estilo Netflix

Sitio estático de una sola página (`index.html`) con catálogo moderno de películas y series (incluidos estrenos), sección Anime, búsqueda unificada, filas por género, Top 10, hero destacado, ficha en modal, lista personal, reproductor integrado y preferencias de idioma y subtítulos (español por defecto).

No tiene backend ni build step: el navegador consulta metadatos públicos de Cinemeta (catálogo tipo Stremio basado en IMDb/TMDB), reproduce desde servidores de embed de terceros y, para clásicos, directamente desde Internet Archive.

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
- **Reproducción**: iframe embebido con 5 servidores intercambiables (chips "Servidor" en la ficha). Orden actual:

  | Servidor | Película | Serie | Estado verificado |
  |---|---|---|---|
  | VidFast (`vidfast.vc`) | `/movie/{id}` | `/tv/{id}/{s}/{e}` | Película y serie OK (probado "The Odyssey" 2026 y Breaking Bad T1E1) |
  | VidLink (`vidlink.pro`) | `/movie/{id}` | `/tv/{id}/{s}/{e}` | Película OK; serie devolvió error 500 en la prueba (queda como alternativa) |
  | VidSrc (`vidsrc.sh`) | `/embed/movie?imdb={id}` | `/embed/tv?imdb={id}&season={s}&episode={e}` | Película y serie OK (requiere tocar el play del póster) |
  | VidNest (`vidnest.fun`) | `/movie/{id}` | `/tv/{id}/{s}/{e}` | Carga lento; respaldo |
  | VidSrc 2 (`vidsrc.to`) | `/embed/movie/{id}` | `/embed/tv/{id}/{s}/{e}` | Funciona pero muestra un aviso publicitario antes de reproducir |

  Descartados tras probar: 2Embed (captcha), VidBinge (pantalla negra), VidSrc 2 (`vidsrc.net`, negro), Videasy (página en blanco), `vidsrc.xyz`/`vidsrc.pro`/`vidsrc.in`/`vidsrc.icu`/`embed.su`/`moviesapi.club`/`111movies.com` (HTTP 502).

### Sección Anime

- **Acceso**: pestaña "Anime" en la barra de navegación y botones "Ver todo ›" en las filas de anime de la portada.
- **Catálogo**: Cinemeta con `genre=Anime` (solo `top` e `imdbRating`; `year` devuelve 0 resultados para Anime). Series y películas se piden en páginas de 50 con `skip=50, 100, …` y se intercalan.
- **Filtros**: tipo (Todo / Series / Películas), orden (Tendencias / Mejor valoradas) y género (15 géneros: Acción, Aventura, Comedia, Drama, Fantasía, Ciencia ficción, Romance, Terror, Misterio, Suspenso, Crimen, Deporte, Música, Historia, Familia).
- **Género en el cliente**: Cinemeta devuelve `genres[]` en cada ítem; como el filtro por género no está disponible por separado para Anime, el género elegido se aplica en el navegador sobre las páginas cargadas (con alias: Acción/Aventura incluyen `Action & Adventure`, Fantasía/Ciencia ficción incluyen `Sci-Fi & Fantasy`, Ciencia ficción incluye `Science Fiction`).
- **Carga**: botón "Cargar más" + scroll infinito (sentinela con `IntersectionObserver`). Cada lote agrega hasta ~24 títulos nuevos, deduplica y muestra un aviso cuando el catálogo o el filtro se agotan. Si un filtro de género no aparece en las páginas exploradas, el aviso lo indica y "Cargar más" continúa desde la página siguiente.
- **Filas en la portada**: Anime popular, Películas de anime, Anime mejor valorado y Películas de anime mejor valoradas.

### Idioma de audio y subtítulos

- **Preferencias**: se abren con el botón de engranaje del encabezado (Ajustes) o con "Cambiar" en la ficha del título. Quedan guardadas en `localStorage` bajo `cinebox:prefs:v1` y se aplican al abrir cualquier ficha. Valores por defecto: audio `es` (Español) y subtítulos `es` (Español).
- **Opciones**: audio: Español, Inglés, Portugués, Francés, Italiano, Alemán, Japonés, Idioma original. Subtítulos: Español, Inglés, Portugués, Francés, Sin subtítulos.
- **Servidores embebidos (mejor esfuerzo)**: al montar el iframe se agregan parámetros según el servidor:
  - VidFast, VidLink y VidNest: `lang=<código>&sub=<código>` (se omite `sub` si está desactivado o si la opción no tiene código; "Idioma original" no agrega `lang`).
  - VidSrc (`vidsrc.sh`) y VidSrc 2 (`vidsrc.to`): `ds_lang=<código>`.
  - La ficha muestra el idioma elegido y aclara que el servidor recibe la preferencia cuando la admite. Si el servidor no tiene esa pista, reproduce la que tenga; el usuario siempre puede cambiarla en los menús de audio/CC del propio reproductor.
- **Clásicos de Internet Archive**: el audio es el original de la copia. Al abrir la ficha se consulta `https://archive.org/metadata/{id}` y se buscan archivos de subtítulos (`.srt`, `.vtt`, `format` SubRip/WebVTT; hasta 6). Se descargan por el espejo CORS `https://archive.org/cors/{id}/{archivo}`, se convierten de SubRip a WebVTT en el navegador y se adjuntan como `<track kind="subtitles">` con un Blob URL. Se intenta detectar el idioma por el nombre del archivo/campo `language` (alias como `es`, `spa`, `spanish`, `latino`, `en`, `eng`, etc.). Si hay pista del idioma preferido se activa; si no, se activa la primera disponible y se avisa. Con "Sin subtítulos" quedan desactivados. Los Blob URL se revocan al cerrar el reproductor.
- **Nota**: la sección "Límites conocidos" explica qué está garantizado y qué depende de cada servidor o copia.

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
- `PROVIDERS` — servidores de reproducción (plantillas `movie(id)` y `tv(id, s, e)`). El orden define el servidor por defecto. `applyLangParams()` decide qué parámetros de idioma se agregan a cada uno.
- `PREFS_KEY`, `AUDIO_LANGS`, `SUB_LANGS` — preferencias de reproducción, opciones y alias de detección de idioma.
- `MOVIE_GENRES` / `SERIES_GENRES` / `GENRE_ES` — chips de género en "Explorar" y etiquetas en español.
- `ANIME_GENRES` / `ANIME_GENRE_ALIASES` — filtros de género de la sección Anime.
- `archiveSearch()` — siempre agrega `format:(MPEG4)` salvo que la consulta ya lo incluya.

## Verificación (17/12/2026, v2.1.0)

- **Local (http://localhost:8765/index.html)**: sin errores propios de JavaScript en consola; los únicos avisos son 404 de pósters faltantes de Metahub (la tarjeta muestra el título como respaldo) y el aviso de `unload` de los iframes de terceros.
- **Portada y filas**: 48 filas definidas; carga diferida verificada al hacer scroll. Muestras cargadas con 24–50 tarjetas: `series-scifi` incluye "Westworld (2016)" (`c:series:tt0475784`); `cine-hidden`, `series-hidden`, `cine-war`, `cine-western`, `anime-pop`, `anime-rated` y `anime-movies-rated` cargan títulos.
- **"Ver todo"**: desde la fila "Tendencias ahora" abre Explorar → Películas con el tipo, orden y filtros correctos y el enlace "Películas" activo; cambiar a tipo Series actualiza el título a "Series" y el enlace activo.
- **Anime**: carga inicial 100 tarjetas (lotes automáticos), scroll → 200 → 300; filtro de género Romance en Todo/Tendencias → 28 títulos; en Mejor valoradas → 4 títulos con aviso de filtro agotado; filtros de tipo y orden recargan y muestran los chips activos. En mobile: grilla de 3 columnas, sin desborde horizontal.
- **Ajustes**: por defecto `Español` / `Español`; abrir con engranaje y con "Cambiar" de la ficha; cambiar a Inglés + Sin subtítulos persiste `{"audio":"en","subs":"off"}` en `localStorage`, actualiza las etiquetas de la ficha y remonta el iframe; tras recargar la página se mantienen las preferencias; "Restablecer (Español)" vuelve a `es`/`es`; `Esc` cierra primero los ajustes y mantiene bloqueado el cuerpo mientras el modal de título sigue abierto; al cerrar no quedan bloqueos.
- **Parámetros de idioma en iframes** (verificados en el `src` generado): VidFast `?lang=es&sub=es`; VidLink `?lang=es&sub=es`; VidSrc `?imdb=…&ds_lang=es`; con Inglés + Sin subtítulos: `?lang=en`; tras restablecer: `?lang=es&sub=es`.
- **Búsqueda "westworld"**: 17 resultados (10 películas, 7 series); "Westworld" (serie, 2016) aparece 4.º con etiqueta SERIE, junto a la película Westworld (1973) y otras variantes. "Westworld" también está en la fila Ciencia ficción de series.
- **Clásicos con subtítulos**: "Sex Madness" (`a:sex_madness`) tiene `sex_madness.asr.srt` (SubRip, 35.248 bytes, sin campo de idioma); se descargó por `/cors/`, se convirtió a WEBVTT y el `<video>` expuso 403 cues; al buscar 48,3 s se mostró el cue activo "And."; la nota indica que el archivo no declara idioma. Con "Sin subtítulos" la pista queda `disabled`; al restablecer vuelve a `showing`; al cerrar el modal se revocan los Blob URL.
- **Mobile (390×844)**: sin desborde horizontal en portada, Anime, panel de ajustes ni modal de título; menú hamburguesa a ancho completo; panel de ajustes dentro del viewport; barra de preferencias y chips envuelven correctamente.
- **Público (GitHub Pages)**: verificado tras cada despliegue.

## Límites conocidos

- **Idioma de audio/subtítulos en servidores embebidos**: los reproductores son de terceros y el iframe es de otro origen. CINEBOX no puede inspeccionar ni forzar sus pistas. Los parámetros `lang`/`sub`/`ds_lang` son un pedido de mejor esfuerzo: VidFast y VidNest exponen sus propios menús de audio/subtítulos y VidNest intenta elegir el audio según el idioma del navegador; en VidLink, VidSrc y VidSrc 2 la respuesta a esos parámetros depende del servidor y no está garantizada. Si el título no tiene doblaje ni subtítulos en el idioma pedido, el reproductor usará lo disponible; para elegir otra pista hay que usar los menús del propio reproductor. El español por defecto no crea pistas que no existan.
- **Clásicos de Internet Archive**: el audio no se cambia (es la copia original, generalmente en inglés). Solo hay subtítulos si el ítem incluye archivos `.srt`/`.vtt`; no se generan ni traducen subtítulos. Algunos archivos no declaran idioma (se etiqueta "Subtítulos" y se avisa) y la detección por nombre es heurística. El conversor SubRip→WebVTT cubre el formato estándar (incluye milisegundos de 1–3 dígitos) y no interpreta estilos ASS/SSA ni etiquetas de posición.
- **Anime**: depende de que Cinemeta etiquete los títulos con `genre=Anime` en `top`/`imdbRating`; el filtro de género es del lado del cliente sobre las páginas cargadas, por lo que un género poco frecuente puede requerir varios toques en "Cargar más" antes de encontrar resultados. Los catálogos `year` de Anime no se usan porque devuelven 0 resultados.
- **Servidores de embed**: son de terceros; pueden caer, cambiar de dominio, mostrar publicidad o abrir pestañas; por eso hay 5 alternativas y se puede cambiar sin salir de la ficha. No hay forma de detectar desde el navegador si un iframe cargó un video o un error (política de mismo origen), así que la detección es visual.
- **Búsqueda**: Cinemeta devuelve hasta 20 resultados por catálogo (máximo 120 fusionados); no hay corrección de errores de tipeo (p. ej. "westword" no encuentra "Westworld"); para catálogo completo está "Explorar" y la sección Anime.
- **Portadas**: algunos títulos de IMDb no tienen póster y muestran la tarjeta con el título (fallback).
- **Archive.org**: las portadas son miniaturas de ~180 px; las copias pueden ser de baja calidad; la disponibilidad y velocidad dependen del archivo.
- **Ficha**: no incluye reparto ni tráiler (no se muestran en la interfaz).
- **Dependencias**: las APIs públicas de Cinemeta y Archive.org pueden fallar o limitar pedidos; si fallan, las filas muestran "Reintentar" y algunas tarjetas no cargan póster.
- **Aviso legal**: CINEBOX no aloja contenido; los metadatos son públicos y la reproducción ocurre en servidores de terceros. El uso es responsabilidad de cada usuario.

## Archivos

- `index.html` — todo el sitio (HTML + CSS + JS, sin dependencias).
- `README.md` — este documento.
- `CHANGELOG.md` — historial de versiones.
- `LAUCRAFT-ESTADO.md` — estado interno de Laucraft (ignorado por git y por el empaquetador).
