Lab 6 — Campaña de marketing automatizada

Descripción
Para este laboratorio configuré en **Mailchimp** una campaña de bienvenida para BIXO. La idea es que cuando una persona se suscribe desde el formulario de la tienda, reciba automáticamente un correo personalizado con su nombre y con el producto que le interesa, sin que nadie del equipo tenga que escribirle a mano.

La campaña tiene los tres elementos que pide el lab:
- Segmentación: contactos interesados en el *Estuche personalizado*.
- Trigger: el contacto se registra en el público de BIXO por el formulario de suscripción.
- Email automatizado con campo personalizado: el saludo usa el nombre del contacto.

Preparación
- Creé un público llamado BIXO con un campo personalizado `Producto de interés` (desplegable con Estuche personalizado, Pack de stickers, Poster y Mousepad).
- Edité el formulario de suscripción para que pida correo, nombre y producto de interés.
- Agregué contactos de prueba con distintos productos de interés.

Segmentación
Creé el segmento Interesados en Estuche con este criterio:

`Producto de interés` → es → `Estuche personalizado`

La vista previa del segmento muestra solo al contacto que eligió el estuche, así que el filtro separa bien a los contactos.

![Segmento Interesados en Estuche](segmentacion.png)

Trigger y flujo
El flujo de automatización empieza con el activador "Se registra para correo electrónico" en el público de BIXO, es decir, cuando alguien se suscribe por el formulario. Después hay una condición If/Else:

- Sí (`Producto de interés` es `Estuche personalizado`): se envía el correo de bienvenida.
- No: el contacto sale del flujo.

![Flujo de automatización](trigger-flujo.png)

Email automatizado
El correo tiene un saludo personalizado con el nombre del contacto, mediante el campo `*|FNAME|*` de Mailchimp (en la vista previa aparece reemplazado por un nombre de prueba). Incluye un texto breve sobre BIXO, el plazo de entrega de 7 a 10 días hábiles y un botón de llamada a la acción ("Diseñar mi estuche"). El pie de página trae la opción de cancelar la suscripción, que es obligatoria.

![Vista previa del email](email-configurado.png)

Justificación de negocio
BIXO fabrica cada producto bajo demanda, así que no tiene sentido mandarle el mismo correo a todo el mundo: lo importante es que cada persona vea el producto que le interesa. Esta campaña nutre a los interesados (lead nurturing) en la etapa de **interés** del embudo de conversión, antes de que decidan comprar.

Segmentar por producto permite que el mensaje sea relevante, por ejemplo hablarle del estuche, que es el producto más vendido, a quien lo pidió. Personalizar con el nombre mejora la cercanía del correo. Y al automatizarlo, el equipo se ahorra el trabajo manual de escribirle a cada nuevo suscriptor y todos reciben la bienvenida al instante.

Limitaciones
- La campaña quedó configurada pero no activada, porque el plan gratuito de Mailchimp no permite publicar flujos de automatización (pide actualizar el plan). Por eso no hay evidencia de un envío real.
- El enlace del botón es temporal, porque el sitio de BIXO todavía no está publicado. Cuando lo esté, apuntará al editor de diseño.
- Solo hay un segmento y un correo (para estuche). Los demás productos no tienen su propio correo todavía.

Mejoras a futuro
- Un correo distinto para cada producto (stickers, poster y mousepad).
- Una campaña de carrito abandonado cuando BIXO esté conectado a su tienda.
- Un segundo correo de seguimiento unos días después si el contacto no entra al sitio.

Declaración de uso de IA
Usé IA como apoyo para guiarme en la configuración de Mailchimp y para organizar este README. La campaña, el segmento y el correo los configuré yo, y las capturas son de mi propia cuenta.
