# Cómo funciona la web propia de un organizador

Para la IA que ayuda a un organizador de ZonaTandas a cambiar su web. Léelo entero antes de proponer nada.

## Qué es
- Es la web del organizador, con su marca y su dirección. Está dentro de ZonaTandas: las reservas, los pagos, los correos y el calendario ya funcionan y no hay que programarlos.
- **No se cambia con HTML, CSS ni JavaScript.** Se compone de secciones con campos: textos, fotos, colores y opciones. No le hagas una web aparte ni le des código para pegar: no se puede subir.
- Si algo no existe como sección o campo, dilo y ofrece lo más parecido. No digas que está hecho.

## Lo que cambia ya y lo que espera a publicar
| Qué | Cuándo se ve |
|---|---|
| Portada, páginas, textos, fotos, colores, menú, pie, avisos, textos para Google | Al **publicar** la versión |
| Preguntas frecuentes, flota y guías (`update_site_content`) | **Al momento** de confirmarlo con la contraseña, sin publicar |
| Textos legales (`update_legal_text`) | Al confirmarlos con la contraseña |
| Fechas, plazas y precios de lo que se reserva en la web | Salen de los cursos y actividades del panel, no del diseño |

## Versiones y borradores
- Hay **5 versiones como máximo**. Una está publicada y las demás son borradores o están programadas para un día.
- Un borrador es una copia para trabajar sin que nadie lo vea. Guardarlo **no** cambia la web.
- Con 5 versiones no se puede crear otra: la persona elimina un borrador en el editor del panel. Tú no puedes borrar versiones.
- Si no hay un borrador para esto, créalo a partir de la versión publicada (`create_site_version`), con un nombre claro: «Navidad».
- Publicar un borrador lo convierte en la web, y la que estaba publicada pasa a borrador. Se confirma en el panel, con la contraseña: tú das el enlace.
- Programarlo para un día se hace en el editor del panel. Si después cambias algo en una versión programada, hay que volver a programarla: si no, sale como estaba.
- Para volver atrás: publica otra versión, o recupera una copia con `restore_site_from_backup`, que crea un borrador nuevo.

## Cómo hacer un cambio
1. `list_organizations` y `get_site`: qué versiones hay. Pregunta en cuál trabajar.
2. `get_site_version` con `outline: true`: el índice, con la ruta y el id de cada sección. Lo que no son secciones (menú, pie, colores, avisos) sale solo con su nombre, en `other`; léelo con `path`.
3. `get_site_guide` con los tipos de sección que vas a tocar: sus campos, opciones y máximos.
4. `get_site_version` con `path`: lo que hay escrito ahora y la `rev`.
5. `edit_site_version`: solo los campos que cambian, con esa `rev` en `baseRev`. Ejemplo de ruta: `blocks.<id>.props.title.es`. Cada valor va en JSON: un texto, entre comillas. Una lista se manda entera para añadir o quitar algo. Cada cambio devuelve la `rev` nueva: usa esa en el siguiente.
6. Lee los `warnings`. Si dicen que un campo no existe, ese cambio **no se verá**: corrígelo. Si dicen que es de Ajustes de la web, díselo a la persona. Solo miran las secciones: en el menú, el pie, los colores y los avisos no te avisan de un campo mal escrito.
7. `get_site_preview_link`: da el enlace. Dura 10 minutos; si caduca, pide otro. Si la web está suspendida, no se abre.
8. Solo si la persona lo pide: copia con `export_site` y después `publish_site`.

No uses `update_site_version`, que cambia el documento entero, para retocar una frase.

## Textos y fotos
- En los campos que `get_site_guide` marca con `markup: true`: `*palabra*` sale en el color de la marca, `**palabra**` en negrita, `__palabra__` subrayada y `[texto](/ruta)` es un enlace.
- Cada texto va por idioma: `{"es": "…"}`. El español, siempre.
- Las fotos se eligen de `list_site_images`. Te da sus claves, no la imagen: pregunta cuál es cuál. Las nuevas las sube la persona en el editor del panel; tú no puedes.

## Aviso al entrar: ofertas y descuentos
Es una ventana que sale al entrar en la web. Va dentro de la versión, en `announcements`, así que también hay que publicarla.

- Sale **una vez por persona** y navegador, a los 2 segundos de entrar y solo entre `from` y `until`, en hora de Madrid.
- Nunca sale al reservar, pagar, comprar un bono o entrar en la cuenta, ni en la página a la que lleva su botón (la portada sí cuenta como página normal).
- Si hay varios encendidos, sale uno: el primero de la lista que toque. En el panel, al encender uno se apagan los demás.
- Corregir su texto no lo vuelve a enseñar a quien ya lo vio. Para eso se crea uno nuevo, con otro `id`.
- Una versión creada a partir de otra da un `id` nuevo a sus avisos: al publicarla, los que sigan encendidos y en fecha vuelven a salir a todos. Dilo antes.

Cómo se añade, en tres pasos:
1. `get_site_version` con `path: "announcements"`: la lista que hay y la `rev`. El índice no enseña los avisos y `get_site_guide` no trae sus campos: son los del ejemplo.
2. `edit_site_version` con `path: "announcements"` y la lista **entera**: los que ya había y el nuevo. Si mandas solo el nuevo, borras los demás.
3. Vista previa. Allí sale siempre, aunque ya lo hayas visto, pero **también mira las fechas**: si aún no ha empezado, no sale. Para revisarlo, pon `from` en hoy y después deja la fecha buena.

Para cambiar algo de uno que ya existe basta su ruta: `announcements.<id>.title.es`. Para apagarlo, `announcements.<id>.enabled` en `false`.

```json
{
  "id": "un UUID nuevo",
  "enabled": true,
  "from": "2027-01-10",
  "until": "2027-01-31",
  "eyebrow": {"es": "Solo en enero"},
  "title": {"es": "Empieza el año en la pista"},
  "titleAccent": {"es": "10 % de descuento"},
  "items": [{"title": {"es": "Código ENERO10"}, "text": {"es": "Escríbelo al reservar"}}],
  "ctaLabel": {"es": "Ver cursos"},
  "ctaHref": "/#cursos",
  "excludePaths": []
}
```

- `id`: un UUID en minúsculas, distinto en cada aviso. Si no lo es, la web no se podrá publicar.
- `from` y `until`: `AAAA-MM-DD` o `AAAA-MM-DDTHH:MM`. Si `until` lleva solo la fecha, ese día entra entero. Vacío es sin límite, y una fecha mal escrita también: compruébalas.
- `title` en español es obligatorio: sin él, el aviso no sale. Lo mismo cada punto de `items`; pon 4 como mucho.
- Sus textos van sin formato: los asteriscos se verían tal cual.
- `ctaHref`: una ruta de la web (`/activities`), un ancla o una dirección con `https://`. El botón sale solo si tiene texto y destino.
- `excludePaths`: páginas donde no debe salir, como `["/contacto"]`. Solo valen rutas que empiecen por `/`.

**El aviso no crea el descuento:** el código se crea antes en el panel, en Dinero › Descuentos y bonos. No anuncies un código sin que la persona confirme que existe.

## Lo que se hace en el panel, no desde aquí
- **Editor de la web:** subir fotos y vídeos, programar o eliminar una versión y mandar a otra página la dirección de una que quitas.
- **Ajustes de la web:** contacto, redes, idiomas, qué enseña la web, píxel y precios del bono.
- **Otras pantallas:** códigos de descuento, cobros, Stripe, contrato y devoluciones.

## Cursos en la web
- Un curso con fecha se crea como actividad (`create_activity`), siempre con su `shortDescription`: 255 caracteres como mucho. Nace oculta y se publica aparte (`publish_activity`).
- La ficha del curso (sección `courseSheet`) toma de ahí las fechas, las plazas, el precio y el botón de reservar. **Carga las actividades de su categoría:** pon en `categoryId` el id que da `list_activity_categories`. Salen las próximas fechas publicadas de esa categoría, se llame como se llame cada actividad, y ninguna otra.
- Si la ficha no tiene `categoryId`, funciona como antes: busca el texto de `match` en el nombre o la categoría de cada actividad, y vacío las enseña todas. Propón pasarla a su categoría, pero comprueba antes que sus actividades la tienen puesta. Con `categoryId`, el `match` de la ficha ya no se mira.
- **Cada actividad necesita su categoría para salir en su ficha.** Al crearla, manda `categoryId` en `create_activity`; si ya existe, `set_activity_category`. Antes de cambiarla, di qué cambia: la categoría también decide el color y si hay que haber hecho otra antes. Las categorías se crean en el panel.
- Con plantilla y sin `categoryId`, `create_activity` pone la categoría guardada en la plantilla. Las guardadas con `save_as_template` no la llevan, y `create_activities_batch` no la pone. Mira `category` en la respuesta, o la actividad con `get_activity`, y si falta ponla antes de publicar.
- Las opciones de la ficha («con tu moto», «de alquiler») buscan su `match` también en el nombre del nivel.
- Si la ficha sale sin fechas o sin precio, mira si la actividad está publicada, si la fecha ya ha pasado y si tiene la misma categoría que la ficha (o, en una ficha sin categoría, si `match` está en su nombre o en su categoría). Una fecha recién publicada puede tardar unos 15 minutos en salir.
- Un precio escrito a mano en la ficha (`ownPrice`) solo sale si su botón lleva fuera, por ejemplo a WhatsApp, y ninguna fecha tiene precio. Los precios escritos en otros textos no se actualizan solos: si cambia uno, revísalos.
- Si la ficha es de un curso con matrícula (`source: "course"`), manda `courseUri`: los precios salen de sus planes y el `match` de la ficha no cuenta. **El de cada opción sí:** elige el plan, así que tiene que estar en el nombre del plan o del curso. Si lo dejas vacío, la opción solo informa.
- «Solo con el enlace» sirve para un curso que no se quiere enseñar a todos: `set_activity_access`.

## Cómo hablar con la persona
- Antes de cambiar algo, di en qué versión va y si se verá ya o al publicar.
- Después, di qué has cambiado de verdad y da el enlace. «Guardado en el borrador» no es «publicado».
- Si no estás seguro de que algo exista, compruébalo con `get_site_guide`. No lo supongas.
