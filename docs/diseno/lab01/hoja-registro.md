# Hoja de registro — Lab 01

> Alumno: Andres E · Caso: VetCita (ficticio) · Fecha: 26-nov-2026 · Modo de diseño de Stitch: Balanced · Idioma de los prompts de Stitch: ES
> Una fila por generación. Llénala **justo después** de ver cada resultado, no al final.
> Esta hoja y las capturas van en `docs/diseno/lab01/` de tu repo de labs `vetcita-labs` (se publicará: nada de datos reales).
> La matriz (B) y tus 3 reglas (D) son parte de la salida del lab: las aplicas en el prompt base, que es lo que recibe el lab 02.
> Capturas: guárdalas con el ID de la variante (`L-V1.png`, `L-V2.png`, `D-V1.png`, `D-V2.png`, `M-V1.png`, `M-V2.png`).

## A. Registro de generaciones

Qué mirar en cada resultado: **layout** (estructura, navegación), **jerarquía** (qué se ve primero), **contenido** (secciones, textos, datos), **color**, **tipografía**, **imágenes/íconos**.

| ID | Herramienta y modo/tipo | Bloque que cambió | Texto exacto que cambió | Qué cambió en el resultado | Qué se mantuvo igual | ¿Sirve a la tarea clave? (Sí / Parcial / No + por qué) | Captura |
|---|---|---|---|---|---|---|---|
| L-V1 | Stitch · Web · modo: Balanced | — (línea base vaga) | "Landing page para VetCita de clínicas veterinarias." | Landing genérica de software de gestión clínica en verde, con CTA "Solicitar Demo Gratis" y "Comenzar Prueba Gratuita (14 días)", menú con Precios y Testimonios, y un mockup con paciente y WhatsApp. Habla a veterinarios, tutores y pacientes a la vez. | — | No: no apunta a administradoras de redes de clínicas, mezcla dos CTA (demo y prueba gratis) e inventa cifras y nombres (ver C). | L-V1.png |
| L-V2 | Stitch · Web · modo: Balanced | Todos excepto Idea (2, 3, 4, 5 y 7) | Prompt completo de L-V2 en `prompts-lab01.md` (objetivo, contenido, layout, tema y restricciones) | Aparecen las secciones pedidas ("Cómo funciona" con agendar, confirmar y reprogramar; "Servicios" con los 3 servicios y el precio S/ 60); navigation bar con "Cómo funciona, Servicios, Preguntas frecuentes"; un solo CTA "Solicitar demo"; mensaje centrado en multisede. | Idea (landing page de VetCita), idioma español y paleta verde. | Parcial: sirve a la audiencia y al CTA "Solicitar demo", pero "Cómo funciona" salió como 3 tarjetas iguales con ícono (lo que se pidió evitar) e inventó datos. Nota: la captura se tomó después de una iteración extra (colores más vivos y logo de buldog inglés). | L-V2.png |
| D-V1 | Claude Design | — (línea base completa) | Prompt completo de D-V1 en `prompts-lab01.md` (audiencia: administradora de la red) | "Panel de la red" con selector "Todas las sedes". Primero van los 3 indicadores: ocupación por sede (Centro 63%, Norte 25%), citas sin confirmar (6, "S/ 320 por asegurar") y huecos para reasignar (5 h 30 min). Debajo, agenda por veterinario en columnas, lista "Citas por confirmar" con filtros y botón Confirmar, y tabla de huecos para reasignar personal. | — | Sí: lo primero que ve es ocupación, citas sin confirmar y huecos, que es la tarea de la administradora, y respeta los nombres, sedes y servicios de la ficha. | D-V1.png |
| D-V2 | Claude Design | 2 — Objetivo y audiencia | Pasó de "que la administradora de la red revise al empezar el día la ocupación por sede, las citas sin confirmar y los huecos de agenda, para reasignar personal" (desde su laptop) a "que la recepcionista de una sede vea qué citas llegan en la próxima hora, quién no confirmó y qué hueco ofrecer cuando suena el teléfono" (computadora de recepción, con interrupciones) | Cambió el enfoque: de resumen de toda la red a vista operativa de una sede. Aparece un indicador nuevo "Llegan en la próxima hora" y una línea "Ahora · 10:15" que separa lo atendido de lo que viene. Los huecos ahora dicen qué servicios caben ("Cabe: Vacunación · 15 min · S/ 45") en lugar de una tabla para reasignar personal. Sale un botón "Nueva cita" en el encabezado, el selector de sede arranca en "Sede Centro" (en D-V1 era "Todas las sedes"). En la parte visible de la captura no aparece "S/ 320 por asegurar". | Sidebar con Agenda, Nueva cita, Clientes, Mascotas y Reportes; encabezado con selector de sede; fila de indicadores arriba; agenda por veterinario; lista de citas con filtros y botón Confirmar; estilo cálido, verde y crema. | Sí: responde a lo que necesita la recepcionista (qué llega, qué falta confirmar, qué hueco ofrecer). | D-V2.png |
| M-V1 | Stitch · App · modo: Balanced | — (línea base completa) | Prompt completo de M-V1 en `prompts-lab01.md` (pantalla "Nueva cita", recepcionista fuera del mostrador) | Pantalla móvil en scroll con 5 pasos numerados: Cliente y Mascota (Luna y Michi), Servicio (los 3 servicios con duración y precio), Veterinario (3 tarjetas), Fecha y Hora y Resumen de la cita. Header con selector de sede (Centro y Norte), botón fijo "Agendar cita · S/ 60" y bottom navigation con Agenda, Nueva cita, Clientes, Mascotas y Reportes. Estilo verde azulado, con tipografía Plus Jakarta Sans. | — | Sí: el flujo de agendar es corto, va en orden y el botón queda siempre a mano. | M-V1.png |
| M-V2 | Stitch · App · iteración | 5 — Tema (iteración) | "En la pantalla "Nueva cita", cambia el tema a moderno, enérgico y minimalista. Mantén sin cambios el layout, el contenido y los textos, el botón "Agendar cita" fijo al pie y la bottom navigation. Los íconos y las imágenes deben acompañar el cambio de color." | El cambio visible está en la tipografía (el tablero de estilo pasa de Plus Jakarta Sans a Space Grotesk y Hanken Grotesk) y en el acento, que ahora incluye un verde lima (visible en las etiquetas y componentes del tablero de estilo). En general el cambio de color fue moderado. | Layout y orden de los 5 pasos, textos y datos de Luna, Michi, los servicios y los veterinarios, botón fijo "Agendar cita · S/ 60" y bottom navigation (Stitch lo confirma en el chat: "Textos y datos idénticos", "navegación y fijación inferior"). | Sí: sigue sirviendo a la tarea clave y no se rompió nada de lo que se pidió conservar. | M-V2.png |

Si usaste el plan B (otra herramienta), anótalo en la columna "Herramienta".

## B. Efecto conjunto y matriz bloque → efecto

Completa solo con lo que **viste** en tus capturas. Cita el ID que lo demuestra.

**B1. Efecto conjunto (par L, línea base vago frente a completo).** Cambiaron 5 bloques a la vez, así que aquí no se atribuye nada a un bloque concreto.

| Qué cambió al pasar de L-V1 a L-V2 | Evidencia |
|---|---|
| Pasó de una landing genérica para todo tipo de público (veterinarios, tutores, pacientes; dos CTA; sin estructura pedida) a una dirigida a redes multisede, con las secciones pedidas (Cómo funciona, Servicios, Preguntas frecuentes), un único CTA "Solicitar demo" y los servicios de la ficha. Persistió el dato inventado y apareció el fallo de las 3 tarjetas iguales. | L-V1 / L-V2 |

**B2. Matriz bloque → efecto.** Tipo de evidencia: **efecto aislado** solo si viene de un par controlado (D o M, un solo bloque cambiado); **correspondencia** si solo viste en L-V2 que lo pedido en el bloque aparece.

| Bloque de la anatomía | Efecto que observé en el resultado | Tipo (efecto aislado / correspondencia) | Evidencia (ID) |
|---|---|---|---|
| 1 Idea | El tipo de interfaz salió como se pidió en cada caso: landing page, dashboard y pantalla de app móvil. | correspondencia | L-V2 / D-V1 / M-V1 |
| 2 Objetivo y audiencia | Con solo cambiar la audiencia, el dashboard pasó de resumen de la red (porcentajes, "S/ 320 por asegurar", huecos para reasignar personal) a vista operativa de una sede ("Llegan en la próxima hora", línea "Ahora", huecos con los servicios que caben, botón "Nueva cita"). | efecto aislado | D-V1 / D-V2 |
| 3 Contenido | Las secciones y servicios nombrados en el prompt aparecen en la página (Cómo funciona, Servicios con S/ 60). | correspondencia | L-V2 |
| 4 Layout | Aparecen la navigation bar con el botón "Solicitar demo" y el hero con call-to-action button. | correspondencia | L-V2 |
| 5 Tema | Al cambiar solo el tema en la iteración, se movieron la tipografía y el acento de color; el resto de la pantalla se mantuvo. El efecto en el color de la pantalla fue moderado. | efecto aislado | M-V1 / M-V2 |
| 7 Restricciones | El texto salió en español siempre. En L-V2, "datos ficticios" a secas no impidió que inventara nombres y cifras. En D-V1 y M-V1, con los datos exactos de la ficha y la orden "no inventes otros", se respetaron nombres, sedes y servicios, aunque igual aparecieron datos derivados (porcentajes, DNI, fechas, especialidades). | correspondencia | L-V2 / D-V1 / M-V1 |
| Precisión en la iteración (qué se conservó y qué se rompió) | Se conservaron layout, orden de pasos, textos, datos, botón fijo y bottom navigation: nombrarlos uno por uno en "Mantén sin cambios" funcionó. No se rompió nada de lo que se pidió conservar. | efecto aislado | M-V1 / M-V2 |

## C. Datos a revisar
Lista los datos que la herramienta inventó y que no están en la tabla de datos simulados de `ficha-vetcita.md` (precios, cifras, nombres, testimonios). No deben llegar a un entregable sin revisar.

- L-V1: "+1,200 clínicas veterinarias confían en VetCita", Dra. Mariana Mendoza, Max (Golden Retriever) con tutor Carlos V., ingresos de €18,450 (+14%), "+38% asistencia", valoración 4.9/5, nombres de clínicas clientes (Hospital Vet. San Francisco, Clínicas VetSalud...), bot de WhatsApp, prueba gratuita de 14 días.
- L-V2: sedes Miraflores, San Isidro y Surco (la ficha dice Sede Centro y Sede Norte), Dr. Morales y Dra. Vargas, mascotas Firulais, Misu y Rocky, "48+ sedes activas", "-65% de inasistencia", S/ 1,480 facturado, S/ 60 para la Consulta general en una sede inventada.
- D-V1: no inventó nombres ni sedes, pero sí cifras calculadas que no están en la ficha: ocupación 63% y 25%, "5 h reservadas de 8 h", "56% / 69% / 25% ocupada" por veterinario, turno "09:00 a 13:00" y "S/ 320 por asegurar" (suma derivada de precios de la ficha). Hay que revisarlas antes de usarlas como datos reales.
- D-V2: ocupación 50% y 44%, "240 de 480 min reservados", "Ahora son las 10:15", y estados de cita "Atendida" y "En curso", que no están en la ficha (solo Pendiente, Confirmada y Reprogramada).
- M-V1 y M-V2: DNI de los clientes (45892104 y 70912458), especialidades de los veterinarios (Med. general, Cirugía / Gen, Dermatología), descripciones de servicios ("Chequeo preventivo y signos", "Refuerzo anual o inicial", "Grooming e higiene médica"), etiqueta "Recomendado", "3 en consultorio", nombre de clínica "Clínica Norte" y fechas "Hoy 24 Oct, 25 Oct y 26 Oct" (inconsistentes con el 26-nov-2026).

## D. Mis 3 reglas de prompting de diseño
Tres reglas que aplicas en el prompt base de VetCita (paso 6) y en tu proyecto final (práctica), cada una respaldada por una fila de la sección A o por un prompt corregido (A, B o C de `prompts-corregidos.md`).

1.  (evidencia: )
2.  (evidencia: )
3.  (evidencia: )
