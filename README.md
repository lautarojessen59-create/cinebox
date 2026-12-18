# CINEBOX — películas y series gratis, estilo Netflix

Sitio estático de una sola página (`index.html`) con catálogo moderno de películas y series (incluidos estrenos), búsqueda unificada, filas por género, Top 10, hero destacado, ficha en modal, lista personal y reproductor integrado.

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
  - Filtro por género: `/catalog/{type}/{cat}/genre={Género}.json` (19 géneros de películas, 22 de series).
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

### Clásicos gratis (Internet Archive)

- **Búsqueda**: `https://archive.org/advancedsearch.php` (JSON, CORS `*`). Todas las consultas agregan `format:(MPEG4)` para excluir ítems sin video reproducible: de 30.717 películas de `feature_films` quedan 22.487 reproducibles.
- **Ficha y video**: `https://archive.org/metadata/{id}`; se elige el mejor video (prioridad MP4 h.264 → MP4 → M4V → WebM → OGV) y se arma `https://archive.org/download/{id}/{archivo}`.
- **Multiparte**: copias con `1of5`, `part1`, etc. se encadenan como playlist con badge "Parte X de N".
- **Búsqueda del archivo**: al buscar desde el header se consulta `title:("texto") AND mediatype:movies` (coincidencia por título, no texto completo) y `format:(MPEG4)` se agrega siempre salvo que la consulta ya lo incluya.
- **Clásicos destacados**: la fila principal filtra `avg_rating:[3.5 TO 5]` (3.111 títulos) para evitar basura; las filas por género usan `subject:`.
- **Series de TV clásicas**: `collection:classic_tv AND mediatype:movies AND format:(MPEG4)` (7.651 ítems reproducibles).

### Interfaz

- **Hero**: película destacada de `movie/top` con fondo desenfocado, logo, año, rating, duración y sinopsis.
- **Filas**: 2 de películas + 8 de géneros + Top 10 numerado + Mi lista + 6 de series + 7 del archivo. Carga diferida con `IntersectionObserver`.
- **Explorar**: vista dedicada con filtros de tipo (Películas/Series), orden (Tendencias/Estrenos/Mejor valoradas) y género; scroll infinito de a 50 títulos (`skip`), sin tope práctico.
- **Búsqueda**: un solo buscador para catálogo general (6 catálogos Cinemeta fusionados; ordena por coincidencia exacta de título —ignorando artículo inicial como "The"— y rating) + clásicos del archivo (18 por página, "Ver más clásicos").
- **Mi lista**: `localStorage` (`cinebox:list:v2`), migra la lista vieja (`cinebox:list`).
- **Enlaces directos**: `#/ver/c:movie:tt0133093`, `#/ver/c:series:tt0903747`, `#/ver/a:{identifier}` abren la ficha al cargar.
- **Teclado**: `Esc` cierra el modal; `/` enfoca la búsqueda.
- **Mobile**: menú hamburguesa, grilla adaptable, modal a pantalla completa.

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
  - `{ id, title, type:'movie'|'series', cat:'top'|'year'|'imdbRating', genre, count }` para Cinemeta.
  - `{ id, title, source:'archive', q, sort, count }` para Internet Archive.
  - `top10: true` + `reuse:'cine-trending'` para numerar el Top 10.
  - `local: true` para "Mi lista".
- `PROVIDERS` — servidores de reproducción (plantillas `movie(id)` y `tv(id, s, e)`). El orden define el servidor por defecto.
- `MOVIE_GENRES` / `SERIES_GENRES` / `GENRE_ES` — chips de género en "Explorar".
- `archiveSearch()` — siempre agrega `format:(MPEG4)` salvo que la consulta ya lo incluya.

## Verificación (17/12/2026)

- Home local: 0 errores propios de consola; 25 filas, 234 tarjetas cargadas al hacer scroll; hero con fondo y logo.
- Búsqueda "breaking bad": 20 resultados (13 películas, 7 series) + clásicos del archivo por título; primera coincidencia Breaking Bad (serie).
- Búsqueda "the matrix": primera coincidencia The Matrix (película) y en el archivo aparecen The Matrix y The Matrix Reloaded.
- Fichas desde búsqueda: al abrir un resultado sin metadatos se completa solo con `/meta/{tipo}/{id}.json` (sinopsis, rating, géneros, duración y episodios).
- Serie: 5 temporadas, 12 episodios en T1, miniaturas; VidFast reproduce `S1:E1` (iframe `vidfast.vc/tv/tt0903747/1/1`).
- Película: "The Odyssey" (2026) y "The Matrix" (1999) reproducen en VidFast; VidLink y `vidsrc.sh` también con play manual.
- Explorar: 50 → 100 tarjetas por scroll infinito; cambio de tipo Series → Películas recarga y sigue paginando.
- Mi lista: guarda, muestra badge ✓ y persiste en `localStorage`.
- Mobile (390×844): menú hamburguesa que cierra al tocar afuera, hero y filas sin desborde horizontal, modal a pantalla completa.
- Archivo: "Sex Madness" (1938) reproduce directo desde Archive.org (`readyState 4`, 51:57, `Accept-Ranges`).
- Público (GitHub Pages): verificado tras cada despliegue.

## Límites conocidos

- Los servidores de embed son de terceros: pueden caer, cambiar de dominio, mostrar publicidad o abrir pestañas; por eso hay 5 alternativas y se puede cambiar sin salir de la ficha. No hay forma de detectar desde el navegador si el iframe cargó un video o un error (política de mismo origen), así que la detección es visual.
- La búsqueda de Cinemeta devuelve hasta 20 resultados por catálogo (máximo 120 fusionados); para catálogo completo está "Explorar" con scroll infinito.
- Algunos títulos sin póster en IMDb muestran la tarjeta con el título (fallback).
- Las portadas de Archive.org son miniaturas de ~180 px.
- La ficha no incluye reparto ni tráiler (no se muestran en la interfaz).
- Depende de las APIs públicas de Cinemeta y Archive.org; si fallan, cada fila muestra "Reintentar".
- Aviso legal: CINEBOX no aloja contenido; los metadatos son públicos y la reproducción ocurre en servidores de terceros. El uso es responsabilidad de cada usuario.

## Archivos

- `index.html` — todo el sitio (HTML + CSS + JS, sin dependencias).
- `README.md` — este documento.
- `CHANGELOG.md` — historial de versiones.
- `LAUCRAFT-ESTADO.md` — estado interno de Laucraft (ignorado por git y por el empaquetador).
