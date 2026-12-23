# Laconeo Games

Mini arcade retro de 16 bits con 7 juegos, menú de inicio, pantalla completa y controles táctiles. Funciona sin conexión una vez cargado y se puede instalar en el móvil.

**Juegos:** Corre, Dragón · Vuela, Pajarito · Lluvia de Estrellas · Circo del León · Invasión Pixel · Topo Cavador · Torre de Gemas.

Todo el código y el arte (sprites dibujados con código) están en un solo archivo, `index.html`. No hay dependencias ni paso de compilación; solo se carga la tipografía *Press Start 2P* desde Google Fonts, y el service worker la guarda para jugar sin conexión.

## Publicar en GitHub Pages

### Opción A: sin Actions (la más simple)
1. Crea un repositorio nuevo en GitHub (por ejemplo `laconeo-games`).
2. Sube **todo el contenido de esta carpeta** a la raíz del repositorio (incluido `.nojekyll`).
3. Ve a **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. En uno o dos minutos tendrás el sitio en `https://TU-USUARIO.github.io/laconeo-games/`.

### Opción B: con GitHub Actions
El archivo `.github/workflows/pages.yml` ya está listo.
1. Sube todo el contenido a la rama `main`.
2. En **Settings → Pages → Build and deployment**, elige **Source: GitHub Actions**.
3. Cada `push` a `main` vuelve a publicar el sitio.

### Con la terminal
```bash
git init
git add .
git commit -m "Laconeo Games"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/laconeo-games.git
git push -u origin main
```
Después sigue el paso 3 de la opción A (o la B).

## Instalar en el móvil
- **Android (Chrome):** menú ⋮ → *Instalar app* o *Añadir a pantalla de inicio*.
- **iPhone (Safari):** botón Compartir → *Añadir a pantalla de inicio*.

Se abre a pantalla completa y funciona sin internet.

## Actualizar el sitio
Si cambias `index.html`, sube también un número nuevo en `VERSION` dentro de `sw.js` (por ejemplo `laconeo-v2`). Así los navegadores descartan la copia guardada y descargan la nueva.

## Estructura
```
index.html            el juego completo
manifest.webmanifest  datos para instalarlo como app
sw.js                 service worker (modo sin conexión)
icons/                iconos de la app
.nojekyll             evita que GitHub procese el sitio con Jekyll
.github/workflows/    despliegue automático opcional
```

## Controles
- **Teclado:** `1`–`7` eligen juego, `M` silencia, `Esc` vuelve al menú. Cada juego muestra sus teclas en la pantalla de inicio.
- **Móvil:** botones táctiles en pantalla; gira el teléfono y usa *Pantalla completa* para jugar más grande.
