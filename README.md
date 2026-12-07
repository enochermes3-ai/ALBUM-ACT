# Álbum ACT (Android)
App en WebView que carga el álbum de estampas (`app/src/main/assets/index.html`).

## Compilar el APK en GitHub
1. Crea un repositorio y sube TODO el contenido de este zip a la raíz.
2. Si la carpeta oculta `.github` no se sube: en GitHub, Add file → Create new file,
   nombre `.github/workflows/build.yml`, y pega el contenido de `build.yml.txt`.
3. Pestaña Actions → "Build APK" (o Run workflow). Tarda 3-5 min.
4. Descarga el artefacto **AlbumACT-apk**, descomprime e instala el .apk.

## Agregar imágenes después
Reemplaza/edita `app/src/main/assets/index.html` y vuelve a compilar.
