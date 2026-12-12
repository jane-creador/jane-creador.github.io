# Jane-creador — guía rápida

## 1. Publicar el sitio (una sola vez)

1. En GitHub crea un repositorio **público** llamado exactamente `jane-creador.github.io` (vacío, sin README).
2. En la terminal, dentro de esta carpeta:

   ```bash
   git init -b main
   git add .
   git commit -m "Primera versión del sitio"
   git remote add origin https://github.com/jane-creador/jane-creador.github.io.git
   git push -u origin main
   ```

3. En el repo: **Settings → Pages → Source: GitHub Actions**.
4. Espera a que termine la pestaña **Actions** (2–3 min). El sitio queda en <https://jane-creador.github.io>.

## 2. Activar comentarios (giscus)

1. **Settings → General → Features →** activa **Discussions**.
2. En **Discussions**, crea una categoría llamada `Comments` (tipo *Announcement*, así solo giscus crea los hilos).
3. Instala la app: <https://github.com/apps/giscus> → solo este repo.
4. Entra a <https://giscus.app>, escribe `jane-creador/jane-creador.github.io`, elige la categoría `Comments` y copia `data-repo-id` y `data-category-id`.
5. Pégalos en `_config.yml` → `comments.giscus.repo_id` y `category_id`.

Quien comenta necesita cuenta de GitHub. Tú moderas desde Discussions.

## 3. Editar desde tu propio sitio (/admin)

Entras a <https://jane-creador.github.io/admin/> y editas como usuaria: agregar, editar, guardar y eliminar escritos, proyectos, tu currículum y los textos del inicio.

**Una sola vez, crea tu llave (token):**

1. GitHub → foto → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. *Repository access:* **Only select repositories** → `jane-creador.github.io`.
3. *Permissions → Contents:* **Read and write**. Genera y copia el token.
4. En `/admin`, elige **Sign in with token** y pégalo. Tu navegador lo recuerda.

Cada vez que guardas, el sitio se actualiza solo en 2–3 minutos. Solo quien tiene ese token puede editar: tú.

Tablas: en el editor cambia a modo *Markdown* (raw) para editarlas cómodamente.

## 4. Agregar un escrito o proyecto nuevo

- Desde `/admin`: **Writing** o **Projects** (inglés) y **Escritos** o **Proyectos** (español).
- En cada versión pon el link de la otra (campo *translation* / *URL en inglés*), así funciona el botón ES / EN.

## 5. Cambios visuales

- Colores del fondo mate, grano, fuente y esquinas: `assets/css/jekyll-theme-chirpy.scss` (variables al inicio).
- Portada: `_layouts/home.html` · Proyectos: `_includes/project-list.html`.
- Tu foto: reemplaza `assets/img/avatar.webp`.
