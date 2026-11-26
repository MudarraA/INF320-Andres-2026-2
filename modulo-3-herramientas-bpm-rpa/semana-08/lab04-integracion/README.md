Lab 4 — Integración funcional de dos servicios

Descripción
En este laboratorio conecté Google Forms, Google Sheets y Gmail usando Make. La idea es que cuando un cliente llena el formulario de pedidos, la información se guarde sola en una hoja de cálculo y se envíen dos correos: uno de confirmación al cliente y otro de aviso al equipo, sin tener que hacer nada manualmente.

Flujo de integración

- Herramienta:Make
- Trigger:Google Forms → Watch Responses (nueva respuesta del formulario)
- Paso 1:Google Sheets → Add a Row (agrega la fila con los datos del pedido)
- Paso 2:Gmail → Send an email (confirmación al cliente)
- Paso 3:Gmail → Send an email (aviso al equipo)

Diagrama de datos

Formulario → [nombre, email, producto, cantidad]
     ↓
Sheets     → [fecha, nombre, email, producto, cantidad, estado = "nuevo"]
     ↓
Email cliente → "Gracias {{nombre}}, recibimos tu pedido de {{producto}}"
Email equipo  → "Nuevo pedido de {{nombre}}: {{producto}} × {{cantidad}}"

Capturas

Flujo completo en Make (los 4 módulos ejecutados correctamente):

![Flujo en Make](capturas/flujo.png)

Fila agregada en Google Sheets (Estado = nuevo):

![Fila en Sheets](capturas/sheets.png)

Correo de confirmación recibido por el cliente:

![Email al cliente](capturas/email-cliente.png)

Correo de aviso recibido por el equipo:

![Email al equipo](capturas/email-equipo.png)

Tipo de trigger: API vs. webhook
Con una API yo le pregunto al sistema cada cierto tiempo si hay algo nuevo (polling). Con un webhook pasa al revés: el sistema me avisa solo cuando ocurre el evento, por eso es más eficiente porque no hay consultas de más.

El trigger que usé (*Watch Responses* de Google Forms) funciona por **polling**: Make revisa cada cierto tiempo si llegaron respuestas nuevas, por eso no se ejecuta en el mismo instante en que se envía el formulario. Un trigger tipo webhook sí sería instantáneo.

Observaciones
- En las pruebas, los campos del formulario llegaron a la hoja y a los correos como texto en formato JSON (con el `questionId` y el `value`) en lugar del valor limpio. El flujo funciona y los datos llegan, pero habría que extraer solo el campo `value` de cada respuesta para que los correos se vean bien.
- El campo **To** del correo al cliente lo puse fijo con mi correo de prueba, porque Make no tomaba bien el correo que venía del formulario.
- La hoja también tiene las filas que agrega Google automáticamente al recibir la respuesta, por eso se ven filas de más.

Reflexión: cómo aplica al proyecto integrador
En un proyecto de comercio electrónico, registrar los pedidos y avisar al cliente y al equipo a mano es lento y se presta para errores, por ejemplo que un pedido se pierda o que el cliente no reciba confirmación. Con esta integración el pedido se registra solo, el cliente recibe su confirmación y el equipo se entera enseguida sin estar revisando el formulario.

Lo que mejoraría es arreglar el formato de los datos para que los correos se vean profesionales, agregar un paso que actualice el inventario o cambie el estado del pedido (de "nuevo" a "en proceso"), y conectar un CRM para asignar un responsable a cada pedido.

Declaración de uso de IA
Usé IA como apoyo para guiarme en la configuración de Make y para organizar el README. El flujo lo armé y lo probé yo, y las capturas son de mi propia ejecución.
