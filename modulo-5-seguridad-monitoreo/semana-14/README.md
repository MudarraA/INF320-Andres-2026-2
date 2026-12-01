Lab 7 — Tablero de KPIs y checklist de seguridad

Descripción
En este laboratorio definí cuatro KPIs para el proceso de pedidos de BIXO y armé un tablero en Looker Studio. También revisé la checklist de seguridad y cumplimiento del proyecto, con la Ley 81 de 2019 de Panamá como referencia.

Los datos del tablero son simulados (25 pedidos de noviembre) y no llevan nombres ni correos. Los usé porque mi hoja real tiene muy pocos pedidos de prueba y tiene datos personales.

Tablero de KPIs
Link del tablero: https://datastudio.google.com/reporting/81a437bd-b31e-457b-8dce-56263615d7a6

![Tablero de KPIs de BIXO](tablero-kpis.png)

KPIs definidos

| KPI | Fórmula | Fuente de datos | Meta | Frecuencia | Resultado |
|---|---|---|---|---|---|
| Tasa de pagos rechazados | (pedidos con pago rechazado / total de pedidos) × 100 | Hoja de pedidos | < 10% | Semanal | 8% |
| Pedidos confirmados | (pedidos confirmados / total de pedidos) × 100 | Hoja de pedidos | > 90% | Semanal | 92% |
| Tasa de error de la automatización | (ejecuciones fallidas / total de ejecuciones) × 100 | Historial de Make | < 5% | Semanal | 4% |
| Participación del estuche | (unidades de estuche / total de unidades) × 100 | Hoja de pedidos | ≥ 40% | Mensual | 44% |

Con los datos simulados los cuatro indicadores cumplen su meta. Las metas las propuse yo para el laboratorio. En el tablero los valores aparecen en formato decimal (por ejemplo 0,08 es 8%).

Cómo ayudan a la mejora continua
Los KPIs sirven para aplicar **Kaizen**: si la tasa de pagos rechazados sube, se revisa el proceso de cobro y se hace un cambio pequeño; si el error de la automatización sube, se revisa el historial de Make para ver en qué paso falló. Es el ciclo de medir, analizar, mejorar y controlar (DMAIC) aplicado a un flujo automatizado.

Checklist de seguridad y cumplimiento

Datos personales
- [x] ¿El proyecto recopila datos personales? Sí: nombre y correo electrónico (formulario de pedidos, Mailchimp y chatbot). No se piden teléfono ni dirección.
- [ ] ¿Hay consentimiento explícito?** Parcial. La suscripción de Mailchimp es voluntaria, pero el formulario de pedidos no tiene un aviso de consentimiento. Falta agregarlo.
- [x] ¿Los datos están anonimizados en la demo? El tablero usa datos simulados sin nombres ni correos. Las pruebas de Make, Mailchimp y el chatbot se hicieron con correos propios.

Almacenamiento
Los datos se guardan en Google Sheets (pedidos), Mailchimp (contactos), Make (historial de ejecuciones) y Voiceflow (conversaciones del chatbot).
- [ ] ¿El acceso está protegido?** Parcial. Las hojas y las cuentas son privadas, pero el webhook de Make que usa el chatbot no tiene autenticación: cualquiera que tenga la URL puede consultar el estado de un pedido si conoce el correo. Es el principal riesgo que encontré.
- [ ] ¿Se eliminan los datos de prueba al finalizar? Pendiente. Al terminar el curso hay que borrar las filas de prueba, los contactos de Mailchimp y apagar el webhook.

Normativa
- [ ] ¿Cumple con la Ley 81 de 2019 de Panamá? Parcialmente. Se aplica la minimización de datos (solo nombre y correo) y la finalidad es clara, pero faltan el consentimiento explícito en el formulario de pedidos y la protección del webhook.
- [x] GDPR y CCPA:** Se consideraron. BIXO es un proyecto académico en Panamá y no tiene usuarios previstos en la UE ni en California, pero habría que cumplirlos si el negocio se expande.
- [x] ¿Existe una política de privacidad? Sí, un borrador básico para el negocio simulado (ver abajo).

Mejoras de seguridad pendientes
1. Agregar al webhook una clave secreta y consultar el pedido con un número de orden en vez del correo.
2. Agregar un aviso de consentimiento en el formulario de pedidos.
3. Borrar los datos de prueba al terminar el proyecto.

Política de privacidad básica (borrador para el negocio simulado)
BIXO recopila únicamente tu nombre y tu correo electrónico para procesar tus pedidos, avisarte del estado de tu compra y, si te suscribes, enviarte información sobre nuestros productos. No vendemos ni compartimos tus datos con terceros, salvo con los servicios que usamos para operar (pagos, correo y atención al cliente). Puedes pedir en cualquier momento que accedamos a tus datos, los corrijamos o los eliminemos, y puedes cancelar tu suscripción desde cualquier correo que te enviemos. Conservamos tus datos solo el tiempo necesario para cumplir con tu pedido.

Declaración de uso de IA
Usé IA como apoyo para definir los KPIs, guiarme en la configuración de Looker Studio y organizar este README. Revisé los datos y la checklist según lo que realmente tiene mi proyecto.
