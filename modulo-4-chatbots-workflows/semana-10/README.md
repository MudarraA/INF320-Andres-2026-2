Lab 5 — Workflow con manejo de excepciones

Descripción
En este laboratorio armé en Make un workflow para BIXO que procesa pedidos nuevos y decide qué hacer según el resultado del pago. Si el pago se aprueba, se confirma el pedido; si el pago falla, se avisa al cliente, se alerta al equipo y el pedido queda pendiente. Así el flujo no se queda solo con el caso feliz, también maneja la excepción.

Como el backend de BIXO con Stripe todavía no está desplegado, el resultado del pago lo simulé con una pregunta del formulario ("Resultado del pago": Aprobado o Rechazado).

Flujo completo

![Flujo completo en Make](flujo-completo.png)

Trigger: Google Sheets → Watch New Rows (`Nuevo pedido en hoja`). Detecta cada respuesta nueva del formulario de pedidos, que Google guarda en la hoja.

Router: separa el pedido en dos rutas según el valor de la columna `Resultado del pago`. Cada ruta tiene un filtro con nombre.

Descripción de cada rama

Ruta 1: Pago aprobado
- Condición (filtro): `Resultado del pago` es igual a `Aprobado`.
- Confirmar pedido al cliente (Gmail): envía un correo confirmando el pedido y el plazo de 7 a 10 días hábiles.
- Marcar como confirmado (Google Sheets, Update a Row): escribe `confirmado` en la columna Estado de esa fila.

Ruta 2: Pago rechazado (manejo de la excepción)
- Condición (filtro): `Resultado del pago` es igual a `Rechazado`.
- Avisar pago fallido al cliente (Gmail): le explica que el pago no se pudo procesar y que el pedido quedó pendiente.
- Alertar al equipo (Gmail): avisa al equipo del pago rechazado, con el nombre del cliente y el producto.
- Marcar como pendiente (Google Sheets, Update a Row): escribe `pendiente` en la columna Estado.

Resultados de la prueba
Probé el flujo con dos pedidos, uno por cada ruta.

Hoja de cálculo con el estado de cada pedido (Estado = `pendiente` para el pago rechazado y `confirmado` para el aprobado):

![Hoja con los estados](hoja-estados.png)

Correo al cliente con el pago aprobado:

![Email pedido confirmado](email-confirmado.png)

Correo al cliente con el pago rechazado:

![Email pago fallido](email-pago-fallido.png)

Correo de alerta al equipo:

![Email alerta al equipo](email-alerta-equipo.png)

Checklist de calidad
- ¿Cada paso tiene nombre descriptivo? Sí, renombré todos los módulos y puse etiqueta a los filtros (`Pago aprobado` y `Pago rechazado`).
- ¿Hay al menos una rama para el caso de error? Sí, la ruta de pago rechazado.
- ¿Los datos entre pasos están claros? Sí, los pasos usan las columnas de la hoja: nombre, correo, producto, cantidad y resultado del pago.
- ¿Cómo sabría en qué paso falló? Make marca en rojo el módulo que falla y guarda el historial de cada ejecución. Además, la columna Estado queda vacía si el pedido no llegó a los últimos pasos.
- ¿Algún paso expone datos personales sin necesidad? No. El correo al equipo solo lleva el nombre y el producto, sin el correo del cliente ni datos de pago.

Principios de diseño aplicados
- Simplicidad: el flujo hace una sola cosa, procesar un pedido nuevo según el pago.
- Trazabilidad: la columna Estado deja registrado qué pasó con cada pedido.
- Manejo de excepciones: el pago rechazado tiene su propio camino y no se pierde.

Limitaciones y mejoras
- El resultado del pago es simulado. Lo ideal es que lo envíe Stripe por un webhook desde el backend de BIXO.
- Falta manejar el caso de que falle el envío del correo, por ejemplo con un manejador de errores en Make.
- Se podría agregar un reintento de cobro para los pedidos pendientes.

Declaración de uso de IA
Usé IA como apoyo para guiarme en la configuración de Make y para organizar este README. El flujo lo armé y lo probé yo, y las capturas son de mi propia ejecución.
