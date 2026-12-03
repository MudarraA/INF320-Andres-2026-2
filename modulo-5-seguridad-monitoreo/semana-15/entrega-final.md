Entrega final — BIXO

Integrante: Andrés Mudarra
Universidad de Panamá, Facultad de Informática, Electrónica y Comunicación
Proyecto integrador: automatización del proceso de pedidos y pagos de BIXO, con chatbot y tablero de KPIs

1. Contexto del negocio
BIXO (Build Interactive Xclusive Origin) es una tienda en línea donde el cliente diseña sus propios productos píxel a píxel con un editor de pixel art y ve una vista previa en tiempo real antes de comprar. Funciona con **manufactura sobre demanda**: no hay inventario prefabricado, cada pedido es único y se produce y entrega en 7 a 10 días hábiles después de confirmar el pedido y el pago. El catálogo inicial tiene estuches personalizados (el más vendido), packs de stickers, posters y mousepads. BIXO es un proyecto académico, no una empresa real.

Proceso elegido: el procesamiento de los pedidos y pagos, incluyendo la atención al cliente cuando pregunta por el estado de su pedido. Como cada producto es único y se fabrica solo después de pagar, registrar el pedido rápido y avisar al cliente y al equipo es lo más importante.

2. Proceso AS-IS y TO-BE (BPMN)

AS-IS: el proceso manual
Antes de automatizar, el pedido se anota a mano, el pago se revisa a mano, el equipo le escribe al cliente para confirmar y le avisa a producción por mensaje. Si el pago falla, el equipo avisa al cliente y el pedido queda pendiente.

![BPMN AS-IS](bpmn-as-is.png)

TO-BE: el proceso automatizado
Con la automatización, el pedido se registra solo en Google Sheets, el pago aprobado o rechazado decide qué ruta sigue, el cliente recibe su correo al instante y el estado queda guardado en la hoja.

![BPMN TO-BE de pedidos](bpmn-to-be-pedidos.png)

Además, el cliente puede preguntar por su pedido en el chatbot, que consulta el estado real a través de un webhook de Make:

![BPMN TO-BE del chatbot](bpmn-to-be-chatbot.png)

Qué cambia

| AS-IS (manual) | TO-BE (automatizado) |
|---|---|
| El pedido se anota a mano | El pedido se registra solo en la hoja |
| El pago se revisa a mano | El resultado del pago decide la ruta (aprobado o rechazado) |
| Se le escribe al cliente para confirmar | El cliente recibe el correo de confirmación o de pago fallido al instante |
| Se avisa a producción por mensaje | El equipo recibe la alerta cuando hay un problema con el pago |
| El estado se lleva de memoria | La columna Estado de la hoja guarda `confirmado` o `pendiente` |
| El cliente le escribe al equipo para saber su pedido | El chatbot le responde el estado sin intervención humana |

3. Automatización del flujo de pedidos (Make)
Usé Make como plataforma no-code y Google Forms, Google Sheets y Gmail como servicios conectados.

- Integración de servicios (Lab 4): Google Forms → Google Sheets → Gmail, con un correo al cliente y otro al equipo.
- Prototipo (Checkpoint 2): el mismo flujo aplicado a los pedidos de BIXO. Ver [checkpoint-2.md](../../modulo-3-herramientas-bpm-rpa/semana-09/checkpoint-2.md).
- Manejo de excepciones (Lab 5): un Router separa los pedidos según el resultado del pago. Con pago aprobado se confirma el pedido y el Estado queda en `confirmado`. Con pago rechazado se avisa al cliente y al equipo y el Estado queda en `pendiente`. Ver [Lab 5](../../modulo-4-chatbots-workflows/semana-10/README.md).

El resultado del pago está simulado con una pregunta del formulario, porque el backend de BIXO con Stripe todavía no está desplegado.

4. Chatbot
Armé el asistente de BIXO con Voiceflow, en español y con una base de conocimiento del catálogo. Tiene tres intents:

| Intent | Qué hace |
|---|---|
| Estado de pedido | Pide el correo del cliente, consulta el estado en la hoja mediante un webhook de Make y responde según el estado del pedido |
| Información de producto | Responde sobre los productos y el plazo de entrega con la base de conocimiento |
| Hablar con un agente | Indica cómo contactar a una persona del equipo |

El chatbot es la parte conversacional del flujo de automatización: no guarda datos por su cuenta, sino que consulta el mismo Google Sheets que llena el workflow de pedidos. El guion de pruebas completo, con las preguntas, el intent detectado y la respuesta, está en [checkpoint-3.md](../../modulo-4-chatbots-workflows/semana-12/checkpoint-3.md).

5. Marketing automation
Configuré en **Mailchimp** una campaña de bienvenida: el activador es el registro del contacto por el formulario de suscripción, la segmentación es por producto de interés (estuche personalizado) y el correo usa el nombre del contacto. La campaña quedó configurada pero **no activada**, porque el plan gratuito de Mailchimp no permite publicar flujos de automatización. Ver [Lab 6](../../modulo-5-seguridad-monitoreo/semana-13/README.md).

6. KPIs
Armé un tablero en Looker Studio con cuatro indicadores. Los datos son simulados (25 pedidos de noviembre, sin nombres ni correos).

Tablero: https://datastudio.google.com/reporting/81a437bd-b31e-457b-8dce-56263615d7a6

| KPI | Meta | Resultado |
|---|---|---|
| Tasa de pagos rechazados | < 10% | 8% |
| Pedidos confirmados | > 90% | 92% |
| Tasa de error de la automatización | < 5% | 4% |
| Participación del estuche | ≥ 40% | 44% |

Ver [Lab 7](../../modulo-5-seguridad-monitoreo/semana-14/README.md) para las fórmulas y las fuentes de datos.

7. Seguridad y cumplimiento
BIXO recopila nombre y correo electrónico, y aplica la minimización de datos: no pide teléfono ni dirección. El tablero usa datos simulados sin información personal. Los puntos pendientes que identifiqué en la checklist son:

- El webhook del chatbot no tiene autenticación: quien tenga la URL puede consultar el estado de un pedido si conoce el correo. Habría que agregar una clave secreta y usar un número de pedido.
- El formulario de pedidos no tiene aviso de consentimiento, que es lo que pide la Ley 81 de 2019 de Panamá.
- Hay que borrar los datos de prueba al terminar el proyecto.

Dejé una política de privacidad básica para el negocio simulado en el [Lab 7](../../modulo-5-seguridad-monitoreo/semana-14/README.md).

8. Limitaciones
- El resultado del pago es simulado, no viene de Stripe.
- Los pedidos se identifican por correo, y si un cliente tiene varios pedidos el chatbot solo devuelve uno.
- La campaña de Mailchimp no se pudo activar por el plan gratuito.
- Los datos del tablero de KPIs son simulados.
- La atención con una persona se resuelve dando un correo de contacto, no con un traspaso real.

9. Lecciones y qué haría diferente
- Probar con datos reales desde el principio: los problemas de formato (como los datos que llegaban en JSON) y los errores de filtros aparecieron al conectar los servicios, no al diseñarlos.
- Identificar los pedidos con un número de orden desde el inicio en lugar de usar el correo.
- Pensar en la seguridad antes de publicar un webhook, no al final.
- Revisar los límites de los planes gratuitos antes de diseñar una automatización, porque varias funciones estaban bloqueadas.
- Conectar el flujo con el backend real de BIXO (Node.js y Stripe) para que el pago deje de ser simulado, y cambiar el activador del flujo por un webhook para que funcione en tiempo real.

10. Declaración de uso de IA
Usé IA como apoyo durante todo el proyecto: para guiarme en la configuración de Make, Voiceflow, Mailchimp y Looker Studio, para redactar y organizar los documentos de entrega, y para generar los diagramas BPMN, que se crearon con ayuda de IA a partir del proceso que describí. También usé el asistente de Voiceflow (Atlas) para crear la estructura inicial del chatbot. Los flujos, las pruebas y las capturas son de mis propias herramientas y cuentas.
