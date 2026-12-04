# Bimsoils: from the shear box to the hillside

Página de apoyo de la tesis doctoral de Melissa Parra (Universidad de Medellín), publicada con GitHub Pages.

Abrir local: doble clic en `index.html`. Funciona sin internet, excepto el mapa base del visor (calles, topográfico o satélite de Esri). OpenStreetMap solo aparece cuando la página está publicada en GitHub, porque bloquea páginas abiertas como archivo local.

## Pestañas
- **Overview**: resumen gráfico, cifras clave y la caracterización propuesta.
- **Experimental model**: puntos de falla y envolventes por serie, φ contra VBP con la Ecuación 7.3 y calculadora de resistencia.
- **Numerical model**: φ de los compuestos (RS3) contra la Ecuación 7.3 y la tasa relativa k por forma y matriz.
- **Probabilistic model**: visor de mapas EPADYM (`visor/`), áreas por categoría de amenaza y estadísticas por unidad.
- **Support**: todas las figuras de la tesis y los anexos A–E, con filtro y búsqueda, y las tablas principales.

## Archivos
- `index.html`: la página con pestañas.
- `visor/`: el visor de mapas (Leaflet). También se abre solo en `visor/index.html`.
- `figs/`: figuras de la tesis y anexos (JPG).
- `data/thesis_data.js`: datos de los anexos C, D, E y F que usan las gráficas.
- `lib/chart.umd.js`: Chart.js 4.4.7 para las gráficas.
- `lib/leaflet.*` y `data/data.js`, `data/layers/`: archivos de la primera versión del visor en la raíz. Ya no los usa `index.html` (el visor ahora lee los de `visor/`), se dejan para no borrar nada.

## Publicar cambios
Subir los archivos modificados con "Add file → Upload files" o con Git. GitHub Pages publica la rama `main`, carpeta raíz, en uno o dos minutos.
