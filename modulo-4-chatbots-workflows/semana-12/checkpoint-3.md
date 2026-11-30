Checkpoint 3 — Chatbot de BIXO conectado al flujo de automatización

Integrante: Andrés Mudarra
Proyecto: BIXO (Build Interactive Xclusive Origin), plataforma de e-commerce con manufactura sobre demanda

1. Descripción del chatbot
Armé un asistente virtual para BIXO usando Voiceflow. Su trabajo es atender al cliente sin que una persona tenga que responder cada consulta: le da información de los productos, le dice en qué estado está su pedido y, si lo necesita, le indica cómo hablar con alguien del equipo.

El chatbot responde en español y usa una base de conocimiento con el catálogo de BIXO (estuches personalizados, packs de stickers, posters y mousepads, fabricados bajo demanda con un tiempo de 7 a 10 días hábiles).

2. Intents implementados

| Intent | Qué hace | Ejemplos de utterances |
|---|---|---|
| Estado de pedido | Pide el correo del cliente, consulta el estado real del pedido y responde | "¿Dónde está mi pedido?", "¿Cómo va mi pedido?" |
| Información de producto | Responde sobre los productos y el plazo de entrega usando la base de conocimiento | "¿Tienen mousepads?", "¿Qué productos venden?" |
| Hablar con un agente | Indica cómo contactar a una persona del equipo | "Quiero hablar con un agente", "Necesito hablar con una persona" |

En el intent de estado la **entidad** clave es el correo electrónico con el que se hizo el pedido.

3. Cómo se articula con el flujo de automatización
El chatbot funciona como la parte conversacional del flujo que ya tenía en Make. Los pedidos se guardan en una hoja de Google Sheets con una columna Estado (`confirmado` o `pendiente`, según el resultado del pago), que se llena desde el workflow con manejo de excepciones del laboratorio anterior. El chatbot consulta esa misma hoja a través de un webhook:

Cliente: "¿Dónde está mi pedido?"
   ↓
Chatbot (Voiceflow): pide el correo del cliente
   ↓  llamada GET con el correo
Webhook de Make (Custom webhook)
   ↓
Google Sheets → Search Rows (busca el pedido por correo)
   ↓
Webhook response → {"estado":"...","producto":"..."}
   ↓
Chatbot: responde según el estado (confirmado o pendiente)

URL del webhook (recortada por seguridad): `https://hook.us2.make.com/xxxx...`

Flujo del webhook en Make, con los tres módulos ejecutados correctamente:

![Flujo del webhook en Make](flujo-webhook-make.png)

4. Pruebas del chatbot
Prueba hecha en el panel de pruebas de Voiceflow, con pedidos reales de prueba en la hoja.

| Utterance probada | Intent detectado | Respuesta del chatbot | ¿Correcta? |
|---|---|---|---|
| ¿Dónde está mi pedido? | Estado de pedido | Pide el correo electrónico con el que se hizo el pedido | Sí |
| (correo de un pedido con pago rechazado) | Estado de pedido | "Su pedido de Estuche quedó pendiente porque su pago no se pudo procesar. Puede intentar el pago de nuevo o escribir al correo de soporte para recibir ayuda." | Sí |
| ¿Cómo va mi pedido? + (correo de un pedido con pago aprobado) | Estado de pedido | "el pedido de Poster está confirmado y llega en 7 a 10 días hábiles." | Sí (el texto empieza en minúscula, detalle de formato) |
| (correo que no está en la hoja) | Estado de pedido | "No encontré un pedido asociado a ese correo. ¿Podría confirmarme el correo electrónico con el que realizó su pedido?" | Sí |
| ¿Tienen mousepads? | Información de producto | "Sí, BIXO ofrece mousepads, diseñados píxel a píxel al igual que el resto de nuestros productos. El plazo de entrega es de 7 a 10 días hábiles." | Sí |
| Quiero hablar con un agente | Hablar con un agente | Recomienda escribir al correo de soporte, donde una persona del equipo responde, y ofrece seguir ayudando con productos o pedidos | Sí |

Respuesta del chatbot con un pedido pendiente (pago rechazado):

![Chatbot con pedido pendiente](chatbot-pendiente.png)

Respuesta del chatbot con un pedido confirmado:

![Chatbot con pedido confirmado](chatbot-confirmado.jpg)

Respuesta del chatbot cuando el correo no existe en la hoja:

![Chatbot con pedido no encontrado](chatbot-no-encontrado.png)

5. Aporte al proceso AS-IS → TO-BE
Antes, para saber el estado de un pedido el cliente tenía que escribirle al equipo y alguien tenía que revisar la hoja a mano. Con el chatbot, el cliente consulta cuando quiere y recibe el estado real del pedido al instante, sin intervención humana. El equipo solo atiende los casos que el chatbot no resuelve, que es el intent de hablar con un agente.

6. Qué falta
- Conectar el flujo con los pedidos reales de BIXO: que el backend (Node.js) y Stripe envíen el resultado del pago por webhook, en lugar de simularlo con un formulario.
- Identificar el pedido con un número de orden y no solo con el correo, porque si un cliente tiene varios pedidos el chatbot solo devuelve uno.
- Conectar el escalado a humano con un sistema real (por ejemplo, que avise al equipo por correo) en vez de solo dar un correo de contacto.
- Revisar y documentar cómo responde Make cuando el correo no está en la hoja.
- Mejorar la redacción de algunas respuestas (por ejemplo, que la del pedido confirmado empiece con mayúscula).

7. Declaración de uso de IA
Usé IA como apoyo para guiarme en la configuración del chatbot y del webhook, y para organizar este documento. También usé el asistente de Voiceflow (Atlas) para generar la estructura inicial del agente. El flujo de Make, las pruebas y las capturas las hice yo.
