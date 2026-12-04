# Llanaditas – visor de amenaza (prototipo)

Abrir local: doble clic en `index.html`. Funciona sin internet, excepto el mapa base (calles, topográfico o satélite de Esri). OpenStreetMap solo aparece cuando la página está publicada en GitHub, porque bloquea páginas abiertas como archivo local.

## Contenido
- `index.html`: el visor (Leaflet 1.9.4, en `lib/`).
- `data/data.js`: unidades geológicas, área del modelo, inventario GeoHazards (≤ 1 km) y áreas por categoría (PF total), en formato que el navegador carga sin servidor.
- `data/layers/*.png`: resultados de EPADYM reproyectados a Web Mercator (1 m). Nombres: `variable_modelo_escenario.png`
  - variables: `cat`, `pft`, `pfdry`, `pfsat`, `fsdry`, `fssat`
  - modelos: `conv`, `matrix` (cohesión de la matriz), `reduced` (cohesión reducida)
  - escenarios: `s1` a `s4` (Tabla 9) o `pga45` / `pga500`
- `data/*.geojson` y `data/manifest.json`: los mismos datos en formato normal, por si se usan en QGIS u otra página.

## Publicar en GitHub Pages
1. Crear un repositorio nuevo en GitHub (por ejemplo `llanaditas-visor`).
2. Subir todo el contenido de esta carpeta (Add file → Upload files, arrastrando las carpetas).
3. Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
4. En uno o dos minutos queda en `https://<usuario>.github.io/llanaditas-visor/`.
