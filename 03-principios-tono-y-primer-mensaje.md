---
titulo: "Principios de diseño conversacional, tono y primer mensaje"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 03 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/03-principios-tono-y-primer-mensaje.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Principios de diseño conversacional, tono y primer mensaje

*Una conversación se diseña igual que una pantalla, solo que sin pantalla: cada mensaje tiene que decir, por sí solo, qué se espera del cliente. Este capítulo da los principios, la voz de Pía por escrito y el mensaje que abre todas sus conversaciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/03-principios-tono-y-primer-mensaje.html.

En el capítulo 2 viste cómo entiende un bot. Este capítulo trata de lo que dice. Parece lo fácil: cualquiera sabe escribir un mensaje. Pero mira este, que un bot real le podría mandar a Laura: «Estimado usuario, para continuar con su solicitud indique nombre completo, número de documento, correo electrónico y motivo de la consulta». Laura responde «Laura, quiero pagar» y el bot ya no sabe qué hacer con los tres datos que faltan.

El problema no es de inteligencia artificial: es de **diseño**. El mismo bot, con el mismo motor, funciona o fracasa según cómo estén escritos sus mensajes. Por eso existe una disciplina para eso.

## Qué es el diseño conversacional y quién lo hace en el equipo

El **diseño conversacional** (*conversation design*) es la disciplina que diseña las interacciones escritas o habladas entre una persona y un sistema, tomando como modelo cómo conversan las personas: turnos cortos, un propósito claro en cada turno y confirmación de lo entendido antes de seguir.

> **Imagínalo así.** Piensa en el guion que usa un buen agente de un centro de llamadas. No es un libreto que se recita: es una guía de qué preguntar primero, qué confirmar antes de cobrar, qué nunca decir y cómo cerrar. Pero el agente tiene algo que el bot no tiene: oye el tono de voz y ve cuándo el cliente se confunde. El bot solo tiene sus mensajes. Por eso su guion tiene que estar mucho mejor escrito.

En una pantalla, el menú siempre está a la vista y el usuario puede mirar alrededor para orientarse. En un chat no hay alrededor: solo está el último mensaje. Si ese mensaje no dice qué puede responder el cliente, el cliente adivina.

En un equipo que construye un chatbot, el diseño conversacional lo hacen varios roles:

- **Diseñador conversacional** (*conversation designer*): diseña los flujos, escribe los mensajes y mantiene la guía de voz. Es el dueño de cómo suena el bot.
- **Redactor de experiencia** (*UX writer*): en equipos grandes, pule los textos y cuida la consistencia con el resto de la marca.
- **Dueños de contenido de cada área**: cobranza, soporte, ventas. Aportan las reglas y aprueban lo que se dice de su tema.
- **Desarrolladores**: convierten los flujos en configuración o código y conectan los sistemas.
- **Analista de conversaciones**: lee las conversaciones reales y trae de vuelta lo que falla.

Los principios generales de diseño de interfaces están en el curso [Interacción humano-computador](https://aaramirez.github.io/interaccion-humano-computador/temario.html); aquí se aplican a la conversación.

## Los principios: claridad, brevedad, un objetivo por turno y confirmación progresiva

Cuatro principios hacen la mayor parte del trabajo. Son simples de decir y difíciles de cumplir en cada mensaje.

1. **Claridad.** Cada mensaje dice qué se espera del cliente. «¿Me confirmas tu número de cuenta? Son 4 dígitos y está arriba a la derecha de tu factura» es claro; «Ingrese el identificador» no lo es. Nada de jerga del sistema: «error 500», «intención no reconocida» o «transacción fallida» no le dicen al cliente qué hacer distinto.
2. **Brevedad.** En un celular, tres líneas ya son mucho. Un buen mensaje de bot rara vez pasa de 40 palabras. Lo que no cabe se parte en varios turnos o se manda como enlace.
3. **Un objetivo por turno.** Se pide un dato o una decisión a la vez. Si pides cuatro datos juntos, recibes dos, en desorden y con un error de tipeo en el tercero.
4. **Confirmación progresiva** (*progressive confirmation*). Antes de un paso que no tiene vuelta atrás, el bot resume lo que entendió y pide un «sí» explícito: «Vas a pagar US$ 25,00 de la factura F-2207. ¿Te envío el enlace?». Los datos menores se confirman de pasada («Listo, a nombre de Laura»), sin preguntar cada vez.

*Diagrama: **El mismo trámite, mal y bien escrito.** A la izquierda, un bot que pide cuatro datos en un mensaje con lenguaje de sistema: la clienta responde a medias y el bot se traba. A la derecha, Pía hace el mismo trámite en turnos cortos, un dato por turno, y confirma antes del paso irreversible. Las etiquetas junto a cada mensaje del bot marcan qué principio rompe, en naranja, o cumple, en verde. La versión de la derecha tiene más turnos, pero cada uno se responde sin pensar.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/03-principios-tono-y-primer-mensaje.html#03-diagrama-1))

Fíjate en una consecuencia que sorprende: la conversación bien diseñada suele tener **más** turnos, no menos. No importa: lo que cansa no es la cantidad de turnos, sino tener que pensar qué responder. Un turno que se contesta con un toque de botón cuesta un segundo.

## Botones o texto libre: cuándo guiar y cuándo dejar escribir

Los canales de mensajería permiten dos formas de responder. Los **botones de respuesta** (*quick replies* o *reply buttons*) y las **listas** (*list messages*) convierten la respuesta en un toque. El **texto libre** deja escribir lo que sea. Ninguno es mejor siempre:

- **Botones** cuando las opciones son pocas y cerradas: «¿Te envío el enlace? [Sí] [No]», «¿Qué servicio falla? [Internet] [TV]». También para las confirmaciones de pasos irreversibles: un botón «Sí, pagar» no se malinterpreta.
- **Listas** cuando las opciones son más, pero cerradas: las agencias de una ciudad, los últimos tres meses de facturas.
- **Texto libre** cuando el dato es abierto (una dirección, la descripción de una falla) o cuando el cliente ya sabe lo que quiere y escribirlo es más rápido que buscar en un menú.

Cada canal pone sus propios límites, y el diseño tiene que respetarlos. En **WhatsApp Business Platform**, un mensaje admite hasta **3 botones de respuesta**, de **20 caracteres** como máximo cada uno, y una lista admite hasta **10 filas**. Telegram permite teclados con más botones, y el widget web, casi cualquier cosa. El capítulo 8 compara los canales a fondo; aquí basta una regla: si tu menú necesita cinco botones, en WhatsApp vas a tener que partirlo o convertirlo en lista.

*Diagrama: **¿Botones, lista o texto libre?** Cada fila es una situación típica de la conversación de Pía; las columnas dicen qué control conviene, un ejemplo y por qué. Abajo, los límites de los botones y las listas de WhatsApp, que suelen ser el canal más restrictivo y por eso marcan el diseño de todos los demás.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/03-principios-tono-y-primer-mensaje.html#03-diagrama-2))

Una regla de oro cierra esta sección: **los botones no deben ser una jaula**. Aunque ofrezcas botones, el bot tiene que entender si el cliente escribe libremente; y siempre debe haber una salida («Otra cosa» o «Hablar con una persona»). Un bot que solo acepta botones repite la frustración del IVR telefónico.

## Personalidad y tono de marca: la guía de voz

La **personalidad** (*persona* o *personality*) de un bot es el conjunto de rasgos estables con que habla: formal o cercano, directo o cálido, con humor o sin él. El **tono** (*tone*) es cómo esa personalidad se ajusta a cada momento: la misma persona no habla igual cuando te saluda que cuando te informa que tienes una deuda vencida.

> **Imagínalo así.** Piensa en una buena maestra. Su personalidad no cambia en todo el año: es clara, paciente y exigente. Pero su tono sí cambia: es alegre en la presentación del primer día, firme cuando hay que cumplir una regla y suave cuando un alumno está pasando por algo difícil. Si un día hablara como otra persona, los alumnos lo notarían de inmediato. Con un bot pasa lo mismo.

La herramienta para fijarlas es la **guía de voz** (*voice guide*): un documento corto, escrito antes de redactar los flujos, que todos los que escriben mensajes deben seguir. La de Pía tiene cuatro partes:

- **Cuatro adjetivos**: Pía es **cercana, clara, resolutiva y nunca condescendiente**.
- **Reglas de estilo**: tutea; mensajes de 40 palabras o menos; una pregunta por mensaje; sin jerga de sistema; sin emojis ni signos de exclamación cuando el tema es dinero, una falla o un reclamo; nunca culpa al cliente; nunca promete lo que no controla («garantizado», «seguro que»).
- **Lo que siempre dice**: que es una asistente virtual al presentarse, el siguiente paso concreto y cómo llegar a una persona.
- **Lo que nunca dice**: diagnósticos que no tiene («seguro es tu router»), plazos que no salen de un sistema, opiniones sobre la competencia, chistes sobre la deuda.

Además, la guía dice cómo cambia el tono según la situación: más cálido en el saludo; directo y sin adornos en una deuda vencida; empático y concreto en una falla; reconocer el problema y pasar a una persona en un reclamo.

> **Laboratorio interactivo: Guía de voz: el mismo mensaje en tres personalidades**
>
> Elige una situación: verás el mismo mensaje escrito con tres personalidades, una formal, la de Pía y una jovial. Debajo de cada uno, el revisor de la guía de voz marca qué reglas cumple y cuáles rompe. Al final, escribe tu propia versión: el revisor la evalúa con las mismas reglas.
>

>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/03-principios-tono-y-primer-mensaje.html#03-lab-1

El revisor del laboratorio no es un juguete: es una versión pequeña de algo que los equipos maduros usan. Las reglas mecánicas de la guía (longitud, número de preguntas, palabras prohibidas, emojis en temas sensibles) se pueden revisar con un programa, igual que un corrector ortográfico, y se corren cada vez que alguien cambia un mensaje. Lo que no es mecánico (si el mensaje es empático o condescendiente) lo revisa una persona.

### Práctica (en el navegador): Reescribe tres mensajes con la guía de voz de Pía

Abre cualquier asistente de IA gratuito (cualquiera sirve) y pídele que reescriba tres mensajes siguiendo la guía de voz. Después pasa cada resultado por el revisor del laboratorio 1.

```
Reescribe estos tres mensajes del chatbot
de una empresa de internet y TV.
Guía de voz:
- La asistente se llama Pía: cercana, clara,
  resolutiva y nunca condescendiente. Tutea.
- Máximo 40 palabras y una sola pregunta por mensaje.
- Sin jerga de sistema.
- Sin emojis ni exclamaciones si el tema es dinero,
  una falla o un reclamo.
- Nunca culpa al cliente ni promete lo que no controla.
- Termina con el siguiente paso.
Mensajes:
1. "Estimado usuario, su pago no pudo ser procesado
   debido a un error en la transacción. Intente nuevamente."
2. "¡Ups! 😅 Parece que olvidaste pagar tu factura.
   ¡Págala ya para evitar el corte!"
3. "Su reclamo ha sido registrado en el sistema
   y será atendido en orden de llegada."
```

1. Copia cada mensaje reescrito en el cuadro «Escribe tu versión» del laboratorio, con la situación que corresponde (el 1 y el 2 son de deuda; el 3, de reclamo).
2. Anota qué reglas rompió el asistente, si rompió alguna.
3. Pídele una segunda versión del mensaje que peor salió, diciéndole qué regla rompió.

**Qué observar:** el modelo suele cumplir el tono general, pero a menudo se pasa de largo, mete dos preguntas o agrega una promesa («lo resolveremos de inmediato») que la empresa no puede garantizar. Por eso una guía de voz no basta con dársela al modelo: se revisa lo que produce, con reglas mecánicas y con una persona.

## El mismo tono en todos los canales y en todos los flujos

Un cliente no sabe que el flujo de pagos lo escribió cobranza y el de fallas lo escribió soporte. Para él, es una sola Pía. Si en un flujo lo tutea y en otro le dice «estimado usuario», el bot parece tener dos personalidades, y eso le quita confianza justo en los momentos sensibles.

Mantener la voz cuando muchas áreas escriben es un problema de proceso, y se resuelve con tecnología:

- **Los mensajes viven en un solo lugar.** En vez de escribir textos sueltos dentro de cada flujo, los mensajes se guardan como **plantillas** (*templates*) con un identificador, en un archivo o en el gestor de contenido de la plataforma. El flujo dice «mostrar `pago.confirmar`» y el texto se mantiene aparte, con su historial de versiones.
- **Revisión automática.** Cada cambio de un mensaje pasa por un revisor como el del laboratorio antes de publicarse, igual que el código pasa por pruebas.
- **Revisión humana por muestreo.** El diseñador conversacional lee cada semana una muestra de conversaciones reales buscando quiebres de tono.
- **La guía entra al modelo.** Cuando un LLM redacta respuestas, la guía de voz es parte de sus instrucciones; aun así, su salida se revisa con las mismas reglas.

El formato sí cambia de canal a canal, aunque la voz no: en WhatsApp, mensajes cortos y botones; en el widget web, un poco más de texto y enlaces a la página donde está el cliente; en una notificación, una sola línea. Personalidad fija, formato adaptado.

> **Un caso real.** Un operador de servicios de la región que construye su bot por áreas suele descubrir el problema el día que junta todos los flujos: cobranza escribió con «usted» y en tono de aviso legal, soporte con emojis y ventas con signos de exclamación en cada línea. La corrección típica no es reescribir todo de una vez, sino crear la guía de voz, pasar todos los mensajes por un revisor automático para encontrar los peores y reescribirlos por orden de tráfico: primero los mensajes que más clientes ven.

## El primer mensaje: presentarse como bot, decir qué puede hacer y ofrecer una salida

El **primer mensaje** (*welcome message*) es la primera impresión del bot y fija las expectativas de toda la conversación. Un buen primer mensaje hace cuatro cosas, en pocas palabras:

1. **Dice quién es y qué es**: un nombre y la aclaración de que es un asistente virtual.
2. **Dice qué puede hacer**, con dos o tres ejemplos concretos, no con un «te ayudo con lo que necesites».
3. **Propone el siguiente paso**: botones o una pregunta que se responde fácil.
4. **Muestra la salida humana**: cómo llegar a una persona, sin tener que buscarla.

*Diagrama: **Anatomía del primer mensaje de Pía.** En el centro, el mensaje como se ve en WhatsApp, con sus tres botones. A los lados, cada parte numerada con su función: presentarse como asistente virtual, el alcance con ejemplos concretos, el siguiente paso con botones y la salida humana. Abajo, en gris, lo que no lleva: ni avisos legales largos, ni pedir datos antes de saber qué quiere la persona.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/03-principios-tono-y-primer-mensaje.html#03-diagrama-3))

Presentarse como bot no es solo cortesía. Es cada vez más una obligación legal: la ley SB 1001 de California, vigente desde 2019, prohíbe usar un bot para engañar sobre su naturaleza artificial cuando se busca vender algo o influir en un voto; y el artículo 50 del Reglamento de Inteligencia Artificial de la Unión Europea exige, desde agosto de 2026, que las personas sepan que interactúan con un sistema de IA, salvo que sea evidente. Pero aun donde no hay ley, ocultarlo sale caro: el cliente que descubre a mitad de un reclamo que hablaba con una máquina se siente engañado, y con razón.

Prometer de más tampoco ayuda. «Puedo ayudarte con lo que necesites» invita a pedir cosas que el bot no hace, y cada una termina en un «no entendí». Decir el alcance real («tu factura, una falla o un ticket») hace que los pedidos fuera de alcance se vayan a una persona desde el principio, sin frustración.

> **Laboratorio interactivo: Primer mensaje: qué promete, qué opciones muestra y si se presenta como bot**
>
> Arma el primer mensaje de Pía con las cuatro decisiones de arriba y mira cómo se ve. Luego observa el recorrido de 100 usuarios simulados: cuántos llegan a lo que buscaban con el bot, cuántos pasan a una persona sin frustrarse, cuántos se frustran y cuántos abandonan en el primer turno. Prueba la peor combinación que se te ocurra y luego la mejor.
>
> Modelo de ejemplo con supuestos simples (por ejemplo, con 3 botones el 93 % de quienes piden algo del alcance llega al primer intento; con texto libre, el 78 %). Sirve para comparar decisiones, no para predecir un bot real: eso se mide con usuarios reales, como verás en los capítulos 14 y 15.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/03-principios-tono-y-primer-mensaje.html#03-lab-2

## Cuando el cliente vuelve: saludo para nuevos y para conocidos

Laura escribe por tercera vez este mes. No necesita la presentación completa: ya sabe que Pía es una asistente virtual y qué puede hacer. Repetirle todo la hace sentir que el bot no la recuerda. Pero tampoco se puede saludar a cualquiera como si se le conociera.

El canal casi siempre trae un identificador: en WhatsApp, el número de teléfono; en el widget web, la sesión si el cliente inició sesión en el portal. Con él, el bot busca en el **CRM** (*Customer Relationship Management*, el sistema donde la empresa guarda a sus clientes y su historia) y adapta el saludo:

- **Cliente nuevo** (el número no está registrado): presentación completa, alcance y botones.
- **Cliente conocido sin casos abiertos**: un saludo corto que no repite el alcance: «Hola de nuevo. ¿En qué te ayudo hoy? [Mi factura] [Falla] [Otra cosa]».
- **Cliente conocido con un caso abierto**: el bot se adelanta: «Hola de nuevo. ¿Escribes por el ticket n.º 5512? [Sí] [Es otra cosa]».

Hay un límite importante: **conocer el número no es verificar la identidad**. Un teléfono se presta, se pierde o lo comparte una familia. Por eso el saludo personalizado no muestra nada sensible: ni montos, ni direcciones, ni el detalle del ticket. Eso llega después de la verificación, como viste en el capítulo 1. Que el saludo diga el nombre de la persona es una decisión de la política de privacidad de cada empresa; Pía no lo hace hasta verificar.

*Diagrama: **Qué saludo recibe cada cliente.** El mensaje entra por arriba. El bot consulta el CRM con el número del canal y sigue una de tres ramas: número desconocido, cliente conocido sin casos y cliente conocido con un caso abierto. Cada rama termina en el saludo que corresponde. La franja de abajo recuerda la frontera: todo lo de arriba se hace sin verificar identidad, así que ningún saludo muestra datos sensibles.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/03-principios-tono-y-primer-mensaje.html#03-diagrama-4))

Lo que te llevas de este capítulo: **un objetivo por turno, una voz definida por escrito y un primer mensaje que fija expectativas.** En el capítulo 4 esos mensajes se ordenan en flujos completos, con lo que pasa cuando el cliente no responde lo esperado.

### Pruébate

- **¿Qué cuatro principios del diseño conversacional se ven en un buen mensaje de bot?**
  Respuesta: Claridad (dice qué se espera del cliente), brevedad, un objetivo por turno (un dato o decisión a la vez) y confirmación progresiva antes de los pasos irreversibles.
- **¿Por qué la versión bien diseñada de un trámite suele tener más turnos y aun así es mejor?**
  Respuesta: Porque lo que cansa al cliente no es la cantidad de turnos sino tener que pensar qué responder. Turnos cortos con un solo objetivo se responden rápido y con menos errores.
- **Un menú necesita cinco opciones y el canal es WhatsApp. ¿Qué haces?**
  Respuesta: WhatsApp admite hasta tres botones de respuesta por mensaje. Se convierte en una lista (hasta 10 filas) o se parte en dos pasos, y siempre se deja una salida «Otra cosa».
- **¿Qué diferencia hay entre personalidad y tono?**
  Respuesta: La personalidad son los rasgos estables con que habla el bot; el tono es cómo esa personalidad se ajusta a cada situación, por ejemplo más cálido en un saludo y más directo en una deuda vencida.
- **¿Qué cuatro cosas hace un buen primer mensaje?**
  Respuesta: Dice quién es y que es un asistente virtual, dice qué puede hacer con ejemplos concretos, propone el siguiente paso y muestra cómo llegar a una persona.
- **¿Por qué el saludo a un cliente conocido no muestra su saldo, aunque el número de teléfono esté en el CRM?**
  Respuesta: Porque conocer el número no es verificar la identidad: un teléfono se presta o se comparte. Los datos sensibles se muestran solo después de verificar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «máxima de cantidad» de Grice y qué otras máximas propuso sobre cómo cooperan las personas en una conversación?
   Pista: busca «principio de cooperación de Grice».
2. ¿Qué es el efecto ELIZA y por qué la gente atribuye comprensión a programas muy simples?
   Pista: busca «ELIZA Weizenbaum 1966».
3. ¿Qué dice la ley de Hick sobre el número de opciones y el tiempo que tardamos en elegir?
   Pista: busca «ley de Hick-Hyman».
4. ¿Qué son las pautas de accesibilidad WCAG y qué piden sobre el lenguaje claro y los textos de botones?
   Pista: busca «WCAG 2.2 legible comprensible».
5. ¿Qué es el «valle inquietante» y se aplica también a los bots que imitan demasiado a una persona?
   Pista: busca «uncanny valley chatbots».

### Para saber más

- [Voice and Tone, de Mailchimp](https://styleguide.mailchimp.com/voice-and-tone/) · una guía de voz pública y muy citada, con ejemplos de tono por situación
- [Conversation design, de Google](https://developers.google.com/assistant/conversation-design/welcome) · la guía de diseño conversacional que Google publicó para sus asistentes
- [Interactive reply buttons messages](https://developers.facebook.com/docs/whatsapp/cloud-api/messages/interactive-reply-buttons-messages) · la documentación oficial de los botones de WhatsApp y sus límites
- [Artículo 50 del Reglamento de IA de la UE](https://artificialintelligenceact.eu/article/50/) · las obligaciones de transparencia para sistemas que conversan con personas
