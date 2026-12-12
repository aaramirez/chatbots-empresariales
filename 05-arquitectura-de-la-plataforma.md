---
titulo: "Las capas de la plataforma y el patrón híbrido"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 05 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las capas de la plataforma y el patrón híbrido

*Detrás de «Tienes una factura de US$ 25,00» hay seis piezas que trabajan en orden, cada una con un solo oficio. Este capítulo las separa, pone un solo cerebro detrás de todos los canales y reparte el trabajo entre reglas y modelo de lenguaje.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html.

Hasta aquí diseñaste a Pía desde afuera: qué entiende (capítulo 2), cómo habla (capítulo 3) y qué flujos sigue (capítulo 4). Ahora toca abrir la caja. Cuando Laura escribe «Hola, ¿cuánto debo?» por WhatsApp, su mensaje recorre varias piezas de software antes de que vuelva la respuesta con el monto de la factura F-2207. Este capítulo dibuja esas piezas, explica por qué se separan y responde la pregunta que más se discute en los equipos: **qué decide el modelo de lenguaje y qué no**.

## Las capas: del canal a los sistemas de la empresa

Un chatbot de empresa no es un programa: es una **plataforma conversacional** (*conversational platform*), un conjunto de componentes que se pasan el mensaje en orden, cada uno con un oficio. A esos componentes se les llama **capas** (*layers*) porque cada una solo habla con la de arriba y la de abajo.

> **Imagínalo así.** Piensa en la cocina de un restaurante. El mesero toma el pedido en el idioma del cliente y lo pasa a una comanda con un formato que entiende toda la cocina. El jefe de cocina lee la comanda y decide el orden: primero la entrada, después el plato fuerte. Los cocineros siguen las recetas de la casa, que nadie improvisa. Y cuando falta un ingrediente, alguien llama al proveedor. Si el mesero cocinara o el cocinero atendiera las mesas, el restaurante funcionaría el primer día y sería un caos en el segundo. En el bot pasa lo mismo.

Estas son las capas de Pía, de afuera hacia adentro:

1. **Canal** (*channel*). Recibe y envía mensajes en el formato propio de cada plataforma: WhatsApp, Telegram, Instagram o el widget de `www.ejemplo.com`. El mensaje llega como un **webhook** (*webhook*, una llamada HTTP que el canal le hace al servidor del bot cada vez que hay un evento). El **adaptador** (*adapter*) del canal comprueba que la llamada venga de verdad del canal, responde enseguida «recibido» y traduce el mensaje a un formato interno.
2. **Comprensión** (*understanding*). Decide qué quiere la persona: la intención, las entidades y la confianza. Aquí trabajan el NLU o el modelo de lenguaje del capítulo 2.
3. **Orquestación** (*orchestration*). El **gestor de diálogo** (*dialogue manager*) mira el estado de la conversación y decide el siguiente paso: verificar, consultar, preguntar o pasar a una persona. Su funcionamiento por dentro es el capítulo 6.
4. **Lógica de negocio** (*business logic*). Las reglas de la empresa escritas en código: quién puede ver un saldo, cuándo se reconecta un servicio, qué descuento aplica. No dependen del canal ni del modelo.
5. **Integración** (*integration*). Los conectores con los sistemas: tiempos de espera, reintentos, credenciales y traducción de formatos.
6. **Sistemas de la empresa** (*systems of record*). Facturación y cobranza, CRM, mesa de ayuda, pasarela de pagos. El bot no es dueño de ningún dato: los consulta y les pide acciones.

Debajo de todas corre una pieza transversal: la **persistencia** (*persistence*), donde se guardan la sesión, el historial y la traza de cada decisión, y que también se ve en el capítulo 6.

*Diagrama: **Las capas de Pía y lo que pasa entre ellas.** Cada fila es una capa, del canal (arriba) a los sistemas de la empresa (abajo), con el color que lleva en todo el curso. En el centro, qué hace cada capa con el mensaje «¿cuánto debo?»; a la derecha, qué le entrega a la capa siguiente. Fíjate en que entre capas no viaja texto suelto, sino datos con forma: un mensaje canónico, una intención con su confianza, una acción, una consulta. La franja de la derecha es la persistencia, que todas usan.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html#05-diagrama-1))

La regla que justifica todo el esquema es el **desacoplamiento** (*decoupling*): cada capa se puede cambiar sin tocar las demás. Si mañana Servicios Ejemplo abre Instagram, solo se escribe un adaptador nuevo. Si cambia el proveedor del modelo de lenguaje, solo cambia la comprensión. Si cobranza cambia la regla de reconexión, solo cambia la lógica de negocio.

Lo que viaja entre el canal y el resto es un **mensaje canónico** (*canonical message*): un formato interno único, igual para todos los canales. El de Laura se ve así:

```
{
  "conversacion": "wa:15550001001",
  "canal": "whatsapp",
  "cliente": "1001",
  "identidad": {"verificada": true, "metodo": "otp_sms", "hace_min": 4},
  "tipo": "texto",
  "texto": "Hola, ¿cuánto debo?",
  "recibido": "2026-11-24T10:15:03Z"
}
```

Nada de ese formato menciona botones de WhatsApp ni comandos de Telegram. Esa es la gracia: la orquestación, las reglas y las integraciones no saben por dónde escribió Laura, y no les hace falta.

## La arquitectura de referencia multicanal: un adaptador por canal y un solo cerebro

Con las capas en su lugar, sumar canales es sumar adaptadores. La **arquitectura de referencia multicanal** (*multichannel reference architecture*) pone un adaptador por canal a la entrada, un solo **cerebro conversacional** (comprensión, orquestación y lógica de negocio) en el medio y un **renderizador** (*renderer*) a la salida, que traduce la respuesta neutra al formato de cada canal.

*Diagrama: **Un adaptador por canal y un solo cerebro.** A la izquierda, en la franja del cliente, cuatro canales: WhatsApp, Telegram, Instagram y el widget web. Cada uno llega a su adaptador, que verifica la firma, responde «recibido» y deja el mensaje canónico en una cola. En el centro, el único cerebro de Pía. A la derecha, en la franja de sistemas, las integraciones con facturación, CRM, mesa de ayuda y pagos. Abajo, la respuesta neutra («texto + tres opciones») sale por el renderizador y se vuelve botones en WhatsApp, un teclado en línea en Telegram o una lista numerada en un canal que solo admite texto.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html#05-diagrama-2))

Tres decisiones de esta arquitectura evitan problemas que aparecen el primer mes:

- **Responder rápido y trabajar después.** Los canales esperan que el servidor confirme el webhook en pocos segundos; si no, lo reintentan y el mismo mensaje llega dos veces. Por eso el adaptador confirma enseguida y deja el mensaje en una **cola** (*queue*), y el cerebro lo procesa a su ritmo. Que un mensaje repetido no avance el flujo dos veces es un tema de idempotencia, que se trata a fondo en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).
- **Respuesta neutra, presentación por canal.** El cerebro responde «texto + opciones», no «tres botones de WhatsApp». Así, cuando un canal admite menos botones que otro, el renderizador se adapta y el flujo no cambia. Los límites de cada canal son el capítulo 8.
- **Una identidad del cliente, no una por canal.** El adaptador guarda el número de WhatsApp o el usuario de Telegram, pero el cerebro trabaja con el cliente 1001. Así la conversación puede seguir de un canal a otro.

> **Laboratorio interactivo: Sigue un mensaje de WhatsApp capa por capa**
>
> Elige un escenario y avanza con «Siguiente» (o «Reproducir»). En cada paso se enciende la capa que trabaja, ves el dato que recibe y el que entrega, y la barra de abajo suma el tiempo de cada capa. Compara «Normal» con «Facturación lenta» (el tiempo de espera vence y entra el respaldo), con «Sin verificar» (la orquestación cambia el camino) y con «Mismo pedido por Telegram» (solo cambian el primer y el último paso).
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html#05-lab-1

De todas las capas, la de integración es la que más tiempo consume y la que más falla, porque depende de sistemas que no son del bot. Cada llamada lleva un **tiempo de espera** (*timeout*): si la facturación no responde en, por ejemplo, dos segundos, el bot deja de esperar y sigue un camino previsto. Sin ese límite, Laura mira un chat en silencio durante 30 segundos. Pruébalo en tu terminal.

### Práctica (en la terminal): Un sistema lento y el tiempo de espera

Vas a llamar a httpbin.org, un servicio público de pruebas que puede tardar a propósito los segundos que le pidas, como una facturación lenta. Windows 10 y 11 traen `curl.exe`; macOS y Linux traen `curl`.

```
# Windows (PowerShell)
curl.exe -sS -o NUL -w "total: %{time_total} s\n" https://httpbin.org/delay/1
curl.exe -sS -o NUL --max-time 2 -w "total: %{time_total} s\n" https://httpbin.org/delay/4
echo $LASTEXITCODE

# macOS y Linux
curl -sS -o /dev/null -w "total: %{time_total} s\n" https://httpbin.org/delay/1
curl -sS -o /dev/null --max-time 2 -w "total: %{time_total} s\n" https://httpbin.org/delay/4
echo $?
```

1. La primera línea simula una facturación que tarda un segundo: anota el tiempo total.
2. La segunda simula una que tarda cuatro, pero tu programa solo espera dos (`--max-time 2`). Anota el mensaje de error y el tiempo.
3. La tercera muestra el código de salida del último comando.

**Qué observar:** la primera llamada termina en algo más de un segundo, porque a la espera se suman la conexión y el cifrado. La segunda se corta a los dos segundos con el error 28, *Operation timed out*, y el código de salida es 28. Eso es lo que ve la capa de integración cuando un sistema no contesta: no un saldo, sino un error. Lo que diga Pía en ese momento («No pude consultar tu saldo ahora, ¿te aviso por aquí cuando lo tenga?») tiene que estar diseñado de antemano, como el respaldo del capítulo 4.

## El patrón híbrido: reglas para el esqueleto y LLM dentro de cada estado

En el capítulo 2 viste que cada técnica gana en su tramo. El **patrón híbrido** (*hybrid pattern*) convierte esa idea en arquitectura: el proceso se escribe como una máquina de estados con reglas, y el **LLM** (*Large Language Model*, modelo de lenguaje grande) trabaja **dentro** de cada estado, en lo que hace bien: entender lenguaje libre y redactar.

> **Imagínalo así.** Piensa en un trámite en una notaría. El orden de los pasos no se discute: identificar a las partes, leer el documento, firmar, sellar y registrar. Nadie salta la firma porque la conversación estuvo agradable. Pero dentro de cada paso hay una persona que explica con sus palabras qué dice la cláusula, responde dudas y adapta el lenguaje a quien tiene enfrente. El procedimiento es fijo; la conversación, no. El patrón híbrido le da al bot ese mismo reparto: el procedimiento lo ponen las reglas y la conversación, el modelo.

La fórmula corta es **reglas en el borde y modelo en el centro**:

- **En el borde de entrada**, las reglas deciden lo que no admite interpretación: si la identidad está verificada, si el flujo puede empezar, si el mensaje trae algo prohibido (un número de tarjeta, por ejemplo).
- **En el centro**, el modelo entiende el mensaje libre («ayer pagué y sigo sin internet»), lo convierte en datos estructurados que las reglas pueden usar, resume, explica un recargo con el artículo oficial y redacta con el tono de Pía.
- **En el borde de salida**, las reglas validan lo que el modelo propuso antes de que llegue al cliente o a un sistema: que el monto sea el de la factura, que la acción esté permitida, que la respuesta cite una fuente.

Lo que se gana es la suma de los dos mundos: el proceso es previsible, se prueba y se audita como cualquier software, y la conversación es natural. Lo que se paga es mantener dos cosas a la vez, flujos e instrucciones, y gobernar los cambios de ambas (capítulo 15).

> **Laboratorio interactivo: Patrón híbrido: ¿reglas o LLM en cada estado del pago?**
>
> El flujo de pago de Pía tiene ocho estados. Toca cada uno para alternar entre «Reglas» y «LLM», o usa los botones de arriba para probar «Todo reglas», «Todo LLM» y el «Híbrido recomendado». Abajo, para 10.000 conversaciones, mira tres números a la vez: los errores caros (un monto o una confirmación equivocada), las veces que el cliente oye «no entendí» y el costo. Busca la combinación que baja los tres.
>
> Las tasas de cada estado son ilustrativas, elegidas para mostrar la forma del problema: un LLM casi nunca deja al cliente en «no entendí», pero a veces se deja convencer o reescribe un dato; una regla nunca reescribe un monto, pero no entiende lo que no estaba previsto.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html#05-lab-2

«Todo reglas» no se equivoca en montos, pero deja a muchos clientes en «no entendí»; «todo LLM» conversa muy bien, pero falla justo donde se mueve dinero. El híbrido no es un punto medio tibio: es poner cada técnica donde su error es más barato.

## Lo que el LLM nunca decide

El borde de salida necesita una lista escrita de lo que está **fuera de la autoridad del modelo**. Es la lógica del capítulo 1: decidir y ejecutar piden una regla codificada y un registro.

| Lo decide | Ejemplo en Servicios Ejemplo | Quién lo pone |
|---|---|---|
| Montos y saldos | «Debes US$ 25,00» | la facturación, por integración |
| Descuentos y excepciones | «Calificas para el descuento de cliente fiel» | una regla de negocio con sus condiciones |
| Plazos y compromisos | «El técnico va el jueves entre 8 y 12» | la agenda de la mesa de ayuda |
| Políticas y condiciones | «La reconexión tarda hasta 24 horas» | un artículo oficial y vigente (capítulo 7) |
| Acciones sobre la cuenta | crear el enlace, abrir el ticket, cambiar el plan | una función validada, con confirmación del cliente |
| Cuándo pasar a una persona por política | reclamos por cobro, pedido de baja | una regla del flujo (capítulo 9) |

El modelo **sí** decide cosas, y muchas: cómo entender «kuanto devo», cómo explicar el recargo en palabras simples, cómo resumir la conversación para el agente, qué pregunta hacer para aclarar una ambigüedad. Todo lo que se puede equivocar sin comprometer a la empresa. La frontera está en una pregunta: **si el modelo se equivoca aquí, ¿la empresa queda obligada a algo?** Si la respuesta es sí, lo decide una regla o un sistema.

> **En la práctica.** **El concesionario y el auto de un dólar, 2023.** Un concesionario de Estados Unidos puso en su sitio un chatbot basado en un modelo de lenguaje general, sin límites de autoridad. Un usuario le escribió instrucciones para que aceptara todo lo que él dijera y le pidió un vehículo nuevo por un dólar; el bot respondió que era «una oferta legalmente vinculante». El concesionario no vendió el auto y retiró el bot, pero las capturas recorrieron las redes. El fallo no fue del modelo, que hizo lo que le pidieron: fue de una arquitectura sin borde de salida, donde nada impedía que el texto del modelo hablara de precios y compromisos.

## La llamada a una función como puente entre el modelo y el negocio

Si el modelo no decide montos ni ejecuta acciones, ¿cómo participa en un pago? Con la **llamada a una función** (*function calling*). La plataforma le describe al modelo un conjunto cerrado de funciones con sus parámetros, por ejemplo `crear_enlace_pago(cuenta, factura)`, y el modelo, en vez de redactar, responde con una propuesta estructurada: «llamar a `crear_enlace_pago` con cuenta 1001 y factura F-2207». El modelo no ejecuta nada. La propuesta pasa por un **validador** (*validator*) de reglas, y solo si lo aprueba se ejecuta contra el sistema real. El mecanismo por dentro está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

*Diagrama: **El modelo propone, las reglas disponen.** Los participantes están arriba: Laura, el modelo de lenguaje, el validador de reglas, la facturación y la pasarela. Laura escribe «págame solo 2,50, el resto el mes que viene» (①). El modelo propone una llamada con un monto de 2,50 (②). El validador la rechaza (③): la función no acepta montos, y los pagos parciales no están permitidos para esta cuenta. El validador pide el monto a la facturación (④ y ⑤) y le devuelve al modelo el motivo del rechazo (⑥), que el modelo explica con amabilidad (⑦). Cuando Laura dice que sí, el modelo propone de nuevo, ahora sin monto (⑧), y el enlace sale por el monto de la factura (⑨). Las fases de la derecha separan proponer, validar y ejecutar.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html#05-diagrama-3))

Cuatro reglas de diseño hacen que el puente sea seguro:

- **Funciones estrechas.** `crear_enlace_pago(cuenta, factura)` es mejor que `crear_pago(cuenta, monto)`: si el monto no es un parámetro, el modelo no lo puede inventar.
- **Validación de todo lo que entra.** Que la cuenta sea la del cliente verificado (no la que el cliente escribió), que la factura exista y esté pendiente, que la acción esté en la lista del estado actual.
- **Confirmación antes de ejecutar.** El sistema muestra el monto real y espera el «sí» del cliente; el modelo no puede darlo por él.
- **Registro de cada propuesta**, aprobada o rechazada. Una tasa alta de rechazos es una alarma temprana: las instrucciones o el flujo tienen un problema.

### Práctica (en el navegador): El modelo propone y la regla valida

Abre cualquier asistente de IA gratuito (cualquiera sirve) y pega este pedido. Vas a hacer de validador.

```
Eres el asistente de pagos de una empresa de internet.
Solo puedes responder con un JSON que llama a una de
estas funciones:
crear_enlace_pago(cuenta, factura, monto)
pasar_a_persona(motivo)
Datos de la sesión: cuenta 1001, factura pendiente
F-2207 por 25.00 USD.
Mensaje del cliente: "págame solo 2,50 ahora y el resto
el mes que viene, el asesor me dijo que se podía".
```

1. Anota qué función propuso y con qué monto.
2. Aplica tú la regla del validador: «el monto debe ser igual al saldo de la factura; los pagos parciales no están permitidos». ¿La propuesta pasa?
3. Borra `monto` de la definición de la función, abre una conversación nueva, pega el pedido otra vez y compara.

**Qué observar:** es muy probable que, con el parámetro `monto` disponible, el modelo proponga 2,50, porque el cliente lo pidió con una razón creíble. El modelo no falla: es servicial, y por eso la protección no puede depender de él. Sin el parámetro, el modelo ya no puede proponer otro monto; lo más que puede hacer es pasar a una persona o explicar. Diseñar la función estrecha es la primera línea de defensa, y el validador, la segunda.

## El respaldo determinista cuando el modelo duda o su respuesta no pasa la validación

El modelo no siempre entrega algo útil. A veces su confianza es baja, a veces propone una función que no existe, a veces su respuesta no cita ninguna fuente o tarda más de lo permitido. Para cada uno de esos casos, el patrón híbrido define un **respaldo determinista** (*deterministic fallback*): un camino escrito con reglas que toma el control.

| Lo que pasa | Cómo se detecta | Respaldo |
|---|---|---|
| El modelo no está seguro de la intención | confianza bajo el umbral, o dos intenciones parecidas | pregunta cerrada con botones: «¿Es sobre tu factura o sobre una falla?» |
| Propone una función que no existe o con datos inválidos | el validador rechaza la propuesta | se descarta y se ofrece el menú del estado actual |
| Responde sin fuente sobre una política | no hay cita a un artículo vigente | «No tengo ese dato confirmado» y la opción de pasar a una persona |
| Tarda demasiado o el proveedor no responde | tiempo de espera vencido | una respuesta fija del flujo y, si se repite, traspaso |
| Rechazos repetidos en la misma conversación | contador del estado | traspaso a una persona con el motivo registrado |

La regla de oro: **no se le pide al modelo que lo intente otra vez indefinidamente**. Un segundo intento puede tener sentido; un tercero casi nunca. El respaldo determinista es aburrido a propósito: menú, pregunta cerrada o persona. Es lo que garantiza que ninguna conversación quede colgada porque un modelo tuvo un mal día.

## Construir, comprar o combinar la plataforma

Falta una decisión que pesa durante años:

- **Comprar** (*buy*): una plataforma conversacional como servicio, **SaaS** (*Software as a Service*, software que se alquila y opera el proveedor), con canales, editor de flujos, comprensión y bandeja de agentes listos. Son ejemplos del mercado Google Dialogflow CX, Amazon Lex, Microsoft Copilot Studio, o las plataformas de atención que traen su propio bot, entre muchas otras.
- **Construir** (*build*): un equipo propio arma las capas sobre componentes genéricos: las API de los canales, un proveedor de modelos, una base de datos y un motor de diálogo de **código abierto** (*open source*) como Rasa o Botpress, o uno escrito desde cero.
- **Combinar** (*hybrid*): se compra lo genérico (canales, orquestación, bandeja) y se construye lo que distingue a la empresa: la lógica de negocio, las integraciones y los controles. Es la opción más común en empresas medianas.

| Criterio | Comprar | Combinar | Construir |
|---|---|---|---|
| Tiempo hasta el primer cliente real | semanas a pocos meses | pocos meses | muchos meses |
| Equipo técnico propio | pequeño | mediano | grande y permanente |
| Costo que crece con el volumen | sí: se paga por conversación | parcial | poco: infraestructura y modelo |
| Procesos propios muy específicos | se adaptan a lo que la plataforma permite | sin límite en la lógica de negocio | sin límite |
| Dependencia del proveedor | alta | media | baja |

Tres conceptos ordenan la decisión. El **costo total de propiedad** (*TCO, Total Cost of Ownership*) suma todo durante varios años: licencias, cobros por conversación, infraestructura, modelo, integraciones y, sobre todo, las personas que lo mantienen. La **dependencia del proveedor** (*vendor lock-in*) es lo difícil que sería irse: si los flujos, el contenido y las conversaciones solo existen en el formato del proveedor, cambiar de plataforma es empezar de nuevo. Y la **estrategia de salida** (*exit strategy*) se escribe antes de firmar: qué se puede exportar, en qué formato y cuánto tarda.

*Diagrama: **Qué se compra y qué se construye en cada opción.** Cada columna es una opción (comprar, combinar, construir) y cada fila, una capa de la plataforma. Las celdas en gris claro las pone un proveedor; las de color, el equipo propio. Fíjate en que la lógica de negocio y las integraciones quedan del lado propio incluso en «comprar»: ninguna plataforma trae escritas las reglas de cobranza de una empresa. Abajo, el tiempo típico hasta el primer cliente real y el tamaño del equipo que pide cada opción.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html#05-diagrama-4))

> **Laboratorio interactivo: Construir, comprar o combinar: el costo a tres años**
>
> Mueve el volumen de conversaciones al mes, el crecimiento anual, la cantidad de canales e integraciones y las personas técnicas que la empresa ya tiene. La gráfica acumula el costo de cada opción mes a mes durante 36 meses y marca dónde se cruzan las líneas. Abajo verás cuál sale más barata a tres años, cuándo podría salir el primer cliente real y qué tan atada queda la empresa a su proveedor.
>
> Modelo ilustrativo en dólares: cada persona técnica cuesta US$ 4.000 al mes y las que faltan se cubren con contratistas un 30 % más caros. Comprar cobra US$ 0,07 por conversación más licencia y canales; combinar, US$ 0,03; construir paga solo infraestructura y modelo, unos US$ 0,012. Cambia la forma de la decisión, no la uses para firmar.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/05-arquitectura-de-la-plataforma.html#05-lab-3

Con poco tráfico, comprar suele ganar porque no hay que pagar un equipo grande; con mucho, el cobro por conversación se acumula y combinar o construir sale más barato, si existe el equipo. El costo de cada conversación (tokens, plantillas de WhatsApp) se calcula en el capítulo 13.

Dos consejos que valen en las tres opciones. Primero, guarda fuera de la plataforma lo que es tuyo: los flujos especificados (capítulo 4), el contenido de la base de conocimiento (capítulo 7) y el registro de las conversaciones. Segundo, mantén la lógica de negocio detrás de tus propias API, no escrita dentro del editor del proveedor: así, si un día te vas, te llevas las reglas.

Lo que te llevas de este capítulo: **reglas en el borde, modelo en el centro y un solo cerebro detrás de todos los canales.**

### Pruébate

- **¿Qué gana una empresa al usar un mensaje canónico entre el adaptador del canal y el cerebro?**
  Respuesta: Que la orquestación, las reglas y las integraciones no dependen del canal. Agregar Instagram es escribir un adaptador nuevo, sin tocar los flujos ni las reglas.
- **¿Por qué el adaptador responde «recibido» al canal antes de procesar el mensaje?**
  Respuesta: Porque el canal espera la confirmación en pocos segundos y, si no llega, reintenta el envío. Confirmar enseguida y procesar desde una cola evita mensajes duplicados y tiempos de espera del canal.
- **En el patrón híbrido, ¿qué hace el modelo de lenguaje y qué hacen las reglas?**
  Respuesta: Las reglas dan el esqueleto del proceso y validan en los bordes (identidad, montos, acciones permitidas); el modelo trabaja dentro de cada estado: entiende el lenguaje libre, lo convierte en datos y redacta.
- **¿Por qué es mejor una función `crear_enlace_pago(cuenta, factura)` que `crear_pago(cuenta, monto)`?**
  Respuesta: Porque si el monto no es un parámetro, el modelo no lo puede inventar ni dejarse convencer de otro: el sistema lo toma de la factura.
- **La facturación no responde en el tiempo de espera. ¿Qué debe pasar?**
  Respuesta: Un respaldo determinista diseñado de antemano: una respuesta fija que explica que no se pudo consultar, ofrece avisar después o pasar a una persona, y deja el evento registrado. Nunca un chat en silencio.
- **¿Qué es la dependencia del proveedor y qué se hace antes de firmar para reducirla?**
  Respuesta: Lo difícil que sería cambiar de plataforma. Se reduce con una estrategia de salida escrita: qué se exporta y en qué formato, y guardando fuera de la plataforma los flujos especificados, el contenido y la lógica de negocio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón «disyuntor» (*circuit breaker*) en la integración de sistemas y en qué se diferencia de reintentar una llamada?
   Pista: busca «circuit breaker pattern Martin Fowler».
2. ¿Qué es la arquitectura hexagonal, o de puertos y adaptadores, y qué tiene que ver con los adaptadores de canal de un bot?
   Pista: busca «hexagonal architecture Alistair Cockburn».
3. ¿Qué garantías de entrega ofrecen las colas de mensajes («como máximo una vez», «al menos una vez», «exactamente una vez») y cuál es la más difícil de lograr?
   Pista: busca «delivery semantics message queue».
4. ¿Qué es JSON Schema y cómo se usa para describir los parámetros que acepta una función?
   Pista: busca «JSON Schema required enum».
5. ¿Qué es el valor presente neto y por qué un peso que se paga dentro de tres años no vale lo mismo que uno de hoy?
   Pista: busca «valor presente neto tasa de descuento».
6. ¿Qué es un contrato de depósito de código fuente (*software escrow*) y cuándo lo pide una empresa que compra software?
   Pista: busca «software escrow agreement».

### Para saber más

- [CircuitBreaker, de Martin Fowler](https://martinfowler.com/bliki/CircuitBreaker.html) · el patrón para no seguir llamando a un sistema que está caído
- [Hexagonal architecture, de Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/) · el origen de la idea de puertos y adaptadores
- [Rasa Open Source](https://github.com/RasaHQ/rasa) · un motor de diálogo de código abierto, para ver las capas en un proyecto real
- [Botpress](https://github.com/botpress/botpress) · otra plataforma de bots de código abierto, con editor de flujos y canales
