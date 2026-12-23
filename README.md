# Sitio personal de Mateo Leal Sandoval

Página estática (HTML y CSS, sin JavaScript ni dependencias externas) publicada con GitHub Pages en https://mateolealsandoval.github.io.

## Estructura

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Contenido de la página: perfil, resultados, proyectos, experiencia, habilidades y contacto. |
| `styles.css` | Estilos, con modo claro y oscuro automático y diseño adaptable a móvil. |
| `img/` | Imágenes de los proyectos y la imagen para redes (`og.png`). |
| `404.html`, `robots.txt`, `sitemap.xml`, `favicon.svg` | Página de error y SEO básico. |
| `.nojekyll` | Evita que GitHub procese el sitio con Jekyll. |

## Probarlo en local

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

## Cómo actualizarlo

Edita `index.html`, crea una rama, abre un pull request y mézclalo: GitHub Pages republica solo, en uno o dos minutos.
