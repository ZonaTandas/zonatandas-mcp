---
name: web-propia
description: Editar y publicar la web propia de un organizador de ZonaTandas por versiones: portada, páginas, marca, menú, aviso, flota, preguntas frecuentes, guías y textos legales.
---

# Tu web propia

**Antes de nada, lee la guía completa:** https://raw.githubusercontent.com/ZonaTandas/zonatandas-mcp/master/skills/web-propia/guia.md
Explica qué se puede cambiar, qué espera a publicar y cómo se pone un aviso. Lo de abajo es el resumen del orden de trabajo.

La web tiene hasta 5 versiones: una publicada y las demás en borrador o programadas. Lo que se hace en una versión no
sale hasta publicarla.

1. `get_site` para ver el dominio y las versiones. Pregunta en cuál trabajar; si no hay ninguna en borrador y quiere
   cambiar algo, `create_site_version` a partir de la publicada (con un nombre que diga para qué es, como «Navidad»).
2. Cambia sólo lo que pida, sin reescribir la web entera:
   - `get_site_version` con `outline: true`: el índice, con la ruta, el id, el tipo y el título de cada sección.
   - `get_site_guide` con los tipos de esas secciones: qué campos tienen, sus opciones, sus máximos y el marcado de los
     textos. Con `path`, `get_site_version` enseña lo que hay escrito en una sección.
   - `edit_site_version` con las rutas que cambian, usando el id de la sección (`blocks.<id>.props.title.es`), y la `rev`
     que leíste en `baseRev`. Si dice que esa sección ya no está, vuelve a pedir el índice; si dice que la web ha
     cambiado, vuelve a leer ese trozo y repite el cambio sobre lo que haya. Si trae `warnings`, o ese campo no existe
     (corrígelo) o se cambia en Ajustes de la web.
   - El contacto, las redes, los idiomas, los módulos, el píxel y los precios del bono son de Ajustes de la web, en el
     panel: aquí no se cambian.
   - Las fotos y los vídeos se eligen de `list_site_images`; los nuevos se suben en el editor del panel.
   - `update_site_version` (el documento entero, con el `rev` que leíste) sólo para rehacer la web.
3. Enseña la vista previa de esa versión (`get_site_preview_link`) en la página que se ha tocado.
4. Antes de publicar: avisa de que guardarás una copia de la web actual y pregunta cómo llamarla. `export_site` y
   guárdala en su equipo con ese nombre.
5. `publish_site` (delicada) con la versión. Si la versión quita páginas que estaban publicadas, dilo antes: sus
   direcciones dejarán de existir; para reenviarlas a otra página, que lo haga desde el editor del panel. Da los enlaces
   de cada página publicada.
6. Flota, preguntas frecuentes y guías no van por versiones: `update_site_content` las cambia en la web al momento. Es delicada: enseña antes lo que vas a publicar y espera el sí.
   Pide confirmación antes.
7. Textos legales: `get_legal_text` y `update_legal_text` (se publica al confirmar).
8. Para volver a una copia guardada: `restore_site_from_backup` la deja como una versión nueva, que luego se publica.
