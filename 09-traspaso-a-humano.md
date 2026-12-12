---
titulo: "Escalamiento y traspaso a un humano con el contexto"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 09 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/09-traspaso-a-humano.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Escalamiento y traspaso a un humano con el contexto

*El mejor momento de un bot a veces es cuando se aparta. Este capítulo decide cuándo Pía debe ceder la conversación, qué le entrega a la persona que sigue y cómo la recupera cuando el agente termina, sin que Laura repita una sola palabra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/09-traspaso-a-humano.html.

Laura abre su factura de diciembre y ve un recargo de US$ 5,00 por reconexión. Ella pagó a tiempo, así que escribe a Pía: «Me cobraron una reconexión que no corresponde, pagué el día 3». Pía puede consultar la factura, puede mostrar el recargo y puede explicar en qué casos se cobra. Lo que no puede, ni debe, es decidir si el cobro se anula. Ese es el momento del **traspaso a humano** (*human handoff*): la conversación pasa a una persona del equipo de cobranza.

El capítulo 1 lo puso entre los tres ingredientes de un chatbot empresarial: la salida humana se diseña desde el primer día. El capítulo 4 ya trató un caso particular, el del bot que no entiende y escala después de uno o dos respaldos. Aquí va el diseño completo: todos los motivos para ceder, la cola en la que espera el cliente, el paquete que recibe el agente, la herramienta donde lo recibe y la vuelta al bot.

## Los disparadores: cuándo Pía cede la conversación

Un **disparador de escalamiento** (*escalation trigger*) es una regla que, al cumplirse, saca la conversación del flujo automático y la pone en la cola de una persona. Pía tiene cinco tipos, y cada escalamiento registra cuál lo provocó:

| Disparador | Cómo se detecta | Ejemplo en Servicios Ejemplo | Motivo registrado |
|---|---|---|---|
| **Pedido explícito** | la intención «hablar con una persona», o el botón | «Quiero hablar con alguien» | `pedido_cliente` |
| **Respaldo repetido** | el contador de respaldos llega al límite (capítulo 4), o se detecta frustración | dos «no te entendí» seguidos | `respaldo` |
| **Política del negocio** | una regla del flujo: ciertos temas van siempre a personas | reclamo por un cobro, pedido de baja, mención de una demanda | `politica` |
| **Baja confianza** | la comprensión queda bajo el umbral en un tema sensible | «lo de la plata del mes pasado que me pusieron», ¿pago, recargo o reembolso? | `baja_confianza` |
| **Límite de autoridad** | el flujo llega a una acción que el bot no puede ejecutar | pedir un plan de pagos fuera de la regla | `limite_autoridad` |

El primero se respeta de inmediato y sin discutir: el primer mensaje de Pía prometió la salida humana (capítulo 3), y un bot que responde «antes de pasarte, cuéntame qué necesitas» tres veces seguidas está rompiendo esa promesa. El segundo es el del capítulo 4. Los otros tres son nuevos y tienen algo en común: **el bot entendió perfectamente**, y aun así no debe seguir.

> **Imagínalo así.** Piensa en un cajero de banco. Atiende depósitos y retiros todo el día sin llamar a nadie. Pero si un cliente reclama un cobro, pide una excepción o quiere cerrar la cuenta, el cajero no improvisa: llama al supervisor, aunque sepa perfectamente qué le están pidiendo. No es que no entienda; es que no le corresponde. Los disparadores de política y de autoridad son ese «esto lo ve el supervisor».

La **baja confianza** merece una aclaración. En un tema inofensivo, como el horario de una agencia, una duda se resuelve con una pregunta cerrada («¿Buscas el horario o la dirección?»). En un tema de dinero o de identidad, adivinar es caro: si Pía interpreta mal «lo de la plata del mes pasado» y abre un trámite de reembolso, crea un problema que alguien deshará a mano. Por eso el umbral para escalar es más alto en los temas sensibles que en los demás.

*Diagrama: **El traspaso de un reclamo por un cobro.** Los participantes están arriba: Laura, Pía, el motor de reglas, la cola de cobranza y Carla, la agente que la atiende. Laura reclama el recargo (①); Pía consulta la factura y confirma el dato (② y ③); la regla de política marca el tema como «siempre a una persona» (④). Pía arma el paquete de traspaso y lo deja en la cola con prioridad (⑤), le dice a Laura qué pasa y cuánto puede tardar (⑥), y Carla toma el caso con todo el contexto (⑦). Carla responde por el mismo WhatsApp (⑧) y, al resolver, devuelve la conversación a Pía (⑨), que cierra con la encuesta. Las fases de la derecha separan detectar, entregar, atender y devolver.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/09-traspaso-a-humano.html#09-diagrama-1))

## Cola y prioridad según el motivo, y qué se le dice al cliente mientras espera

Escalar no es tirar la conversación a un buzón. Cada caso entra a una **cola** (*queue*) que atiende un equipo con la habilidad que hace falta: cobranza, soporte técnico de segundo nivel, retención, ventas. A esto se le llama **enrutamiento por habilidades** (*skills-based routing*), y lo hace la misma herramienta donde trabajan los agentes, como en un centro de llamadas.

Dentro de cada cola, el orden no es solo de llegada. La **prioridad** se calcula con reglas sobre el motivo y el contexto:

- **Lo urgente y lo irreversible primero**: un cliente sin servicio que trabaja desde la casa, un aviso de corte para mañana, un pago que salió dos veces.
- **El riesgo de perder al cliente**: un pedido de baja va antes que una consulta de plan.
- **El tiempo que ya esperó**: la prioridad sube con la espera, para que ningún caso quede al fondo para siempre.

Cada cola tiene un **acuerdo de nivel de servicio** (*SLA, Service Level Agreement*), por ejemplo «el 80 % de los casos de cobranza se toma en menos de 5 minutos en horario de atención». Ese número decide cuántos agentes se necesitan, y se mide.

Mientras Laura espera, el peor mensaje es el silencio. El segundo peor es «Un agente te atenderá pronto», repetido cada minuto. Un buen **mensaje de transición** (*transition message*) hace tres cosas: dice qué pasó, dice qué sigue con una expectativa honesta y dice qué puede hacer mientras tanto.

> «Los reclamos por cobros los revisa una persona del equipo de cobranza. Ya le pasé tu caso con la factura y el recargo, así que no tendrás que repetir nada. El tiempo de espera ahora es de unos 4 minutos. Puedes cerrar el chat: te responderán por aquí mismo.»

La última frase importa más de lo que parece. En la mensajería, a diferencia del teléfono, el cliente no tiene que quedarse «en línea». La conversación es **asíncrona** (*asynchronous*): Laura puede irse a hacer otra cosa y la respuesta de Carla le llega como cualquier mensaje. Una cola de chat bien diseñada lo aprovecha.

## El paquete de traspaso: lo que recibe el agente

Si el agente recibe solo el último mensaje («pagué el día 3»), le toca empezar de cero: pedir la cuenta, verificar la identidad, buscar la factura, preguntar qué pasó. Laura repite todo y el bot no sirvió de nada. Por eso el traspaso entrega un **paquete de traspaso** (*handoff package*): un objeto con forma fija, igual para todos los flujos, que la herramienta del agente sabe mostrar.

> **Imagínalo así.** Piensa en el cambio de turno de enfermería en un hospital. La enfermera que se va no le dice a la que llega «en la cama 4 hay un señor». Le entrega, en un formato que todas conocen, quién es el paciente, por qué está, qué se le hizo, qué se probó sin éxito y qué falta. Así la que llega sigue el tratamiento sin volver a preguntarle todo al paciente. El paquete de traspaso es ese parte de turno.

El de Laura se ve así:

```
{
  "conversacion": "wa:15550001001",
  "canal": "whatsapp",
  "cliente": "1001",
  "identidad": {"verificada": true, "metodo": "otp_sms", "hace_min": 3},
  "motivo": "politica",
  "regla": "reclamo_cobro_siempre_persona",
  "cola": "cobranza",
  "prioridad": "alta",
  "resumen": "Reclama el recargo de US$ 5,00 de F-2207; dice que pagó el día 3.",
  "datos": {
    "factura": "F-2207", "monto": "25.00", "recargo": "5.00",
    "fecha_pago_dicha": "día 3"
  },
  "consultas": [
    {"sistema": "facturacion", "resultado": "pago registrado el día 6"}
  ],
  "intentos_fallidos": 0,
  "sentimiento": "molesta",
  "transcripcion": "/conversaciones/wa:15550001001/hoy"
}
```

Cada campo le ahorra una pregunta a Carla:

- **Identidad y cómo se verificó.** No basta con «verificada»: el método y hace cuánto le dicen a Carla si puede hablar de datos de pago sin volver a pedir un código.
- **Motivo y regla.** Por qué llegó el caso a ella. Si el motivo es `politica`, el bot no falló; si es `respaldo`, quizás sí, y ese caso sirve para mejorarlo (capítulo 14).
- **Resumen.** Dos o tres líneas que se leen en diez segundos.
- **Datos recogidos.** Lo que el cliente ya dio: la factura, el monto, la fecha.
- **Consultas a sistemas.** Lo que el bot ya preguntó y lo que le respondieron. Aquí hay un hallazgo: la facturación registró el pago el día 6, no el 3. Carla empieza su conversación sabiendo dónde está la diferencia.
- **Intentos fallidos y sentimiento.** Cuántas veces el bot no entendió y cómo llega el cliente. Carla no saluda igual a alguien molesto.
- **Transcripción completa.** A un toque, para quien la necesite.

El laboratorio te deja provocar cada disparador y comparar dos maneras de traspasar: con el paquete completo o con solo el último mensaje. Fíjate en cuántas preguntas tiene que repetir el agente en cada caso.

> **Laboratorio interactivo: Provoca cada disparador y mira lo que recibe el agente**
>
> Toca uno de los seis disparadores: la conversación de la izquierda muestra cómo llega Laura al traspaso y qué le dice Pía. A la derecha, el paquete que recibe el agente, con su cola y su prioridad. Cambia a «Solo el último mensaje» y mira qué datos desaparecen y cuántas preguntas le toca repetir al agente.
>
> Supuesto del ejemplo: cada pregunta que el agente tiene que repetir le suma unos 40 segundos a la atención y le resta paciencia al cliente.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/09-traspaso-a-humano.html#09-lab-1

## Resumir con un modelo y dejar la transcripción completa a mano

El resumen del paquete casi siempre lo escribe un **LLM** (*Large Language Model*, modelo de lenguaje grande): es justo el tipo de tarea en que el modelo brilla, condensar una conversación desordenada en tres líneas claras. Pero un resumen puede equivocarse de una forma peligrosa: **omitir o cambiar un dato** por ser breve. «Reclama un recargo» sin el monto, o «pagó el 6» cuando Laura dijo el 3, cambian el caso.

Por eso el patrón híbrido del capítulo 5 también vale aquí:

- **Los datos no salen del resumen.** El monto, la factura, las fechas y la identidad viajan en campos estructurados que vienen de los sistemas y de lo que el cliente escribió, no del texto que redactó el modelo.
- **El resumen se valida.** Una regla simple compara: si el paquete tiene un monto y el resumen no lo menciona, o menciona otro, se marca para revisión o se usa un resumen de plantilla («Reclamo por cobro · F-2207 · recargo US$ 5,00»).
- **La transcripción completa siempre está a un toque.** El resumen acelera, no reemplaza. Si Carla duda, lee lo que Laura escribió de verdad.
- **El resumen distingue lo que dijo el cliente de lo que dicen los sistemas.** «Dice que pagó el día 3» no es lo mismo que «pagó el día 3».

### Práctica (en el navegador): Pide un resumen de traspaso y revísalo como validador

Abre cualquier asistente de IA gratuito (cualquiera sirve) y pega este pedido con una conversación inventada. Vas a comprobar si el resumen conserva los datos críticos.

```
Resume en 2 líneas, para la agente que recibe el caso,
esta conversación de un chat de atención:
Cliente: hola me cobraron 5 dolares de reconexion
Bot: Veo un recargo de US$ 5,00 en la factura F-2207.
Cliente: pero si yo pague el 3, antes de que venciera
Bot: En nuestro sistema el pago figura el día 6.
Cliente: pague por transferencia el 3, tengo el comprobante
Cliente: y no es la primera vez que pasa, ya me paso en agosto
```

1. Lee el resumen y marca si aparecen: el monto (US$ 5,00), la factura (F-2207), las dos fechas (3 y 6), el medio de pago y el antecedente de agosto.
2. Fíjate si el resumen separa lo que dice la clienta de lo que dice el sistema, o si mezcla las fechas.
3. Pide de nuevo el resumen, ahora «en una sola línea», y repite la revisión.

**Qué observar:** con dos líneas suele quedar casi todo; con una, lo que el modelo sacrifica primero suelen ser las fechas, el medio de pago o el antecedente, justo lo que la agente necesita para resolver. A veces el modelo afirma «pagó el día 3» como un hecho, cuando es lo que dice la clienta. Por eso los datos van en campos aparte y la transcripción queda a mano: el resumen es una ayuda para leer rápido, no la fuente.

## Mismo canal, mensaje de transición y el regreso al bot

Para Laura, el traspaso no debería notarse como un cambio de lugar. Escribió por WhatsApp y Carla le responde por WhatsApp, en el mismo hilo, sin pedirle que llame a un número ni que entre a otra aplicación. Lo que sí debe notar es **quién** le escribe: «Hola, Laura, soy Carla, del equipo de cobranza. Ya vi tu caso del recargo de la factura F-2207». Presentarse como persona es tan importante como que Pía se presente como asistente virtual.

Por dentro, cada conversación tiene un **dueño del control** (*conversation control*): en todo momento, o la tiene el bot, o está en cola, o la tiene un agente. Las plataformas lo resuelven de distintas maneras; Messenger e Instagram, por ejemplo, tienen un mecanismo de **enrutamiento de conversaciones** (*conversation routing*, que reemplazó al antiguo *handover protocol*) para que el bot y la herramienta de agentes se pasen el control del mismo hilo. La regla que importa en cualquier plataforma: **mientras un agente tiene el control, el bot no responde**. Sin esa regla, Laura recibe a la vez la respuesta de Carla y un «¿En qué más te ayudo?» de Pía.

*Diagrama: **Quién tiene el control de la conversación.** Cada caja es un estado: con el bot, en cola, con un agente, devuelta al bot y cerrada. Las flechas son las transiciones, con el evento que las provoca: un disparador lleva de «con el bot» a «en cola», tomar el caso lleva a «con un agente», y el agente puede cerrar o devolver al bot. La franja de abajo dice quién puede escribirle al cliente en cada estado; en ningún estado escriben los dos a la vez.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/09-traspaso-a-humano.html#09-diagrama-2))

Cuando Carla termina, tiene dos opciones. Puede **cerrar** la conversación, o puede **devolverla al bot** (*handback*) para algo concreto: la encuesta de satisfacción, el enlace de pago de la diferencia o el aviso de cuándo se verá el ajuste en la próxima factura. La devolución lleva su propio dato: en qué estado debe retomar Pía. Una devolución sin estado deja a Pía saludando como si la conversación empezara.

## La bandeja unificada: todas las conversaciones en una sola vista

Carla no atiende un chat; atiende varios a la vez, de varios canales. Si tuviera que abrir una herramienta para WhatsApp, otra para Instagram y otra para el widget, perdería tiempo y contexto. La **bandeja unificada** (*unified inbox*) junta todo en una sola vista. Son ejemplos del mercado Zendesk, Freshdesk, Intercom, Twilio Flex o Chatwoot (de código abierto), entre muchas otras; casi todas las plataformas conversacionales traen la suya.

*Diagrama: **Anatomía de la bandeja unificada.** A la izquierda, la lista de conversaciones de todos los canales, con el ícono del canal, el motivo, la prioridad y el tiempo en cola. En el centro, el hilo con el cliente, donde los mensajes del bot y los del agente se distinguen. A la derecha, el panel de contexto con el paquete de traspaso: identidad, resumen, datos, consultas y acciones rápidas. Arriba, el estado de la conversación y quién la tiene; abajo, las acciones de cerrar y devolver al bot.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/09-traspaso-a-humano.html#09-diagrama-3))

Lo que separa una buena bandeja de una lista de chats:

- **Agrupa por cliente, no por canal.** Si Laura escribió ayer por Instagram y hoy por WhatsApp, Carla ve las dos conversaciones juntas (es la identidad del capítulo 8).
- **Muestra el panel de contexto.** El paquete de traspaso no sirve si queda escondido en un campo que nadie abre.
- **Tiene acciones rápidas.** Consultar la factura, crear un ticket o registrar un ajuste sin salir de la bandeja, con las mismas integraciones que usa el bot y con los permisos de la persona, no los del bot.
- **Hace visible el estado.** Todos ven quién tiene cada conversación, para que dos agentes no respondan al mismo cliente.
- **Mide.** Tiempo en cola, tiempo de primera respuesta, conversaciones por agente y motivo de cada traspaso.

> **Laboratorio interactivo: Bandeja unificada: atiende tres conversaciones y devuelve una al bot**
>
> Eres agente. En la lista hay tres conversaciones de canales distintos. Ábrelas, lee el panel de contexto y atiende cada una con las respuestas sugeridas: toma la conversación, responde, y luego ciérrala o devuélvela al bot con un estado. Prueba a desactivar «Sincronizar el estado con el bot» y mira qué recibe el cliente.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/09-traspaso-a-humano.html#09-lab-2

## Fuera de horario y sin agentes disponibles

El bot atiende a las tres de la mañana; las personas, no. Y hay momentos en horario de atención en que todos los agentes de una cola están ocupados. El diseño tiene que decir qué pasa en cada caso, y la peor respuesta es dejar al cliente en una cola que nadie mira hasta el lunes.

Las opciones, de mejor a peor según el caso:

1. **Decirlo con honestidad y con una hora concreta.** «Nuestro equipo de cobranza atiende de lunes a viernes de 8:00 a 18:00. Tu caso ya quedó registrado y te escribirán por aquí mañana a primera hora.»
2. **Dejar el caso listo para mañana.** El paquete de traspaso se guarda igual, la conversación queda en la cola con su prioridad y la primera persona que llega la toma con todo el contexto.
3. **Seguir con el bot en lo que sí puede.** Si Laura además quiere el enlace de pago de su factura, Pía puede enviárselo: el traspaso pendiente no bloquea lo demás.
4. **Ofrecer otro camino para lo urgente.** Una falla total del servicio puede tener una guardia técnica de 24 horas aunque cobranza duerma.

Hay un detalle técnico que une este capítulo con el anterior. Si Laura escribe por WhatsApp a las 21:00 y Carla responde a las 9:00 del día siguiente, todavía está dentro de la ventana de 24 horas. Pero si el caso entra el viernes a las 19:00 y lo toman el lunes, la ventana se cerró: Carla tiene que reabrir con una plantilla aprobada («Hola, Laura, te escribe el equipo de cobranza sobre tu reclamo. ¿Seguimos por aquí?»). En Instagram, la ventana de 7 días para respuestas de personas cubre un fin de semana. Una cola sin esa lógica deja casos que nadie puede responder.

Y otro detalle que causa errores: el horario se evalúa en la **zona horaria** (*time zone*) de la empresa, no en la del servidor. Los servidores en la nube suelen trabajar en **UTC** (*Coordinated Universal Time*, tiempo universal coordinado); si el bot compara «son las 19:00» con el reloj del servidor, en Servicios Ejemplo anunciará el cierre a la hora equivocada.

### Práctica (en la terminal): ¿Está abierta la oficina? La hora del servidor y la de la empresa

Vas a ver la hora actual en UTC, como la ve un servidor en la nube, y en una zona horaria de ejemplo (la de Bogotá, UTC−5, que no cambia en verano). Windows trae PowerShell; macOS y Linux traen `date`.

```
# Windows (PowerShell)
(Get-Date).ToUniversalTime().ToString("yyyy-MM-dd HH:mm 'UTC'")
[System.TimeZoneInfo]::ConvertTimeBySystemTimeZoneId([DateTime]::UtcNow, "SA Pacific Standard Time").ToString("yyyy-MM-dd HH:mm")
[System.TimeZoneInfo]::ConvertTimeBySystemTimeZoneId([DateTime]::UtcNow, "Pacific SA Standard Time").ToString("yyyy-MM-dd HH:mm")

# macOS y Linux
date -u "+%Y-%m-%d %H:%M UTC"
TZ=America/Bogota date "+%Y-%m-%d %H:%M"
TZ=America/Santiago date "+%Y-%m-%d %H:%M"
```

1. Anota las tres horas: UTC, Bogotá y Santiago de Chile.
2. Supón que el equipo de cobranza atiende de 8:00 a 18:00 en Bogotá. Con la hora de UTC, ¿el bot diría «abierto» o «cerrado»? ¿Y con la de Bogotá?
3. Compara Bogotá con Santiago: ¿la diferencia entre las dos es la misma en enero y en julio?

**Qué observar:** la hora de UTC está 5 horas adelante de la de Bogotá. Un bot que compara el horario de atención con el reloj del servidor «cierra» la oficina a las 13:00 hora local, o la «abre» de madrugada. Por eso el horario se guarda con su zona horaria escrita, por su nombre (`America/Bogota`) y no como un número fijo de horas, porque hay países que cambian la hora en verano y otros que no. Si tu equipo está en otro país, cambia la zona por la tuya.

## Casos IRS y Klarna: la salida humana siempre visible y la recalibración

> **En la práctica.** **IRS, 2022-2023.** La agencia tributaria de Estados Unidos puso en marcha asistentes de voz y de chat, en inglés y en español, para preguntas básicas, avisos y planes de pago. En septiembre de 2023 informó que habían atendido a más de 13 millones de contribuyentes que así evitaron la espera telefónica, y que habían ayudado a configurar unos 151 millones de dólares en acuerdos de pago. Dos decisiones de diseño explican buena parte del resultado: un alcance acotado, con tareas de resultado claro, y una salida a una persona disponible en todo momento. Es evidencia de nivel A en los términos del capítulo 1: un resultado operativo publicado por el propio organismo público, con cifras concretas.

El otro caso ya apareció en el capítulo 1: **Klarna**, que anunció en 2024 que su asistente atendía dos tercios de los chats y, meses después, volvió a reforzar la atención humana para los casos con matices. Visto desde este capítulo, la lección es de operación: la frontera entre bot y persona no se fija el día del lanzamiento. Se mueve con los datos de los traspasos: cuántos hubo por cada motivo, cuántos eran evitables, cuántos clientes volvieron por lo mismo y cómo calificaron la atención. Si los traspasos por `respaldo` crecen, hay que mejorar el bot; si los clientes que nunca llegaron a una persona vuelven a escribir, hay que bajar el umbral o abrir una salida más visible. Medir eso es el tema del capítulo 14.

> **Un caso real.** Un operador de servicios de la región que lanza su bot con la consigna de «contener» lo más posible suele esconder el botón de hablar con una persona detrás de dos o tres menús. El primer mes la contención sube, y el segundo mes suben también las llamadas al centro de contacto y las quejas en redes. La corrección habitual es volver a poner la salida humana en el primer mensaje, medir los traspasos por motivo y atacar los motivos evitables uno por uno. La contención baja un poco y la resolución real sube.

Lo que te llevas de este capítulo: **escalar con motivo registrado y entregar el caso completo, para que el cliente no repita nada.**

### Pruébate

- **Pía entendió perfectamente que Laura reclama un recargo y tiene acceso a la factura. ¿Por qué igual pasa la conversación a una persona?**
  Respuesta: Porque es un disparador de política: los reclamos por cobros van siempre a una persona. Decidir si el cobro se anula compromete a la empresa y no está dentro de la autoridad del bot.
- **¿Por qué el umbral de confianza para escalar es más alto en temas de dinero que en una consulta de horario?**
  Respuesta: Porque adivinar mal en un tema sensible es caro (un trámite equivocado, un dato personal expuesto), mientras que en un tema inofensivo basta una pregunta cerrada para aclarar.
- **¿Qué gana el agente con el campo «consultas» del paquete de traspaso?**
  Respuesta: No repite consultas que el bot ya hizo y ve de entrada lo que respondieron los sistemas, por ejemplo que el pago figura el día 6 y no el 3, que es justo la diferencia que tiene que resolver.
- **¿Por qué el monto y la factura no deben salir del resumen escrito por el modelo?**
  Respuesta: Porque el resumen puede omitir o cambiar un dato por ser breve. Los datos críticos viajan en campos estructurados que vienen de los sistemas y de lo que escribió el cliente; el resumen solo ayuda a leer rápido y se valida contra esos campos.
- **¿Qué pasa si el bot no sabe que un agente tomó la conversación?**
  Respuesta: El cliente recibe dos respuestas a la vez, la del agente y la del bot. Mientras un agente tiene el control, el bot no debe responder.
- **Un caso de WhatsApp entra el viernes a las 19:00 y lo toman el lunes a las 9:00. ¿Cómo le escribe el agente al cliente?**
  Respuesta: Con una plantilla aprobada, porque la ventana de 24 horas se cerró. Si el cliente responde, se abre una ventana nueva y la conversación sigue libre.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la fórmula de Erlang C y cómo la usan los centros de contacto para calcular cuántos agentes necesitan para un tiempo de espera dado?
   Pista: busca «Erlang C staffing calculator».
2. ¿Qué es el «tiempo medio de atención» (*AHT, Average Handle Time*) y por qué un agente de chat puede atender varias conversaciones a la vez y uno de teléfono no?
   Pista: busca «chat concurrency average handle time».
3. ¿Qué es el formato SBAR que se usa en hospitales para pasar un paciente de un turno a otro, y qué tiene en común con un paquete de traspaso?
   Pista: busca «SBAR handoff communication».
4. ¿Cómo decide Messenger qué aplicación tiene el control de una conversación cuando una página tiene conectados un bot y una herramienta de agentes?
   Pista: busca «Messenger Platform conversation routing default app».
5. ¿Por qué algunos países cambian la hora en verano y otros no, y qué base de datos usan los sistemas para saberlo?
   Pista: busca «IANA tz database».

### Para saber más

- [IRS expands use of chatbots… served 13 million taxpayers](https://www.irs.gov/newsroom/irs-expands-use-of-chatbots-to-help-answer-questions-on-key-notices-expands-on-technology-thats-served-13-million-taxpayers) · el anuncio del organismo con sus cifras y el alcance del servicio
- [Chatwoot](https://github.com/chatwoot/chatwoot) · una bandeja de atención multicanal de código abierto, para ver cómo se organiza por dentro
- [Messenger Platform: conversation routing](https://developers.facebook.com/docs/messenger-platform/conversation-routing) · cómo se pasan el control un bot y una herramienta de agentes en el mismo hilo
