---
titulo: "Cuatro formas de entender: reglas, NLU, LLM y agentes"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 02 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/02-tipos-de-bot.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cuatro formas de entender: reglas, NLU, LLM y agentes

*Un menú de botones, un clasificador de intenciones, un modelo de lenguaje y un agente que usa herramientas entienden al cliente de formas muy distintas. Ninguna es la mejor en todo: cada una gana algo y arriesga algo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/02-tipos-de-bot.html.

Laura escribe a Pía, la asistente virtual de Servicios Ejemplo: «ayer pagué y sigo sin internet, ¿qué pasa?». Para responder bien, el bot tiene que hacer dos cosas antes de hablar: **entender** qué quiere ella y **decidir** qué hacer con eso. En el capítulo 1 viste que esa tarea la hace la capa de comprensión, junto con la orquestación. Este capítulo abre esas capas y muestra las cuatro técnicas con las que se construyen.

Las cuatro son **reglas**, **NLU clásico**, **LLM generativo** y **agentes**. No son una escalera en la que lo nuevo reemplaza a lo viejo. Son herramientas con perfiles distintos de **previsibilidad** (qué tan seguro estás de lo que el bot hará), **flexibilidad** (cuánta variedad de lenguaje aguanta), **costo** y **riesgo**. Un bot maduro las mezcla, y saber cuál poner en cada tramo de la conversación es una de las decisiones más importantes del diseño.

> **Imagínalo así.** Piensa en cuatro maneras de atender una ventanilla. La primera es un formulario impreso con casillas: rápido y sin sorpresas, pero si tu caso no tiene casilla, no hay nada que hacer. La segunda es un empleado nuevo con una lista de trámites: escucha lo que dices, lo ubica en uno de los trámites de su lista y sigue el procedimiento. La tercera es un empleado muy conversador que sabe un poco de todo: te entiende aunque te expliques mal, pero a veces responde con seguridad algo que no es cierto. La cuarta es un gestor al que le das el problema completo y él va a tres oficinas, junta los papeles y vuelve con la solución, si le diste permiso para ir a esas oficinas.

## Bots de reglas: menús, palabras clave y máquinas de estado

El bot de **reglas** (*rule-based bot*) es el más antiguo y el más predecible. Cada cosa que puede hacer está escrita de antemano por una persona: si el cliente toca el botón «Pagar», el bot pide la verificación; si escribe una palabra que contiene «factura», muestra el saldo. No hay nada que aprender ni que adivinar.

Hay tres formas de escribir esas reglas, de la más simple a la más robusta:

- **Menús y botones.** El bot ofrece opciones y el cliente elige una. Es lo que hace el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva) del teléfono con su «marque 1 para facturación». En el chat, los botones evitan casi todos los malentendidos.
- **Palabras clave** (*keywords*). El bot busca palabras o patrones en el texto, a menudo con **expresiones regulares** (*regular expressions*, *regex*, patrones de texto como `pag(ar|o)`, que reconoce «pagar» y «pago»). Es barato y rápido, pero frágil: «no quiero pagar, quiero reclamar» contiene «pagar».
- **Máquinas de estado** (*state machines*). La conversación tiene **estados** con nombre (esperando el código, código verificado, esperando la confirmación) y **transiciones** que dicen qué entrada lleva de un estado a otro. Lo que el bot acepta depende del estado: «sí» significa algo distinto si estás confirmando un pago o si te preguntó si el equipo tiene luces.

*Diagrama: **El tramo de pago de Pía como máquina de estados.** Cada caja es un estado y cada flecha, una transición con la entrada que la dispara (un botón o un dato válido). El camino feliz va de izquierda a derecha: menú, código, saldo, confirmación y enlace. Abajo, en naranja, la salida de respaldo: cualquier entrada que no corresponde al estado suma un intento, y al segundo intento fallido la conversación pasa a una persona. Nada aquí depende de que el bot «entienda»: depende de que la entrada sea una de las previstas.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/02-tipos-de-bot.html#02-diagrama-1))

La máquina de estados es la forma correcta de escribir los procesos cortos que no admiten error: verificar identidad, confirmar un pago, aceptar unos términos. Ahí no quieres creatividad; quieres que el mismo paso produzca siempre el mismo resultado y que puedas probarlo y auditarlo. Por eso, aunque el resto del bot use modelos de lenguaje, esos tramos casi siempre quedan con reglas.

La debilidad también es clara: el bot de reglas solo entiende lo que alguien previó. Cuando el cliente escribe libremente, las palabras clave aciertan por casualidad o fallan por casualidad. Pruébalo tú mismo en la terminal.

### Práctica (en la terminal): Una regla de palabras clave que se equivoca

Vas a usar el buscador de patrones que trae tu sistema para simular la regla «si el mensaje contiene pagar o pago, ir al flujo de pago». No necesitas instalar nada.

```
# Windows (PowerShell)
"quiero pagar mi factura" -match "pag(ar|o)"
"no quiero pagar, quiero reclamar un cobro" -match "pag(ar|o)"
"cuanto debo?" -match "pag(ar|o)"

# macOS y Linux
echo "quiero pagar mi factura" | grep -Eio "pag(ar|o)"
echo "no quiero pagar, quiero reclamar un cobro" | grep -Eio "pag(ar|o)"
echo "cuanto debo?" | grep -Eio "pag(ar|o)"
```

1. Ejecuta las tres líneas. En Windows verás `True` o `False`; en macOS y Linux, la palabra encontrada o nada.
2. Anota cuál de los tres mensajes iría al flujo de pago con esta regla.
3. Inventa dos mensajes más que confundan a la regla: uno que debería ir a pago y no entra, y otro que entra sin deber.

**Qué observar:** la regla manda el reclamo al flujo de pago porque contiene «pagar», y deja fuera «cuánto debo», que es casi el mismo pedido. Con reglas de palabras clave, cada arreglo crea otro caso raro; por eso las reglas se reservan para entradas controladas, como botones, y el lenguaje libre se deja a un clasificador.

## NLU clásico: intenciones, entidades, ejemplos y umbral

El **NLU** (*Natural Language Understanding*, comprensión del lenguaje natural) clásico resuelve justo ese problema. En lugar de buscar palabras exactas, usa un modelo de aprendizaje automático entrenado para dos tareas:

1. **Clasificar la intención** (*intent classification*). El modelo asigna el mensaje a una de las **intenciones** (*intents*) de un catálogo cerrado: `consultar_deuda`, `pagar_factura`, `reportar_falla`. Junto con la etiqueta, entrega una **confianza** (*confidence*), un número entre 0 y 1 que dice qué tan seguro está.
2. **Extraer entidades** (*entity extraction*). Encuentra en el texto los datos que la intención necesita: una fecha, un monto, un número de ticket, un mes. A esos datos que el flujo necesita completar se les llama **espacios** (*slots*).

El modelo aprende de **ejemplos de entrenamiento** (*training phrases* o *utterances*): decenas de frases reales por intención, escritas de muchas maneras, con faltas de ortografía y con las palabras de la región. Por eso «kuanto devo», «cuánto me toca pagar» y «¿cuál es mi saldo?» terminan en la misma intención aunque no compartan ninguna palabra con la regla del ejemplo anterior. Por dentro, los motores actuales convierten cada frase en un **embedding** (*embedding*, una lista de números que representa su significado) y comparan esas listas; los detalles están en el curso [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

*Diagrama: **Qué hace el NLU con un mensaje.** El mensaje entra por la izquierda, se normaliza (minúsculas, sin tildes) y pasa a dos modelos en paralelo: el clasificador, que devuelve la intención con su confianza y las dos alternativas siguientes, y el extractor, que encuentra la entidad «periodo = mes pasado». A la derecha, el umbral decide: si la confianza supera 0,70, el gestor de diálogo sigue con la intención; si no, entra el respaldo («¿te refieres a tu deuda o a un pago?»). La salida del NLU nunca es texto para el cliente: es un dato estructurado que otra pieza usa para decidir.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/02-tipos-de-bot.html#02-diagrama-2))

La pieza que más se discute en un equipo de NLU es el **umbral de confianza** (*confidence threshold*). Si el modelo dice «consultar_deuda, 0,62», ¿el bot actúa o pregunta? Con un umbral alto, el bot casi nunca se equivoca, pero responde «no entendí» muchas veces. Con uno bajo, responde casi siempre, pero algunas respuestas son a la pregunta equivocada, y eso es peor: el cliente pidió reclamar un cobro y recibió un enlace de pago. No hay un valor correcto universal; se elige con datos de prueba y según el costo de cada error.

> **Laboratorio interactivo: Clasificador de intenciones en vivo**
>
> Escribe un mensaje como cliente o toca uno de los ejemplos: verás las tres intenciones más probables con su confianza, las entidades que encontró y qué haría el bot. Después mueve el umbral y mira la tabla de 20 mensajes de prueba: cuántos se aceptan bien, cuántos se aceptan mal (el error caro) y cuántos caen en «no entendí».
>
> El clasificador del laboratorio es una versión pequeña y simplificada: cuenta palabras parecidas a las de unos 75 ejemplos de entrenamiento y convierte los puntajes en confianzas que suman 1. Un motor real usa más ejemplos y un modelo de significado, pero se comporta igual frente al umbral.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/02-tipos-de-bot.html#02-lab-1

Hay un tercer caso que el umbral solo no resuelve: la **ambigüedad**. Si el modelo duda entre dos intenciones con confianzas parecidas, lo honesto es preguntar cuál de las dos. Muchos motores marcan ese caso cuando la diferencia entre la primera y la segunda intención es pequeña. En el laboratorio, «me llegó la factura muy alta» queda entre la deuda y el reclamo.

Y hay errores que ningún umbral atrapa. En la tabla, «no quiero pagar, quiero reclamar» va a `pagar_factura` con mucha confianza: el clasificador también tropieza con la negación, igual que la regla de palabras clave, solo que con más aplomo. Esos errores se corrigen agregando ejemplos de entrenamiento con negaciones al catálogo, y por eso los equipos revisan cada semana una muestra de mensajes aceptados con confianza alta, no solo los que cayeron en «no entendí».

Los motores de NLU del mercado, como Rasa (de código abierto), Dialogflow de Google, Amazon Lex o el servicio de comprensión de lenguaje de Microsoft Azure, funcionan con estas mismas piezas: catálogo de intenciones, ejemplos, entidades, umbral y una consola para revisar los mensajes mal clasificados.

## El catálogo de intenciones: granularidad, solapamientos y «fuera de alcance»

Un clasificador es tan bueno como su catálogo. Diseñarlo es un trabajo de producto, no solo técnico, y tiene tres decisiones difíciles.

**La granularidad** (*granularity*, qué tan finas son las intenciones). Si separas `consultar_saldo_internet` de `consultar_saldo_tv`, obligas al modelo a distinguir algo que el cliente casi nunca dice. Las intenciones demasiado finas se confunden entre sí y bajan la precisión de todo el bot. La regla práctica: una intención distinta solo cuando el bot va a **hacer algo distinto**. Si lo que cambia es un dato (internet o TV), es una entidad, no una intención.

**Los solapamientos** (*overlaps*). «Me cobraron de más» puede ser `consultar_deuda` o `reclamo_cobro`. Si los ejemplos de las dos intenciones se parecen, el modelo duda entre ellas para siempre. La herramienta para verlo es la **matriz de confusión** (*confusion matrix*), una tabla que cruza la intención real con la que predijo el modelo: los números fuera de la diagonal muestran qué pares se confunden, y ahí se refuerzan los ejemplos o se fusionan intenciones.

**La intención «fuera de alcance»** (*out of scope*). Un catálogo cerrado no sabe decir «esto no es mío»: si solo conoce diez intenciones, todo mensaje cae en alguna de las diez. Por eso se entrena una intención más, `fuera_de_alcance`, con ejemplos de lo que el bot no atiende: «¿venden pizza?», «cuéntame un chiste», «¿quién ganó el partido?». Así el bot puede responder con honestidad que eso no lo puede resolver, en vez de mandar al cliente a un flujo que no tiene nada que ver.

| Intención de Pía | Ejemplos de entrenamiento | Entidades | Qué hace el bot |
|---|---|---|---|
| `consultar_deuda` | «cuánto debo», «mi saldo», «cuándo vence» | periodo | verifica y consulta la facturación |
| `pagar_factura` | «quiero pagar», «mándame el link» | factura | verifica y crea el enlace de pago |
| `reclamo_cobro` | «me cobraron de más», «cobro indebido» | monto, periodo | pasa a una persona con el caso |
| `reportar_falla` | «no tengo internet», «va lento» | servicio | revisa averías y abre ticket |
| `estado_ticket` | «y mi ticket», «cuándo viene el técnico» | n.º de ticket | consulta la mesa de ayuda |
| `fuera_de_alcance` | «venden pizza», «cuéntame un chiste» | — | dice qué sí puede hacer |

## LLM generativo: lenguaje libre, con más riesgo y más costo

Un **LLM** (*Large Language Model*, modelo de lenguaje grande) no clasifica dentro de una lista: **genera** texto nuevo, palabra por palabra, a partir de unas **instrucciones** (*prompt*, el texto con las órdenes y el contexto que se le da al modelo) y del historial de la conversación. Qué es un modelo de lenguaje y cómo se usa está en el curso [IA generativa](https://aaramirez.github.io/ia-generativa/temario.html); aquí importa lo que cambia en un bot.

Lo que gana el bot con un LLM:

- **Entiende lenguaje sin catálogo.** Mensajes largos, con dos pedidos a la vez, con ironía o con faltas de ortografía. No hace falta escribir ejemplos de entrenamiento para cada intención.
- **Redacta.** Puede explicar un recargo con palabras simples, resumir una conversación para el agente humano o adaptar el tono a un cliente molesto.
- **Responde preguntas abiertas sobre la base de conocimiento.** Con **RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación), el sistema busca primero los artículos oficiales que hablan del tema y el modelo responde a partir de ellos. Cómo se escribe ese contenido es el capítulo 7.

Lo que arriesga:

- **Alucinaciones** (*hallucinations*): respuestas fluidas y seguras que no son ciertas. Un LLM sin fuente puede inventar una política, como le pasó a Air Canada, o un monto.
- **Variabilidad.** La misma pregunta puede recibir dos redacciones distintas. Para un texto legal o una confirmación de pago, eso es un problema.
- **Costo y latencia** (*latency*, el tiempo de espera). Cada turno se cobra por **tokens** (*tokens*, los pedazos de palabra que el modelo lee y escribe) y tarda uno o varios segundos, frente a milisegundos y fracciones de centavo de un clasificador.
- **Superficie de ataque.** Un modelo que obedece instrucciones escritas en lenguaje natural puede recibir instrucciones maliciosas del propio cliente. Los límites del bot ante esos intentos están en el capítulo 12.

> **Un caso real.** Un operador de servicios de la región que reemplaza su bot de menús por un LLM que responde todo suele ver dos cosas en el primer mes. Las preguntas abiertas («¿qué pasa si me mudo?») empiezan a resolverse, y los clientes lo notan. Pero aparecen respuestas que nadie aprobó: un plazo de instalación que no existe, una promoción mezclada con otra. La corrección típica no es volver a los menús, sino dejar al modelo entender y redactar, y sacar de sus manos los datos que comprometen a la empresa: montos, plazos y promociones salen de los sistemas y de reglas.

## LLM frente a NLU: no es una decisión binaria

Plantear «¿migramos a LLM o nos quedamos con NLU?» es la pregunta equivocada. La correcta es: **¿qué técnica conviene en cada tarea del bot?** Y la respuesta cambia según cuatro preguntas:

- **¿El conjunto de pedidos es cerrado o abierto?** «Ver mi saldo» es cerrado; «¿qué pasa con mi servicio si me mudo a otra ciudad?» es abierto.
- **¿El texto de la respuesta debe ser exacto?** Una confirmación de pago o un aviso legal debe decir siempre lo mismo; una explicación puede variar.
- **¿Cuánto volumen tiene?** Pagar un LLM grande por cada «hola» y cada «gracias» cuesta mucho a fin de mes.
- **¿Hace falta razonar o sintetizar?** Comparar planes con la situación del cliente o resumir un caso exige un modelo generativo.

Además, la frontera se volvió borrosa: hoy se usa un LLM **como clasificador**. Se le da el catálogo de intenciones en las instrucciones y se le pide que responda solo con una etiqueta de la lista, en una **salida estructurada** (*structured output*, una respuesta en un formato fijo como JSON que el programa puede validar). Así se gana su comprensión del lenguaje sin dejarle redactar lo que ve el cliente. El precio: es más lento y caro que un clasificador entrenado, y su «confianza» no está calibrada como la del NLU. Muchos equipos usan un clasificador pequeño para el tráfico frecuente y un LLM solo para lo que el clasificador no reconoce.

### Práctica (en el navegador): Un LLM como clasificador del catálogo de Pía

Abre cualquier asistente de IA gratuito (cualquiera sirve) y pega este pedido. Luego compara sus respuestas con las del clasificador del laboratorio 1.

```
Eres el clasificador de intenciones del chatbot
de una empresa de internet y TV.
Responde SOLO con un JSON por línea, así:
{"mensaje": ..., "intencion": ..., "confianza": ...}
Intenciones válidas:
consultar_deuda, pagar_factura, reclamo_cobro,
reportar_falla, estado_ticket, recomendar_plan,
horario_agencias, hablar_con_persona, saludo,
fuera_de_alcance.
Mensajes:
1. kuanto devo este mes
2. me llego la factura muy alta
3. ayer pague y sigo sin internet
4. quiero dar de baja el servicio
5. venden pizza?
6. el tecnico no vino
```

1. Revisa si todas las intenciones que devolvió están en la lista. Busca cuál puso en «quiero dar de baja el servicio», que no tiene intención en el catálogo.
2. Pega el mismo pedido una segunda vez en una conversación nueva y compara: ¿cambió alguna etiqueta o alguna confianza?
3. Escribe los mismos mensajes en el laboratorio 1 y compara.

**Qué observar:** el modelo entiende muy bien los mensajes con faltas y con dos pedidos a la vez. Pero puede inventar una intención que no está en la lista (por ejemplo `cancelar_servicio`) o cambiar sus confianzas entre una vez y otra. Por eso, en producción, su respuesta se valida contra el catálogo: si la etiqueta no existe, se trata como «fuera de alcance». Esa validación es una regla, no un modelo.

## Agentes conversacionales: tareas de varios pasos

Vuelve al mensaje de Laura: «ayer pagué y sigo sin internet». Ningún flujo único lo resuelve. Hay que verificar quién es, ver si el pago llegó, ver el estado del servicio y, según lo que se encuentre, reconectar, abrir un ticket o explicar que el pago todavía no se aplicó. Cada paso **depende del resultado del anterior**.

Un **agente conversacional** (*conversational agent*) es un LLM que, además de redactar, puede usar **herramientas** (*tools*): funciones del sistema que alguien le dejó disponibles, como `verificar_identidad`, `consultar_pagos` o `estado_servicio`. El modelo no ejecuta nada por sí mismo: propone qué herramienta llamar y con qué datos, en un formato que el programa valida. A eso se le llama **llamada a funciones** (*function calling*), y su mecanismo está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

El agente trabaja en un ciclo de tres tiempos que se repite: **pensar** qué falta, **actuar** con una herramienta y **observar** el resultado. El ciclo termina cuando tiene la respuesta, cuando necesita al cliente o cuando llega a un límite.

*Diagrama: **El agente resuelve «ayer pagué y sigo sin internet».** Arriba, los participantes: Laura, el agente y tres sistemas de Servicios Ejemplo (identidad, facturación y red). El tiempo corre hacia abajo. Cada vuelta del ciclo es una llamada a una herramienta (②, ④, ⑥, ⑧) seguida de su resultado. La reconexión (⑧) es una acción, por eso el agente la pide solo después de comprobar que la factura F-2207 quedó pagada, y la regla del sistema, no el modelo, decide si se permite. A la derecha, la cuenta de vueltas contra el límite de seis.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/02-tipos-de-bot.html#02-diagrama-3))

Un agente bien construido tiene límites escritos, no solo buenas intenciones:

- **Lista cerrada de herramientas**, con permisos mínimos: el agente de atención puede consultar pagos, pero no puede crear descuentos.
- **Límite de pasos** (*max steps*): si en seis vueltas no resolvió, deja de intentar y pasa a una persona. Sin límite, un agente confundido gira y gasta.
- **Confirmación antes de lo irreversible**: un pago, una baja o un cambio de plan esperan el «sí» explícito del cliente.
- **Traza** de cada paso: qué pensó, qué herramienta llamó y qué recibió, para auditar y depurar después.

## Cuándo usar cada uno, y el anticipo del patrón híbrido

Con las cuatro técnicas a la vista, la elección deja de ser una cuestión de moda. Cada una tiene un territorio donde gana:

|  | Reglas | NLU clásico | LLM generativo | Agente |
|---|---|---|---|---|
| Entiende | solo lo previsto | variantes de pedidos conocidos | lenguaje libre | lenguaje libre y tareas compuestas |
| Previsible y auditable | totalmente | mucho: salida cerrada | poco: texto nuevo cada vez | poco, salvo con límites y traza |
| Costo por mensaje | casi nulo | muy bajo | medio | alto: varias llamadas por pedido |
| Latencia | milisegundos | milisegundos | uno a varios segundos | varios segundos |
| Mantener | escribir cada rama | curar ejemplos y reentrenar | cuidar instrucciones y fuentes | cuidar herramientas, permisos y pruebas |
| Donde gana | verificar, confirmar, cobrar | pedidos frecuentes y cerrados | explicar, resumir, preguntas abiertas | tareas de varios pasos con sistemas |

*Diagrama: **Cada técnica en su tramo.** Arriba, una comparación de las cuatro técnicas en cinco criterios: cuantos más puntos, mejor en ese criterio. Abajo, la conversación de pago de Pía dividida en tramos, cada uno con el color de la técnica que lo resuelve: el LLM entiende el saludo libre, el NLU reconoce la intención frecuente, las reglas verifican y confirman, el sistema pone el monto y el LLM explica el recargo con la fuente oficial. Ninguna técnica cubre todo el recorrido.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/02-tipos-de-bot.html#02-diagrama-4))

El laboratorio siguiente pone las cuatro técnicas frente a los mismos pedidos. Fíjate en que ninguna gana en todos: el bot de reglas es imbatible en el pago simple y se pierde en la pregunta abierta; el agente resuelve el caso enredado, pero cuesta veinte veces más que el NLU en el caso simple.

> **Laboratorio interactivo: El mismo pedido con cuatro técnicas**
>
> Elige uno de los tres pedidos de clientes y una técnica. Verás la conversación paso a paso, qué hizo el bot por dentro, si resolvió y qué riesgo corrió. La tabla de abajo compara las cuatro técnicas para ese pedido: turnos, resultado, riesgo, tiempo de espera y costo de mil conversaciones.
>
> Costos y tiempos de espera de ejemplo, para comparar órdenes de magnitud: dependen del proveedor, del modelo y del largo de cada conversación. El capítulo 13 enseña a calcularlos.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/02-tipos-de-bot.html#02-lab-2

Si combinas lo que viste, aparece la idea que el capítulo 5 desarrolla a fondo: el **patrón híbrido**. Las reglas dan el esqueleto del proceso (los pasos que no se pueden saltar y las acciones que comprometen a la empresa); el NLU o un LLM pequeño reconocen los pedidos frecuentes; el LLM grande entiende y redacta dentro de cada paso; y las capacidades de agente se dan con cuentagotas, para tareas concretas y con herramientas acotadas. La pregunta deja de ser «¿qué tipo de bot somos?» y pasa a ser «¿qué técnica va en este tramo?».

> **En la práctica.** **Erica, de Bank of America.** El asistente del banco, lanzado en 2018 y con decenas de millones de usuarios según la propia empresa, nació con un catálogo cerrado de tareas bancarias y una comprensión del lenguaje acotada a ese dominio, y fue sumando capacidades por etapas. Su diseño privilegió respuestas previsibles sobre la conversación libre: en un banco, un saldo mal dicho cuesta más que un «no entiendo». La lección no es «no uses LLM», sino que el paradigma se elige por el riesgo del tramo.

Lo que te llevas de este capítulo: **elegir el paradigma por tramo de la conversación, no por moda: reglas donde no se puede fallar y lenguaje libre donde aporta.**

### Pruébate

- **¿Por qué la regla «si contiene pagar, ir al flujo de pago» manda mal el mensaje «no quiero pagar, quiero reclamar»?**
  Respuesta: Porque las reglas de palabras clave buscan texto, no significado: el mensaje contiene «pagar» aunque el pedido sea un reclamo. Por eso las reglas sirven para entradas controladas, como botones.
- **¿Qué devuelve un NLU clásico y qué no devuelve nunca?**
  Respuesta: Devuelve un dato estructurado: una intención del catálogo con su confianza y las entidades encontradas. Nunca devuelve texto redactado para el cliente; la respuesta la arma otra pieza.
- **Si subes el umbral de confianza de 0,60 a 0,90, ¿qué pasa con los errores y con los «no entendí»?**
  Respuesta: Bajan las respuestas a la intención equivocada, pero suben los mensajes que caen en «no entendí». Se cambia un error caro (actuar mal) por uno más barato (preguntar de nuevo).
- **¿Cuándo conviene crear una intención nueva y cuándo una entidad?**
  Respuesta: Una intención nueva solo cuando el bot va a hacer algo distinto. Si solo cambia un dato del pedido (internet o TV, este mes o el pasado), es una entidad.
- **¿Por qué un agente necesita un límite de pasos y confirmación antes de las acciones irreversibles?**
  Respuesta: Sin límite, un agente confundido puede girar sin fin y gastar en cada vuelta. Sin confirmación, podría encadenar un pago o una baja que el cliente no pidió exactamente.
- **¿Qué gana y qué pierde un equipo al usar un LLM como clasificador de intenciones?**
  Respuesta: Gana comprensión de lenguaje libre sin escribir ejemplos para todo. Pierde velocidad y costo bajo, y su confianza no está calibrada; además puede inventar etiquetas, por lo que su salida se valida contra el catálogo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función *softmax* y por qué muchos clasificadores la usan para convertir puntajes en confianzas que suman 1?
   Pista: busca «softmax clasificación probabilidades».
2. ¿Qué son la precisión (*precision*), la exhaustividad (*recall*) y el puntaje F1, y por qué un solo porcentaje de aciertos puede engañar con intenciones poco frecuentes?
   Pista: busca «precision recall F1 clases desbalanceadas».
3. ¿Qué es la calibración de un modelo y por qué una confianza de 0,9 no siempre significa que acierta 9 de cada 10 veces?
   Pista: busca «calibración de modelos diagrama de confiabilidad».
4. ¿Cómo se mide qué tan parecidos son dos embeddings y por qué se usa tanto la similitud coseno?
   Pista: busca «similitud coseno embeddings».
5. ¿Qué es la temperatura en un modelo de lenguaje y cómo cambia la variedad de sus respuestas?
   Pista: busca «temperatura muestreo LLM».

### Para saber más

- [Rasa Open Source](https://github.com/RasaHQ/rasa) · el motor de NLU y diálogo de código abierto, con intenciones, entidades y políticas
- [BofA's Erica surpasses 2 billion interactions](https://newsroom.bankofamerica.com/content/newsroom/press-releases/2024/07/bofa-s-erica-surpasses-2-billion-interactions--helping-42-millio.html) · las cifras de Erica contadas por el propio banco (evidencia de nivel B o C)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) · el artículo que popularizó el ciclo pensar, actuar y observar
