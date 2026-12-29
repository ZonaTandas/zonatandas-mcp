---
name: nivel-anterior
description: Pedir que el cliente haya hecho antes otra actividad para poder reservar (p. ej. Fundamentos antes de Circuito), poner una actividad solo con el enlace y obtener su enlace en ZonaTandas. Úsala cuando hablen de niveles, requisitos, categorías o enlaces privados.
---

# Pedir un nivel anterior

El requisito va en la categoría, no en cada actividad: «Circuito» pide haber hecho «Fundamentos».

1. `list_organizations` y `list_activity_categories`: qué categorías hay y qué pide cada una. Si falta alguna, se crea en el panel, en Actividades › Categorías.
2. Enseña lo que hay y lo que quedará, y con su visto bueno `set_category_requirement` (cadena vacía para quitarlo: entonces podrá reservar cualquiera, y se confirma con contraseña).
3. Comprueba que las actividades de los dos niveles llevan su categoría (`get_activity`). Si no, `set_activity_category`. Sin categoría no cuentan.
4. Las actividades del segundo nivel tienen que ser públicas: así todos las ven y solo reserva quien ya hizo el anterior, con la fecha ya pasada. Si alguna está «solo con el enlace», ofrécele `set_activity_access` con `PUBLIC`; si ya está a la venta, se confirma con contraseña.
5. Para todos, el enlace de la ficha. El privado deja reservar sin comprobar el nivel: es solo para quien lo hizo en otro sitio, y no se publica. Lo da `get_activity_link`. Si aún no tiene enlace privado, `create_activity_link`. Hacer uno nuevo deja sin valor el anterior y pide contraseña: avisa antes.
6. Da los enlaces de «Dónde verlo». Quién cambió qué se ve en el panel, en Categorías › Historial de cambios.

«Solo con el enlace» (`UNLISTED`) no mira el nivel: entra cualquiera que tenga el enlace.
