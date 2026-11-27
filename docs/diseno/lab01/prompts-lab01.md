# Prompts del Lab 01 — VetCita — Andres E

> Llena este archivo durante el lab. Está en `docs/diseno/lab01/` de tu **repo de labs** (`vetcita-labs`).
> Contexto: `ficha-vetcita.md` (usuarias, tareas, tema, vocabulario y datos simulados). No inventes otro caso ni otras usuarias.
> Cada variante tiene un ID que usarás en la hoja de registro y en el nombre de la captura.
> Regla de oro: en los pares controlados (D y M) cambia **solo el bloque indicado** y copia el resto tal cual. El par L es la excepción: línea base vago frente a completo.

---

## L — Landing page · Google Stitch · proyecto Web

Para quién: administradoras de redes de clínicas veterinarias que evalúan VetCita. Objetivo: que soliciten una demo.

### L-V1 · prompt vago (dado; lo lanzas en el paso 1 guiado)
```text
Landing page para VetCita de clínicas veterinarias.
```

### L-V2 · anatomía completa (bloques 1 a 5 y 7)
```text
[1 Idea] Landing page para VetCita, una web app de agenda, registro y seguimiento de citas veterinarias para redes de clínicas con varias sedes.
[2 Objetivo] Objetivo: que la visitante solicite una demo de VetCita. Audiencia: administradoras de redes de clínicas veterinarias que evalúan el producto desde su laptop. Importa porque la demo es el primer paso para que adopten VetCita en todas sus sedes.
[3 Contenido] Contenido: hero con título, subtítulo y call-to-action "Solicitar demo"; sección "Cómo funciona" (agendar, confirmar y reprogramar citas); servicios: Consulta general (30 min, S/ 60), Vacunación (15 min, S/ 45), Baño y corte (60 min, S/ 50); preguntas frecuentes; footer con contacto.
[4 Layout] Layout: navigation bar superior con logo y botón "Solicitar demo"; hero a ancho completo con call-to-action button; secciones en bloques de distinto formato; preguntas frecuentes en lista desplegable; footer.
[5 Tema] Tema: cálido, confiable y ordenado. Evita degradados morados, tres tarjetas iguales con ícono y fotos de stock genéricas de personas en una oficina.
[7 Restricciones] Todo el texto de la interfaz en español. Datos de ejemplo ficticios.
```
Bloque que cambia entre V1 y V2: **todos excepto Idea**. Es la línea base (vago frente a completo): mide el efecto conjunto de la anatomía, no el de un bloque concreto.

---

## D — Dashboard · Claude Design · un Diseño nuevo por variante (Artefactos → Diseño)

### D-V1 · anatomía completa, para la administradora de la red
```text
[1 Idea] Dashboard de la red para VetCita, una web app de agenda, registro y seguimiento de citas veterinarias para redes de clínicas con varias sedes.
[2 Objetivo] Objetivo: que la administradora de la red revise al empezar el día la ocupación por sede, las citas sin confirmar y los huecos de agenda, para reasignar personal. Audiencia: la administradora de la red, que lo usa desde su laptop. Importa porque una cita sin confirmar o un hueco vacío es un ingreso perdido y un veterinario mal aprovechado.
[3 Contenido] Contenido: indicadores de ocupación por sede (Sede Centro y Sede Norte); agenda del día por veterinario (Dra. Paredes, Dr. Quispe y Dra. Salinas); lista de citas sin confirmar con su estado (Pendiente, Confirmada o Reprogramada); huecos de agenda disponibles para reasignar personal; filtros por sede, veterinario y estado.
[4 Layout] Layout: sidebar izquierda con Agenda, Nueva cita, Clientes, Mascotas y Reportes; encabezado con selector de sede; fila de indicadores arriba; debajo, agenda por veterinario y lista de citas sin confirmar; filtros sobre la lista.
[5 Tema] Tema: cálido, confiable y ordenado. Evita degradados morados, tres tarjetas iguales con ícono y fotos de stock genéricas de personas en una oficina.
[7 Restricciones] Todo el texto de la interfaz en español. Datos de ejemplo ficticios: usa solo estos y no inventes otros. Servicios: Consulta general (30 min, S/ 60), Vacunación (15 min, S/ 45), Baño y corte (60 min, S/ 50). Clientes y mascotas: Ana Torres con Luna (perra, 4 años) y Jorge Díaz con Michi (gato, 2 años).
```

### D-V2 · cambia SOLO el bloque 2 (Objetivo y audiencia) a la recepcionista de una sede
```text
[1 Idea] Dashboard de la red para VetCita, una web app de agenda, registro y seguimiento de citas veterinarias para redes de clínicas con varias sedes.
[2 Objetivo] Objetivo: que la recepcionista de una sede vea qué citas llegan en la próxima hora, quién no confirmó y qué hueco ofrecer cuando suena el teléfono. Audiencia: la recepcionista de una sede, que lo usa en la computadora de recepción, con el cliente delante o al teléfono y con interrupciones constantes. Importa porque debe responder rápido sin perder el hilo de lo que estaba haciendo.
[3 Contenido] Contenido: indicadores de ocupación por sede (Sede Centro y Sede Norte); agenda del día por veterinario (Dra. Paredes, Dr. Quispe y Dra. Salinas); lista de citas sin confirmar con su estado (Pendiente, Confirmada o Reprogramada); huecos de agenda disponibles para reasignar personal; filtros por sede, veterinario y estado.
[4 Layout] Layout: sidebar izquierda con Agenda, Nueva cita, Clientes, Mascotas y Reportes; encabezado con selector de sede; fila de indicadores arriba; debajo, agenda por veterinario y lista de citas sin confirmar; filtros sobre la lista.
[5 Tema] Tema: cálido, confiable y ordenado. Evita degradados morados, tres tarjetas iguales con ícono y fotos de stock genéricas de personas en una oficina.
[7 Restricciones] Todo el texto de la interfaz en español. Datos de ejemplo ficticios: usa solo estos y no inventes otros. Servicios: Consulta general (30 min, S/ 60), Vacunación (15 min, S/ 45), Baño y corte (60 min, S/ 50). Clientes y mascotas: Ana Torres con Luna (perra, 4 años) y Jorge Díaz con Michi (gato, 2 años).
```
Bloque que cambia: **2 — Objetivo y audiencia**.

---

## M — Mobile app · Google Stitch · proyecto App

### M-V1 · anatomía completa, pantalla "Nueva cita" para la recepcionista fuera del mostrador
```text
[1 Idea] Mobile app para VetCita, una web app de agenda, registro y seguimiento de citas veterinarias para redes de clínicas con varias sedes. Pantalla "Nueva cita".
[2 Objetivo] Objetivo: que la recepcionista agende una cita nueva en pocos toques. Audiencia: la recepcionista de una sede, que usa el celular fuera del mostrador (sala de espera, consultorios), de pie y con poco tiempo. Importa porque agendar una cita es su tarea más frecuente y no puede volver al mostrador para hacerlo.
[3 Contenido] Contenido: selector de sede (Sede Centro o Sede Norte); cliente y mascota; servicio (Consulta general, Vacunación o Baño y corte, con su duración y precio); veterinario (Dra. Paredes, Dr. Quispe o Dra. Salinas); fecha y hora; resumen de la cita; botón "Agendar cita".
[4 Layout] Layout: header con el título "Nueva cita" y el selector de sede; formulario en scroll vertical con un campo por paso; bottom navigation con Agenda, Nueva cita, Clientes, Mascotas y Reportes; call-to-action button fijo al pie, sobre la bottom navigation.
[5 Tema] Tema: cálido, confiable y ordenado. Evita degradados morados, tres tarjetas iguales con ícono y fotos de stock genéricas de personas en una oficina.
[7 Restricciones] Todo el texto de la interfaz en español. Datos de ejemplo ficticios: usa solo estos y no inventes otros. Servicios: Consulta general (30 min, S/ 60), Vacunación (15 min, S/ 45), Baño y corte (60 min, S/ 50). Clientes y mascotas: Ana Torres con Luna (perra, 4 años) y Jorge Díaz con Michi (gato, 2 años).
```

### M-V2 · iteración visual sobre la pantalla generada (no es un prompt nuevo)
```text
En la pantalla "Nueva cita", cambia el tema a moderno, enérgico y minimalista.
Mantén sin cambios el layout, el contenido y los textos, el botón "Agendar cita" fijo al pie y la bottom navigation.
Los íconos y las imágenes deben acompañar el cambio de color.
```
Bloque que cambia: **5 — Tema**, aplicado como iteración.

---

## Prompts ganadores (paso 6)
Copia aquí la mejor versión de cada interfaz, ya corregida con lo que aprendiste (por ejemplo, con los datos simulados de la ficha para que la herramienta no invente precios). Forman parte de la salida del lab 01 y de la evidencia de tus reglas. El lab 02 parte del prompt base y del brief.

### Ganador landing
```text

```

### Ganador dashboard
```text

```

### Ganador mobile app
```text

```
