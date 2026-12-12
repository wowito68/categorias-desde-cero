# Teoría de Categorías para Computación desde Cero

Curso abierto de teoría de categorías orientado a la programación: composición, funtores, transformaciones naturales, construcciones universales, adjunciones, el lema de Yoneda, mónadas, álgebras, categorías monoidales y la correspondencia entre lógica, tipos y categorías.

## Publicación

Cada clase es un Markdown con encabezado de Jekyll. El tema es Just the Docs, el mismo de los demás cursos del blog. Las fórmulas se escriben entre `$$` y KaTeX las dibuja en el navegador. El flujo `.github/workflows/pages.yml` compila con Jekyll y publica en GitHub Pages en cada push a `main`.

Para activar la publicación la primera vez: `Settings → Pages → Build and deployment → Source: GitHub Actions`.

## Cómo ampliar el curso

- Cada módulo es una carpeta con un `index.md` y una clase por archivo, numeradas `01-`, `02-`, …
- Una clase nueva lleva `parent` con el título exacto del módulo y un `permalink` propio.
- Al agregar una clase, enlázala en el `index.md` del módulo y actualiza el estado en la portada.

## Desarrollo local

- `bundle install && bundle exec jekyll serve`
- El código de las clases usa solo Python estándar: `python3` basta para ejecutarlo.
