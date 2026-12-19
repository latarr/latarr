# Guía Completa de Arquitectura, Cloudflare Pages y Migración — Latarr

> [!IMPORTANT]
> **Nota de visibilidad:** Esta guía está guardada dentro de `C:\API LATAR\github_edition\catalogo\` para ubicarla fácil. Ten en cuenta que cuando ejecutas el `.bat` de actualización (`git add -A` y `npx wrangler pages deploy .`), **todo lo que esté dentro de `catalogo\` se sube públicamente a GitHub y Cloudflare Pages**. Si en algún momento prefieres que este documento quede solo en tu PC sin publicarse en la web, muévelo un nivel arriba a `C:\API LATAR\github_edition\`.

---

## 1. Cómo funciona la arquitectura (una carpeta, dos puertas)

Toda tu web y catálogo funcionan como un **sitio 100% estático** (HTML, CSS, JS, JSONs, imágenes y archivos `.zip`/`.apk`), sin servidor backend ejecutándose en la nube.

- **En tu PC:** `C:\API LATAR\github_edition\catalogo\` contiene todos los archivos estáticos.
- **En Cloudflare Pages:** esa carpeta `catalogo\` se sube por **Direct Upload** (con Wrangler CLI) a **un único proyecto gratuito** llamado `latarr-repo`.
- **Respaldo de código/datos:** el repositorio Git está en `C:\API LATAR\github_edition\` (`.git/config`) conectado a `https://github.com/latarr/latarr.git` (rama `main`).

### Por qué existen dos direcciones (`latarr.shop` y `latarr-repo.pages.dev`)

Ambas URLs apuntan **exactamente a la misma carpeta `catalogo\`** alojada en el proyecto `latarr-repo` de Cloudflare Pages, pero cumplen roles distintos:

| Dirección | Costo | Para qué se usa | Por qué está separada |
|---|---|---|---|
| **`https://latarr.shop`** | Dominio pagado | **Vitrina pública:** portada (`index.html`), Portal Web P2P (`/app/`), descargas `.zip`, anuncios y UI de TV PRO (`/tv-app/`). | Es la URL pública que ven personas, buscadores y redes publicitarias. Por ser pública, es la más expuesta a bloqueos o bajas de dominio. |
| **`https://latarr-repo.pages.dev`** | Gratis (`*.pages.dev`) | **Motor interno del addon Kodi (`plugin.video.latarr`):** lee desde aquí los `.json` del catálogo y enlaces. | Vive oculta dentro del código del addon. Si algún día bloquean o dan de baja `latarr.shop`, **Kodi sigue funcionando sin interrupciones** mientras el proyecto de Pages siga activo. |

---

## 2. Mapa de carpetas y archivos importantes

### En `C:\API LATAR\` (base de datos y generación)
- `database_helper.py` — lee y combina las bases SQLite:
  - `thepiratebay.db`
  - `1337x.db`
  - `ext.db`
  - `nyaa.db`
  - `youbigtorrent.db`
  - `pelispanda.db`
  - `kickasstorrents.db`
  - `catalogo.db`
- `actors_cache.py` — módulo usado por el exportador para armar la colección de actores (`actors.json`).

### En `C:\API LATAR\github_edition\` (scripts, addon y web)
- `exportar_catalogo.py` — lee las bases `.db` y genera los JSON estáticos dentro de `catalogo\`:
  - Catálogos principales: `peliculas.json`, `series.json`, `anime.json`, `actors.json`, `index.json`.
  - Tops y filtros: `top_movies.json`, `top_series.json`, `top_anime.json`, `movies_years.json`, `movies_genres.json`, `series_years.json`, `series_genres.json`, `anime_years.json`, `anime_genres.json`.
  - Zona España (`youbigtorrent.db`): `top_movies_es.json`, `top_series_es.json`, `peliculas_es.json`, `series_es.json`.
  - Enlaces por título: `links\movies\{tmdb_id}.json`, `links\series\{tmdb_id}.json`, `links\anime\{tmdb_id}.json`.
- `crear_zip.py` — empaqueta `C:\API LATAR\github_edition\plugin.video.latarr\` en:
  - `C:\API LATAR\github_edition\catalogo\descargas\plugin.video.latarr-2.0.0.zip`
  - copia en `C:\API LATAR\plugin.video.latarr-2.0.0.zip`
  > ⚠️ **Ojo:** `crear_zip.py` tiene escrita la ruta absoluta `C:\API LATAR\...` en sus líneas 4–6.
- `plugin.video.latarr\` — código fuente del addon Kodi (`addon.xml`, `main.py`, `resources\lib\api.py`, `resources\settings.xml`).
  - La URL del catálogo (`https://latarr-repo.pages.dev`) está definida en:
    - `plugin.video.latarr\resources\lib\api.py` (líneas 19–21)
    - `plugin.video.latarr\resources\settings.xml` (línea 7)

### En `C:\API LATAR\github_edition\catalogo\` (lo que se publica en la web)
- `index.html` — página principal pública (`latarr.shop`).
- `app\index.html` — Portal Web P2P (`latarr.shop/app/`). Consume los `.json` con **rutas relativas** (`/peliculas.json`, `/series.json`, `/anime.json`, `/links/...`), por lo que funciona bajo cualquier dominio o proyecto Pages sin tocar código.
- `tv\index.html` — landing de Latarr TV PRO para Kodi.
- `tv-app\index.html` — aplicación web de TV PRO que carga la APK (`latarr.shop/tv-app/`).
- `descargas\` — archivos `.zip` descargables.
- Más todos los `.json` y carpetas `links\` generados por `exportar_catalogo.py`.

---

## 3. Cómo se actualiza y publica normalmente

El `.bat` de publicación ejecuta en orden:
1. `python exportar_catalogo.py` → regenera los JSON dentro de `catalogo\`.
2. `python crear_zip.py` → regenera el `.zip` instalable del addon.
3. `cd catalogo` → entra a la carpeta estática.
4. `git add -A` + `git commit` + `git push` → respalda todo en GitHub (`latarr/latarr`).
5. `npx wrangler pages deploy . --project-name=latarr-repo --branch=main` → publica `catalogo\` en Cloudflare Pages (`latarr-repo.pages.dev` y `latarr.shop`).

---

## 4. Qué hacer si cambias a otro PC

### Paso 1: Copiar archivos
- Copia **toda la carpeta `C:\API LATAR`** al nuevo PC (incluyendo `database_helper.py`, las bases `.db` y `github_edition\`).
- Procura dejarla en la **misma ruta `C:\API LATAR`** para que `crear_zip.py` funcione sin editar nada. (Si la pones en otro disco o carpeta, actualiza las 3 rutas de `crear_zip.py`).
- Si en el nuevo PC también vas a correr scrapers/crawlers, recuerda copiar aparte tu carpeta `C:\cli-app\`.

### Paso 2: Programas a instalar en el PC nuevo
1. **Python** (para ejecutar `exportar_catalogo.py` y `crear_zip.py`).
2. **Git** con tu cuenta de GitHub autenticada (para que `git push` suba a `https://github.com/latarr/latarr.git`).
3. **Node.js (incluye `npm` y `npx`)**.
   - No es obligatorio instalar Wrangler por separado porque el `.bat` usa `npx wrangler ...`, aunque instalarlo una vez (`npm install -g wrangler`) acelera cada ejecución.
   - **Obligatorio una sola vez en el PC nuevo:** iniciar sesión en Cloudflare ejecutando:
     ```bat
     npx wrangler login
     ```

---

## 5. Plan de emergencia: si Cloudflare cierra `latarr-repo` o la cuenta

Como los archivos originales están en tu PC y en GitHub, no se pierde el proyecto:

1. **Crear un nuevo proyecto gratuito en Cloudflare Pages** (con la misma cuenta o con una cuenta nueva tras `npx wrangler login`):
   ```bat
   npx wrangler pages project create nuevo-nombre --production-branch=main
   ```
   *(También puedes crearlo en el panel web de Cloudflare: **Workers & Pages → Create → Pages → Upload assets**).*

2. **Subir la carpeta `catalogo\` al proyecto nuevo:**
   ```bat
   cd "C:\API LATAR\github_edition\catalogo"
   npx wrangler pages deploy . --project-name=nuevo-nombre --branch=main
   ```
   Con eso vuelve a quedar online al instante en `https://nuevo-nombre.pages.dev`.

3. **Actualizar las referencias al nuevo proyecto:**
   - **En tu `.bat`:** cambia `--project-name=latarr-repo` por `--project-name=nuevo-nombre`.
   - **En el addon Kodi (`plugin.video.latarr`):**
     - Cambia `https://latarr-repo.pages.dev` por `https://nuevo-nombre.pages.dev` en:
       - `C:\API LATAR\github_edition\plugin.video.latarr\resources\lib\api.py` (línea 21)
       - `C:\API LATAR\github_edition\plugin.video.latarr\resources\settings.xml` (línea 7)
     - Ejecuta `python crear_zip.py` y vuelve a subir `catalogo\`.
     - *(Nota: quienes ya tenían instalado el `.zip` anterior pueden cambiar la URL sin reinstalar entrando en Kodi a **Ajustes del addon → Catálogo → URL del catálogo**, o bien instalar el `.zip` nuevo).*
   - **En el Portal Web (`catalogo\app\index.html`):** no necesita cambios porque usa rutas relativas (`/peliculas.json`, `/links/...`).
   - **Dominio `latarr.shop` (si lo conservas):** en el panel de Cloudflare del nuevo proyecto entra a **Custom domains** y vuelve a conectar `latarr.shop` ahí.
   - **Solo si además cambiaras de dominio web (por ejemplo si dejaras de usar `latarr.shop`) y usas la APK TV PRO:** actualiza también `HOST` / `START_URL` en `C:\API LATAR\latarr_tvpro_app\app\src\main\java\com\latarr\tvpro\MainActivity.java` y `DATA_CLOUD_URL` en `tv-app\index.html`.
