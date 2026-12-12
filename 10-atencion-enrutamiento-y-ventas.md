---
titulo: "Atención, enrutamiento entre áreas, prospectos y ventas"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 10 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/10-atencion-enrutamiento-y-ventas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Atención, enrutamiento entre áreas, prospectos y ventas

*Pía no trabaja solo para soporte. El mismo número recibe preguntas de horarios, pedidos para cobranza, quejas que son de dos áreas a la vez y personas que quieren contratar. Este capítulo arma los flujos que informan, derivan y venden, y la integración con el CRM que hace que ningún prospecto se pierda ni se duplique.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/10-atencion-enrutamiento-y-ventas.html.

Un lunes cualquiera, a Pía le llegan en una hora mensajes como estos: «¿hasta qué hora abre la agencia del centro?», «me llegó la factura con un monto raro», «se me cae el wifi cada rato», «quiero cancelar, llevo tres días sin internet», «¿tienen fibra en Calle Ejemplo 450?». Cada uno pertenece a un área distinta de Servicios Ejemplo, y uno pertenece a dos. Y el último no es de un cliente: es de alguien que podría serlo.

El capítulo 1 mostró que un chatbot empresarial sirve a varias áreas. Este capítulo arma tres familias de flujos que no son la cobranza ni el soporte técnico (esos llegan en el capítulo 11): los que **informan**, los que **derivan** al área correcta y los que **venden**. Y la pieza que los une por detrás: el **CRM** (*Customer Relationship Management*, el sistema donde la empresa guarda a sus clientes, sus prospectos y su historia).

## Atención y consultas generales: planes, oficinas, horarios y preguntas frecuentes

Las consultas generales son el volumen más grande y el riesgo más bajo: horarios, direcciones de agencias, requisitos de un trámite, qué incluye un plan. Por eso son un buen terreno para automatizar, y también un lugar donde un bot descuidado se desprestigia rápido, porque el cliente puede comprobar el dato. Si Pía dice que la agencia abre el sábado y el sábado está cerrada, Laura no vuelve a creerle.

Tres reglas sostienen estos flujos:

- **El dato sale de su fuente.** Los horarios y direcciones de las agencias no se escriben en el flujo: se consultan a un **directorio de agencias** con sus horarios, sus feriados y sus cierres temporales. Lo que es contenido (qué documentos pide un cambio de titular) viene de la base de conocimiento del capítulo 7. Así, un cambio de horario se hace una vez y vale en todos los canales.
- **Primero la respuesta corta, después el detalle.** «La agencia del centro abre de lunes a viernes de 8:00 a 17:00 y los sábados de 8:00 a 12:00. ¿Quieres la dirección o cómo llegar?». No el artículo completo.
- **Si no hay fuente, no hay respuesta.** Una pregunta que la base de conocimiento no cubre se reconoce como tal: «No tengo ese dato confirmado. Te paso con alguien del equipo o te dejo el enlace de la página de requisitos». Inventar un horario es el caso Air Canada en pequeño.

Y una cuarta, que conecta con la sección siguiente: **una consulta general muchas veces es la puerta de un trámite**. «¿Cómo cambio mi plan?» empieza como pregunta y termina en una venta; «¿por qué me cobraron esto?» empieza como duda y termina en cobranza. El flujo de atención no se cierra solo porque respondió: está atento a ese cambio de intención y lo deriva.

## Enrutamiento entre áreas: detectar a quién le toca y pasar el contexto

El **enrutamiento** (*routing*) es la decisión de qué flujo, y en última instancia qué área, se hace cargo de un pedido. En un bot pequeño es una sola clasificación de intenciones. En uno que atiende a cinco áreas con decenas de intenciones, conviene hacerlo en **dos niveles**: primero el **dominio** (*domain*: atención, cobranza, soporte, ventas, retención) y después la intención concreta dentro de él.

> **Imagínalo así.** Piensa en la recepción de un hospital. La persona de la entrada no diagnostica: decide si vas a urgencias, a consulta externa, a laboratorio o a facturación. Dentro de cada área, otra persona decide qué te hace exactamente. Si la recepción intentara diagnosticar, se equivocaría mucho y haría esperar a todos. El enrutamiento en dos niveles es esa recepción: una decisión gruesa y rápida, y después la fina, en manos de quien sabe del tema.

¿Por qué dos niveles? Porque cada área puede tener su propio catálogo de intenciones, sus propios ejemplos y hasta su propio modelo, y porque un error en el primer nivel es el más caro: manda el caso al lugar equivocado. Concentrar en él las mejores señales y las reglas más claras paga.

*Diagrama: **Enrutamiento en dos niveles.** El mensaje entra por la izquierda. Primero pasan las reglas fijas, que deciden sin modelo los casos que nunca se discuten («dar de baja» va a retención). Después, el clasificador de dominio con su confianza: sobre el umbral, el mensaje va al dominio; bajo el umbral, Pía hace una pregunta cerrada; si dos dominios quedan casi empatados, se aplica la tabla de prioridad entre áreas. A la derecha, cada dominio con su clasificador de intenciones propio. Abajo, las señales que entran en la decisión además del texto.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/10-atencion-enrutamiento-y-ventas.html#10-diagrama-1))

El texto del mensaje no es la única señal. Un buen enrutador también usa:

- **Las entidades** que trae el mensaje: un número de factura apunta a cobranza; un número de ticket, a soporte.
- **El contexto del cliente**: si tiene un ticket abierto por falla, «sigue igual» casi seguro es de soporte; si acaba de ver la página de planes (capítulo 8), «¿y cuánto sale?» es de ventas.
- **El origen**: un mensaje que llega desde un anuncio del plan de 500 Mbps es, con alta probabilidad, de ventas.
- **Las reglas fijas del negocio**: frases que van siempre al mismo lugar, sin importar lo que diga el clasificador. «Dar de baja», «cancelar el servicio» o «portabilidad» van a retención. Son pocas, se escriben a mano y se prueban.

Y el enrutamiento no ocurre una sola vez. El gestor de diálogo (capítulo 6) reevalúa el dominio en cada turno: si Laura estaba consultando su factura y escribe «en realidad lo que quiero es cambiar de plan», el flujo cambia de dominio. Lo que **no** cambia es lo que ya se sabe. La identidad verificada, la cuenta y los datos ya dados pasan al nuevo flujo, igual que pasan a un agente en un traspaso (capítulo 9). Un cambio de área que vuelve a pedir la cédula es un bot que reinicia.

> **Laboratorio interactivo: Enrutamiento: clasifica 20 mensajes y mira los que caen entre dos áreas**
>
> Asigna cada mensaje al área que creas con el selector de su fila. Después toca «Comparar con el enrutador»: verás qué decidió el enrutador, con qué confianza y por qué señal. Mueve el umbral de confianza y mira cuántos mensajes se van solos a su área, cuántos reciben una pregunta para aclarar y cuántos caen entre dos áreas y necesitan la regla de prioridad.
>
> Tabla de prioridad del ejemplo: soporte antes que retención; cobranza antes que retención, que ventas y que soporte; retención antes que ventas; cualquier área antes que atención general. Dos áreas «empatan» si sus confianzas difieren en menos de 0,15 y ambas pasan de 0,35.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/10-atencion-enrutamiento-y-ventas.html#10-lab-1

## Pedidos que caen entre dos áreas y qué hacer con ellos

«Quiero cancelar, llevo tres días sin internet». ¿Es de soporte, porque hay una falla, o de retención, porque el cliente quiere irse? Las dos cosas. Estos pedidos **multiintención** (*multi-intent*) son pocos, pero son los que más daño hacen cuando se manejan mal, porque suelen venir de clientes molestos.

El error clásico es el **efecto ping-pong**: soporte dice «eso es de retención», retención dice «primero resuelva la falla con soporte», y el cliente rebota entre los dos. Se evita con tres decisiones tomadas de antemano, no en el momento:

1. **Una tabla de prioridad entre áreas.** Para cada par de dominios que suelen chocar, quién va primero. En Servicios Ejemplo: falla + baja → primero soporte, porque la causa de la baja es la falla y resolverla es la mejor retención; cobro + baja → primero cobranza; venta + deuda → primero cobranza, porque no se vende un plan nuevo con una deuda vencida.
2. **Un dueño del caso.** El área que va primero es dueña de la conversación hasta el final, aunque consulte a la otra. Las demás áreas aportan, pero no reciben el caso de vuelta.
3. **El otro pedido queda anotado.** Si soporte resuelve la falla, el «quiero cancelar» no se borra: queda en el paquete del caso, y retención recibe un aviso para llamar al cliente si la intención de baja sigue en pie.

> **Un caso real.** Un operador de servicios de la región que revisa a mano una muestra de conversaciones derivadas suele encontrar que una parte pequeña de los mensajes mezcla dos temas, y que esa parte concentra muchas de las quejas por «me pasaron de un lado a otro». La mejora más rentable no suele ser un clasificador más fino, sino escribir la tabla de prioridad entre áreas con los jefes de cada una sentados en la misma mesa, y medir cuántos casos cambian de cola más de una vez.

## Prospección: calificar el interés, pedir solo los datos necesarios y el consentimiento

No todos los que escriben son clientes. Un **prospecto** (*lead*) es una persona que muestra interés en comprar: comentó «precio» en una publicación de Instagram, tocó un anuncio, preguntó por cobertura en el widget. El flujo de **prospección** (*lead generation*) tiene un objetivo modesto y muy concreto: averiguar si el interés es real y si la empresa puede atenderlo, y dejarle a ventas un registro útil.

El orden de las preguntas importa. Un formulario de diez campos en el primer mensaje espanta a casi todos. Pía hace primero las preguntas que le sirven también a la persona:

1. **Abrir con el contexto del origen.** «Hola, soy Pía, la asistente virtual de Servicios Ejemplo. Vi que te interesa el plan de 500 Mbps. ¿Te reviso si llega a tu dirección?»
2. **Calificar con lo mínimo.** La dirección, para consultar la **cobertura** (*coverage*) en el sistema de red; el uso, hogar o negocio, porque son productos distintos; y la urgencia, «¿lo necesitas esta semana o estás comparando?».
3. **Consultar la cobertura de verdad.** Con la dirección, una integración responde si hay servicio. Si no hay, se dice y se ofrece avisar cuando llegue; el interés igual se registra.
4. **Recién entonces, los datos de contacto.** Nombre y un teléfono o correo. Nada más. Ni la cédula, ni la fecha de nacimiento, ni el ingreso mensual: no hacen falta para que un asesor llame.
5. **Pedir el consentimiento.** Con una pregunta explícita, no con una casilla marcada de antemano.
6. **Decir qué sigue.** «Un asesor te escribe hoy antes de las 18:00 por este mismo chat.»

La **calificación** (*lead qualification*) termina en un puntaje sencillo que viaja con el prospecto: **caliente** (hay cobertura, es para ya, dio sus datos), **tibio** (hay cobertura, está comparando) o **frío** (sin cobertura o solo curioseando). Ventas atiende primero a los calientes.

El **consentimiento** (*consent*) merece su propio párrafo porque es una obligación legal en casi todos los países de la región, con sus leyes de **protección de datos personales** (*personal data protection*). Tres reglas prácticas: se pide para un fin concreto («que un asesor te contacte por este plan»), se guarda con evidencia (qué texto se mostró, cuándo, por qué canal y qué respondió la persona) y el consentimiento para recibir **ofertas** en el futuro es otro, aparte, que se puede negar sin perder la atención. Quien solo aceptó que lo llamen por este plan no entra a la lista de promociones.

### Práctica (en el navegador): Clasifica pedidos con un asistente y compáralo con tu criterio

Abre cualquier asistente de IA gratuito (cualquiera sirve) y pega este pedido. Vas a comparar lo que hace un modelo de lenguaje con las reglas de esta sección.

```
Clasifica cada mensaje en UNA de estas áreas:
atencion, cobranza, soporte, ventas, retencion.
Si el mensaje es de dos áreas, dilo y elige cuál
va primero. Responde en una tabla con área,
confianza (0 a 1) y la palabra que te hizo decidir.
1. hasta que hora abre la agencia del centro
2. quiero cancelar, llevo 3 dias sin internet
3. me llego la factura con un monto raro
4. tienen fibra en calle ejemplo 450?
5. quiero el plan de 500 pero tengo una factura vencida
6. dar de baja
```

1. Anota el área y la confianza de cada mensaje.
2. Compara los mensajes 2 y 5 con la tabla de prioridad de esta sección: falla + baja va primero a soporte; venta + deuda va primero a cobranza.
3. Mira el mensaje 6: ¿el modelo lo mandó a retención? En el diseño de Pía, esa frase es una regla fija y ni siquiera llega al modelo.

**Qué observar:** el modelo acierta casi todos los mensajes claros, y en los de dos áreas suele elegir bien uno de los dos, pero no siempre el que dice tu tabla de prioridad: no la conoce. La confianza que reporta tampoco es una probabilidad medida, es un número que el modelo redacta. Por eso, en producción, las prioridades entre áreas y las frases que van siempre al mismo lugar se escriben como reglas, y el modelo trabaja en lo ambiguo.

## Entregar el prospecto a ventas: el CRM en ambos sentidos y sin duplicados

El prospecto calificado no sirve de nada si se queda en la base de datos del bot. Tiene que llegar al CRM, donde trabaja ventas, y tiene que llegar bien. La integración con el CRM tiene **dos sentidos**:

- **Del CRM al bot (lectura).** Antes de crear nada, Pía pregunta: ¿esta persona ya existe? ¿Es cliente? ¿Es un prospecto que ya habló con un asesor la semana pasada? Esta lectura ocurre durante la conversación, así que tiene que ser rápida y con tiempo de espera, como cualquier integración del capítulo 5.
- **Del bot al CRM (escritura).** Crear o actualizar el prospecto, registrar la conversación como una actividad, asignar un asesor. Esta escritura puede ir por una cola, sin hacer esperar al cliente, y con reintentos si el CRM está lento.

*Diagrama: **Del chat al CRM sin duplicados.** Los participantes están arriba: el visitante, Pía, el servicio de cobertura, el CRM y el asesor de ventas. Pía consulta la cobertura (① y ②), normaliza el teléfono que escribió el visitante y busca en el CRM si ya existe (③ y ④). Como existe, actualiza ese registro en vez de crear otro, con una clave que evita duplicar si el envío se repite (⑤). El CRM asigna el asesor que ya lo atendía (⑥) y le avisa (⑦); Pía le dice al visitante qué sigue (⑧). Al final, el CRM le cuenta al bot que el asesor tomó el caso (⑨), para que Pía no responda por su cuenta. Las fases separan calificar, deduplicar y asignar.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/10-atencion-enrutamiento-y-ventas.html#10-diagrama-2))

El enemigo de esta integración es el **duplicado**: la misma persona registrada dos veces. Pasa cuando el visitante escribe su teléfono distinto cada vez («555.010.0123», «+1 (555) 010-0123»), cuando comenta en Instagram y después escribe por WhatsApp, o cuando un reintento del bot crea el registro dos veces. Las consecuencias son concretas: dos asesores llaman a la misma persona el mismo día, o el asesor de la semana pasada no se entera de que su prospecto volvió.

Tres técnicas lo evitan:

1. **Normalizar antes de buscar.** El teléfono se convierte al formato internacional **E.164** (*la norma de la UIT para numerar teléfonos*: un «+», el código de país y el número, sin espacios ni guiones), y el correo, a minúsculas. Así «555.010.0123» y «+1 (555) 010-0123» son el mismo `+15550100123`.
2. **Buscar y actualizar, o crear** (*upsert*, de *update* e *insert*). Si ya existe un registro con ese teléfono o ese correo, se actualiza y se le agrega la actividad; si no, se crea.
3. **Una clave que hace inofensivos los reintentos.** Cada envío lleva una **clave de idempotencia** (*idempotency key*), por ejemplo el identificador de la conversación más el paso. Si el mismo envío llega dos veces, el CRM reconoce la clave y no crea otro registro. El mecanismo a fondo está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

### Práctica (en la terminal): Normaliza teléfonos como lo hace la integración antes de buscar

Vas a quitar todo lo que no es dígito de tres maneras de escribir el mismo teléfono de ejemplo y a compararlas, como hace la integración antes de buscar en el CRM. Los números con 555-01xx están reservados para ejemplos y no pertenecen a nadie.

```
# Windows (PowerShell)
"555.010.0123" -replace '\D',''
"+1 (555) 010-0123" -replace '\D',''
"1-555-010-0123" -replace '\D',''
"+" + ("555.010.0123" -replace '\D','').PadLeft(11,'1')

# macOS y Linux
printf '%s\n' "555.010.0123" | tr -cd '0-9\n'
printf '%s\n' "+1 (555) 010-0123" | tr -cd '0-9\n'
printf '%s\n' "1-555-010-0123" | tr -cd '0-9\n'
printf '+1%s\n' "$(printf '%s' '555.010.0123' | tr -cd '0-9')"
```

1. Ejecuta las tres primeras líneas y compara los resultados: ¿son iguales?
2. La cuarta agrega el código de país (1) cuando falta y antepone el «+». Compara su resultado con el de la segunda línea.
3. Piensa qué pasaría si el CRM buscara con el texto tal como lo escribió el visitante.

**Qué observar:** sin normalizar, el CRM ve tres textos distintos y crearía tres prospectos para la misma persona. Al quitar los símbolos, dos quedan iguales (`15550100123`) y el primero queda sin código de país (`5550100123`); por eso la normalización completa también agrega el código del país cuando falta, y el resultado E.164 es `+15550100123` en los tres casos. En la práctica se usa una biblioteca que conoce las reglas de cada país, como libphonenumber, en vez de escribirlas a mano.

> **Laboratorio interactivo: Captura de prospectos: califica a un visitante y mira lo que llega al CRM**
>
> Un visitante pregunta por el plan de 500 Mbps en el widget. Responde por él: dirección (con o sin cobertura), uso, urgencia, cómo escribe su teléfono y qué consentimientos da. A la derecha, el registro que Pía envía al CRM y la tabla del CRM, donde ya existe un prospecto de la semana pasada. Activa y desactiva la normalización y la clave de idempotencia, y usa «Reintentar el envío» para ver de dónde salen los duplicados.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/10-atencion-enrutamiento-y-ventas.html#10-lab-2

## Vender en el chat: presentar planes, comparar, catálogos y cerrar la venta

Calificado el prospecto, a veces la venta se puede cerrar ahí mismo. **Vender en el chat** (*conversational commerce*) funciona cuando el producto es estándar, el precio es de catálogo y el cliente ya sabe más o menos lo que quiere, como cambiar de plan de internet. No funciona igual de bien para ventas que piden negociación o visitas técnicas complejas; esas pasan a una persona con el contexto, como en el capítulo 9.

*Diagrama: **Una venta en el chat, de la pregunta al pedido de instalación.** Cada caja es un paso del flujo de ventas de Pía, de arriba abajo: entender la necesidad, presentar dos o tres planes, responder dudas y objeciones, resumir y confirmar, verificar la identidad, cobrar o firmar, y crear la orden de instalación. A la derecha de cada paso, de dónde sale el dato (catálogo, base de conocimiento, sistema de cobertura, pasarela, mesa de ayuda). A la izquierda, en naranja, las salidas: la negociación pasa a un asesor y el cliente que no confirma queda como «oportunidad avanzada».* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/10-atencion-enrutamiento-y-ventas.html#10-diagrama-3))

El flujo tiene pasos que se repiten en cualquier venta conversacional:

- **Presentar pocas opciones, no el catálogo.** Con lo que ya sabe (cuántas personas usan internet en la casa, si trabajan desde ahí), Pía propone dos o tres planes. «Para dos personas que trabajan desde casa te sirve el plan de 200 Mbps (US$ 25,00 al mes); si además ven televisión en varias pantallas, el de 500 Mbps (US$ 35,00)». En WhatsApp, esos planes pueden ir como mensaje de catálogo (capítulo 8).
- **Comparar con datos.** Una tabla corta: velocidad, precio, permanencia, instalación. Todo de la fuente oficial.
- **Responder las objeciones** (*objections*) más comunes con respuestas preparadas: precio, permanencia mínima, tiempo de instalación, qué pasa si me mudo. Cada respuesta cita su artículo de la base de conocimiento.
- **Resumir y confirmar** antes de cualquier compromiso: «Vas a contratar el plan de 500 Mbps por US$ 35,00 al mes, con instalación sin costo, sin permanencia. ¿Confirmas?». El botón dice «Sí, contratar», no «Sí».
- **Verificar la identidad** si la venta crea un contrato o un cobro recurrente (capítulo 12), y **cobrar o firmar** con un enlace de la pasarela o de firma electrónica, nunca pidiendo la tarjeta en el chat.
- **Crear el siguiente paso operativo**: la orden de instalación en la mesa de ayuda, con fecha y dirección confirmadas (capítulo 11).

Y un estado que suele faltar: la **oportunidad avanzada no cerrada**. Si la persona llegó hasta el resumen y no confirmó, no es un prospecto frío: estuvo a un toque de comprar. Ese estado va al CRM con lo que se habló y la objeción que quedó pendiente, para que un asesor retome con contexto, por ejemplo al día siguiente con una plantilla de WhatsApp si la ventana se cerró.

## Lo que el bot de ventas no promete

Un bot de ventas tiene la tentación más grande de todos: decir que sí. El cliente pregunta «¿me lo dejan en 30?», «¿la instalación es mañana?», «¿los 500 Mbps son garantizados?», y un modelo de lenguaje servicial tiende a complacer. El capítulo 5 contó el caso del concesionario cuyo bot aceptó vender un auto por un dólar. Aquí la lista de lo que Pía no promete por su cuenta:

| No promete | Por qué | De dónde sale lo que sí dice |
|---|---|---|
| Precios distintos al catálogo | un precio dicho por el bot es una oferta | el catálogo vigente, con fecha de vigencia |
| Promociones vencidas o de otro segmento | la promoción tiene condiciones y fechas | la regla de la promoción, consultada en el momento |
| Velocidad «garantizada» | los planes se venden como velocidad máxima («hasta») | la ficha del plan y sus condiciones |
| Fechas de instalación | dependen de la agenda técnica | la agenda, consultada al confirmar |
| Cobertura «seguro que sí» | depende de la red en esa dirección | el sistema de cobertura |
| Descuentos por negociación | son decisiones con autoridad | un asesor, con traspaso (capítulo 9) |

La regla de fondo es la del capítulo 5: **si el bot se equivoca aquí, ¿la empresa queda obligada a algo?** En ventas, casi siempre sí. Por eso los precios y las condiciones se muestran tal como vienen de la fuente oficial, con su vigencia, y el modelo solo redacta alrededor de ellos.

> **En la práctica.** **Las condiciones también se publican.** En varios países, las leyes de protección al consumidor obligan a informar el precio total, la permanencia y las condiciones antes de que el cliente acepte, y una oferta comunicada por un canal digital de la empresa puede exigirse igual que una impresa. Por eso las plataformas serias de comercio conversacional muestran, antes del botón de confirmar, un resumen con el precio final y un enlace a las condiciones completas, y guardan la versión exacta que vio el cliente. Es la misma lógica del consentimiento: no basta con que el cliente diga «sí», hay que poder demostrar a qué dijo que sí.

Lo que te llevas de este capítulo: **cada pedido al área correcta con su contexto, y cada prospecto al CRM sin perder ni duplicar datos.**

### Pruébate

- **¿Por qué conviene enrutar en dos niveles, primero el dominio y después la intención?**
  Respuesta: Porque el error de dominio es el más caro (manda el caso al área equivocada) y conviene concentrar en él las mejores señales y reglas; además, cada área puede mantener su propio catálogo de intenciones y su propio clasificador.
- **«Quiero cancelar, llevo tres días sin internet». ¿Qué hace Pía según la tabla de prioridad de Servicios Ejemplo?**
  Respuesta: Va primero a soporte, que es dueño del caso, porque la causa de la baja es la falla. La intención de baja queda anotada y retención recibe un aviso si sigue en pie después de resolver la falla.
- **¿Qué es un efecto ping-pong y cómo se evita?**
  Respuesta: Que el cliente rebote entre dos áreas que se pasan el caso. Se evita con una tabla de prioridad entre áreas decidida de antemano y un dueño del caso que lo lleva hasta el final.
- **¿Por qué Pía consulta la cobertura antes de pedir los datos de contacto?**
  Respuesta: Porque la cobertura le sirve también a la persona y define si hay venta posible; pedir datos antes espanta y genera registros de prospectos que la empresa no puede atender.
- **Un reintento del bot envía el mismo prospecto dos veces al CRM. ¿Qué evita el duplicado?**
  Respuesta: La clave de idempotencia: el CRM reconoce que ese envío ya se procesó y no crea otro registro. La normalización y la búsqueda antes de crear evitan los duplicados que vienen de escribir el dato de formas distintas.
- **¿Qué es una oportunidad avanzada no cerrada y por qué no se trata como un prospecto frío?**
  Respuesta: Una persona que llegó hasta el resumen de compra y no confirmó. Estuvo muy cerca de comprar, así que va al CRM con lo hablado y la objeción pendiente para que un asesor la retome con contexto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma E.164 de la UIT y por qué un número internacional no puede tener más de 15 dígitos?
   Pista: busca «ITU-T E.164 numbering plan».
2. ¿Qué es el método BANT para calificar prospectos y qué critican de él los equipos de ventas actuales?
   Pista: busca «BANT lead qualification».
3. ¿Qué es la biblioteca libphonenumber, quién la mantiene y cómo sabe si un número es válido en un país?
   Pista: busca «libphonenumber metadata».
4. ¿Qué es la «doble confirmación» (*double opt-in*) para listas de marketing y por qué algunas leyes la recomiendan?
   Pista: busca «double opt-in consentimiento marketing».
5. ¿Qué es una matriz de confusión y cómo se usa para ver entre qué áreas se equivoca un clasificador?
   Pista: busca «confusion matrix multiclass».

### Para saber más

- [libphonenumber](https://github.com/google/libphonenumber) · la biblioteca de Google para validar y normalizar números de teléfono de todo el mundo
- [Mensajes de producto de WhatsApp (catálogo)](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/sell-products-and-services) · cómo se envían productos del catálogo dentro de la conversación
- [ITU-T E.164](https://www.itu.int/rec/T-REC-E.164) · la norma internacional de numeración telefónica
