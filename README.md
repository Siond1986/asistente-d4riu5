# Verdea — demo de jardinería

Sitio estático de una sola página, hecho con HTML, CSS y JavaScript sin dependencias ni recursos externos. Todas las ilustraciones botánicas son SVG integrados; el formulario es demostrativo y no transmite datos.

## Servir en local

Desde esta carpeta, ejecuta:

```sh
python3 -m http.server 8000
```

Abre <http://localhost:8000>. Para producción, publica la carpeta en el directorio público de **nginx** o **Apache** (por ejemplo, `/var/www/html/verdea`) y configura el servidor para servir `index.html` como página de inicio. No hay compilación ni instalación de paquetes.

El calendario ofrece orientación general para el hemisferio norte y clima templado; las épocas de siembra varían según el clima local.
