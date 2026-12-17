# Diario de un neófito

Web personal de econometría aplicada construida con Quarto y preparada para publicarse en GitHub Pages.

Estado: proyecto preparado localmente, **listo para subir**. El primer artículo está marcado como `draft: false`, así que saldrá publicado cuando se ejecute la acción de GitHub Pages.

## Estructura

- `index.qmd`: portada y listado de artículos.
- `sobre-mi.qmd`: presentación de thepredic-cmyk.
- `articulos/index.qmd`: índice de artículos.
- `articulos/hipotecas-tipos-interes/index.qmd`: primer artículo, con código Python reproducible.
- `_quarto.yml`: configuración de la web.
- `styles.scss`: estilo visual.
- `requirements.txt`: dependencias de Python.
- `.github/workflows/publish.yml`: publicación manual en GitHub Pages.

## Previsualizar en local

Instalar Quarto y Python. Después, desde esta carpeta:

```bash
pip install -r requirements.txt
quarto preview
```

Para generar la web estática sin publicar:

```bash
quarto render
```

La salida quedará en `_site/`.

## Antes de publicar

1. Revisar nombre definitivo de la web.
2. Revisar `sobre-mi.qmd` y decidir qué datos personales aparecen.
3. El enlace de GitHub ya apunta al perfil `thepredic-cmyk`.
4. Repetir el modelo mensual del primer artículo con HICP actualizado.
5. Reescribir el artículo con voz propia.
6. Cambiar `draft: true` a `draft: false` en el primer artículo solo cuando esté listo.

## Publicar en GitHub Pages

1. Crear un repositorio en GitHub, por ejemplo `diario-de-un-neofito`.
2. Subir el contenido de esta carpeta al repositorio.
3. En GitHub, ir a **Actions** y ejecutar manualmente **Publicar web en GitHub Pages**.
4. En **Settings → Pages**, seleccionar la rama `gh-pages` como fuente si GitHub no lo hace automáticamente.
5. La URL será `https://thepredic-cmyk.github.io/diario-de-un-neofito/`.

El workflow está configurado solo con `workflow_dispatch`: no publica automáticamente al subir cambios. Publicar requiere ejecutar la acción manualmente.

## Añadir un artículo

Crear una carpeta dentro de `articulos/` con un `index.qmd`. Ejemplo:

```text
articulos/nuevo-tema/index.qmd
```

Cabecera mínima:

```yaml
---
title: "Título del artículo"
description: "Resumen breve"
author: "thepredic-cmyk"
date: 2027-01-15
categories: [econometría]
draft: true
---
```

Mantener `draft: true` mientras se trabaja y cambiarlo solo al publicar.
