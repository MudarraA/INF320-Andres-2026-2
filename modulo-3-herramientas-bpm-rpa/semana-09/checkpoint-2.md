Checkpoint 2 — Prototipo de automatización para BIXO

Integrante: Andrés Mudarra
Proyecto: BIXO (Build Interactive Xclusive Origin), plataforma de e-commerce con manufactura sobre demanda

1. Descripción del prototipo
BIXO vende productos personalizados (estuches, stickers, posters y mousepads) que se fabrican solo cuando el cliente hace el pedido, con un tiempo estimado de 7 a 10 días hábiles. Como cada pedido es único, es importante registrarlo rápido y avisar tanto al cliente como a producción.

El prototipo automatiza justo eso usando Make: cuando llega un pedido nuevo, se guarda solo en una hoja de cálculo, el cliente recibe un correo de confirmación con el plazo de entrega y el equipo recibe un aviso con el detalle del pedido. Por ahora el pedido se simula con un formulario de Google, porque el backend de BIXO (Node.js + Stripe) todavía no está desplegado.

Flujo:
1. Trigger: Google Forms → Watch Responses (nuevo pedido)
2. Paso 1: Google Sheets → Add a Row (registro del pedido con Estado = "nuevo")
3. Paso 2: Gmail → Send an email (confirmación al cliente)
4. Paso 3: Gmail → Send an email (aviso al equipo de producción)

2. Evidencia de que funciona
El escenario se ejecutó completo y los cuatro módulos terminaron sin error:

![Flujo en Make](flujo-make.png)

Pedido registrado en la hoja de Google Sheets:

![Hoja de pedidos](hoja-pedidos.png)

Correo de confirmación recibido por el cliente:

![Email al cliente](email-cliente.png)

Correo de aviso recibido por el equipo:

![Email al equipo](email-equipo.png)

El flujo también se puede mostrar en vivo llenando el formulario y ejecutando el escenario en Make.

## 3. Herramientas y servicios conectados

| Herramienta / servicio | Para qué se usa |
|---|---|
| Make | Plataforma no-code donde se arma y ejecuta el flujo |
| Google Forms | Simula el formulario de pedido (nombre, correo, producto, cantidad) |
| Google Sheets | Registro de pedidos y su estado |
| Gmail | Envío de la confirmación al cliente y del aviso al equipo |

El trigger de Google Forms funciona por polling: Make revisa cada cierto tiempo si hay respuestas nuevas, por eso no se ejecuta en el mismo instante en que se envía el formulario.

4. Aporte al proceso AS-IS → TO-BE

| AS-IS (manual) | TO-BE (con el prototipo) |
|---|---|
| El pedido se anota a mano | El pedido se registra solo en la hoja |
| Se le escribe al cliente para confirmar | El cliente recibe confirmación automática con el plazo de 7 a 10 días hábiles |
| Se le avisa a producción por mensaje | El equipo recibe un correo con producto y cantidad |
| El estado del pedido se lleva de memoria | La hoja tiene una columna Estado ("nuevo") que se puede ir actualizando |

Con esto se reducen errores y retrasos en el primer paso de la cadena: recibir el pedido y ponerlo a producir.

5. Observaciones
- Los campos del formulario llegaron a la hoja y a los correos en formato JSON (con el `questionId` y el `value`) en lugar del texto limpio. El flujo funciona y los datos llegan, pero falta extraer solo el valor de cada respuesta para que los correos se vean bien.
- Como el flujo se probó varias veces, la hoja tiene filas repetidas.

6. Qué falta para el Checkpoint 3
- Arreglar el formato de los datos para que los correos y la hoja muestren texto limpio.
- Reemplazar el formulario por un webhook que envíe el backend de BIXO (Node.js) cuando Stripe confirme el pago, para que el flujo sea instantáneo.
- Incluir en el aviso al equipo los datos del diseño pixel art del cliente.
- Actualizar el estado del pedido ("en producción", "enviado") y avisar al cliente en cada cambio.
- Actualizar el BPMN TO-BE para que refleje la automatización implementada.

7. Declaración de uso de IA
Usé IA como apoyo para guiarme en la configuración de Make y para organizar este documento. El flujo lo armé y lo probé yo, y las capturas son de mi propia ejecución.
