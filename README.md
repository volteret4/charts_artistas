# Charts de artistas

Visor al estilo de `charts_sellos`, pero por artista: escribes un nombre y muestra su discografía, con vídeos de YouTube y la información de Last.fm.

**[Instalación](#instalación-individual)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/charts_artistas/)

## Para qué sirve

Para explorar la discografía de un artista de un vistazo: un mosaico de portadas con vídeos de YouTube e información de Last.fm, guardado en tu servidor para no repetir consultas.

## Instalación individual

Necesitas Docker.

```bash
git clone https://github.com/volteret4/charts_artistas.git
```

```bash
cd charts_artistas && cp .env.example .env && mkdir -p data
```

```bash
docker build -t charts-artistas .
```

```bash
docker run -d --name charts-artistas --restart unless-stopped --env-file .env -e CHARTS_DATA_DIR=/app/data -v "$PWD/data:/app/data" -p 8793:8793 charts-artistas
```

Se abre en <http://localhost:8793>.

## Instalación desde tumtumpa

Este módulo forma parte de [tumtumpa](https://volteret4.github.io/tumtumpa-web/), que permite elegir qué módulos instalar: [ver la instalación](https://github.com/volteret4/tumtumpa-web#instalación). Allí se llama `charts_artistas`.

## Uso

Escribe el nombre de un artista, elige la coincidencia correcta y qué secciones traer. La discografía se va completando en segundo plano. Pulsa un disco para ver sus vídeos y su información; **▶ Álbumes**, **▶ EPs** y **▶ Singles** abren una playlist de YouTube con lo que estás viendo.

## Versión pública

Hay una [versión para navegador](https://volteret4.github.io/charts-web/artistas/) que no necesita servidor: guarda las búsquedas en tu navegador y usa tus propias claves.

## Cambiar a otro servicio

Con `CHARTS_SWITCH=Nombre:puerto,Nombre:puerto` en el `.env`, la barra lateral muestra un selector con los servicios de ese mismo host que estén respondiendo. Sin la variable no aparece.

## Cómo funciona

1. **Búsqueda**: se piden candidatos a MusicBrainz y Discogs. Se marca por defecto la coincidencia exacta de cada fuente, y puedes cambiarla porque hay muchos artistas homónimos.
2. **Discografía**: se juntan los dos catálogos por artista + título. De Discogs solo cuentan los discos donde el artista es el titular (`role=Main`); sus remezclas y apariciones no. MusicBrainz manda en el tipo de disco. Lo que solo está en Discogs saca el tipo del formato de su edición principal.
3. **Last.fm**: oyentes, escuchas, etiquetas, portada, wiki y canciones del disco; biografía, etiquetas y similares del artista. Con `LASTFM_USERNAME` también tus escuchas de cada disco. Se refresca a los 14 días.
4. **YouTube**: `yt-dlp` busca y guarda hasta 5 vídeos cuyo título o canal nombren disco y artista. Si un disco solo está subido pista a pista, valen los vídeos del artista que nombren una de sus canciones. Si aún no se ha buscado un disco, se busca al pulsarlo.

Al añadir un artista eliges qué secciones traer (álbumes, EP, singles, recopilatorios…). El botón **Secciones** las cambia después: lo desmarcado desaparece y, al volver a marcarlo, no se repiten las consultas ya guardadas.

Al pulsar un artista similar en la cabecera, se busca para añadirlo.

Hay dos colas independientes. La primera trae discografía y Last.fm; al terminar, el artista pasa a la de YouTube. Así, mientras se buscan los vídeos de un artista, los siguientes ya van trayendo su información. YouTube va después porque aprovecha las canciones y la duración que da Last.fm.

## Buscar en Orpheus y Soulseek

En el detalle de cada disco, **◈ Orpheus** enlaza a su grupo de torrents si existe (lo mira `charts_orpheus`, puerto 8745, con su clave de la API) o a la búsqueda si no, y **⇩ Soulseek** lo busca en el Nicotine+ del PC: el enlace `nicobuscar://` lo abre `~/Scripts/Musica/MoverMusica/nicobuscar.py`, que se lo pasa al plugin «Búsqueda externa». Sin `charts_orpheus` arrancado, el botón de Orpheus abre la búsqueda.

## Playlists de YouTube

Sobre el grid, **▶ Álbumes**, **▶ EPs** y **▶ Singles** abren en YouTube una playlist temporal (sin cuenta) con lo que se está viendo: todos los vídeos de cada disco (los enlaces propios si los hay), sin repetir el mismo tema subido por varios canales. YouTube solo admite 50 vídeos en estas playlists, así que con más salen en tramos (1, 2, 3…).

`/api/playlists` da lo mismo por cada fuente para `scripts/charts_yt_playlists.py` de tumtumpa, que cada noche las crea como playlists de verdad en un canal de YouTube.

**Búsqueda completa** (`discos_completos.py`, apagada hasta que el script la enciende con `POST /api/full/start` cuando todas las playlists están al día): por cada disco, los vídeos que Discogs enlaza en la edición y, si no hay un «full album/EP», yt-dlp busca una a una y despacio (`FULL_YT_WAIT`, 20 s por defecto) las canciones del listado de Last.fm que siguen sin vídeo. Lo guarda en las columnas `full_videos`/`full_at` de la tabla `albums` y lo añade a `/api/playlists` y a las playlists temporales. `GET /api/full` dice cómo va. Si un disco tiene un vídeo «full album» o «full EP», va solo con ese.

## Desarrollo

Sin Docker y desde esta carpeta (lee `.env` si existe):

```bash
pip install -r requirements.txt && python app.py
```

| Variable | Para qué |
|---|---|
| `LASTFM_API_KEY` | Información de Last.fm |
| `DISCOGS_TOKEN` | Opcional: sin él solo se usa MusicBrainz |
| `LASTFM_USERNAME` | Opcional: tus escuchas de cada disco |
| `YT_WORKERS` | Búsquedas de YouTube simultáneas (2 por defecto). Cada una suma unas 1700 búsquedas/h desde la misma IP |
| `SETTINGS_PASSWORD` | Panel de configuración ⚙ |
| `CHARTS_DATA_DIR` | Carpeta de datos (por defecto `data/`) |

## Si YouTube bloquea las búsquedas

Si responde «Sign in to confirm you're not a bot», la cola de YouTube se pausa 30 minutos y reintenta sola; si sigue bloqueado, la pausa se duplica hasta un máximo de 4 horas. La cola de Last.fm sigue avanzando. Si no se resuelve, exporta las cookies en formato Netscape a `data/cookies.txt` y pulsa ↻ en cualquier elemento para reintentar ya: solo se buscan los discos que faltan.

## Limitaciones

- Dos ediciones con títulos distintos («Beat» y «Beat (Remastered)») cuentan como discos distintos.
- Los iconos de «ya lo tengo» vienen del servicio `ya_lo_tengo` (puerto 8780); sin él, simplemente no salen.

## Código

- `app.py`: servidor sin dependencias web, trabajos en segundo plano y SQLite (`data/charts_artistas.db`).
- `static/app.js`: la web.

## Bases propias primero

`base_propia.py` pregunta a mb_proxy (`/local/...`, variable `MB_BASE_URL`) qué saben ya las bases de datos de los demás
proyectos: fichas de sellos y artistas, portadas y vídeos. Solo se sale a Discogs, MusicBrainz, Cover Art Archive o YouTube
por lo que falte.
