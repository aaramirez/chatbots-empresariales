---
titulo: "Consultar la deuda, cobrar y abrir tickets: el bot que actúa"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 11 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/11-deuda-pagos-y-tickets.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Consultar la deuda, cobrar y abrir tickets: el bot que actúa

*«Listo, tu pago quedó registrado» es la frase más cara que puede escribir un bot: solo se dice cuando el sistema de cobranza lo confirma. Este capítulo conecta a Pía con la facturación, la pasarela de pagos y la mesa de ayuda, y diseña qué pasa cuando alguno de ellos tarda, falla o avisa dos veces.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/11-deuda-pagos-y-tickets.html.

Hasta ahora Pía conversaba, entendía, recordaba y sabía pasar a una persona. En este capítulo empieza a **actuar**: consulta la deuda de Laura en la facturación, le cobra la factura F-2207 por medio de una pasarela de pagos y abre o consulta tickets en la mesa de ayuda. Son los flujos que más valor dan a la empresa y los que más daño hacen cuando fallan, porque dejan rastro en sistemas que mueven dinero y compromisos.

La idea que recorre el capítulo es simple de decir y difícil de cumplir: **el bot nunca afirma algo que el sistema de origen no confirmó**, y ninguna conversación se queda colgada esperando a un sistema que no contesta.

## El flujo de pago paso a paso

Un pago por chat parece un solo paso («págame»), pero son seis momentos distintos, cada uno con su control. En el capítulo 1 viste la versión corta; aquí va completa, con lo que pasa después de que Laura toca el enlace.

> **Imagínalo así.** Piensa en pagar la cuenta en un restaurante con tarjeta. El mesero confirma la mesa (identidad), trae la cuenta impresa desde la caja (saldo del sistema, no de memoria), te acerca el datáfono para que tú escribas la clave (el cobro lo hace el banco, no el mesero) y no te dice «pagado» hasta que el datáfono imprime el comprobante. Si la máquina dice «transacción pendiente», no te vas con la cuenta saldada: alguien llama al banco. Y en la caja queda la copia del comprobante para el cierre del día. Pía hace lo mismo, en el mismo orden.

1. **Intención sensible.** Laura escribe «quiero pagar lo que debo». La comprensión reconoce `pagar_factura`, que el catálogo marca como sensible: toca dinero y datos personales.
2. **Verificación.** Antes de mostrar un monto, Pía confirma que quien escribe es la titular de la cuenta 1001 (cómo se elige el factor y cuánto dura está en el capítulo 12).
3. **Saldo en tiempo real.** Pía consulta la facturación en ese momento: factura F-2207, US$ 25,00, vence el 5 de diciembre.
4. **Cobro.** Con el «sí» de Laura, Pía pide a la pasarela un **enlace de pago** (*payment link*) por el monto de la factura. Laura paga en la página de la pasarela, nunca dentro del chat.
5. **Confirmación.** La pasarela avisa del resultado al servidor de Pía; la facturación registra el pago, y solo entonces Pía escribe «pago recibido» con el número de comprobante.
6. **Auditoría.** Cada paso queda en el **registro de auditoría** (*audit log*): quién pidió, qué se verificó, qué monto, qué respondió cada sistema y a qué hora.

*Diagrama: **El pago de la factura F-2207, de la intención al comprobante.** Arriba, los participantes: Laura, Pía, la facturación, la pasarela y el registro de auditoría. El tiempo corre hacia abajo y cada flecha numerada es un mensaje. Las fases de la derecha separan los seis momentos. Fíjate en el salto entre ⑧ y ⑨: Laura paga en la página de la pasarela y la conversación queda en espera, sin afirmar nada. El aviso de la pasarela (⑨) llega por un webhook firmado, se comprueba y solo después de que la facturación registra el pago (⑪) Pía confirma (⑫).* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/11-deuda-pagos-y-tickets.html#11-diagrama-1))

El momento más delicado es el quinto. Entre el clic de Laura y el aviso de la pasarela pueden pasar dos segundos o, con una transferencia, dos horas. Durante ese tiempo el bot no sabe si el pago salió, y lo único honesto es decirlo: «Cuando la pasarela me confirme el pago, te escribo por aquí con el comprobante». Un bot que escribe «¡Pagado!» cuando Laura vuelve del enlace está adivinando, y un día va a adivinar mal.

## Integración con facturación y cobranza: el saldo nunca sale de una caché

La facturación es el **sistema de registro** (*system of record*) de la deuda: el único que sabe cuánto debe Laura en este momento. Pía la consulta por su API con tres preguntas: qué facturas están pendientes, cuándo vence cada una y si tiene **recargos** (*late fees*) por atraso. La respuesta típica trae más datos de los que el cliente necesita ver:

```
GET /cuentas/1001/facturas?estado=pendiente

{
  "cuenta": "1001",
  "facturas": [
    {"numero": "F-2207", "monto": "25.00", "moneda": "USD",
     "vence": "2026-12-05", "recargo": "0.00",
     "estado": "pendiente", "pagos_en_proceso": 0}
  ],
  "suspension_programada": null,
  "consultado": "2026-11-24T10:15:05Z"
}
```

Una tentación frecuente es guardar ese saldo en una **caché** (*cache*, una copia temporal de un dato para no pedirlo de nuevo) para responder más rápido. Con la deuda, no. Si Laura pagó por la web hace diez minutos y Pía le dice que debe US$ 25,00 porque leyó una copia de las 8:00, Laura paga dos veces o llama furiosa. La regla es: **los datos que cambian con una acción del cliente se consultan en vivo, cada vez**. La caché sirve para lo que cambia poco y no compromete a nadie: el horario de las agencias o la lista de planes.

Tres detalles de la integración que se olvidan en la primera versión:

- **Pagos en proceso.** Si hay un pago enviado que la facturación todavía no aplicó, el saldo «pendiente» engaña. Por eso la respuesta trae `pagos_en_proceso`, y Pía dice «tienes un pago de US$ 25,00 en proceso; no hace falta pagar otra vez».
- **Fecha de consulta.** El campo `consultado` viaja con el dato hasta la respuesta y hasta el registro: si alguien reclama, se sabe qué vio el bot y cuándo.
- **Permisos mínimos.** El usuario técnico con que Pía llama a la facturación puede leer facturas y registrar pagos de la cuenta verificada, nada más: no puede anular facturas ni aplicar descuentos.

## Integración con la pasarela: enlace, conciliación por webhook y pagos que no salen

La **pasarela de pagos** (*payment gateway*) es el servicio que cobra la tarjeta o la transferencia. Pía no le habla para cobrar, sino para pedir un enlace: «crea una página de cobro por US$ 25,00 para la factura F-2207 de la cuenta 1001, válida por 30 minutos». La pasarela devuelve una dirección como `pagos.ejemplo.com/f/F-2207` y Pía se la envía a Laura. Cómo se protege ese cobro para que la tarjeta nunca toque el chat es el capítulo 12.

Cuando Laura paga, la pasarela avisa al servidor de Servicios Ejemplo con un **webhook** (*webhook*, una llamada HTTP que un sistema le hace a otro cuando ocurre un evento). Ese aviso es la base de la **conciliación** (*reconciliation*): cruzar lo que dice la pasarela con lo que dice la facturación para que los dos cuenten el mismo dinero.

*Diagrama: **Los estados de un pago y quién los mueve.** Cada caja es un estado del pago de la factura F-2207; cada flecha, el evento que lo cambia, con el color de quien lo produce: Pía (orquestación), la pasarela o el banco (sistemas) y la conciliación (medición). El camino feliz va por arriba: creado, pendiente, aprobado, registrado. Debajo, los caminos que el bot tiene que saber contar: rechazado (se puede reintentar), vencido (el enlace caducó) y la caja naranja, «aprobado sin registrar», que no debería existir y que la conciliación busca cada noche.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/11-deuda-pagos-y-tickets.html#11-diagrama-2))

Un webhook es una puerta abierta a Internet, y por eso cada aviso pasa por tres comprobaciones antes de mover un centavo:

1. **Firma.** La pasarela firma cada aviso con un **HMAC** (*Hash-based Message Authentication Code*, código de autenticación de mensajes basado en una función resumen), calculado con el contenido del aviso y un secreto que solo conocen la pasarela y Servicios Ejemplo. Si alguien fabrica un aviso de «pago aprobado», no puede calcular la firma correcta sin el secreto. Es el mismo mecanismo de los webhooks de WhatsApp del capítulo 8, con otro secreto y otra cabecera.
2. **Monto y referencia.** El aviso dice que se pagaron US$ 25,00 de la factura F-2207. Se compara con lo que se pidió al crear el enlace. Si no coincide, no se registra: se alerta.
3. **Duplicados.** Las pasarelas reintentan sus avisos cuando no reciben respuesta a tiempo, así que el mismo evento puede llegar dos o tres veces. Cada aviso trae un identificador único (`evt_7781`); si ya se procesó, se responde «recibido» y no se hace nada más. A esa propiedad, la de que repetir una operación no repite su efecto, se le llama **idempotencia** (*idempotency*). Cómo se implementa a fondo está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

### Práctica (en el navegador): Los rechazos tienen nombre: tarjetas de prueba de una pasarela

Las pasarelas publican tarjetas de prueba que simulan cada tipo de rechazo, para que los equipos prueben sus flujos sin cobrar a nadie. Vas a leer las de una pasarela del mercado, Stripe (hay muchas otras con documentación parecida), y a traducir cada rechazo en una respuesta de Pía. Solo necesitas el navegador; la página está en inglés y el traductor sirve.

1. Abre [la página de pruebas de Stripe](https://docs.stripe.com/testing) y busca la sección de tarjetas rechazadas (*declined payments*).
2. Anota tres códigos de rechazo con su tarjeta de prueba: uno de fondos insuficientes (`insufficient_funds`), uno de tarjeta vencida (`expired_card`) y uno de rechazo genérico (`card_declined` o `generic_decline`).
3. Abre [la lista de códigos de rechazo](https://docs.stripe.com/declines/codes) y lee, para esos tres, qué se recomienda decirle al cliente.
4. Escribe para cada uno la frase de Pía con la guía de voz del capítulo 3, y decide si Pía ofrece reintentar con el mismo enlace, otro medio de pago o una persona.

**Qué observar:** cada rechazo trae un código que el sistema puede leer, y la respuesta de Pía se elige por ese código, no por lo que el modelo imagine. Fíjate también en lo que la documentación pide **no** decir: en ciertos rechazos el banco no explica el motivo, y ni la pasarela ni el bot deben adivinarlo («tu tarjeta fue reportada como robada» es una frase que nunca se escribe). Que el aviso de la pasarela venga firmado y cómo se verifica esa firma está en la práctica del capítulo 8: aquí la cuenta es la misma, con otro secreto.

Falta lo que pasa cuando el pago **no** sale bien. La pasarela devuelve un código por cada rechazo, y cada código pide una respuesta distinta de Pía:

| Lo que pasó | Qué dice la pasarela | Qué hace Pía |
|---|---|---|
| Fondos insuficientes | rechazado, motivo del banco | «Tu banco no aprobó el pago. Puedes intentar con otra tarjeta o pagar en una agencia». Sin culpas ni detalles del banco |
| Tarjeta vencida o datos mal escritos | rechazado, error de datos | ofrece el mismo enlace otra vez, si sigue vigente |
| Transferencia en proceso | pendiente | «Tu pago está en proceso; te aviso cuando se confirme». No ofrece pagar de nuevo |
| El enlace caducó sin pago | vencido | si Laura vuelve, consulta el saldo otra vez y crea un enlace nuevo |
| Pagó, pero el aviso nunca llegó | (nada) | la conciliación lo detecta; si Laura pregunta, Pía consulta el estado a la pasarela en vez de esperar |

El último caso merece atención. Los webhooks se pierden: un servidor reiniciado, una red caída, un aviso rechazado por error. Por eso, además de escuchar, el sistema **pregunta**: si un enlace lleva un tiempo en «pendiente», consulta su estado a la pasarela, y cada noche un proceso de conciliación cruza todos los pagos del día. La caja naranja del diagrama, «aprobado sin registrar», es la que ese proceso busca.

El laboratorio siguiente te pone en el medio. Haces de Laura, pagas, y luego eliges qué le pasa al pago en el camino.

> **Laboratorio interactivo: Simulador de conversación de pago**
>
> Avanza la conversación con los botones de Laura: pide pagar, escribe el código de verificación, confirma y abre el enlace. Luego elige qué responde la pasarela: aprobado, rechazado, pendiente, un webhook duplicado, un aviso falso sin firma válida o un aviso que nunca llega. A la derecha ves cada evento del sistema y, abajo, el estado de la factura y cuántos pagos quedaron registrados. Apaga «Descartar duplicados» o «Verificar firma» y repite: mira qué se rompe.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/11-deuda-pagos-y-tickets.html#11-lab-1

## Tickets: crear uno con los datos justos y consultar el estado

El otro gran flujo transaccional es el **ticket** (*ticket*, caso numerado en la mesa de ayuda). El flujo de «reportar una falla» del capítulo 4 termina en un nodo «crear ticket»; aquí se ve qué datos lleva y de dónde salen.

La regla de diseño es pedir al cliente **solo lo que el sistema no sabe**. Pía ya conoce la cuenta, la dirección registrada, el servicio contratado y si hay una avería masiva en la zona; no tiene sentido preguntarlos. Lo que sí necesita del cliente es lo que solo él puede decir:

| Dato del ticket | De dónde sale |
|---|---|
| Cuenta, dirección y servicio | del CRM, con la identidad verificada |
| Avería masiva en la zona | del monitoreo de la red; si existe, no se abre un ticket nuevo: se asocia al de la avería |
| Síntoma (sin servicio, lento, cortes) | del cliente, con botones |
| Desde cuándo | del cliente, como entidad de fecha |
| Lo que ya probó (reiniciar el equipo) | del cliente, sí o no |
| Disponibilidad para la visita | del cliente, de las franjas que ofrece la agenda |
| Contacto para avisos | del CRM, confirmado con el cliente |

Con eso, Pía crea el ticket por la API de la mesa de ayuda y recibe su número: 5512. Lo que Pía le dice a Laura sale de la respuesta del sistema, no de una plantilla optimista: si la mesa de ayuda devuelve una franja de visita, la menciona; si devuelve un **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio: el plazo comprometido para atender) de 24 horas, menciona ese plazo y no otro.

Consultar el estado es la otra mitad, y suele ser el pedido más frecuente después de «cuánto debo». La respuesta debe traducir el estado interno a algo útil para el cliente: «asignado a la cuadrilla 7» no le sirve a Laura; «un técnico tiene tu caso y la visita es el jueves entre las 9:00 y las 12:00», sí.

> **Un caso real.** Un operador de servicios de la región que conecta su bot a la mesa de ayuda suele descubrir que los estados internos son demasiados para el cliente: «en diagnóstico», «escalado a nivel 2», «pendiente de material», «en ruta». La práctica que funciona es una tabla de traducción con pocos estados visibles para el cliente (recibido, programado, en camino, resuelto) y, para cada uno, la frase que dice el bot y lo que el cliente puede hacer. La tabla tiene dueño en el área de operaciones y se versiona como cualquier contenido.

## Integración con la mesa de ayuda y avisos proactivos

Si Laura tiene que preguntar «¿y mi ticket?», el bot ya llegó tarde. Un **aviso proactivo** (*proactive notification*) es un mensaje que el bot envía sin que el cliente pregunte, porque algo cambió: se asignó la visita, el técnico va en camino, el caso se resolvió.

Para lograrlo, la mesa de ayuda emite un evento cada vez que un ticket cambia de estado y lo envía por webhook al servicio de avisos de la plataforma. Ese servicio decide, con reglas, si el cambio merece un mensaje, a quién, por qué canal y con qué texto.

*Diagrama: **Del cambio en la mesa de ayuda al mensaje en el teléfono de Laura.** A la derecha, en la franja de sistemas, el técnico o el agente cambia el estado del ticket 5512 en la mesa de ayuda. El cambio sale como evento hacia el servicio de avisos, en el centro, que aplica cuatro reglas en orden: ¿este estado se avisa?, ¿el cliente aceptó avisos?, ¿es una hora razonable?, ¿la ventana del canal está abierta? Según la última, el aviso sale como mensaje libre o como plantilla aprobada. A la izquierda, el mensaje llega a Laura, y su respuesta («gracias» o «no puedo el jueves») vuelve a la misma conversación con el contexto del ticket.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/11-deuda-pagos-y-tickets.html#11-diagrama-3))

Cuatro decisiones de diseño:

- **No todo cambio se avisa.** «Escalado a nivel 2» es ruido para el cliente. Se avisan los cambios que le cambian algo: cuándo viene el técnico, que va en camino, que se resolvió y si hace falta que haga algo.
- **El aviso abre una conversación.** Si Laura responde «no puedo el jueves», Pía tiene que saber de qué ticket habla. Por eso el aviso deja en la sesión el contexto del ticket.
- **El canal pone sus reglas.** En WhatsApp, pasadas 24 horas del último mensaje del cliente, solo se puede escribir con una **plantilla** (*template*) aprobada; sus reglas y su costo están en los capítulos 8 y 13.
- **El cierre se confirma.** Cuando el técnico marca «resuelto», Pía pregunta: «¿Ya tienes servicio?». Si Laura dice que no, el ticket se reabre con esa respuesta, en vez de que Laura tenga que reportar todo de nuevo.

> **Laboratorio interactivo: Ticket de punta a punta**
>
> Reporta una falla como Laura con los botones del chat: Pía toma del CRM lo que ya sabe y te pregunta solo lo que falta. Cuando el ticket esté creado, cambia su estado como si fueras el técnico en el panel de la mesa de ayuda y mira qué aviso le llega a Laura, o por qué no le llega. Marca y desmarca qué estados se avisan, mueve las horas desde el último mensaje de Laura y pregunta «¿y mi ticket?» en cualquier momento.
>
> Supuestos del ejemplo: Laura ya está verificada en esta sesión; no hay avería masiva en su zona; los avisos solo salen entre las 8:00 y las 20:00 (si no, esperan a las 8:00); pasadas 24 horas desde su último mensaje, WhatsApp exige una plantilla de utilidad aprobada.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/11-deuda-pagos-y-tickets.html#11-lab-2

## Patrones de integración: síncrono, asíncrono, tiempos de espera y reintentos

Cada llamada de Pía a un sistema sigue uno de dos patrones. En el **síncrono** (*synchronous*), Pía pregunta y espera la respuesta para seguir: consultar el saldo es síncrono, porque no tiene sentido contestar sin el monto. En el **asíncrono** (*asynchronous*), Pía pide algo, responde al cliente que el pedido está en marcha y sigue la conversación; el resultado llega después, por un evento: el pago con transferencia y el cambio de estado del ticket son asíncronos.

> **Imagínalo así.** El síncrono es preguntar en el mostrador de una farmacia si tienen un medicamento: esperas ahí, unos segundos, la respuesta. El asíncrono es encargarlo: te dan un número, te vas a casa y te avisan cuando llega. Ningún farmacéutico te hace esperar parado dos horas frente al mostrador, y ninguno te da un número para decirte si hay aspirinas.

*Diagrama: **Tres maneras de esperar a un sistema.** Cada fila es un patrón y el eje horizontal es el tiempo en segundos, igual para las tres. Arriba, el síncrono con tiempo de espera: Pía espera hasta dos segundos y, si no llega la respuesta, sigue por el respaldo. En el medio, el síncrono con aviso de espera: a los dos segundos Pía escribe «Estoy consultando…» y sigue esperando hasta ocho. Abajo, el asíncrono: Pía responde enseguida «te aviso» y el resultado llega por un evento, aunque sea mucho después. Debajo de cada fila, qué ve el cliente y para qué flujos sirve.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/11-deuda-pagos-y-tickets.html#11-diagrama-4))

Dos parámetros gobiernan cada llamada:

- **El tiempo de espera** (*timeout*). Cuánto espera Pía antes de abandonar. En una conversación, más de dos o tres segundos de silencio ya se sienten; por eso, si una consulta puede tardar más, Pía escribe algo antes («Estoy consultando tu saldo…»).
- **Los reintentos** (*retries*). Si la llamada falla por una causa pasajera (el sistema está saturado, la red se cortó), conviene intentarlo otra vez, pero con cuidado: esperando cada vez un poco más, lo que se llama **espera exponencial** (*exponential backoff*), con un número máximo de intentos y solo para los errores que pueden arreglarse solos. Un «factura no existe» no mejora con un segundo intento.

El reintento esconde un peligro. Si Pía pide «crear el enlace» y la respuesta se pierde, no sabe si el enlace se creó. Reintentar puede crear dos. Por eso las acciones se envían con una **clave de idempotencia** (*idempotency key*): un identificador del pedido que el sistema recuerda, de modo que el segundo intento devuelve el mismo enlace en vez de crear otro.

### Práctica (en la terminal): Reintentos: cuándo sirven y cuándo no

Vas a llamar dos veces a httpbin.org, un servicio público de pruebas. Primero a una dirección que responde 503 (servicio no disponible, un error pasajero), y luego a una que responde 404 (no existe, un error que no se arregla solo). En las dos le pides a curl que reintente hasta tres veces.

```
# Windows (PowerShell)
curl.exe -o NUL --no-progress-meter --retry 3 --retry-delay 1 -w "codigo: %{http_code}\n" https://httpbin.org/status/503
curl.exe -o NUL --no-progress-meter --retry 3 --retry-delay 1 -w "codigo: %{http_code}\n" https://httpbin.org/status/404

# macOS y Linux
curl -o /dev/null --no-progress-meter --retry 3 --retry-delay 1 -w "codigo: %{http_code}\n" https://httpbin.org/status/503
curl -o /dev/null --no-progress-meter --retry 3 --retry-delay 1 -w "codigo: %{http_code}\n" https://httpbin.org/status/404
```

1. Ejecuta la primera línea y cuenta las advertencias que aparecen antes del código final. Fíjate en cuánto tarda en total.
2. Ejecuta la segunda y compara.
3. Piensa qué pasaría si la primera fuera «crear el enlace de pago» y cada intento sí hubiera llegado al sistema.

**Qué observar:** con el 503, curl avisa «3 retries left», «2 retries left» y «1 retry left», espera un segundo entre intentos y al final se rinde con el mismo 503: cuatro llamadas y unos tres segundos en total. Con el 404 no reintenta nada, porque sabe que un «no existe» no cambia. Esa es la regla del buen reintento: solo para errores pasajeros, con un límite y con espera entre intentos. Y si la acción no es idempotente, cuatro intentos pueden ser cuatro enlaces o cuatro cobros.

Mientras tanto, el cliente necesita saber qué pasa. Las frases para cada situación se escriben de antemano, con la guía de voz del capítulo 3:

| Situación | Lo que dice Pía |
|---|---|
| La consulta tarda más de dos segundos | «Estoy consultando tu saldo, dame un momento». |
| Se agotaron los reintentos | «No pude consultar tu saldo ahora. ¿Te aviso por aquí cuando lo tenga, o prefieres hablar con una persona?» |
| El sistema está en mantenimiento programado | «La consulta de saldos vuelve a las 6:00. Puedo avisarte en cuanto esté disponible». |
| La acción quedó en duda | «Estoy confirmando si tu enlace se creó; no hace falta que lo pidas otra vez». |

## El agente de varios pasos: verificar, consultar y generar el enlace con herramientas

El flujo de pago se puede construir como una máquina de estados escrita a mano (capítulo 6) o con un **agente** (*agent*): un modelo de lenguaje que recibe un conjunto de **herramientas** (*tools*) y decide en qué orden usarlas. Para el pago, Pía-agente tiene tres:

```
verificar_identidad(telefono)        -> {cuenta, nivel, vigente_hasta}
consultar_saldo(cuenta)              -> {facturas[], pagos_en_proceso}
crear_enlace_pago(cuenta, factura)   -> {url, monto, vence}
```

Con el mensaje «quiero pagar lo que debo», el agente razona y llama: primero `verificar_identidad`, después `consultar_saldo`, muestra el monto, espera el «sí» y llama a `crear_enlace_pago`. La traza de una conversación real se ve así:

```
turno 1  cliente   "quiero pagar lo que debo"
         agente    -> verificar_identidad("+1 555 000 1001")
         sistema   <- {cuenta: 1001, nivel: "otp", vigente_hasta: 10:31}
         agente    -> consultar_saldo(1001)
         sistema   <- {F-2207: 25.00 USD, vence 2026-12-05, en_proceso: 0}
         agente    "Tienes la factura F-2207 por US$ 25,00. ¿Te envío el enlace?"
turno 2  cliente   "sí"
         validador confirmación explícita: ok · cuenta = sesión: ok
         agente    -> crear_enlace_pago(1001, "F-2207")
         sistema   <- {url: pagos.ejemplo.com/f/F-2207, monto: 25.00, vence: 10:46}
```

La ventaja frente a la máquina de estados es la flexibilidad: si Laura pregunta en medio «¿y por qué subió este mes?», el agente puede consultar el detalle y volver al pago sin que nadie haya dibujado esa rama. Lo que no cambia es el patrón del capítulo 5: **el agente propone y las reglas disponen**. Las herramientas son estrechas (no hay parámetro de monto), el validador exige que la cuenta sea la de la sesión, la acción de cobro pide una confirmación explícita registrada y el agente tiene un **límite de pasos** (*step limit*): si en cinco llamadas no llegó a ninguna parte, pasa a una persona. Cómo funciona por dentro la llamada a herramientas, con sus esquemas y su ciclo, está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

## Caso Lemonade: automatizar dentro del proceso transaccional

> **En la práctica.** **Lemonade, 2016 en adelante.** La aseguradora estadounidense construyó su atención y sus reclamos alrededor de bots desde el primer día: «Maya» vende la póliza y «AI Jim» recibe el reclamo. Según la propia empresa, en uno de sus casos más citados AI Jim revisó el reclamo por un abrigo robado, pasó sus controles contra fraude y ordenó el pago en tres segundos (evidencia de nivel C o B, porque la cifra la publica la empresa). Lo que enseña no es la velocidad, sino dónde está el bot: dentro del sistema de reclamos, con las reglas de la póliza y los controles de fraude, no como un folleto delante de un proceso manual. En 2021, tras una polémica por publicaciones que sugerían que analizaba los videos de los clientes para detectar fraude, la empresa aclaró que su IA no rechaza reclamos por sí sola: puede aprobar los simples y los dudosos van a una persona. Es la misma frontera de este capítulo: el bot ejecuta lo que una regla verificable permite, y lo que perjudica al cliente lo decide un humano.

Lo que te llevas de este capítulo: **datos vivos del sistema de origen, acciones confirmadas por el sistema y nunca una conversación que queda colgada.**

### Pruébate

- **¿Por qué Pía no escribe «pago recibido» cuando Laura vuelve de la página de la pasarela?**
  Respuesta: Porque en ese momento no sabe si el pago salió: puede estar aprobado, rechazado o pendiente. Solo confirma cuando la pasarela avisa por webhook, se verifica el aviso y la facturación registra el pago.
- **¿Por qué el saldo no se guarda en una caché?**
  Respuesta: Porque cambia con acciones del cliente (un pago por otro canal) y un saldo viejo provoca pagos dobles o reclamos. Los datos que cambian con una acción del cliente se consultan en vivo cada vez.
- **¿Qué tres comprobaciones pasa un webhook de la pasarela antes de registrar un pago?**
  Respuesta: La firma HMAC con el secreto compartido, que el monto y la referencia coincidan con lo que se pidió y que el identificador del evento no se haya procesado antes (idempotencia).
- **Un webhook de pago aprobado nunca llegó. ¿Cómo se entera la empresa?**
  Respuesta: Consultando el estado a la pasarela cuando un pago lleva tiempo pendiente o el cliente pregunta, y con la conciliación que cruza cada día los pagos de la pasarela con los de la facturación.
- **¿Qué datos le pide Pía al cliente al abrir un ticket de falla?**
  Respuesta: Solo los que el sistema no sabe: el síntoma, desde cuándo, qué probó y su disponibilidad. La cuenta, la dirección, el servicio y si hay avería en la zona salen del CRM y del monitoreo.
- **¿Por qué reintentar «crear el enlace de pago» puede ser peligroso y cómo se evita?**
  Respuesta: Porque si la primera llamada sí llegó y solo se perdió la respuesta, el reintento crea un segundo enlace o cobro. Se evita con una clave de idempotencia: el sistema reconoce el pedido repetido y devuelve el mismo resultado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es SHA-256 y por qué una función resumen cambia por completo su resultado cuando cambia un solo carácter?
   Pista: busca «efecto avalancha función hash».
2. ¿Qué es la fluctuación aleatoria (*jitter*) que se agrega a la espera exponencial y qué problema evita cuando miles de clientes reintentan a la vez?
   Pista: busca «exponential backoff and jitter».
3. ¿Qué es un contracargo (*chargeback*) y por qué una empresa puede perder un pago que ya había recibido?
   Pista: busca «contracargo tarjeta de crédito disputa».
4. ¿Qué diferencia hay entre una transferencia inmediata y una que se liquida por lotes, y por qué cambia cuándo se confirma un pago?
   Pista: busca «liquidación bruta en tiempo real» y «cámara de compensación».
5. ¿Qué es ITIL y cómo distingue un incidente de un problema en la gestión de servicios?
   Pista: busca «ITIL incidente frente a problema».

### Para saber más

- [Webhooks de Stripe: verificar la firma](https://docs.stripe.com/webhooks) · una pasarela del mercado explica cómo firma y reintenta sus avisos
- [Idempotent requests, de Stripe](https://docs.stripe.com/api/idempotent_requests) · la clave de idempotencia en una API pública
- [Timeouts, retries and backoff with jitter (Amazon Builders' Library)](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · cómo se diseñan tiempos de espera y reintentos en sistemas grandes
- [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104) · la norma del código de autenticación con el que se firman los avisos
