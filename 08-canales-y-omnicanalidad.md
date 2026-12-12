---
titulo: "WhatsApp, Telegram, Instagram, la web y la omnicanalidad"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 08 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# WhatsApp, Telegram, Instagram, la web y la omnicanalidad

*Pía piensa igual en todas partes, pero no puede hablar igual en todas partes: cada canal tiene sus reglas, sus límites y su reloj. Este capítulo recorre WhatsApp, Telegram, Instagram y el widget web, y muestra cómo hacer que Laura cambie de uno a otro sin empezar de cero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html.

En el capítulo 5 pusiste un adaptador por canal y un solo cerebro detrás. Ese esquema promete que sumar un canal es «solo» escribir un adaptador. La letra pequeña de ese «solo» es este capítulo. Cada plataforma de mensajería decide cuándo puede escribir la empresa, cuántos botones caben en un mensaje, cómo se demuestra que un mensaje viene de verdad de ella y qué dato de identidad trae el cliente. Si el diseño de Pía ignora esas reglas, el flujo que funcionaba en la demo falla en producción, y a veces la cuenta queda bloqueada.

Servicios Ejemplo arranca con WhatsApp y el widget de `www.ejemplo.com`; Telegram e Instagram llegan después. Vamos canal por canal y terminamos con la pregunta que el cliente sí nota: si empiezo en la web y sigo en WhatsApp, ¿Pía se acuerda de mí?

## WhatsApp Business Platform: la ventana de 24 horas y las plantillas

Hay dos productos con nombre parecido. **WhatsApp Business App** es la aplicación del celular para el pequeño negocio que contesta a mano. **WhatsApp Business Platform** (la plataforma empresarial de WhatsApp, de Meta) es la **API** (*Application Programming Interface*, interfaz de programación) con la que un sistema envía y recibe mensajes a escala. Un bot empresarial usa la segunda, casi siempre en su versión en la nube (*Cloud API*), directamente o a través de un **BSP** (*Business Solution Provider*, proveedor autorizado que revende el acceso y suele añadir bandeja de agentes y editor de plantillas).

La regla que más condiciona el diseño es la **ventana de servicio al cliente** (*customer service window*): cada vez que el cliente escribe, se abre (o se renueva) una ventana de 24 horas. Dentro de ella, la empresa responde con **mensajes de formato libre** (*free-form messages*): texto, imágenes, botones, listas, lo que haga falta. Fuera de ella, la empresa solo puede escribir con una **plantilla de mensaje** (*message template*) que Meta aprobó antes.

> **Imagínalo así.** Piensa en la puerta de una casa. Mientras el cliente tiene la puerta abierta, puedes conversar con él como quieras. Cuando la cierra, ya no puedes entrar a conversar: solo puedes deslizar por debajo de la puerta una tarjeta con un formato que el portero del edificio revisó antes, y esperar a que él vuelva a abrir. Cada vez que el cliente escribe, abre la puerta 24 horas más. La plantilla es la tarjeta.

*Diagrama: **La ventana de 24 horas de WhatsApp.** El tiempo corre de izquierda a derecha durante tres días. Cada punto ámbar, el color del canal, es un mensaje de Laura y abre (o alarga) una franja verde de 24 horas en la que Pía y los agentes escriben libremente. En las zonas grises, la ventana está cerrada: el único mensaje que sale es una plantilla aprobada (las tarjetas naranjas), y si Laura la responde, se abre una ventana nueva. Abajo, el mismo aviso de factura enviado en dos momentos: dentro de la ventana es un mensaje libre; fuera, tiene que ser la plantilla.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html#08-diagrama-1))

Las plantillas se escriben con huecos numerados que el sistema llena al enviarlas, se envían a revisión y Meta las aprueba o las rechaza, a veces en minutos y a veces en horas. Cada plantilla pertenece a una **categoría**, y la categoría decide sus reglas de contenido y su precio:

| Categoría | Para qué sirve | Ejemplo de Pía |
|---|---|---|
| **Utilidad** (*utility*) | avisos sobre algo que el cliente ya tiene o pidió | «Hola, {{1}}. Tu factura {{2}} por {{3}} vence el {{4}}. [Ver y pagar]» |
| **Marketing** (*marketing*) | promociones, ofertas, reenganche | «Este mes, el plan de 500 Mbps con la instalación sin costo. [Me interesa]» |
| **Autenticación** (*authentication*) | códigos de un solo uso | «Tu código de verificación es {{1}}. No lo compartas.» |

Dos errores se repiten. El primero es esconder una promoción dentro de una plantilla de utilidad para pagar menos: Meta la recategoriza o la rechaza, y si el abuso se repite, castiga la cuenta. El segundo es dejar la aprobación de las plantillas fuera del cronograma: el bot está listo, pero el aviso de vencimiento no tiene plantilla aprobada.

Desde julio de 2025, Meta cobra **por mensaje entregado**, con un precio que depende de la categoría de la plantilla y del país del cliente, y con reglas propias para los mensajes de servicio dentro de la ventana. Esas reglas cambian cada pocos trimestres, así que la cuenta fina del costo se hace en el capítulo 13 con la tabla vigente. Para el diseño basta una idea: **conversar dentro de la ventana es barato y abrir conversación fuera de ella cuesta**, por eso un buen flujo resuelve todo lo posible mientras la ventana está abierta.

El laboratorio te deja mover el reloj. Prueba en especial el caso que más sorprende: un agente que retoma un caso al día siguiente ya no puede escribirle a Laura con texto libre, porque la ventana se cerró de noche.

> **Laboratorio interactivo: La ventana de 24 horas: mueve el reloj y mira qué mensajes salen**
>
> Mueve el reloj (horas desde el primer mensaje de Laura). La franja verde es la ventana abierta. Con «Laura escribe ahora» agregas un mensaje suyo en ese instante y ves cómo se renueva la ventana. Abajo, cada mensaje que Pía o un agente quieren enviar dice si sale libre, si necesita una plantilla aprobada y de qué categoría, o si no puede salir.
>
> Simplificado: la ventana dura 24 horas desde el último mensaje de Laura. Cada plantilla necesita aprobación previa de Meta y se cobra por mensaje entregado según su categoría y el país; la tabla de precios vigente se usa en el capítulo 13.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html#08-lab-1

## WhatsApp: verificación, calidad, límites, catálogos y webhooks firmados

Antes del primer mensaje hay un trámite. La empresa crea un **portafolio empresarial** (*business portfolio*) en Meta, registra el número que va a usar y pide la **verificación del negocio** (*business verification*): demuestra con documentos que es la empresa que dice ser. El nombre que verá el cliente (*display name*) también pasa por revisión. Sin verificación, la cuenta funciona con límites bajos; con ella, puede crecer.

Ese crecimiento lo gobiernan dos números que el equipo tiene que mirar como mira la disponibilidad del servidor:

- **La calificación de calidad** (*quality rating*): alta, media o baja, según cómo reaccionan los clientes a los mensajes de la empresa, en especial cuántos la bloquean o la reportan como **spam** (*spam*, mensajes no deseados). Una plantilla con mala calidad puede quedar pausada, y una cuenta con mala calidad deja de subir de nivel.
- **El límite de mensajería** (*messaging limit*): cuántos clientes distintos puede contactar la empresa **fuera de la ventana**, es decir, con plantillas, en 24 horas móviles. Los escalones actuales son 250, 2.000, 10.000, 100.000 e ilimitado, y se calculan para todo el portafolio, no por número. Se sube un escalón al verificar el negocio y, después, al usar buena parte del límite con buena calidad.

La consecuencia de diseño es directa: si cobranza quiere avisar el vencimiento a 40.000 clientes el mismo día, necesita el escalón de 100.000 y avisos que no se sientan como spam. Una campaña masiva y confusa hunde la calidad y arrastra con ella a los avisos de cobranza.

WhatsApp también ofrece **catálogos** (*catalogs*): la empresa carga productos con imagen, precio y descripción, y el bot puede enviar un mensaje con un producto o con varios, organizados por secciones, para que el cliente los vea sin salir del chat. Para Servicios Ejemplo, el catálogo son los planes de internet y televisión, y se usa en el flujo de ventas del capítulo 10. Ojo: el precio del catálogo tiene que ser el de la fuente oficial, con la misma vigencia (capítulo 7).

Y está la parte técnica que nadie ve hasta que falla. Los mensajes entrantes, y también los **estados** de los mensajes salientes (enviado, entregado, leído, fallido), llegan al servidor de Pía como **webhooks** (*webhooks*, llamadas HTTP que la plataforma le hace al servidor del bot cada vez que pasa algo). Como la dirección del webhook es pública, cualquiera podría llamarla y hacerse pasar por WhatsApp. Por eso cada llamada viene **firmada** (*signed*): Meta calcula un **HMAC** (*Hash-based Message Authentication Code*, código de autenticación hecho con una función de resumen y una clave secreta) del cuerpo del mensaje con el secreto de la aplicación y lo envía en la cabecera `X-Hub-Signature-256`. El adaptador repite el cálculo con su copia del secreto y compara.

*Diagrama: **El viaje de un mensaje de WhatsApp, firmado de ida y con estados de vuelta.** Los participantes están arriba: Laura, la plataforma de WhatsApp, el adaptador de Pía, la cola y el cerebro. Al registrar el webhook, la plataforma comprueba una sola vez que la dirección es de la empresa (⓪). Laura escribe (①), la plataforma llama al adaptador con el mensaje y su firma (②), el adaptador recalcula la firma y responde «200 OK» enseguida (③), y deja el mensaje en la cola (④). El cerebro lo procesa (⑤) y envía la respuesta por la API (⑥). Después llegan, como webhooks aparte, los estados entregado y leído (⑦ y ⑧). Si la firma no coincide, el adaptador descarta la llamada en ②, sin tocar la cola.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html#08-diagrama-2))

Puedes hacer tú mismo la cuenta que hace el adaptador. No necesitas cuenta de WhatsApp: basta un mensaje de ejemplo y un secreto inventado.

### Práctica (en la terminal): Firma y verifica un webhook como lo hace el adaptador

Vas a calcular la firma HMAC-SHA256 de un mensaje de ejemplo con un secreto inventado, como hace Meta antes de enviarlo, y luego vas a cambiar una sola letra del mensaje para ver qué pasa. Windows trae PowerShell; macOS y Linux traen `openssl`.

```
# Windows (PowerShell)
$secreto = [Text.Encoding]::UTF8.GetBytes("secreto-de-ejemplo")
$hmac = New-Object System.Security.Cryptography.HMACSHA256 (,$secreto)
-join ($hmac.ComputeHash([Text.Encoding]::UTF8.GetBytes('{"from":"15550001001","text":"Hola, cuanto debo?"}')) | ForEach-Object { $_.ToString("x2") })
-join ($hmac.ComputeHash([Text.Encoding]::UTF8.GetBytes('{"from":"15550001001","text":"Hola, cuanto debe?"}')) | ForEach-Object { $_.ToString("x2") })

# macOS y Linux
printf '%s' '{"from":"15550001001","text":"Hola, cuanto debo?"}' | openssl dgst -sha256 -hmac "secreto-de-ejemplo"
printf '%s' '{"from":"15550001001","text":"Hola, cuanto debe?"}' | openssl dgst -sha256 -hmac "secreto-de-ejemplo"
```

1. Ejecuta las líneas en orden y anota la primera firma: 64 caracteres hexadecimales.
2. La segunda firma es del mismo mensaje con «debo» cambiado por «debe». Compárala con la primera.
3. Si quieres, cambia el secreto por otro y vuelve a firmar el primer mensaje.

**Qué observar:** cambiar una sola letra del mensaje, o el secreto, produce una firma completamente distinta. Por eso el adaptador puede confiar en un webhook solo si la firma que llega en la cabecera coincide con la que él calcula: alguien que no conoce el secreto no puede fabricar una firma válida, y alguien que altera el mensaje en el camino la rompe. Fíjate también en que la firma se calcula sobre los bytes exactos del cuerpo: si el adaptador reordena el JSON antes de verificar, la comparación falla aunque el mensaje sea legítimo.

## Telegram Bot API: comandos, teclados en línea y bots frente a canales

Telegram es el canal más abierto de los cuatro. Un bot se crea conversando con otro bot, **BotFather**, que entrega un **token** (*token*, la credencial secreta del bot). Desde ahí, la **Telegram Bot API** es una API HTTP sencilla: el bot recibe novedades por webhook, o preguntando cada tanto con `getUpdates`, y responde con métodos como `sendMessage`. Al registrar el webhook, la empresa puede fijar un `secret_token` que Telegram reenvía en la cabecera `X-Telegram-Bot-Api-Secret-Token` de cada llamada: es la forma de comprobar el origen en este canal.

Tres piezas de interfaz son propias de Telegram:

- **Comandos** (*commands*): palabras que empiezan con `/`, como `/start`, `/factura` o `/ayuda`, que Telegram sugiere al cliente en un menú. Son la versión más predecible del menú principal.
- **Teclados en línea** (*inline keyboards*): botones pegados a un mensaje. Al tocarlos, el bot recibe un **callback** (*callback query*) con un dato oculto de hasta 64 bytes, por ejemplo `pago:F-2207`, sin que aparezca un mensaje nuevo en el chat. Sirven para menús y confirmaciones.
- **Teclados de respuesta** (*reply keyboards*): reemplazan el teclado del celular con botones que, al tocarse, sí envían un mensaje de texto visible. Útiles cuando conviene que la elección quede escrita en la conversación.

Telegram no tiene ventana de 24 horas ni plantillas. Eso simplifica los avisos, pero tiene dos condiciones: el bot **nunca puede escribir primero** a alguien que no lo inició con `/start`, y la responsabilidad de no ser intrusivo queda toda del lado de la empresa. También hay límites de ritmo: del orden de un mensaje por segundo en un mismo chat y unos treinta por segundo en total, así que un aviso masivo se envía en tandas.

La confusión más frecuente es entre un **bot** y un **canal** de Telegram. Un bot conversa con cada persona. Un **canal** (*channel*) es una cartelera de difusión: la empresa publica y los suscriptores leen, sin conversación de vuelta. Un **grupo** (*group*) es una conversación de muchos, donde un bot puede participar con permisos limitados. Servicios Ejemplo podría anunciar mantenimientos en un canal y atender a cada cliente con el bot: dos cosas que se enlazan, no la misma.

## Instagram Messaging API: mensajes directos, respuestas a comentarios y sus límites

En Instagram la conversación casi nunca empieza con un «hola». Empieza con un comentario en una publicación, una respuesta a una historia o un toque en un anuncio. La **Instagram Messaging API** (API de mensajería de Instagram, de Meta) permite a una **cuenta profesional** (*professional account*) automatizar sus **mensajes directos** (*direct messages*, DM) y, por eso, es sobre todo un canal de descubrimiento y de ventas.

Sus reglas se parecen a las de WhatsApp, con matices:

- **Ventana estándar de 24 horas** desde el último mensaje del cliente, como en WhatsApp, pero **sin plantillas** para reabrir la conversación. Para respuestas de una persona hay una ventana extendida de 7 días (*human agent*), que sirve cuando un agente necesita más tiempo, no para que el bot envíe promociones.
- **Respuesta privada a un comentario** (*private reply*): si alguien comenta «precio» en una publicación del plan de 500 Mbps, la empresa puede enviarle **un** mensaje directo en los 7 días siguientes al comentario. Si la persona responde, se abre la ventana normal. Es la base de casi todos los flujos de captura de prospectos en este canal (capítulo 10).
- **Respuestas rápidas** (*quick replies*): hasta 13 botones de hasta 20 caracteres, que hoy no se muestran en la versión de escritorio. Los textos van hasta 1.000 bytes, bastante menos que en los otros canales.

La recomendación práctica es usar Instagram para lo que hace bien, el primer contacto y la calificación del interés, y llevar los trámites formales (verificar identidad, pagar) a WhatsApp o a la web, con el contexto. Para eso sirve la última sección de este capítulo.

## El widget web: anónimo o autenticado, persistencia, disparadores y contexto

El **widget web** (*web chat widget*) es la burbuja de chat de `www.ejemplo.com`. Es el único canal sin reglas de terceros: la empresa decide cuántos botones, qué formatos, qué colores. A cambio, tiene que construir lo que las aplicaciones de mensajería traen gratis.

- **Modo anónimo o autenticado.** En una página pública, el widget identifica al visitante solo con un identificador guardado en el navegador. Si el cliente inició sesión en el portal, el portal le entrega al widget un **token de identidad firmado** (*signed identity token*, a menudo un **JWT**, *JSON Web Token*), y el servidor de Pía lo valida. Con eso, la identidad llega verificada desde el primer mensaje, sin pedir códigos.
- **Persistencia.** WhatsApp guarda el historial en el celular del cliente; el navegador no. Si Laura recarga la página, el widget tiene que recuperar la conversación del servidor con el identificador de sesión. Sin eso, cada recarga es un cliente nuevo.
- **Disparadores de apertura** (*triggers*): reglas que deciden cuándo se ofrece el chat. Por tiempo en la página, por una página concreta (la de un error de pago), por una acción (abrir la comparación de planes) o al intentar salir. Un disparador útil ayuda; uno agresivo espanta.
- **Contexto de la página.** El widget le dice al cerebro dónde está el cliente: la dirección de la página, el plan que está mirando, la factura abierta. Así Pía abre con «¿Tienes dudas sobre el plan de 500 Mbps?» en vez de «¿En qué te ayudo?».

Y una obligación que se olvida: el widget se incrusta en el sitio, así que tiene que ser accesible con teclado y lector de pantalla y no puede hacer lenta la página que lo hospeda.

## Elegir el primer canal y diseñar para el más limitado

Con los cuatro canales a la vista, la comparación cabe en una figura.

*Diagrama: **Los cuatro canales lado a lado.** Cada columna es un canal y cada fila, una regla que cambia el diseño: si hay ventana de tiempo, cómo se reabre una conversación, cuántos botones caben, qué identidad trae el cliente, cómo se comprueba que el mensaje es legítimo y para qué es fuerte. Las celdas naranjas son las restricciones que marcan el diseño de todos: los tres botones de 20 caracteres de WhatsApp y su ventana con plantillas.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html#08-diagrama-3))

¿Por cuál empezar? Cuatro preguntas ordenan la decisión:

1. **¿Dónde están tus clientes hoy?** Si ya escriben al número de la empresa por WhatsApp, ese es el volumen que hay que atender. Un canal nuevo que nadie usa no reduce ninguna fila.
2. **¿Qué identidad trae el canal?** WhatsApp trae un número de teléfono, que se puede cruzar con el CRM; el widget autenticado trae al cliente verificado; Instagram trae un usuario que casi nunca está en el CRM.
3. **¿Qué necesita el flujo?** Los avisos proactivos (vencimientos, averías) piden un canal donde la empresa pueda escribir primero: WhatsApp con plantillas, o Telegram si el cliente lo inició.
4. **¿Cuánto cuesta y quién lo opera?** Cada canal es un adaptador, un conjunto de pruebas, unas reglas que cambian y alguien que lee sus avisos de calidad.

Una vez elegido, el principio de diseño es el que adelantó el capítulo 3: **diseña para el canal más limitado**. Si el menú principal de Pía funciona con tres botones de 20 caracteres, funciona en todas partes. Si se diseña para el widget, con ocho botones de texto largo, en WhatsApp habrá que convertirlo en lista, en Instagram se cortarán los textos y en una notificación no cabrá. La respuesta neutra del cerebro («texto + opciones») y el renderizador por canal del capítulo 5 hacen el resto.

> **Laboratorio interactivo: El mismo menú en WhatsApp, Telegram, Instagram y el widget**
>
> Elige un menú de ejemplo o escribe el tuyo, una opción por línea. Los cuatro teléfonos muestran cómo lo dibuja el renderizador de cada canal: botones, lista, teclado en línea, respuestas rápidas o, si nada cabe, una lista numerada en texto. Debajo, cada canal avisa qué regla se rompe. Busca la versión del menú que se ve bien en los cuatro.
>
> Toca un menú de ejemplo o edita las opciones a la derecha.
>
> Reglas de cada canal, simplificadas: WhatsApp, hasta 3 botones de 20 caracteres o una lista de hasta 10 filas de 24; Telegram, teclado en línea sin límite práctico para un menú (dato oculto de hasta 64 bytes por botón); Instagram, hasta 13 respuestas rápidas de 20 caracteres, que no se ven en escritorio; widget web, lo que decida la empresa.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html#08-lab-2

## Omnicanalidad: una identidad del cliente y una conversación que sigue

Tener cuatro canales no es ser omnicanal. **Multicanal** (*multichannel*) es estar en varios canales; **omnicanal** (*omnichannel*) es que el cliente sienta una sola conversación aunque cambie de canal. La diferencia la nota Laura el día que empieza a cambiar su plan en la web, se va a trabajar y sigue desde WhatsApp en el bus.

> **Imagínalo así.** Piensa en una clínica con historia clínica única. Te atienden en urgencias un martes y en consulta externa el viernes, en otro edificio, con otro médico. El médico del viernes abre tu historia y ve lo que pasó el martes: no te pregunta otra vez a qué eres alérgico. Pero sí te pide el documento en la recepción, porque saber quién eres no es lo mismo que comprobar que eres tú. La omnicanalidad es la historia clínica única del bot, con su recepción.

Para que eso funcione hacen falta tres piezas:

- **Una identidad del cliente que une identificadores.** Cada canal conoce a Laura por otro nombre: el número `wa:15550001001`, el usuario de Instagram, la sesión del portal. Un **grafo de identidad** (*identity graph*) los une al cliente 1001. La regla de seguridad: un identificador se une al cliente **solo después de verificar** la identidad en ese canal o con una prueba que venga del canal verificado. Unirlos porque «el nombre coincide» es la puerta de entrada de un fraude.
- **Un historial central.** Los mensajes de todos los canales se guardan en un mismo registro, con el canal de cada uno. El cerebro y la bandeja de agentes (capítulo 9) leen de ahí.
- **Una regla de continuidad.** Cuando llega un mensaje, ¿sigue la conversación anterior o empieza una nueva? Se decide con reglas: cuánto tiempo pasó, si el flujo anterior quedó a medias, si el tema coincide. Muy laxa, mezcla temas; muy estricta, obliga a repetir.

*Diagrama: **Una identidad que cruza canales.** A la izquierda, en la franja del cliente, los cuatro identificadores con los que llega Laura. En el centro, el grafo de identidad los une al cliente 1001; la línea continua es un enlace verificado y la punteada, uno pendiente que no da acceso a datos. A la derecha, en la franja de sistemas, lo que viaja con la conversación cuando cambia de canal (tema, paso del flujo, datos ya dados, historial) y lo que no viaja solo: la verificación, que tiene su propio vencimiento.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html#08-diagrama-4))

La forma más segura de pasar de un canal a otro es un **enlace con referencia**. Cuando Laura toca «Seguir en WhatsApp» en el widget, el servidor genera una referencia de un solo uso (por ejemplo, `ref 7F3K`) y la pone en el texto prellenado de un enlace `wa.me`. Laura envía ese primer mensaje desde su WhatsApp; el adaptador reconoce la referencia, la marca como usada y une la conversación nueva con la de la web. La referencia prueba que es la misma persona que estaba en el portal; el número de WhatsApp, por sí solo, no lo prueba.

### Práctica (en el navegador): Arma el enlace que pasa una conversación de la web a WhatsApp

Vas a construir un enlace de «clic para chatear» (*click to chat*) con un texto prellenado, el mismo mecanismo del botón «Seguir en WhatsApp». Necesitas el navegador y, si quieres verlo completo, WhatsApp en el celular o en el computador. No vas a enviar nada.

1. Abre esta dirección: `https://wa.me/?text=Hola%20P%C3%ADa%2C%20sigo%20aqu%C3%AD.%20ref%207F3K`. Como no lleva número, WhatsApp te pide elegir un contacto. No elijas ninguno: mira el texto prellenado y cierra.
2. Mira el texto: los `%20` son espacios y `%C3%AD` es la «í». Es la **codificación de URL** (*URL encoding*).
3. Cambia la referencia por otra (`ref 9Q2M`) y vuelve a abrir el enlace.
4. Piensa cómo usaría el adaptador ese texto: ¿qué tiene que comprobar antes de unir esta conversación con la de la web?

**Qué observar:** el enlace no lleva datos personales, solo una referencia corta y sin significado. Toda la información (qué plan miraba Laura, en qué paso iba) queda en el servidor, asociada a esa referencia. El adaptador tiene que comprobar que la referencia existe, que no venció (unos minutos bastan) y que no se usó antes. En un botón real, el enlace incluye además el número de la empresa (`wa.me/<número>?text=…`), para que se abra directo su chat.

El laboratorio siguiente te deja probar las combinaciones: con o sin sesión en el portal, con o sin referencia, con poco o con mucho tiempo entre canales. Fíjate en qué datos se conservan siempre y en cuál hay que volver a pedir.

> **Laboratorio interactivo: Cambio de canal: empieza en la web y sigue en WhatsApp**
>
> Laura empieza a cambiar su plan en el widget de `www.ejemplo.com` y sigue en WhatsApp. Activa o desactiva cada pieza (sesión del portal, número registrado en el CRM, enlace con referencia, historial central) y mueve el tiempo que pasa entre un canal y otro. La tabla muestra qué se conserva y qué se pierde, y el chat de la derecha, el primer mensaje de Pía en WhatsApp.
>
> Políticas del ejemplo: la referencia del enlace vence a los 15 minutos y sirve una sola vez; una verificación vale 15 minutos para ver datos de pago; una conversación a medias se retoma sola hasta 24 horas después.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/08-canales-y-omnicanalidad.html#08-lab-3

Una aclaración que evita discusiones: lo que viaja entre canales es el **contexto**, no la autorización para todo. Si Laura se verificó en la web hace dos horas y la política dice que una verificación vale 15 minutos para ver datos de pago, en WhatsApp se le pide de nuevo, aunque Pía ya sepa quién es y en qué iba. Cuánto dura una verificación y con qué método se renueva es el tema del capítulo 12.

> **Un caso real.** Un operador de servicios de la región que abre WhatsApp después de tener el widget web suele descubrir, al revisar los primeros reclamos, que el número de teléfono del CRM no coincide con el de WhatsApp en un buen porcentaje de clientes: líneas cambiadas, números de un familiar, formatos distintos. La solución habitual no es confiar en el número, sino usarlo solo para el saludo (sin datos sensibles) y unir la identidad cuando el cliente se verifica por primera vez en el canal, guardando el enlace para la próxima vez.

## Caso Vodafone: crecer canal por canal empezando por facturación

> **En la práctica.** **Vodafone y TOBi.** El operador de telecomunicaciones lanzó su asistente TOBi en 2017 y lo fue llevando a más países y canales a lo largo de los años, hasta incorporar una versión generativa. El orden importa: empezó por los temas de más volumen y menos ambigüedad, como la facturación y la solución de problemas repetidos, y no intentó cubrir todo el catálogo de soporte desde el primer día. Un caso publicado por Microsoft, el proveedor de la tecnología, habló de decenas de millones de conversaciones al mes y de una baja en la frecuencia de contacto. Con los criterios del capítulo 1, es evidencia de nivel B o C: cifras del proveedor y de la propia empresa, sin verificación independiente. Lo transferible no es la cifra, sino el patrón: un canal y un tema bien resueltos antes del siguiente, y las personas como parte del diseño, no como señal de que el bot falló.

Servicios Ejemplo sigue la misma lógica: WhatsApp y el widget con la primera ola de pedidos (deuda, enlace de pago, falla y estado del ticket), y Telegram e Instagram después, cada uno con un propósito claro. Lo que te llevas de este capítulo: **un adaptador por canal, un solo cerebro y una identidad del cliente que cruza canales.**

### Pruébate

- **Laura escribió a las 9:00 del lunes. El martes a las 11:00 un agente quiere avisarle que su caso quedó resuelto. ¿Cómo lo hace por WhatsApp?**
  Respuesta: Con una plantilla aprobada, probablemente de utilidad, porque la ventana de 24 horas se cerró el martes a las 9:00. Si Laura responde, se abre una ventana nueva y ya se puede conversar libremente.
- **¿Por qué no conviene poner una promoción en una plantilla de categoría utilidad?**
  Respuesta: Porque Meta revisa el contenido y puede recategorizarla o rechazarla, y el abuso repetido afecta a la cuenta. Además, una promoción disfrazada baja la calidad percibida, y la calidad decide el límite de mensajería del que dependen también los avisos de cobranza.
- **¿Qué comprueba el adaptador con la cabecera `X-Hub-Signature-256`?**
  Respuesta: Que el webhook viene de Meta y no fue alterado: recalcula el HMAC-SHA256 del cuerpo con el secreto de la aplicación y lo compara con el que trae la cabecera. Si no coinciden, descarta la llamada.
- **¿Cuál es la diferencia entre un bot y un canal de Telegram?**
  Respuesta: El bot conversa con cada persona; el canal es una difusión de una vía donde la empresa publica y los suscriptores solo leen.
- **¿Por qué se dice «diseña para el canal más limitado»?**
  Respuesta: Porque un menú que cabe en tres botones de 20 caracteres funciona en todos los canales, mientras que uno diseñado para el widget se rompe en WhatsApp e Instagram. El renderizador adapta la presentación, pero no puede inventar espacio.
- **Laura se verificó en la web y sigue en WhatsApp con un enlace con referencia dos horas después. ¿Pía puede mostrarle el detalle de su factura sin pedir nada?**
  Respuesta: Pía conserva el contexto (quién es, qué estaba haciendo), pero si la verificación ya venció según la política, debe pedirla de nuevo antes de mostrar datos sensibles. El contexto viaja; la autorización tiene su propio vencimiento.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué era la versión local de la API de WhatsApp (*On-Premises API*) y por qué Meta la retiró en favor de la versión en la nube?
   Pista: busca «WhatsApp On-Premises API sunset».
2. ¿Por qué la verificación de firmas de webhook debe usar una comparación «de tiempo constante» en vez de comparar las cadenas con `==`?
   Pista: busca «timing attack HMAC compare_digest».
3. ¿Qué es un JWT, qué partes tiene y por qué el servidor puede confiar en él sin consultar a quien lo emitió?
   Pista: busca «JSON Web Token header payload signature».
4. ¿Qué son las notificaciones push del navegador y qué permiso tiene que dar el usuario para recibirlas?
   Pista: busca «Web Push API Notification permission».
5. ¿Qué pide la norma WCAG para que un componente como un widget de chat sea accesible con teclado y lector de pantalla?
   Pista: busca «WCAG 2.2 ARIA live region chat».

### Para saber más

- [WhatsApp Cloud API, documentación para desarrolladores](https://developers.facebook.com/docs/whatsapp/cloud-api) · mensajes, plantillas, webhooks y límites, de la fuente
- [Telegram Bot API](https://core.telegram.org/bots/api) · la referencia completa de métodos, teclados y webhooks
- [Instagram Messaging API](https://developers.facebook.com/docs/instagram-platform/instagram-api-with-instagram-login/messaging-api) · mensajes directos, ventanas y tipos de mensaje
- [Crear enlaces de WhatsApp (clic para chatear)](https://faq.whatsapp.com/5913398998672934) · cómo se arma un enlace wa.me con texto prellenado
