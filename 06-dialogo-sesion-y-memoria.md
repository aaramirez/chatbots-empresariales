---
titulo: "El gestor de diálogo, el contexto multiturno y la sesión"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 06 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/06-dialogo-sesion-y-memoria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El gestor de diálogo, el contexto multiturno y la sesión

*Laura está a punto de pagar, pregunta por un plan más rápido y después escribe «bueno, sigamos». Para que Pía sepa qué significa «sigamos», alguien tiene que recordar dónde quedó cada cosa. Ese alguien es el gestor de diálogo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/06-dialogo-sesion-y-memoria.html.

Mira esta conversación entre Laura y Pía:

- **Laura:** quiero pagar mi factura
- **Pía:** Te envié un código por SMS para confirmar que eres tú. ¿Me lo escribes?
- **Laura:** 482913
- **Pía:** Gracias, Laura. Tu factura F-2207 es de US$ 25,00. ¿Te envío el enlace para pagarla?
- **Laura:** espera, ¿tienen algún plan más rápido?
- **Pía:** Sí: el de 500 Mbps cuesta US$ 35,00 al mes. ¿Quieres que te cuente más o seguimos con el pago de tu factura?
- **Laura:** sigamos. ¿y la del mes pasado ya está pagada?

Cada mensaje de Laura, leído solo, es casi imposible de entender. «482913» no dice nada sin saber que se pidió un código. «Sigamos» no dice qué. «La del mes pasado» no dice de qué. Pía entiende porque, detrás, una pieza lleva la cuenta de dónde está la conversación, qué flujos quedaron abiertos y qué datos ya se dijeron. En el capítulo 5 la llamaste orquestación. Este capítulo la abre.

## El gestor de diálogo: máquina de estados, grafo de nodos o pila de flujos

El **gestor de diálogo** (*dialogue manager*) es el componente que, en cada turno, recibe lo que entendió la comprensión, mira el estado de la conversación y decide la siguiente acción: preguntar, consultar un sistema, responder, abrir otro flujo o pasar a una persona. No entiende el lenguaje ni redacta: decide.

> **Imagínalo así.** Piensa en una empleada de ventanilla que está llenando contigo el formulario de un pago. A mitad del trámite le preguntas por un plan nuevo. Ella no rompe el formulario: le pone un clip donde iba, saca el folleto de planes, te responde y, cuando terminas, vuelve al formulario justo en la casilla donde quedó. Si le dices «mejor otro día», guarda el formulario sin firmar. Esa empleada es un buen gestor de diálogo: sabe en qué trámite está, cuáles quedaron a medias y qué hacer con cada uno.

Hay tres formas de representar el estado de la conversación, y los productos del mercado usan una o varias:

- **Máquina de estados** (*finite state machine*). Un conjunto fijo de estados con nombre y las transiciones permitidas entre ellos, como la que viste en el capítulo 2 para el pago. Es la más simple de probar: para cada estado sabes qué entradas acepta. Su límite es que todo lo que no está dibujado no existe.
- **Grafo de nodos** (*node graph*). Los flujos del capítulo 4, con nodos de mensaje, pregunta, condición y acción, que un editor visual permite dibujar y conectar. Es la forma de los editores de flujos de muchas plataformas, como Botpress o las páginas y flujos de Dialogflow CX. Por dentro sigue siendo una máquina de estados, pero más fácil de leer para quien no programa.
- **Pila de flujos activos** (*dialogue stack*). Varios flujos pueden estar abiertos a la vez, uno encima del otro. El de arriba es el que conversa; cuando termina, se saca de la pila y el de abajo retoma donde quedó. Así funcionan, por ejemplo, la pila de diálogos de Microsoft Bot Framework y la de Rasa. Es la forma natural de manejar interrupciones.

*Diagrama: **Tres formas de llevar la cuenta de la conversación.** A la izquierda, la máquina de estados del pago, con sus estados y transiciones: el estado actual está resaltado. En el centro, el mismo flujo como grafo de nodos, con las formas del capítulo 4. A la derecha, la pila: el flujo de pago quedó abajo, en pausa en el paso «confirmar», y encima está abierto el flujo de planes. Cuando el de planes termina, se saca y el pago retoma en «confirmar».* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/06-dialogo-sesion-y-memoria.html#06-diagrama-1))

En la práctica se combinan: cada flujo es una máquina de estados o un grafo, y la pila decide cuál de ellos está conversando en cada momento.

## Políticas de transición: deterministas o basadas en un modelo

Saber dónde está la conversación no basta: hay que decidir a dónde va. La regla que elige la siguiente acción se llama **política de transición** (*transition policy*), y hay dos familias.

**Deterministas.** Una tabla escrita por personas: «si el estado es `esperando_codigo` y llega un código válido, ir a `mostrar_saldo`; si llega un código inválido, sumar un intento; al tercer intento, pasar a una persona». La misma entrada produce siempre la misma salida. Se prueba caso por caso y se audita leyendo la tabla.

**Basadas en un modelo.** Un modelo, entrenado con conversaciones o un LLM con instrucciones, propone la siguiente acción a partir del historial. Es útil cuando las combinaciones son demasiadas para escribirlas: un cliente que mezcla dos pedidos, que vuelve atrás, que responde otra cosa. El riesgo es el de siempre: el modelo puede proponer una acción que no corresponde al estado.

|  | Determinista | Basada en un modelo |
|---|---|---|
| Cómo decide | tabla de estado + entrada → acción | el modelo propone con el historial |
| Lo previsible | total: mismo caso, misma salida | parcial: casos parecidos pueden variar |
| Lo flexible | solo lo escrito | combina pedidos y desvíos no previstos |
| Cómo se prueba | un caso por fila de la tabla | lotes de conversaciones y métricas |
| Dónde conviene | verificar, cobrar, confirmar | conversación libre, preguntas de varios temas |

La solución madura vuelve a ser híbrida, como en el capítulo 5: el modelo propone, pero solo puede elegir entre las **acciones permitidas en el estado actual**. En `esperando_codigo`, la lista es corta: validar el código, reenviarlo, cancelar o pasar a una persona. Si el modelo propone «crear enlace de pago», la propuesta se rechaza, porque esa acción no existe en ese estado. El modelo aporta flexibilidad; la lista de acciones permitidas, el límite.

## Interrupciones y cambios de tema

Las personas no conversan en línea recta. Laura deja el pago para preguntar por un plan, o recuerda a mitad de un ticket que también quería cambiar su correo. Para el gestor hay cuatro situaciones distintas, y cada una pide una decisión distinta:

- **Digresión** (*digression*): una pregunta breve en medio de un flujo, después de la cual la persona quiere volver. «¿Tienen un plan más rápido?». Se abre el flujo nuevo encima de la pila y, al cerrarlo, se ofrece retomar.
- **Cambio de tema**: la persona abandona el flujo y empieza otro. «Olvídalo, mejor dime cuándo viene el técnico». El flujo anterior se cierra o queda guardado un tiempo corto, por si vuelve.
- **Cancelación**: «ya no quiero pagar». Se cierra el flujo sin ejecutar nada y se confirma que no quedó nada a medias.
- **Urgencia**: «no tengo internet y trabajo desde casa». Algunas intenciones pasan delante de todo, por política del negocio, o van directo a una persona.

Una regla práctica evita la mayoría de los enredos: **al retomar, se pregunta; no se asume**. Después de responder por el plan, Pía no envía el enlace de pago de golpe: pregunta «¿seguimos con el pago de tu factura?». Y antes de retomar un flujo con datos sensibles, revisa si la verificación de identidad sigue vigente.

*Diagrama: **Una digresión en medio del pago.** Los participantes son Laura, el gestor de diálogo y la pila de flujos. El tiempo corre hacia abajo. A la derecha de cada paso se dibuja la pila tal como queda: primero solo el pago; luego el flujo de planes encima del pago (⑤); luego otra vez solo el pago (⑧), que retoma en el paso «confirmar». Las fases separan el pago, la digresión y la vuelta. Fíjate en ⑦: el gestor pregunta antes de retomar.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/06-dialogo-sesion-y-memoria.html#06-diagrama-2))

> **Laboratorio interactivo: El gestor de diálogo a la vista**
>
> Conversa con Pía tocando las respuestas sugeridas o escribiendo. A la derecha ves la máquina de estados del flujo activo, con el estado actual encendido, y la pila de flujos abiertos. Interrumpe el pago con una pregunta por planes o por una falla y mira cómo se apila el flujo nuevo y cómo vuelve el anterior. Toca «Pasan 20 minutos» para ver qué pasa cuando la sesión vence a mitad del pago. Abajo queda la traza de cada decisión.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/06-dialogo-sesion-y-memoria.html#06-lab-1

## El contexto multiturno: espacios, referencias y correcciones

Una conversación es **multiturno** (*multi-turn*) cuando el sentido de un mensaje depende de los anteriores. El **contexto** (*context*) es todo lo que el bot necesita recordar de los turnos previos para entender el actual. Tiene tres trabajos.

**Llenar espacios** (*slot filling*). El flujo necesita datos: la factura, el servicio, el periodo. El gestor los guarda como **variables estructuradas** (*slots*), no como texto suelto. Si Laura ya dijo «la de internet» al principio, el flujo no se lo vuelve a preguntar.

**Resolver referencias** (*reference resolution*). Las personas señalan lo ya dicho: «esa», «la otra», «¿y la del mes pasado?», «mándamelo por correo». Para resolver «la del mes pasado», el bot necesita saber que el tema es una factura, de qué cuenta y cuál es «este mes». Resolver esas referencias es lo que más se nota cuando falla: el cliente siente que habla con alguien que no escucha.

**Aceptar correcciones**. «No, la de TV». «Me equivoqué, el ticket es el 5512». Una corrección cambia un espacio ya lleno y obliga a revisar lo que dependía de él: si cambia el servicio, el diagnóstico que se hizo con el servicio anterior ya no vale.

Una distinción ordena todo esto: hay datos **globales de la sesión** (quién es el cliente, si está verificado, el canal, el idioma) y datos **locales de un flujo** (la factura que se está pagando, la dirección del ticket que se está creando). Cambiar de flujo no debe borrar los globales; cerrar un flujo sí debe limpiar sus locales, para que no contaminen el siguiente.

Cuando el que entiende es un LLM, el contexto también tiene un costo: todo lo que se le envía en cada turno se paga en tokens. Por eso se decide qué parte del historial se envía: los últimos turnos completos, un **resumen progresivo** (*running summary*) de lo anterior y los espacios ya llenos. Enviar todo el historial crudo en cada turno es la forma más cara de recordar, y en conversaciones largas termina por exceder lo que el modelo puede leer.

> **Laboratorio interactivo: Qué recuerda el bot y qué deja de entender**
>
> Laura ya conversó tres turnos con Pía: se verificó, preguntó su deuda de internet y mencionó su ticket. Abajo está el estado que quedó guardado. Desmarca piezas del estado (o cambia cómo se envía el historial al modelo) y mira qué preguntas de seguimiento deja de entender Pía y cuántos tokens cuesta cada turno.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/06-dialogo-sesion-y-memoria.html#06-lab-2

## Sesión y estado: qué se guarda, dónde, cuánto tiempo y cuándo expira

La **sesión** (*session*) es el registro de una conversación en curso: el estado del gestor, los espacios, la pila y los contadores. Se guarda fuera del programa del bot, en un almacén rápido, para que cualquier servidor pueda atender el siguiente mensaje de Laura aunque el anterior lo haya atendido otro. Suele ser un **almacén clave-valor** (*key-value store*) en memoria, como Redis o Valkey, entre otras opciones del mercado, donde la clave identifica la conversación y el valor es el estado.

La sesión de Laura, en el momento en que pregunta por el plan, se ve más o menos así:

```
clave: sesion:cliente:1001
{
  "canal_actual": "whatsapp",
  "identidad": {"verificada": true, "metodo": "otp_sms",
                "verificada_en": "2026-11-24T10:14:20Z"},
  "pila": [
    {"flujo": "consultar_planes", "paso": "mostrar_opciones"},
    {"flujo": "pagar_factura", "paso": "confirmar",
     "espacios": {"factura": "F-2207", "monto": 25.00}}
  ],
  "globales": {"servicio": "internet", "idioma": "es"},
  "intentos_fallidos": 0,
  "escalamiento": "ninguno",
  "ultimo_mensaje": "2026-11-24T10:16:02Z"
}
```

La pregunta difícil no es qué guardar, sino **por cuánto tiempo**. Cada pieza tiene su propio **tiempo de vida** (*TTL, time to live*), y al vencer se borra sola:

- **El estado de un flujo transaccional** (un pago, un cambio de datos) vence pronto, por ejemplo a los 15 minutos sin actividad. Si Laura vuelve una hora después y escribe «sí», ese «sí» no puede confirmar un pago que quedó en el aire: se descarta el flujo y, si hace falta, se verifica de nuevo.
- **La verificación de identidad** tiene su propia vigencia, fijada por la regla del capítulo 12, y no se extiende sola por seguir conversando.
- **El contexto de una consulta general** puede durar horas.
- **La conversación como registro** (la transcripción y la traza) no vence con la sesión: pasa al historial, con sus propias reglas de retención.

*Diagrama: **Cada pieza de la sesión vence a su ritmo.** El eje horizontal es el tiempo desde el último mensaje de Laura, de cero a 24 horas, en una escala que se estira al principio. Cada barra es una pieza de la sesión y termina cuando vence: el flujo de pago a los 15 minutos, la verificación de identidad a los 30, el contexto de la consulta a las 24 horas. Abajo, el historial y la traza no vencen con la sesión. La línea punteada marca el regreso de Laura una hora después: ve qué queda vivo en ese momento.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/06-dialogo-sesion-y-memoria.html#06-diagrama-3))

Dos detalles técnicos más. Si Laura escribe por WhatsApp y por la web a la vez, hay que decidir si son una sesión o dos; si la clave es el cliente verificado y no el canal, son una sola, y la conversación puede seguir de un canal a otro (capítulo 8). Y como los canales a veces entregan el mismo mensaje dos veces, cada cambio de estado debe resistir el duplicado: el mismo mensaje no puede avanzar el flujo dos pasos.

La web resuelve el mismo problema con las **cookies** (*cookies*): pequeños datos que el servidor le pide al navegador guardar, con una fecha de vencimiento. Mira cómo se fija esa vida útil.

### Práctica (en la terminal): Una sesión con fecha de vencimiento

Vas a pedirle a httpbin.org, un servicio público de pruebas, que te entregue una cookie de sesión como lo haría un widget de chat, una vez sin vencimiento y otra con 15 minutos de vida (`Max-Age=900`). La opción `-c -` le dice a curl que muestre las cookies que recibió.

```
# Windows (PowerShell)
curl.exe -s -o NUL -c - "https://httpbin.org/response-headers?Set-Cookie=sesion%3Dabc123"
curl.exe -s -o NUL -c - "https://httpbin.org/response-headers?Set-Cookie=sesion%3Dabc123%3B%20Max-Age%3D900"

# macOS y Linux
curl -s -o /dev/null -c - "https://httpbin.org/response-headers?Set-Cookie=sesion%3Dabc123"
curl -s -o /dev/null -c - "https://httpbin.org/response-headers?Set-Cookie=sesion%3Dabc123%3B%20Max-Age%3D900"
```

1. En la última línea de cada salida, busca la columna con un número justo antes de `sesion`.
2. Compara el número de la primera cookie con el de la segunda.
3. Ejecuta la segunda línea otra vez un minuto después y compara el número.

**Qué observar:** la primera cookie trae un `0`: es una cookie de sesión, que el navegador borra al cerrarse. La segunda trae un número grande: el momento exacto en que vence, contado en segundos. Si la vuelves a pedir un minuto después, el número crece unos 60: cada pedido renueva el plazo. Un bot hace lo mismo con cada pieza de su sesión, con un TTL distinto para el pago, la verificación y la consulta.

### Práctica (en el navegador): Mira la sesión de un sitio con las herramientas del navegador

Vas a ver dónde guarda un sitio web el estado de tu visita. Usa cualquier navegador de escritorio (Chrome, Edge o Firefox) y un sitio público que tenga un chat de atención o un carrito de compras; no necesitas iniciar sesión.

1. Abre el sitio y luego las herramientas de desarrollador (*DevTools*) con F12.
2. Ve a la pestaña «Application» (en Firefox, «Almacenamiento») y abre «Cookies» y «Local Storage».
3. Ordena las cookies por la columna «Expires / Max-Age» y busca cuáles dicen «Session» y cuáles tienen una fecha.
4. Si el sitio tiene un chat, ábrelo, escribe «hola» y vuelve a mirar: busca claves nuevas con palabras como `chat`, `session`, `conversation` o `visitor`.

**Qué observar:** cada sitio guarda poco en tu navegador y casi siempre un identificador, no la conversación: el estado completo vive en el servidor, como la sesión de Pía, y el navegador solo lleva la clave. Las cookies con fecha son memoria que sobrevive al cierre del navegador; las de sesión, no. Lo que veas depende del sitio y del navegador. Solo mira: no borres ni cambies nada.

## Memoria de corto y de largo plazo, y lo que nunca se debe recordar

La sesión es la **memoria de corto plazo** (*short-term memory*): lo que el bot recuerda mientras dura la conversación. La **memoria de largo plazo** (*long-term memory*) es lo que sobrevive entre conversaciones: que Laura prefiere que le escriban por WhatsApp, que la semana pasada reportó una falla, que siempre paga con enlace.

La memoria de largo plazo se arma con dos fuentes. La primera son los **sistemas de la empresa**: el CRM, la facturación y la mesa de ayuda ya guardan casi todo lo que importa, y se consultan en vivo. La segunda es un **resumen de cada conversación** al cerrarla (motivo, resultado, pendientes), que se guarda vinculado al cliente y se recupera la próxima vez. No se guarda la transcripción entera para alimentar al modelo: se guarda lo útil. Cómo se construyen esas capas de memoria por dentro está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

Lo importante aquí es la tercera columna de esta tabla:

| Se recuerda en la sesión | Se recuerda entre conversaciones | No se recuerda nunca |
|---|---|---|
| el flujo activo y la pila | preferencias de canal y de horario | números de tarjeta y códigos de seguridad |
| los espacios llenos (factura, servicio) | resumen de contactos anteriores | códigos de un solo uso y contraseñas |
| la verificación y su hora | casos abiertos (desde la mesa de ayuda) | datos de salud o de terceros que el cliente mencione de pasada |
| intentos fallidos | consentimientos dados, con fecha | opiniones del bot sobre el cliente («parece molesto») como dato permanente |

Lo que no se recuerda no se guarda ni en la sesión ni en el resumen, y en el registro de la conversación queda enmascarado (capítulo 12). La razón es doble: lo que no existe no se filtra, y una memoria que el cliente no espera resulta inquietante. Que Pía recuerde que Laura reportó una falla la semana pasada es servicio; que recuerde algo que Laura contó de pasada sobre su salud es una invasión.

> **Un caso real.** Un operador de servicios de la región que activa la memoria entre conversaciones suele empezar por algo modesto: al abrir una conversación, el bot consulta si el cliente tiene un ticket abierto o un pago reciente y lo menciona en el saludo («Veo que tienes un reporte abierto de ayer. ¿Escribes por eso?»). Ese solo dato, que sale de la mesa de ayuda y no de una memoria propia del bot, ahorra varios turnos en una parte grande de las conversaciones. Lo que no suele funcionar es lo contrario: que el bot «recuerde» detalles personales que nadie le pidió guardar.

## La traza de cada decisión

Cada vez que el gestor decide, deja una línea en la **traza** (*trace*): qué entendió, en qué estado estaba, qué acción eligió, con qué regla y en qué estado quedó. Es la caja negra del bot.

```
{"turno":5,"hora":"10:16:02","intencion":"consultar_planes","confianza":0.88,
 "estado_antes":"pagar_factura/confirmar","accion":"apilar_flujo",
 "regla":"digresion_permitida","estado_despues":"consultar_planes/mostrar_opciones",
 "version_flujo":"pago-v14"}
{"turno":6,"hora":"10:16:40","intencion":"retomar","confianza":0.91,
 "estado_antes":"consultar_planes/mostrar_opciones","accion":"desapilar_y_preguntar",
 "regla":"retomar_con_pregunta","estado_despues":"pagar_factura/confirmar",
 "version_flujo":"pago-v14"}
```

La traza sirve para tres cosas. Para **auditar**: si Laura reclama «el bot me cobró sin preguntarme», la traza muestra si hubo confirmación y en qué turno. Para **depurar**: si muchas conversaciones terminan en el mismo estado sin salida, la traza dice cuál y con qué intención llegaron. Y para **mejorar**: las conversaciones fallidas se encuentran buscando patrones en la traza (capítulo 14). Por eso lleva la versión del flujo: sin ella, no sabes si un error viene del flujo de ayer o del de hoy. Y por la misma razón que la memoria, la traza registra decisiones, no datos sensibles: el código de un solo uso aparece como «código válido», nunca con sus dígitos.

Lo que te llevas de este capítulo: **un estado explícito de la conversación, que sobrevive a interrupciones y deja traza de cada decisión.**

### Pruébate

- **¿Qué decide el gestor de diálogo y qué no hace?**
  Respuesta: Decide la siguiente acción con el estado de la conversación y lo que entendió la comprensión: preguntar, consultar, responder, abrir otro flujo o pasar a una persona. No entiende el lenguaje ni redacta.
- **¿Para qué sirve una pila de flujos activos?**
  Respuesta: Para manejar interrupciones: el flujo nuevo se pone encima, conversa y, al terminar, se saca; el de abajo retoma justo donde quedó.
- **Un modelo propone «crear enlace de pago» cuando el estado es `esperando_codigo`. ¿Qué debe pasar?**
  Respuesta: Se rechaza: el modelo solo puede elegir entre las acciones permitidas en el estado actual, y esa no lo es.
- **¿Por qué el flujo de pago vence a los 15 minutos aunque la conversación siga guardada?**
  Respuesta: Porque un «sí» que llega mucho después no puede confirmar un pago que quedó en el aire. El flujo transaccional se descarta y, si hace falta, se verifica de nuevo la identidad.
- **¿Qué diferencia hay entre datos globales de la sesión y datos locales de un flujo?**
  Respuesta: Los globales (cliente, verificación, canal, idioma) sobreviven a los cambios de flujo; los locales (la factura que se paga, la dirección del ticket) se limpian al cerrar el flujo para no contaminar el siguiente.
- **¿Por qué la traza guarda la versión del flujo y no guarda los dígitos del código de un solo uso?**
  Respuesta: La versión permite saber si un error viene del flujo de ayer o del de hoy. Los dígitos no se guardan porque la traza registra decisiones, no datos sensibles: basta con «código válido».

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Redis y por qué un almacén en memoria responde más rápido que una base de datos en disco?
   Pista: busca «Redis in-memory data store latency».
2. ¿Qué es el tiempo Unix (*epoch*) y por qué las computadoras cuentan el tiempo en segundos desde 1970?
   Pista: busca «Unix time 1 de enero de 1970».
3. ¿Qué es una correferencia en lingüística computacional y por qué «ella» o «esa» son difíciles para una máquina?
   Pista: busca «coreference resolution NLP».
4. ¿Qué dice la norma GDPR sobre la minimización de datos y la limitación del plazo de conservación?
   Pista: busca «GDPR artículo 5 minimización de datos».
5. ¿Qué es un autómata de pila y en qué se diferencia de un autómata finito?
   Pista: busca «pushdown automaton».

### Para saber más

- [Managing dialogs and the dialog stack, de Microsoft Bot Framework](https://learn.microsoft.com/en-us/azure/bot-service/bot-builder-concept-dialog) · cómo funciona una pila de diálogos en un marco real
- [Redis: EXPIRE](https://redis.io/docs/latest/commands/expire/) · el comando que pone tiempo de vida a una clave, la base de las sesiones que vencen
- [Using HTTP cookies, de MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) · cookies de sesión y permanentes, con Max-Age y Expires
