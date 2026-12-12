---
titulo: "El costo por conversación"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 13 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/13-costo-por-conversacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El costo por conversación

*Cada «Hola, ¿cuánto debo?» le cuesta dinero a Servicios Ejemplo: tokens del modelo, llamadas a sistemas, mensajes del canal y, a veces, una persona. Este capítulo desarma ese costo pieza por pieza, muestra cómo bajarlo sin empeorar el servicio y cómo evitar que un mal día se coma el presupuesto del mes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/13-costo-por-conversacion.html.

Cuando Pía era un bot de menús, su costo era casi fijo: un servidor y una licencia. Desde que entiende con un modelo de lenguaje, consulta sistemas y escribe por WhatsApp, **cada conversación tiene su propio costo**, y ese costo varía mucho: un «¿a qué hora abren?» cuesta una fracción de centavo, y una conversación de quince turnos sobre un cobro que termina con una persona cuesta cientos de veces más.

Este capítulo responde tres preguntas que el área de finanzas le va a hacer al equipo del bot: cuánto cuesta una conversación, de qué depende y cómo se evita una sorpresa a fin de mes. La comparación de plataformas a tres años (construir, comprar o combinar) quedó en el capítulo 5; aquí se mira el costo que crece con cada mensaje.

## Los componentes del costo

> **Imagínalo así.** Piensa en un taxi. Pagas un banderazo al subir, un tanto por kilómetro, un tanto por minuto de espera y, si cruzas un peaje, el peaje. Dos viajes con la misma distancia pueden costar distinto si uno se quedó en un trancón. La conversación con un bot se cobra igual: unas piezas fijas por turno, otras que crecen con lo largo de la conversación y algunos peajes que paga solo quien pasa por ellos.

Los modelos de lenguaje no cobran por palabra sino por **token** (*token*): un pedazo de texto, que puede ser una palabra corta, parte de una palabra larga o un signo. Como referencia, mil tokens son unas 700 a 750 palabras en inglés y algo menos en español, que se parte en más pedazos. El proveedor cobra por separado los **tokens de entrada** (*input tokens*), todo lo que se le envía al modelo, y los **tokens de salida** (*output tokens*), lo que el modelo escribe, que suelen costar varias veces más.

La pieza que más sorprende es que **la entrada de cada turno no es solo el mensaje del cliente**. En cada turno, Pía le envía al modelo todo esto:

| Pieza de la entrada | Qué es | Tokens típicos por turno |
|---|---|---|
| Instrucciones del sistema | papel, tono, límites, reglas (capítulo 3) | 1.000 a 3.000 |
| Definiciones de herramientas | las funciones que puede proponer y sus parámetros (capítulo 5) | 300 a 1.500 |
| Historial | los turnos anteriores de la conversación (capítulo 6) | crece con cada turno |
| Fragmentos recuperados | los artículos de la base de conocimiento (capítulo 7) | 0 a 2.000 |
| Mensaje del cliente | «¿y por qué subió este mes?» | 10 a 60 |

El mensaje de Laura es lo más pequeño de la lista. Y como el historial se vuelve a enviar en cada turno, una conversación de diez turnos no cuesta diez veces un turno: cuesta bastante más, porque el turno diez arrastra los nueve anteriores.

*Diagrama: **Lo que viaja al modelo en cada turno.** Cada barra es un turno de la conversación de Laura sobre su factura, del primero al octavo, y su largo es el número de tokens de entrada. Los colores separan las piezas: instrucciones y herramientas (iguales en todos los turnos), fragmentos de la base de conocimiento, historial y, al final, el mensaje de Laura, casi invisible. El historial completo hace crecer cada barra; la columna de la derecha repite la conversación con el historial resumido a partir del cuarto turno. Fíjate en qué pieza es la más grande en todos los turnos: no es el historial ni el mensaje, sino el prefijo fijo que se repite igual.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/13-costo-por-conversacion.html#13-diagrama-1))

Además del modelo principal hay otras piezas, más pequeñas pero que se suman:

- **Llamadas a herramientas** (*tool calls*). Cada consulta a la facturación o a la mesa de ayuda cuesta poco en infraestructura, pero agrega un turno del modelo: uno para proponer la llamada y otro para redactar con el resultado.
- **Modelo por turno.** No todos los turnos usan el mismo modelo; los precios de un modelo pequeño y uno grande pueden diferir veinte veces o más.
- **Embeddings** (*embeddings*, la representación numérica del texto que se usa para buscar en la base de conocimiento). Muy baratos por unidad, pero se calculan en cada búsqueda.
- **Moderación y guardrails** (capítulo 12). A veces gratuitos, a veces un modelo aparte que también se paga.
- **El canal y la verificación.** Los mensajes de WhatsApp que se cobran y los SMS con códigos de un solo uso.
- **La persona.** Cuando la conversación pasa a un agente, su tiempo es, por mucho, el componente más caro.

## Medir por conversación, no en promedio

El primer error es mirar la factura del proveedor del modelo una vez al mes y dividirla entre el número de conversaciones. El promedio esconde lo que importa: **el costo se concentra**. En casi cualquier bot, una minoría de conversaciones largas, con muchas herramientas y traspaso, se lleva una parte grande del gasto.

Para verlo hay que **atribuir el costo** (*cost attribution*): cada llamada al modelo, a una herramienta o al canal se registra con el identificador de la conversación, el canal, el flujo y el área. Con eso se puede responder lo que el promedio no responde:

| Flujo de Pía | Conversaciones al mes | Costo medio | Costo del 5 % más caro | Pasa a persona |
|---|---|---|---|---|
| Consultar deuda | 18.000 | US$ 0,02 | US$ 0,06 | 2 % |
| Enlace de pago | 9.000 | US$ 0,03 | US$ 0,09 | 3 % |
| Reportar falla | 7.000 | US$ 0,05 | US$ 0,22 | 12 % |
| Reclamo por un cobro | 1.500 | US$ 0,11 | US$ 0,40 | 55 % |

Las cifras son ilustrativas, pero la forma se repite: el reclamo por un cobro es pocas conversaciones, largas, con muchas vueltas, y más de la mitad termina con una persona. Mirar el costo **por flujo y por área** permite decidir con datos: quizá ese flujo conviene pasarlo antes a un agente, en vez de pagar ocho turnos de modelo que terminan igual en la bandeja.

Dos medidas completan la vista. La **mediana** (el costo de la conversación del medio) dice cuánto cuesta lo normal; el **percentil 95** (*p95*, el costo por debajo del cual queda el 95 % de las conversaciones) dice cuánto cuesta lo caro. Si el percentil 95 sube mientras la mediana sigue igual, algo está alargando unas pocas conversaciones: un bucle, un flujo roto o un abuso.

### Práctica (en el navegador): Cuenta los tokens de un turno de Pía

Vas a usar un **tokenizador** (*tokenizer*) público, una herramienta que parte un texto en tokens como lo hace un modelo. El Tokenizer Playground de Hugging Face es gratuito, sin registro, y corre en tu navegador (cualquier tokenizador público sirve; el número exacto cambia de un modelo a otro).

1. Abre el [Tokenizer Playground](https://huggingface.co/spaces/Xenova/the-tokenizer-playground) y espera a que cargue.
2. Escribe «Hola, ¿cuánto debo?» y anota el número de tokens.
3. Escribe ahora una instrucción del sistema de ejemplo, de tres o cuatro líneas: «Eres Pía, la asistente virtual de Servicios Ejemplo. Respondes con frases cortas, en español neutro, tuteando. Nunca escribes montos que no vengan de la facturación…». Anota los tokens.
4. Escribe la misma pregunta en inglés, «Hi, how much do I owe?», y compara.

**Qué observar:** el mensaje de Laura son pocos tokens; las instrucciones, muchas veces más, y se envían en cada turno. El español suele necesitar más tokens que el inglés para decir lo mismo, porque los tokenizadores se entrenaron con más texto en inglés: el mismo bot puede costar algo más en español. Multiplica las instrucciones por los turnos de una conversación y por las conversaciones del mes, y verás por qué recortarlas es la primera optimización.

## Optimizar instrucciones e historial

La regla es simple: **no enviar al modelo lo que no necesita en ese turno**. Cada token que no viaja es un ahorro en todas las conversaciones del mes.

- **Instrucciones más cortas y por estado.** Las instrucciones generales (quién es Pía, su tono, sus límites) van siempre; las de cada flujo (cómo explicar un recargo, qué preguntar en una falla) van solo cuando ese flujo está activo. Lo mismo con las herramientas: en el saludo, Pía no necesita la definición de `crear_enlace_pago`.
- **Historial con ventana o resumen.** En vez de enviar toda la conversación, se envían los últimos turnos completos y un **resumen** (*summary*) de los anteriores, que escribe un modelo pequeño o que arma el propio gestor de diálogo a partir del estado: «Clienta verificada, cuenta 1001, preguntó por F-2207, aceptó el enlace». El estado del capítulo 6 ya guarda lo importante: el modelo no necesita releer cada palabra.
- **No reenviar fragmentos viejos.** Si en el turno dos se recuperó el artículo de recargos, en el turno seis no hace falta volver a enviarlo, salvo que la pregunta vuelva al tema.
- **Limitar la salida.** Pía responde en frases cortas por diseño (capítulo 3); fijar un máximo de tokens de salida evita respuestas largas por accidente, que además son las más caras.

Ninguna de estas medidas es gratis: un resumen demasiado agresivo hace que Pía olvide algo que Laura dijo, y una instrucción recortada de más deja pasar un error de tono. Por eso cada optimización se prueba con la batería de conversaciones del capítulo 15 antes de salir.

## Un modelo según la tarea

No todos los turnos necesitan el modelo más capaz. Clasificar «¿cuánto debo?», extraer una fecha o resumir para el agente son tareas que un **modelo pequeño** (*small model*) hace bien y por una fracción del precio. Entender un reclamo enredado o redactar una explicación delicada del recargo pide un **modelo grande** (*large model*).

La estrategia es **enrutar por tarea** (*model routing*): un primer paso barato decide qué tipo de turno es y lo manda al modelo que corresponde. Muchos turnos de Pía ni siquiera necesitan un modelo: el saludo, el menú y las confirmaciones salen del flujo con reglas. Cómo se construye un enrutador entre modelos y cómo se evalúa que el pequeño no pierda calidad está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

*Diagrama: **El camino más barato que todavía responde bien.** El mensaje de Laura entra por la izquierda y pasa por tres puertas, de la más barata a la más cara. Primero, ¿lo resuelve el flujo con reglas (un botón, una confirmación)? Luego, ¿hay una respuesta en la caché de respuestas aprobadas? Después, un clasificador pequeño decide si el turno es simple (modelo pequeño) o difícil (modelo grande). Debajo de cada camino, el costo relativo por turno. Abajo, la caché de instrucciones: el prefijo fijo (instrucciones y herramientas) se cobra con descuento cuando se repite.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/13-costo-por-conversacion.html#13-diagrama-2))

## Caché de respuestas y de instrucciones

Hay dos cachés distintas, y conviene no confundirlas.

La **caché de respuestas** (*response cache*) guarda respuestas ya aprobadas para preguntas frecuentes que no dependen del cliente: «¿a qué hora abre la agencia del centro?», «¿qué necesito para trasladar el servicio?». Si la pregunta nueva es igual, o muy parecida según sus embeddings (**caché semántica**, *semantic cache*), se devuelve la respuesta guardada sin llamar al modelo. Dos reglas la hacen segura: **nunca se guarda en caché nada personal ni que cambie con una acción del cliente** (el saldo se consulta en vivo, capítulo 11), y cada respuesta guardada se invalida cuando cambia el artículo de la base de conocimiento del que salió (capítulo 7).

La **caché de instrucciones** (*prompt caching*) es un mecanismo del proveedor del modelo: si el comienzo de la entrada es idéntico al de una llamada reciente, esa parte se cobra con un descuento grande, a menudo de alrededor del 90 %, y se procesa más rápido. Para aprovecharla, la entrada se ordena de lo fijo a lo variable: primero instrucciones y herramientas (iguales para todos), después el historial y los fragmentos, y al final el mensaje. Cambiar una coma en las instrucciones invalida la caché de todos, así que las versiones de las instrucciones se publican con cuidado (capítulo 15).

> **Un caso real.** Un operador de servicios de la región que revisa por primera vez el costo por turno de su bot suele encontrar que las instrucciones del sistema crecieron sin control: cada área agregó sus párrafos, sus ejemplos y sus advertencias. La limpieza típica tiene tres pasos: separar las instrucciones generales de las de cada flujo, poner primero todo lo fijo para que la caché de instrucciones funcione y mover a la base de conocimiento lo que era contenido y no instrucción. El costo por conversación suele bajar de forma notable sin que los clientes noten diferencia, porque la respuesta no cambió: solo dejó de pagarse varias veces lo mismo.

Con todas las piezas sobre la mesa, puedes armar tu propia conversación y ver qué palanca mueve más el costo. Prueba primero el historial y la caché de instrucciones; después, la proporción de turnos que van al modelo pequeño.

> **Laboratorio interactivo: Calculadora de costo por conversación**
>
> Mueve los turnos por conversación, el tamaño de las instrucciones, el manejo del historial, los fragmentos recuperados, las herramientas, la proporción de turnos que van al modelo pequeño, la caché de instrucciones y la de respuestas. La barra muestra de qué está hecho el costo de una conversación, y abajo ves el costo de mil conversaciones. Al final, activa «Incluir las personas» y ajusta el traspaso y la resolución correcta: es el costo total por resolución de la última sección del capítulo.
>
> Precios ilustrativos, por millón de tokens: modelo grande US$ 3 de entrada y US$ 15 de salida; pequeño US$ 0,25 y US$ 1,25; con la caché de instrucciones, el prefijo fijo (instrucciones y 800 tokens de herramientas) se cobra al 15 % en promedio. Cada turno anterior suma 220 tokens de historial; cada fragmento, 350; cada respuesta, 120. Herramienta: una llamada extra al modelo más US$ 0,0005 de infraestructura. Plantilla de WhatsApp: US$ 0,02. Persona: US$ 3,50 por traspaso; cada pedido no resuelto genera un recontacto de US$ 1,50 en promedio.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/13-costo-por-conversacion.html#13-lab-1

## El costo del canal: WhatsApp y los SMS

El modelo no es el único que cobra por mensaje. Desde julio de 2025, WhatsApp Business Platform cobra **por mensaje entregado**, con una tarifa que depende de la categoría de la plantilla (marketing, utilidad o autenticación) y del país del cliente. Las respuestas dentro de la ventana de 24 horas, los mensajes de servicio, tienen sus propias reglas: según la tabla de Meta vigente al escribir este capítulo, desde octubre de 2026 cada número de la empresa tiene un tramo gratuito mensual de mensajes de servicio y, pasado ese tramo, se cobran. Las tarifas y las reglas cambian cada pocos trimestres, así que la cuenta se hace siempre con la tabla publicada por Meta, no de memoria. Las categorías y la ventana se explican en el capítulo 8.

Para Pía, eso se traduce en decisiones de diseño con precio:

- **Resolver dentro de la ventana.** Si Laura escribió hoy, el aviso de su ticket sale dentro de la ventana; si se espera a mañana, puede necesitar una plantilla pagada.
- **No avisar lo que no hace falta.** Los avisos proactivos del capítulo 11 se eligen por lo que le cambian al cliente; cada aviso de más es ruido y, fuera de la ventana, una plantilla cobrada.
- **El código de verificación por el canal más barato que sea seguro.** Un SMS internacional puede costar más que una plantilla de autenticación de WhatsApp en algunos países y menos en otros; además, el bombeo de SMS del capítulo 12 se paga aquí.
- **Los canales sin cobro por mensaje** (el widget web, Telegram) solo cuestan infraestructura, pero cada uno tiene su propio costo de operación.

### Práctica (en el navegador): Calcula el costo de canal de un mes de Pía

Vas a usar la página pública de precios de WhatsApp Business Platform y una hoja de cálculo (cualquiera: en línea o en tu computadora). La página está en inglés; el traductor del navegador sirve.

1. Abre [la página de precios de WhatsApp Business Platform](https://developers.facebook.com/docs/whatsapp/pricing) y busca la tabla de tarifas (*rate card*). Anota, para tu país o el más cercano, la tarifa de una plantilla de utilidad y una de autenticación.
2. Busca en la misma página qué mensajes no se cobran y si hay un tramo gratuito de mensajes de servicio. Anota la regla y desde qué fecha rige.
3. En la hoja, supón un mes de Pía: 30.000 conversaciones, 6.000 avisos de vencimiento fuera de la ventana (utilidad) y 4.000 códigos de verificación (autenticación). Calcula el costo de canal del mes y el costo de canal por conversación.
4. Cambia los avisos de vencimiento a 2.000 (porque la mitad se envía mientras la ventana sigue abierta) y compara.

**Qué observar:** el costo del canal depende mucho del país y de cuántos mensajes salen fuera de la ventana, y puede igualar o superar al del modelo en un bot con muchos avisos. Fíjate también en la fecha de cada regla: la tabla cambia, y un presupuesto hecho con la del año pasado puede quedarse corto. Por eso el costo de canal se recalcula cada vez que Meta publica una tabla nueva.

## Presupuestos, alertas y límites

Un costo que crece con cada mensaje puede dispararse por razones que nadie planeó: una avería masiva que triplica las conversaciones en una tarde, un flujo con un bucle que repite turnos, un ataque que abre miles de conversaciones falsas. La disciplina que lo controla tiene nombre en el mundo de la nube: **FinOps** (*Financial Operations*, la práctica de gestionar en conjunto el gasto variable de la tecnología entre finanzas, ingeniería y negocio). Para un bot se resume en tres capas:

1. **Presupuesto** (*budget*) por mes, por canal y por área, con la proyección diaria: si a mitad de mes ya se gastó el 70 %, el problema se ve el día 15, no el 31.
2. **Alertas** (*alerts*) en umbrales fijos, por ejemplo al 50 %, al 80 % y al 100 % del presupuesto, y también alertas por anomalía: el costo de la última hora es tres veces el de la misma hora de la semana pasada.
3. **Límites** (*limits*) automáticos, que actúan sin esperar a una persona: un máximo de turnos, de tokens y de llamadas a herramientas por conversación (si se supera, la conversación pasa a un agente, porque algo anda mal), un límite de uso por cliente (capítulo 12) y un plan de qué hacer si se llega al tope del mes.

Ese plan es una decisión de negocio, no técnica. **Apagar el bot** al llegar al tope es lo más simple y lo peor: los clientes se van al teléfono, que cuesta mucho más. Lo habitual es **degradar con elegancia** (*graceful degradation*): pasar los turnos a un modelo pequeño, o a un modo de menús con reglas que sigue resolviendo los pedidos de la primera ola (cuánto debo, enlace de pago, estado del ticket), y dejar el modelo grande solo para los traspasos.

*Diagrama: **Un mes de gasto con presupuesto, alertas y límite.** El eje horizontal son los días del mes y el vertical, el gasto acumulado. La línea punteada es el presupuesto repartido por días; la línea de color, el gasto real. El día 12, una avería masiva triplica las conversaciones y la curva se empina. Las marcas señalan las alertas del 50 % y del 80 %, y la del 100 %, donde Pía pasa al modo degradado en lugar de apagarse. A la derecha, qué hace cada umbral; abajo, qué sigue funcionando en cada modo y qué deja de hacer.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/13-costo-por-conversacion.html#13-diagrama-3))

> **Laboratorio interactivo: Presupuesto en vivo**
>
> Avanza el mes día por día (o con «Reproducir») y mira cómo crece el gasto contra el presupuesto. Provoca un pico de tráfico por una avería masiva o un ataque de conversaciones falsas, ajusta el presupuesto y elige qué hace Pía al llegar al tope: apagarse, pasar a un modelo pequeño o pasar a menús con reglas. Activa o desactiva el límite de uso por cliente. Abajo verás qué alertas saltaron y cuándo, cuánto se gastó y cuántos clientes terminaron llamando por teléfono.
>
> Supuestos del ejemplo: 1.500 conversaciones en día hábil y 1.000 en fin de semana, a US$ 0,065 cada una (modelo y canal). La avería triplica las conversaciones dos días y las alarga un 30 %. El ataque abre 9.000 conversaciones falsas al día durante dos días, a US$ 0,03 cada una; el límite por cliente frena el 95 %. En modo degradado: modelo pequeño US$ 0,015 por conversación y un 3 % más de traspasos; menús con reglas US$ 0,004 y un 10 % pasa a una persona; apagado, el 35 % llama por teléfono. Cada contacto humano cuesta US$ 3,50.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/13-costo-por-conversacion.html#13-lab-2

## El costo total por resolución correcta

Todo lo anterior mide el costo del bot. Pero la pregunta que importa al negocio es otra: **¿cuánto cuesta resolver bien un pedido?** Para responderla hay que sumar lo que el bot no paga directamente:

$$
\text{costo por resolución correcta} = \frac{\text{costo del bot} + \text{costo de los traspasos} + \text{costo de los recontactos}}{\text{conversaciones resueltas correctamente}}
$$

El costo de los traspasos es el tiempo de los agentes que reciben las conversaciones que el bot no cerró. El de los recontactos es el de los clientes que vuelven, por el bot o por el teléfono, porque el primer intento no los resolvió (capítulo 14). Y el denominador no son las conversaciones, sino las **resueltas correctamente**: un bot barato que no resuelve no es barato.

Esa cuenta cambia decisiones. Un modelo más caro que resuelve más a la primera puede bajar el costo por resolución, porque evita traspasos de varios dólares cada uno. Y al revés: un bot que se ahorra centavos de modelo pero deja a la mitad de los clientes en un callejón sin salida cuesta más que no tener bot. Vuelve a la calculadora de este capítulo, activa «Incluir las personas» y compruébalo: baja la resolución correcta cinco puntos y mira cuánto sube el costo por resolución, aunque el costo del bot no cambie.

> **En la práctica.** **Jetblack, de Walmart, 2018-2020.** Walmart lanzó Jetblack, un servicio de compras por mensajes de texto para clientes de altos ingresos de Nueva York: el cliente escribía lo que necesitaba y el servicio lo compraba y lo entregaba. Detrás de la conversación había tecnología, pero sobre todo personas que atendían y resolvían los pedidos. El servicio tenía una cuota mensual alta y aun así no logró un costo por pedido sostenible; Walmart lo cerró a comienzos de 2020, tras intentar sin éxito encontrarle socios. La lección para un bot es el costo total por resolución: una conversación que parece automática pero que, en la práctica, resuelve una persona, cuesta lo que cuesta esa persona, y esa cuenta hay que hacerla antes de escalar, no después.

Lo que te llevas de este capítulo: **costo medido por conversación y por resolución, con un modelo según la tarea y un presupuesto que avisa.**

### Pruébate

- **¿Por qué el turno diez de una conversación cuesta más que el primero, si el cliente escribió lo mismo de largo?**
  Respuesta: Porque en cada turno se reenvía el historial: el turno diez lleva los nueve anteriores, además de las instrucciones, las herramientas y los fragmentos. La entrada crece con cada turno.
- **¿Qué pieza de la entrada suele ser más grande que el mensaje del cliente, y cómo se reduce?**
  Respuesta: Las instrucciones del sistema y las definiciones de herramientas. Se reducen separando las generales de las de cada flujo, enviando solo las herramientas del estado actual y ordenando lo fijo al principio para aprovechar la caché de instrucciones.
- **¿Por qué no basta con el costo promedio por conversación?**
  Respuesta: Porque el costo se concentra en pocas conversaciones largas o con traspaso. Hay que atribuirlo por conversación, canal, flujo y área, y mirar la mediana y el percentil 95.
- **¿Qué nunca debe guardarse en la caché de respuestas?**
  Respuesta: Nada personal ni que cambie con una acción del cliente, como el saldo o el estado de un ticket. Esos datos se consultan en vivo.
- **Al llegar al tope del presupuesto, ¿por qué no conviene apagar el bot?**
  Respuesta: Porque los clientes se van al teléfono o a otro canal más caro. Es mejor degradar: pasar a un modelo pequeño o a menús con reglas que siguen resolviendo los pedidos frecuentes.
- **¿Por qué un modelo más caro puede bajar el costo por resolución correcta?**
  Respuesta: Porque si resuelve más pedidos a la primera, evita traspasos a personas y recontactos, que cuestan mucho más que la diferencia de precio del modelo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué algoritmo usan muchos tokenizadores para partir el texto (BPE, *byte pair encoding*) y por qué las palabras frecuentes quedan en un solo token?
   Pista: busca «byte pair encoding tokenización».
2. ¿Qué es el costo marginal y en qué se diferencia del costo promedio cuando se decide atender un cliente más?
   Pista: busca «costo marginal frente a costo medio».
3. ¿Qué es la ley de Pareto y por qué aparece tan seguido en la distribución de costos y de contactos?
   Pista: busca «principio de Pareto 80/20 distribución de cola larga».
4. ¿Qué es la elasticidad de la demanda y cómo podría cambiar el volumen de conversaciones si el bot resuelve más rápido?
   Pista: busca «paradoja de Jevons» y «demanda inducida».
5. ¿Qué son los modelos destilados y cómo se entrena un modelo pequeño a partir de uno grande?
   Pista: busca «knowledge distillation».

### Para saber más

- [Precios de WhatsApp Business Platform](https://developers.facebook.com/docs/whatsapp/pricing) · las categorías, las tarifas por país y los mensajes que no se cobran
- [Caché de instrucciones en la API de Anthropic](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) · un ejemplo del mercado de cómo se cobra el prefijo repetido
- [Caché de instrucciones en la API de OpenAI](https://platform.openai.com/docs/guides/prompt-caching) · otro proveedor, con reglas parecidas
- [Qué es FinOps](https://www.finops.org/introduction/what-is-finops/) · la práctica de gestionar el gasto variable de la tecnología
- [Jetblack](https://en.wikipedia.org/wiki/Jetblack) · el servicio de compras por mensajes que no logró un costo sostenible
