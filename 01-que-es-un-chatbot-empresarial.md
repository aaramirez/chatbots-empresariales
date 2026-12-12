---
titulo: "Qué es un chatbot empresarial"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 01 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un chatbot empresarial

*Un bot que repite preguntas frecuentes se arma en una tarde. Uno que sabe quién le escribe, deja un pago registrado en el sistema y sabe cuándo pasarle la conversación a una persona es otra cosa: es un sistema de la empresa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html.

## Del bot de preguntas frecuentes al asistente que actúa

Escribes por WhatsApp a la empresa que te vende internet: «Hola, ¿cuánto debo?». Hay dos respuestas posibles. La primera: «Puedes consultar tu saldo en nuestro portal de clientes o en cualquier agencia». La segunda: «Hola, Laura. Tienes una factura de US$ 25,00 que vence el 5 de diciembre. ¿Te envío el enlace para pagarla?».

Las dos las escribió un **chatbot** (*chatbot*, programa que conversa por mensajes escritos). Pero detrás de cada una hay un sistema muy distinto. La primera sale de una lista de **preguntas frecuentes** (*FAQ, Frequently Asked Questions*): el bot reconoce el tema y devuelve el texto que alguien escribió para ese tema. La segunda supone que el bot sabe quién eres, que consultó la facturación con tu número de cuenta y que puede crear un pago de verdad.

> **Imagínalo así.** Piensa en la recepción de un edificio de oficinas. Un recepcionista con un folleto en la mano te dice el horario y en qué piso queda cada oficina. Un empleado de la ventanilla, con acceso al sistema, te pide la cédula, mira tu expediente, cobra y te da un comprobante. Y si tu caso se complica, te lleva con el supervisor y le explica lo que ya hablaron, para que no repitas todo. El bot de preguntas frecuentes es el folleto. El chatbot empresarial es la ventanilla completa, supervisor incluido.

Un **chatbot empresarial** es un sistema de software que conversa con clientes, prospectos o empleados por uno o varios canales (WhatsApp, la web, una aplicación, Telegram) para resolver una necesidad concreta del negocio: informar, vender, cobrar, atender una falla o enrutar un caso. Lo que lo separa del folleto son tres ingredientes, y los vas a ver en todo el curso:

1. **Contexto real.** El bot sabe quién escribe (la identidad está verificada) y conoce su cuenta, sus productos y el estado de sus casos, porque lee el **CRM** (*Customer Relationship Management*, el sistema donde la empresa guarda a sus clientes y su historia) y la facturación.
2. **Acción verificable.** Lo que el bot hace deja un rastro en un sistema real: un pago registrado, un **ticket** (*ticket*, caso numerado en el sistema de soporte) abierto, una visita técnica agendada. Se puede comprobar después, sin creerle al bot.
3. **Salida humana.** Cuando el bot no puede o no debe seguir, pasa la conversación a una persona con todo el contexto. A esto se le llama **traspaso** (*handoff*) y se diseña desde el primer día, no como parche.

*Diagrama: **Del folleto a la ventanilla.** A la izquierda, el bot de preguntas frecuentes: un cliente, un bot y un documento de respuestas, sin más conexiones. A la derecha, el asistente que actúa: el mismo cliente llega por un canal a un cerebro conversacional que se conecta con tres cosas, cada una con su color: los sistemas que dan **contexto** (identidad, CRM y facturación), los que reciben una **acción verificable** (pagos y tickets) y la **persona** que toma el caso con el resumen de lo hablado.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-diagrama-1))

Detrás de la respuesta a «¿cuánto debo?» hay una cadena de piezas que trabajan en orden. El canal recibe el mensaje. Una capa de **comprensión** (*understanding*) decide qué quiere la persona: su **intención** (*intent*), en este caso «consultar deuda». Una capa de **orquestación** (*orchestration*) decide el siguiente paso: antes de hablar de dinero, verificar la identidad. Luego se consulta la facturación por su **API** (*Application Programming Interface*, interfaz de programación: la puerta por la que un programa le pide datos a otro), se aplican las reglas del negocio y se redacta la respuesta. Cuando ninguna de esas piezas puede resolver, la conversación va a una persona.

El laboratorio siguiente te deja ver esa cadena por dentro. Conversas con el asistente del curso y, a la derecha, se encienden las capas que intervienen en cada respuesta. Prueba el mismo mensaje con el bot de preguntas frecuentes y con el asistente que actúa.

> **Laboratorio interactivo: Conversa con el bot y mira qué capa responde**
>
> Toca uno de los mensajes de ejemplo o escribe el tuyo. Cada respuesta enciende, en orden, las capas que la produjeron. Cambia el modo a «Bot de preguntas frecuentes» y repite el mismo mensaje: compara cuántas capas trabajan, qué sistemas se consultan y si el pedido queda resuelto de verdad.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-lab-1

Fíjate en el pedido de descuento: el asistente no inventa uno, consulta la regla y, si no aplica, lo dice y ofrece otra salida. Y en la falla del servicio: antes de abrir un ticket revisa si hay una avería en tu zona, porque abrir mil tickets por la misma avería no ayuda a nadie.

Ese cerebro conversacional puede usar distintas técnicas para entender: reglas fijas, un clasificador de intenciones, un **modelo de lenguaje grande** (*LLM, Large Language Model*, el tipo de modelo detrás de los asistentes de IA generativa) o un agente que encadena pasos. Cuál conviene en cada tramo es el tema del capítulo 2. Aquí importa otra cosa: ninguna técnica, por buena que sea, reemplaza los tres ingredientes. Un modelo de lenguaje que redacta de maravilla pero no sabe quién escribe sigue siendo un folleto elocuente.

Para ver que un mensaje de chat, para el sistema, es solo un dato que viaja, envíale uno a un servicio público que devuelve lo que recibe.

### Práctica (en la terminal): Un mensaje de chat es un dato con forma

Vas a enviar un mensaje simulado, como el que un canal le entrega al servidor del bot, a httpbin.org, un servicio público de pruebas que te devuelve lo que le mandas. No necesitas cuenta ni instalar nada: Windows trae PowerShell, y macOS y Linux traen curl.

```
# Windows (PowerShell)
(Invoke-RestMethod -Method Post -Uri https://httpbin.org/post -ContentType "application/json" -Body '{"canal":"web","cuenta":"1001","texto":"Hola, cuanto debo?"}') | ConvertTo-Json

# macOS y Linux
curl -s https://httpbin.org/post -H "Content-Type: application/json" -d '{"canal":"web","cuenta":"1001","texto":"Hola, cuanto debo?"}'
```

1. Ejecuta el comando y busca en la respuesta el campo `json`: ahí está tu mensaje, separado en campos.
2. Cambia el texto por «No tengo internet desde ayer» y vuelve a enviarlo.
3. Busca también `headers`: son los datos que acompañan al mensaje (qué formato lleva, desde qué programa salió).

**Qué observar:** el mensaje viaja por **HTTPS** (*Hypertext Transfer Protocol Secure*, el protocolo cifrado de la web) como un texto en formato **JSON** (*JavaScript Object Notation*, pares de nombre y valor). El bot nunca «lee» la pantalla del cliente: recibe campos como `canal`, `cuenta` y `texto`, y con ellos decide. Si el campo de identidad no viene o no está verificado, no hay contexto real, por más que el texto diga «soy el titular». Cómo llegan estos mensajes desde WhatsApp o la web se ve en el capítulo 8.

## Expectativas realistas: lo que un bot resuelve bien y lo que nunca debió prometer

Un chatbot no es un empleado incansable que lo sabe todo. Es una máquina muy buena para un tipo de trabajo: pedidos frecuentes, parecidos entre sí, con una respuesta correcta que se puede comprobar y con datos que están en algún sistema. Ahí brilla: responde en segundos, a las tres de la mañana, igual para el cliente mil que para el primero.

Lo que hace bien:

- **Consultas con dato exacto**: saldo, fecha de vencimiento, estado de un pedido o de un ticket, horario de una agencia.
- **Trámites cortos y repetidos**: enviar un enlace de pago, actualizar un correo, agendar una visita, abrir un caso con los datos completos.
- **Clasificar y enrutar**: entender de qué trata el caso y llevarlo a la cola correcta con la información ya recogida.
- **Recordar a tiempo**: avisar antes de un vencimiento o un corte, con el dato de la persona y el paso concreto que le falta.

Lo que nunca debió prometer:

- **«Entiendo todo»**. Todo bot tiene un alcance. Prometer lo contrario garantiza frustración el primer día que alguien pregunta algo fuera de él.
- **Decidir lo que es de la empresa**: un reembolso, un descuento, una excepción a la política. Si el bot «decide» con palabras bonitas y sin regla detrás, la empresa queda comprometida con lo que dijo.
- **Reemplazar a todas las personas**. Los casos con matices, enojo o excepciones necesitan juicio humano. La meta es ubicar bien la frontera entre bot y persona, no borrarla.
- **Funcionar solo después del lanzamiento**. Las preguntas cambian, las tarifas cambian, los modelos cambian. Un bot sin alguien que lo mantenga se degrada en semanas.

> **En la práctica.** **Air Canada, 2024.** Un pasajero preguntó al chatbot de la aerolínea por la tarifa especial por duelo y el bot le dio una regla de reembolso que no era la vigente. El pasajero pidió el reembolso, la aerolínea se negó y alegó que el chatbot era «responsable de sus propios actos». El tribunal civil de Columbia Británica (Canadá) no aceptó el argumento: la empresa responde por todo lo que publica en sus canales, incluido lo que dice su bot, y debía pagar. La lección para el diseño: las políticas, los precios y las condiciones deben salir de una fuente oficial y vigente, citada en la respuesta, no de lo que el modelo redacte de memoria.

## Casos de uso por área: atención, ventas, cobranza, soporte técnico y procesos internos

Un chatbot de empresa rara vez sirve a una sola área. En la empresa de servicios del curso, el mismo número de WhatsApp recibe pedidos de cinco frentes, y cada uno tiene su lógica, sus sistemas y sus riesgos:

| Área | Pedidos típicos | Sistemas que toca | Riesgo de un error |
|---|---|---|---|
| Atención al cliente | horarios, requisitos, cambio de datos, estado de un trámite | base de conocimiento, CRM | bajo a medio |
| Ventas | qué plan me conviene, cobertura, contratar, agendar instalación | catálogo, cobertura, CRM | medio: precios y promociones |
| Cobranza | cuánto debo, enlace de pago, plan de pagos, aviso de corte | facturación, pasarela de pagos | alto: dinero y datos personales |
| Soporte técnico | no tengo servicio, va lento, estado del ticket, visita técnica | tickets, monitoreo de red, agenda | medio: un diagnóstico errado cuesta visitas |
| Procesos internos | vacaciones, nómina, inventario, ayuda al agente | recursos humanos, sistemas internos | variable: datos de empleados |

Dos detalles de la tabla merecen atención. Primero, la columna de sistemas: cada área conecta el bot con sistemas distintos, y cada conexión es un proyecto de integración con sus permisos (capítulo 11). Segundo, la columna de riesgo: cobranza no se puede tratar con los controles de una pregunta de horario. Equivocarse en un horario cuesta una visita en vano; equivocarse en un monto cuesta dinero, un reclamo y quizás una multa.

El área de **procesos internos** suele olvidarse. Un bot para empleados (vacaciones, políticas, ayuda al agente de atención mientras conversa con un cliente) tiene usuarios ya identificados, fuentes internas controladas y tolerancia a errores algo mayor, porque una persona revisa antes de actuar. Por eso muchas empresas empiezan ahí: es un buen lugar para aprender sin exponer a los clientes.

> **Un caso real.** Un operador de servicios de la región que abre un canal de WhatsApp suele descubrir, al contar los mensajes del primer mes, que unos pocos pedidos se llevan la mayor parte del volumen: cuánto debo, cómo pago, no tengo servicio y estado de mi caso. Esa concentración es la que hace rentable al bot. Los pedidos largos y raros, como una disputa por un cobro o un traslado de titular con documentos, siguen yendo a personas.

## La prueba de idoneidad: ocho preguntas antes de automatizar

Ya sabes qué hace bien un bot. La pregunta práctica es otra: de todos los pedidos que llegan, ¿cuáles conviene automatizar primero? Para responderla se usa una **prueba de idoneidad** de ocho preguntas. No es una fórmula mágica; es una lista que obliga a mirar lo que las demos esconden.

> **Imagínalo así.** Cuando un banco decidió qué trámites pasar al cajero automático, empezó por el retiro de efectivo y la consulta de saldo, no por el crédito hipotecario. El retiro es frecuente, igual para todos, verificable (el dinero sale o no sale) y, si algo falla, hay un número al que llamar. El crédito tiene excepciones, documentos y riesgo. La prueba de idoneidad hace esa misma pregunta con cada pedido que piensas darle al bot.

| Pregunta | Qué mira | Cuándo vale 3 (bien) | Cuándo vale 0 |
|---|---|---|---|
| **Valor** | ¿qué resultado cambia y cuánto vale hoy? | hay línea base: volumen, costo o tiempo medidos | «sería bueno tenerlo» |
| **Repetibilidad** | ¿son pocas variantes con resultado correcto observable? | el 90 % de los casos se parece | cada caso es distinto |
| **Fuente autorizada** | ¿hay un sistema o documento oficial, vigente y con permisos? | API de facturación con dueño | lo sabe «la gente de siempre» |
| **Riesgo** | ¿cuánto daño hace la peor respuesta equivocada? | un horario mal dicho | dinero, salud o contratos sin control |
| **Nivel de acción** | ¿están listos los controles que pide su nivel? | informa y la fuente basta | ejecuta sin confirmación ni registro |
| **Traspaso** | ¿puede pasar a una persona rápido y con contexto? | cola, horario y resumen listos | no hay a quién pasarlo |
| **Economía** | ¿cuesta menos por caso bien resuelto que hoy? | medido en piloto | nadie lo calculó |
| **Dueño** | ¿quién responde por el contenido, la operación y el apagado? | una persona con nombre | «lo ve TI» |

La regla que más importa: **los riesgos no se promedian**. Un pedido con nota alta en todo pero cero en fuente autorizada, riesgo, traspaso o dueño no está listo, aunque el total se vea bien. Un promedio de 2,5 con un cero en riesgo es una bomba con buen promedio.

> **Laboratorio interactivo: La prueba de idoneidad: ¿qué automatizar primero?**
>
> Elige uno de los ocho pedidos candidatos de la empresa de servicios. Cada uno trae una puntuación sugerida de 0 a 3 en las ocho preguntas; muévela según lo que creas. Abajo, el ranking se reordena: verde es «primera ola», azul es «más adelante, con controles», gris es «todavía no» y rojo es «bloqueado» por un cero en un criterio crítico.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-lab-2

Si juegas un rato con el laboratorio verás un patrón: los pedidos de informar y los trámites cortos con sistema claro suben solos; la negociación y la disputa bajan, no porque la tecnología no pueda conversar sobre ellas, sino porque no hay fuente autorizada, el riesgo es alto o el resultado correcto depende del juicio de alguien. Elegir qué pedidos llevar a un portafolio de IA de toda la empresa es un tema más amplio, que trata el curso [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html).

## Informar, recomendar, decidir o ejecutar: cada nivel pide controles distintos

Una de las ocho preguntas merece su propia sección: el **nivel de acción**. No es lo mismo que el bot te diga tu saldo que te cobre. Hay cuatro niveles, y cada uno suma controles a los del anterior:

- **Informar**: el bot entrega un dato o una explicación. «Tu factura vence el 5 de diciembre». Pide una fuente autorizada y vigente, citarla cuando es una política, abstenerse cuando no sabe y, si el dato es personal, identidad verificada.
- **Recomendar**: el bot sugiere, la persona elige. «Con tu uso, el plan de 300 Mbps te alcanza». Además de lo anterior, pide criterios explícitos, decir que es una recomendación y guardar qué se recomendó y por qué.
- **Decidir**: el bot resuelve algo que compromete a la empresa. «Sí, calificas para el descuento de cliente fiel». La decisión la toma una **regla codificada** en el sistema, no el texto del modelo; queda un registro auditable y la persona puede apelar ante un humano.
- **Ejecutar**: el bot cambia el estado de un sistema. «Listo, el pago quedó registrado». Pide identidad fuerte, confirmación explícita antes de actuar, que repetir la orden no duplique el efecto, permisos mínimos para el bot, comprobante y una forma de reversar.

*Diagrama: **La escalera de los niveles de acción.** Cada escalón es un nivel, de izquierda a derecha: informar, recomendar, decidir y ejecutar. Debajo de cada uno, un ejemplo de la empresa de servicios y los controles que agrega. Los controles se acumulan: ejecutar pide lo suyo y todo lo de los escalones anteriores. La altura del escalón crece con el daño que puede hacer un error.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-diagrama-2))

> **Imagínalo así.** Piensa en un practicante recién llegado a un banco. El primer día puede informar (dónde queda cada oficina). A la semana puede recomendar (qué cuenta conviene), pero el cliente decide. Decidir un crédito lo hace el comité con reglas escritas. Y mover dinero exige firma, clave y comprobante. Nadie le daría la chequera el primer día por muy bien que hable.

Un mismo flujo puede cruzar varios niveles en pocos turnos. «Cuánto debo» es informar; «mándame el enlace» es ejecutar. El siguiente diagrama sigue esa conversación completa: fíjate en qué momento se verifica la identidad, quién pone el monto y por dónde pasa (y por dónde no pasa) la tarjeta.

*Diagrama: **Flujo de «cuánto debo» hasta el pago.** Los participantes están arriba: la clienta, el asistente, el servicio de identidad, la facturación y la pasarela de pagos. El tiempo corre hacia abajo y cada flecha numerada es un mensaje. Las fases de la derecha separan los tres momentos: verificar quién escribe (①–④), consultar la deuda (⑤–⑦) y ejecutar el pago (⑧–⑫). El monto lo pone la facturación, no el asistente, y la tarjeta se escribe en la página de la pasarela, nunca en el chat.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-diagrama-3))

Dos decisiones del flujo no son detalles. El monto del enlace sale de la factura, nunca de lo que el modelo «entendió»: si un cliente escribe «págame 2,50 en vez de 25», el sistema no le hace caso. Y los datos de la tarjeta nunca pasan por la conversación: el cliente los escribe en la página de la **pasarela de pagos** (*payment gateway*, el servicio que procesa tarjetas y transferencias), que cumple la norma de seguridad de la industria de tarjetas (PCI DSS). Así, aunque alguien lea las conversaciones guardadas, no encuentra tarjetas. El detalle de pagos seguros está en el capítulo 12.

> **Laboratorio interactivo: Mapa de casos por área y nivel de acción**
>
> Toca uno de los doce pedidos y luego la celda de la cuadrícula donde crees que va: la fila es el área y la columna, el nivel de acción. Al ubicarlo verás si coincide con la ubicación sugerida y qué controles pide ese nivel. «Ver la ubicación sugerida» los coloca todos; fíjate en cuántos controles se acumulan en la columna de ejecutar.
>
> 1. Elige un pedido:
>
> 2. Toca la celda donde va (fila: área · columna: nivel de acción). Toca un nivel para ver sus controles.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-lab-3

## Qué cuenta como éxito y como fracaso, y cómo leer la evidencia de un caso público

Todo proveedor de chatbots tiene un caso de éxito con cifras enormes. Para separar la propaganda de la evidencia necesitas dos herramientas: saber qué cuenta como éxito y saber cuánto pesa cada fuente.

**Éxito** es más que volumen. Que un bot tenga un millón de conversaciones demuestra escala, no que resuelva. Un proyecto exitoso muestra evidencia en al menos dos de estas dimensiones:

| Dimensión | Pregunta | Indicador |
|---|---|---|
| Adopción | ¿la gente vuelve por su cuenta? | usuarios que repiten, años de operación |
| Resultado | ¿se resolvió la necesidad, bien? | resolución correcta de extremo a extremo |
| Economía | ¿cambia el costo o la capacidad? | costo total por caso bien resuelto |
| Experiencia | ¿le cuesta menos esfuerzo al cliente? | **CSAT** (*Customer Satisfaction*, satisfacción tras la conversación), NPS, espera, repetición |
| Gobierno | ¿opera con límites y control? | fuentes, permisos, pruebas, traspaso, monitoreo |

**Fracaso** tampoco es una sola cosa. Hay retiros (el servicio se apaga, como Tay de Microsoft en 2016, desconectado en menos de un día después de que usuarios coordinados lo llevaran a publicar mensajes ofensivos), daños con responsabilidad (Air Canada), pilotos que nunca escalan e incidentes controlados (DPD, en 2024: tras una actualización, un cliente logró que el bot dijera groserías y criticara a la propia empresa; la parte afectada se desactivó y se corrigió).

La métrica más engañosa del oficio es la **contención** (*containment rate*): el porcentaje de conversaciones que terminan sin pasar a una persona. Suena a éxito, pero una conversación «contenida» puede ser un cliente que se rindió y llamó por teléfono al día siguiente. Por eso la contención se lee junto al **recontacto** (el mismo cliente vuelve por el mismo motivo dentro de, por ejemplo, siete días) y al costo por caso bien resuelto.

> **Laboratorio interactivo: El tablero que engaña: contención contra resolución**
>
> Simulas un mes de 10.000 conversaciones. Sube la contención y mira el número grande que celebraría un tablero ingenuo. Luego baja el porcentaje de contenidas que de verdad se resolvieron y el de traspasos que llegan con contexto: mira cuántos clientes vuelven, cuánto resuelve de verdad el sistema y cuánto cuesta cada caso bien resuelto frente a atender todo con personas.
>
> Supuestos del ejemplo: cada conversación con el bot cuesta US$ 0,40; un caso atendido por una persona, US$ 3,50 con contexto y US$ 5,00 sin contexto (hay que volver a preguntar todo); las personas resuelven el 90 %; de las contenidas sin resolver, 6 de cada 10 vuelven en siete días (sin contexto) y el resto se va.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-lab-4

> **En la práctica.** **Klarna, 2024.** La empresa de pagos anunció que su asistente con IA atendió en el primer mes dos tercios de sus chats de servicio, con satisfacción similar a la de los agentes y menos consultas repetidas. Meses después, agencias como Reuters y AP informaron que la empresa volvía a reforzar la atención humana para los casos con matices. Las dos noticias no se contradicen: el bot era eficiente en lo rutinario y la empresa ajustó la frontera al medir. Eso es gobierno funcionando, no necesariamente un fracaso.

Para leer un caso público, clasifica su evidencia antes de citarlo:

- **Nivel A, fuerte**: una sentencia o resolución oficial, un experimento con grupo de control publicado, el reconocimiento oficial de la propia empresa sobre un retiro. El fallo de Air Canada y el retiro de Tay están aquí. También el asistente Pounce de la Universidad Estatal de Georgia, que en un ensayo aleatorizado controlado con unos 7.500 admitidos redujo en 21 % los que no llegaban a matricularse.
- **Nivel B, suficiente**: cifras de la propia empresa que un medio independiente corrobora. Klarna y Erica, el asistente de Bank of America con decenas de millones de usuarios, están aquí.
- **Nivel C, indicativa**: un caso publicado por un proveedor, un episodio viral, un comunicado sin verificación. Sirve como señal, no como prueba.

*Diagrama: **La cadena que termina en un caso famoso.** Cada caja es un eslabón de la secuencia que se repite en los fracasos públicos, de arriba abajo: presión por automatizar, alcance amplio, una demo convincente, integración a medias, métricas de interacción en vez de resultado, lanzamiento sin umbrales de daño, la primera excepción real y el daño. A la derecha, en verde, el control que rompe cada eslabón: casi todos son decisiones que se toman antes de escribir una línea de código.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-diagrama-4))

### Práctica (en el navegador): Lee la evidencia de tres casos públicos

Abre las tres fuentes y clasifica cada caso con los criterios de esta sección. Solo necesitas el navegador; los textos están en inglés y el traductor del navegador sirve.

1. El fallo de Air Canada: [el artículo «Moffatt v. Air Canada» en Wikipedia](https://en.wikipedia.org/wiki/Moffatt_v._Air_Canada). Busca quién decidió, qué argumentó la aerolínea y qué ordenó el tribunal.
2. El anuncio de Klarna: [el comunicado de prensa de Klarna](https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month/). Anota cada cifra y quién la mide.
3. El incidente de DPD en The Guardian: [la nota de The Guardian](https://www.theguardian.com/technology/2024/jan/20/dpd-ai-chatbot-swears-calls-itself-useless-and-criticises-firm). Busca qué cambió justo antes del incidente y qué hizo la empresa.
4. Para cada caso, escribe: nivel de evidencia (A, B o C), dimensiones de éxito o tipo de fracaso, y qué control lo habría evitado o lo sostuvo.

**Qué observar:** el anuncio de Klarna es del propio interesado y por sí solo sería nivel C o B; la decisión del tribunal es nivel A aunque el caso sea pequeño. Fíjate en que el de DPD empieza con «tras una actualización»: el bot funcionaba, y un cambio sin pruebas de regresión lo rompió. Nada de esto depende de qué tan inteligente era el modelo.

## El asistente de la empresa de servicios que se construye en todo el curso

Desde el capítulo siguiente vas a construir, pieza por pieza, el asistente de una empresa de servicios ficticia, **Servicios Ejemplo**, que vende internet y televisión para el hogar con factura mensual. Su asistente se llama **Pía** y se presenta siempre como asistente virtual. Atiende por WhatsApp y por la web en `www.ejemplo.com`.

Pía no nace completa. Empieza como en este capítulo recomendamos: con pocos pedidos repetibles, con fuente autorizada, acción verificable y salida humana. Su primera ola son los pedidos que pasaron la prueba de idoneidad: consultar la deuda, enviar el enlace de pago, reportar una falla y ver el estado de un ticket. Lo demás llega por olas, cuando sus controles estén listos.

*Diagrama: **Pía por capas y dónde se construye cada una.** Cada fila es una capa del asistente, del canal (arriba) a la medición (abajo), con el color que mantiene en todo el curso. En el centro, qué hace esa capa en la empresa de servicios; a la derecha, los capítulos donde se construye. Las capas en las que interviene un modelo de lenguaje llevan la marca «IA»: son menos de las que parece.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/01-que-es-un-chatbot-empresarial.html#01-diagrama-5))

En el camino vas a encontrar temas que tienen su propio curso. Cómo funcionan por dentro la recuperación de información para el modelo, las herramientas y la memoria está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html). Los mensajes entre sistemas y cómo evitar que un pago se registre dos veces, en [Backend y APIs](https://aaramirez.github.io/backend/temario.html). Y los riesgos éticos y legales del uso de la IA, en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html). Aquí se usan en una línea y se enlazan.

Lo que te llevas de este capítulo cabe en una frase: **empezar por pocos pedidos repetibles, con fuente autorizada, acción verificable y salida humana**. Todo lo demás del curso es cómo hacerlo bien.

### Pruébate

- **¿Qué tres ingredientes separan a un bot de preguntas frecuentes de un chatbot empresarial?**
  Respuesta: Contexto real (sabe quién escribe y conoce su cuenta), acción verificable (lo que hace deja un rastro comprobable en un sistema) y salida humana (traspasa a una persona con el contexto cuando no puede o no debe seguir).
- **Un bot llega al 85 % de contención, pero el recontacto a siete días subió. ¿Es un éxito?**
  Respuesta: No se puede afirmar. Muchas conversaciones «contenidas» pueden ser clientes que se rindieron y volvieron por otro canal. Hay que medir la resolución correcta de extremo a extremo y el costo por caso bien resuelto.
- **¿Por qué el monto del enlace de pago no lo escribe el modelo de lenguaje?**
  Respuesta: Porque es una decisión que compromete a la empresa: sale de la factura en el sistema, con una regla. Si el modelo lo escribiera, un cliente podría convencerlo de otro monto o el modelo podría equivocarse.
- **En la prueba de idoneidad, ¿qué criterios bloquean un pedido si valen cero, aunque el total sea alto?**
  Respuesta: Fuente autorizada, riesgo, traspaso y dueño. Los riesgos no se promedian.
- **¿En qué nivel de acción está «¿califico para el descuento de cliente fiel?» y qué control pide?**
  Respuesta: Decidir. La elegibilidad la resuelve una regla codificada en el sistema, no el texto del modelo; queda registro auditable y la persona puede apelar ante un humano.
- **¿Qué nivel de evidencia tiene el caso de Air Canada y qué enseña?**
  Respuesta: Nivel A, porque es una decisión de un tribunal. Enseña que la empresa responde por lo que dice su bot: las políticas deben salir de una fuente oficial y vigente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un webhook y por qué es el canal el que llama al servidor del bot, y no el bot el que pregunta cada segundo si hay mensajes nuevos?
   Pista: busca «webhook frente a polling».
2. ¿Qué es la norma PCI DSS, quién la publica y qué le exige a una empresa que acepta pagos con tarjeta?
   Pista: busca «PCI Security Standards Council».
3. ¿Qué es un código de un solo uso (OTP) y por qué deja de servir a los pocos minutos?
   Pista: busca «TOTP [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)».
4. ¿Qué es un ensayo aleatorizado controlado y por qué se asigna al azar quién recibe el tratamiento?
   Pista: busca «grupo de control aleatorización sesgo de selección».
5. ¿Cómo se calcula el NPS (*Net Promoter Score*) y por qué muchas empresas lo usan junto al CSAT?
   Pista: busca «promotores, pasivos y detractores».

### Para saber más

- [Moffatt v. Air Canada](https://en.wikipedia.org/wiki/Moffatt_v._Air_Canada) · el fallo que hizo a la empresa responsable de lo que dijo su chatbot
- [Klarna AI assistant handles two-thirds of customer service chats in its first month](https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month/) · el anuncio original, para leerlo con los niveles de evidencia
- [DPD AI chatbot swears, calls itself useless and criticises delivery firm](https://www.theguardian.com/technology/2024/jan/20/dpd-ai-chatbot-swears-calls-itself-useless-and-criticises-firm) · un incidente después de una actualización
- [Tay (chatbot)](https://en.wikipedia.org/wiki/Tay_(chatbot)) · el retiro en menos de un día
