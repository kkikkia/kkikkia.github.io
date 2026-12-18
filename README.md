# KKIKKIA

Archivo personal de contenido generado con IA: imágenes, vídeos, reels, stories, carruseles y textos para redes sociales.

Web pública: https://kkikkia.github.io/

## Proyectos

El archivo se organiza por proyectos, cada uno con su tarjeta y su filtro en la web:

- **PAW Estética**
- **RoLashes**
- **Pickle&Mix**
- **Otros Proyectos**

Cada pieza lleva uno de estos nombres exactos en su campo `project`. Si aparece un proyecto nuevo, se añade a `projects` en `data/catalog.json` y tendrá su propia tarjeta.

## Cómo se añade una pieza

1. Guardar los archivos en `media/AAAA-MM/` con un nombre corto en minúsculas y guiones, por ejemplo `media/2026-12/pickle-parejas-fijas-story.png`.
2. Añadir la pieza al principio de `items` en `data/catalog.json` y actualizar `updated_at`.
3. Publicar todo en un solo commit para agrupar aprobaciones.

> La web pide una clave al entrar, pero es una barrera visual para visitantes casuales, no un cifrado: este repositorio sigue siendo público y los enlaces directos a archivos o al catálogo se pueden abrir sin pasar por la puerta. No subir material sensible, privado o de clientes sin publicar. Comprimir los vídeos antes de subirlos: GitHub Pages admite sitios de hasta 1 GB.

## Formato de una pieza

```json
{
  "id": "2026-12-18-pickle-parejas-fijas",
  "title": "Parejas fijas, sin líos",
  "type": "story",
  "project": "Pickle&Mix",
  "status": "borrador",
  "created_at": "2026-12-18",
  "cover": "media/2026-12/pickle-parejas-fijas-story.png",
  "files": [
    { "src": "media/2026-12/pickle-parejas-fijas-story.png", "kind": "imagen" }
  ],
  "caption": "Texto de la publicación…",
  "hashtags": ["#PickleballEspaña"],
  "tags": ["parejas fijas", "ranking"],
  "prompt": "Prompt o encargo original…",
  "notes": "Notas de uso, formato o publicación."
}
```

Tipos admitidos: `imagen`, `video`, `reel`, `story`, `carrusel`, `texto`.
Estados admitidos: `borrador`, `aprobado`, `publicado`.
