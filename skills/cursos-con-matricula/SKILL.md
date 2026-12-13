---
name: cursos-con-matricula
description: Montar y llevar una escuela con cursos de matrícula mensual en ZonaTandas (grupos, planes, franjas, solicitudes, alumnos y créditos). Úsala cuando la persona hable de una escuela, un curso por meses o semanas, matrículas o clases que gastan créditos.
---

# Cursos con matrícula

Un curso tiene **grupos** (nivel, edad, plazas), **planes** (cuántas clases por semana o mes y su precio) y
**franjas** semanales. Cada clase es una actividad del circuito; el alumno la reserva gastando un crédito de su
plan. Cobra ZonaTandas cada mes con la tarjeta que guardó al matricularse.

## Crear el curso
1. Pregunta lo que falte: circuito (`list_tracks`), fechas del curso, grupos, planes con precio y franjas (día, hora,
   duración), y parones (vacaciones).
2. `create_course` con `dryRun: true` y enséñale lo que se crearía. Sólo si da el visto bueno, otra vez sin `dryRun`.
3. Nace **en borrador**: se publica en el panel (Cursos › el curso). Da el enlace que devuelve la respuesta.
4. Para ver qué clases saldrían de las franjas, `generate_course_classes` (sólo lee: no crea nada).

## Cambiarlo
- `update_course` para nombre, fechas, ajustes (como las horas que tiene un alumno para pagar la matrícula).
- Un plan con alumnos no cambia de cobro, periodo ni clases; el precio sí. Si hace falta otra forma, plan nuevo.

## Solicitudes y alumnos
- `list_course_requests` y `approve_course_request`. **Rechazar** (`reject_course_request`) no se deshace: es
  delicada, avisa de que se abrirá el panel para confirmarla con su contraseña.
- `list_course_students` para ver quién está, su estado (activa, suspendida por impago o por el organizador,
  terminada) y sus clases restantes.
- `adjust_credits` da o quita hasta 2 clases en un periodo, con motivo (una clase cancelada, un regalo). Pasa
  siempre la misma clave de idempotencia si repites la llamada.

## Lo que no hace el conector
Cobros, devoluciones y pasar lista van en el panel (Cursos › Cobros, Cursos › Clases). Si lo pide, da el enlace.
