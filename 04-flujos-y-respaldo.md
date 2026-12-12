---
titulo: "Flujos, especificación de casos de uso y manejo de errores"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 04 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/04-flujos-y-respaldo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Flujos, especificación de casos de uso y manejo de errores

*Un bot no se queda trabado por falta de inteligencia: se queda trabado porque nadie escribió qué hacer cuando el cliente responde algo inesperado. Este capítulo convierte un pedido en un flujo especificado, con sus caminos de excepción y un respaldo que termina en una persona.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/04-flujos-y-respaldo.html.

Laura escribe «no tengo internet». En el capítulo 2, el clasificador reconoció la intención `reportar_falla`. En el capítulo 3, aprendiste a escribir cada mensaje. Falta lo del medio: **qué pasa después, en qué orden y qué hace el bot cuando algo no sale como se esperaba**. Eso es un flujo.

La mayoría de los bots que fracasan no fallan en el camino feliz, el recorrido en que todo sale bien. Fallan en lo que nadie diseñó: el cliente responde «no sé», el sistema de tickets no contesta, la dirección registrada es otra. Este capítulo enseña a diseñar esos caminos antes de construir, no a improvisarlos en producción.

## Del pedido del usuario al flujo: nodos, ramas, condiciones y salidas

Un **flujo conversacional** (*conversational flow*) es la secuencia estructurada de pasos con que el bot resuelve un pedido. Se dibuja como un grafo: **nodos** (*nodes*), que son los pasos, unidos por **ramas** (*branches*), que son los caminos posibles según lo que pase en cada paso.

> **Imagínalo así.** Piensa en las instrucciones de un electrodoméstico para resolver problemas: «¿La luz está encendida? Si no, revise el enchufe. Si sí, ¿hace ruido? Si hace ruido, llame al servicio técnico». Cada pregunta es un nodo, cada «si» es una rama, y todas terminan en algo: está resuelto o hay que llamar a alguien. Un buen manual no tiene ninguna rama que termine en «...y entonces no sabemos». Un buen flujo tampoco.

En los flujos de Pía hay seis tipos de nodo:

- **Mensaje**: el bot dice algo y sigue. «Lamento la falla».
- **Pregunta**: el bot pide algo y espera la respuesta. «¿Qué servicio falla? [Internet] [TV]». Cada respuesta posible es una rama.
- **Condición** (*condition*): el bot decide con un dato, sin preguntar. «¿Hay una avería masiva en la zona?».
- **Acción** (*action*): el bot llama a un sistema. «Crear el ticket». Toda acción tiene al menos dos ramas: salió bien o falló.
- **Salida de éxito**: el pedido quedó resuelto y el flujo termina.
- **Salida humana**: el caso pasa a una persona con el contexto (el traspaso del capítulo 9).

*Diagrama: **Las piezas de un flujo.** Arriba, los seis tipos de nodo con su forma y su color: mensaje, pregunta, condición, acción con un sistema, salida de éxito y salida humana. Abajo, un tramo del flujo «reportar una falla» armado con esas piezas. Fíjate en que la acción «verificar identidad» tiene dos ramas (verificada y fallida) y en que todas las ramas terminan en una salida: ninguna queda en el aire.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/04-flujos-y-respaldo.html#04-diagrama-1))

La regla que ordena todo el capítulo: **cada nodo tiene definido qué pasa con cada respuesta posible, incluida la que no esperabas**. Si una pregunta tiene botones [Sí] y [No], el flujo también dice qué hacer si el cliente escribe «no sé» o «mañana te digo».

## Árboles de decisión: hasta dónde crecen antes de volverse inmanejables

Un flujo con solo preguntas y condiciones, sin vueltas atrás, es un **árbol de decisión** (*decision tree*). Los árboles son fáciles de leer y de probar mientras son pequeños. El problema es que crecen multiplicando: si cada pregunta tiene 3 respuestas posibles y el flujo hace 3 preguntas seguidas, hay 3 × 3 × 3 = 27 caminos distintos. Con 5 preguntas, 243. Nadie prueba 243 caminos a mano.

Tres técnicas mantienen el árbol manejable:

- **Subflujos reutilizables** (*subflows*). «Verificar identidad» aparece en el pago, en la falla y en el cambio de datos. Se diseña una vez, como un flujo aparte con sus propias salidas (verificada o fallida), y los demás flujos lo llaman. Si mañana cambia la verificación, se cambia en un solo lugar.
- **Llenar espacios en vez de ramificar** (*slot filling*). Si el bot necesita tres datos que no dependen entre sí (servicio, desde cuándo, si hay luces en el equipo), no hace falta un árbol con todas las combinaciones: el bot pregunta solo los que faltan, en cualquier orden, y sigue cuando están todos. Si Laura escribe «no tengo internet desde ayer», el bot ya tiene dos y solo pregunta el tercero.
- **Sacar las decisiones de negocio a tablas** (*decision tables*). «Si la cuenta es empresarial y la falla es total, prioridad alta» no se dibuja como diez ramas: se escribe como una tabla de reglas que el flujo consulta, y que el área dueña puede revisar sin leer el árbol.

Una señal de alarma práctica: si el diagrama de un flujo ya no cabe en una pantalla, o si dos personas del equipo explican distinto qué hace una rama, es hora de partirlo en subflujos.

## Especificar un caso de uso antes de construirlo

Antes de dibujar el árbol, el flujo se escribe en palabras. La **especificación de caso de uso** (*use case specification*) es una plantilla que documenta un flujo antes de construirlo, para que quien lo diseña, quien lo programa y quien lo prueba trabajen sobre lo mismo y no sobre tres interpretaciones del mismo pedido.

Esta es la de «reportar una falla» de Pía:

| Campo | Reportar una falla |
|---|---|
| **Actor** | cliente residencial con servicio de internet o TV |
| **Disparador** | intención `reportar_falla` o botón «Una falla» |
| **Precondiciones** | identidad verificada; cuenta activa (si el servicio está suspendido por mora, el caso va al flujo de pago y reconexión) |
| **Flujo principal** | 1. verificar identidad · 2. revisar avería masiva en la zona: no hay · 3. preguntar qué servicio falla · 4. reinicio guiado: sigue igual · 5. confirmar la dirección · 6. crear el ticket · 7. informar número y plazo |
| **Flujos alternos** | hay avería masiva: aviso con hora estimada y oferta de avisar por el chat · ya funciona tras reiniciar: cierre · no sabe reiniciar: guía paso a paso |
| **Flujos de excepción** | verificación fallida 3 veces: persona · dirección distinta: persona · la mesa de ayuda no responde: disculpa, caso pendiente y persona · pide una persona: persona |
| **Criterio de éxito** | ticket creado con cuenta, servicio, dirección confirmada y reinicio probado; la clienta recibe número y plazo |
| **Canal y riesgo** | WhatsApp y web · riesgo medio: un diagnóstico errado cuesta una visita técnica |

Los **flujos alternos** (*alternative flows*) son variantes válidas del camino principal; los **flujos de excepción** (*exception flows*) son lo que pasa cuando algo falla. El error más común es dejar estos dos para después: nunca se escriben y el desarrollador improvisa en el código un comportamiento que nadie revisó.

El **criterio de éxito** (*success criterion*) merece una línea aparte. «El bot ayuda al cliente» no es un criterio: no se puede probar. «Ticket creado con estos cuatro datos y número informado a la clienta» sí lo es, y de él salen directo los casos de prueba del capítulo 15.

Los equipos que versionan su bot guardan la especificación junto a los flujos, como texto, en el mismo repositorio. Así, un cambio en el flujo y un cambio en la especificación se revisan juntos:

```
caso_de_uso: reportar_falla
actor: cliente residencial
disparador: [intencion: reportar_falla, boton: "Una falla"]
precondiciones: [identidad_verificada, cuenta_activa]
excepciones:
  verificacion_fallida_3_veces: traspaso_humano
  direccion_distinta: traspaso_humano
  mesa_de_ayuda_no_responde: traspaso_humano
exito: [ticket_creado, numero_informado]
riesgo: medio
```

### Práctica (en el navegador): Dibuja el flujo como texto con Mermaid

Mermaid es un lenguaje gratuito para dibujar diagramas a partir de texto, muy usado para documentar flujos en repositorios de código. Su editor en línea, [mermaid.live](https://mermaid.live/), no pide registro. Borra el ejemplo que trae y pega esto:

```
flowchart TD
  A[Lamento la falla] --> B{Verificar identidad}
  B -- verificada --> C{¿Avería masiva?}
  B -- 3 intentos fallidos --> P([Persona])
  C -- sí --> M([Aviso de avería])
  C -- no --> D[¿Probaste reiniciar?]
  D -- ya funciona --> R([Resuelto])
  D -- sigue igual --> E[¿Visita en Calle Ejemplo 123?]
  E -- sí --> T{Crear ticket}
  E -- no --> P
  T -- creado --> K([Ticket 5512])
```

1. Mira el diagrama que aparece a la derecha y cuenta las salidas (las cajas redondeadas).
2. Busca la acción «Crear ticket»: tiene una sola rama. Agrega al final la línea ` T -- sistema caído --> P` y mira cómo cambia el dibujo.
3. Agrega la rama de la guía de reinicio: ` D -- no sé cómo --> G[Guía de reinicio]` y decide tú adónde va `G` después.

**Qué observar:** el diagrama y la especificación son el mismo flujo en dos formas, y escritos como texto se pueden versionar y comparar línea por línea. La acción «Crear ticket» venía sin rama de fallo: es el hueco más común en los flujos reales, y un diagrama lo deja a la vista si te acostumbras a contar las ramas de cada acción.

## Los tres fallos distintos: no entiende, no puede y el usuario se frustra

Cuando algo sale mal en una conversación, casi siempre es uno de tres fallos, y cada uno pide una respuesta distinta. Tratarlos con el mismo «no entendí» es el error de diseño más visible de los bots.

1. **No entiende** (fallo de comprensión). El clasificador no reconoce la intención o la confianza queda bajo el umbral, o el dato que el cliente dio no tiene el formato esperado («mi cuenta es la de mi mamá»). La respuesta es ayudar a decirlo de otra forma.
2. **No puede** (fallo de capacidad). El bot entendió perfectamente, pero el pedido está fuera de su alcance («quiero cambiar el titular») o el sistema que necesita no responde. Decir «no entendí» aquí es mentira y enfurece: el cliente fue claro. La respuesta es reconocer el pedido, explicar que no lo puede hacer y ofrecer el camino correcto.
3. **El usuario se frustra** (fallo de experiencia). Puede pasar con o sin los anteriores: el cliente repite el mismo mensaje, escribe en mayúsculas, usa groserías o dice «ya te dije». La respuesta es no insistir: reconocer la molestia y pasar a una persona.

*Diagrama: **Tres fallos, tres respuestas.** Cada columna es un tipo de fallo. De arriba abajo: qué pasó, con qué señal lo detecta el sistema, qué hace Pía y un ejemplo de su mensaje. Fíjate en la fila de señales: el primero lo detecta el clasificador, el segundo la lógica del flujo o un sistema que no responde, y el tercero, un detector de frustración que mira repeticiones, mayúsculas y palabras de enojo.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/04-flujos-y-respaldo.html#04-diagrama-2))

La detección de frustración se arma con señales simples combinadas: el mismo mensaje repetido, varios respaldos seguidos, mayúsculas sostenidas, signos repetidos («???»), palabras como «inútil» o «ya te dije», y en bots con LLM, un **análisis de sentimiento** (*sentiment analysis*) que estima si el mensaje es negativo. Ninguna señal sola es confiable; juntas, funcionan bien.

## El respaldo progresivo: reformular, ofrecer opciones, acotar y escalar

El **respaldo** (*fallback*) es el camino que se activa cuando el bot no entiende. El peor respaldo posible es el más común: repetir «no entendí, intenta de nuevo» hasta que el cliente se rinde. El cliente no sabe qué hizo mal, así que vuelve a escribir lo mismo, y recibe lo mismo.

El **respaldo progresivo** (*progressive fallback*) cambia de estrategia en cada intento, de la más abierta a la más guiada:

1. **Reformular**: pedir lo mismo con otras palabras y con un ejemplo. «Perdón, no te entendí bien. ¿Me cuentas en pocas palabras qué necesitas? Por ejemplo: «no tengo internet»».
2. **Ofrecer opciones**: si escribir no funcionó, botones. «Puedo ayudarte con esto: [Mi factura] [Una falla] [Un ticket] [Otra cosa]».
3. **Acotar la pregunta**: reducir a algo que se responde con sí o no. «Para ir por partes: ¿es sobre algo que te cobramos? [Sí] [No]».
4. **Escalar**: pasar a una persona con todo lo que el cliente escribió, para que no repita nada.

*Diagrama: **La escalera del respaldo.** Cada escalón es un intento, de arriba abajo, con el mensaje que usa Pía. A la izquierda, el contador de intentos que guarda la sesión. Si en cualquier escalón el cliente responde algo que el bot entiende, vuelve al flujo donde estaba (flechas verdes) y el contador se reinicia. Si se detecta frustración, hay un atajo directo al último escalón, sin pasar por los demás.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/04-flujos-y-respaldo.html#04-diagrama-3))

Por dentro, el respaldo es estado: la sesión guarda un **contador de respaldos** por conversación y el escalón en que va. Cada evento de respaldo se registra con el mensaje que no se entendió, el estado del flujo y el escalón. Ese registro vale oro: los mensajes que caen en respaldo son, literalmente, la lista de lo que el bot todavía no sabe, y de ahí salen los ejemplos de entrenamiento y los flujos nuevos (capítulo 14).

## Cuántos reintentos antes de pasar a una persona

No hay un número universal, pero la práctica de la industria converge en **uno o dos respaldos** antes de escalar. La razón es una cuenta simple. Cada respaldo recupera a algunos clientes, pero también pierde a otros que se cansan y se van; y la proporción que se va crece con cada «no entendí». Pocos reintentos mandan demasiados casos a las personas, que cuestan más; muchos reintentos ahorran agentes, pero pierden clientes, que cuestan mucho más.

Tres reglas completan el diseño:

- **Nunca repetir el mismo mensaje dos veces.** Si el escalón 1 falló, el 2 es distinto.
- **La frustración corta camino.** Un cliente que escribe «¡¡¡QUIERO HABLAR CON ALGUIEN!!!» no pasa por el escalón 2.
- **El pedido explícito de una persona se respeta de inmediato.** No es un fallo: es una opción que el primer mensaje prometió.

> **Laboratorio interactivo: Respaldo: reintentos, reformulación y escalamiento**
>
> Arriba, conversa con un bot que no entiende casi nada: escribe mensajes raros y mira qué escalón usa en cada intento. Prueba también uno enojado, en mayúsculas. Abajo, ajusta cuántos reintentos hay antes de escalar, qué estrategias usa la escalera y si se detecta la frustración, y mira qué pasa con 1.000 conversaciones que empezaron con un «no entendí»: cuántas recupera el bot, cuántas pasan a una persona y cuántas se pierden.
>
> Supuestos del ejemplo: en cada escalón, repetir «no entendí» recupera al 12 % de quienes siguen, reformular al 35 %, las opciones al 50 % y acotar al 40 %. Tras cada fallo se va el 15 % (el 30 % si el bot repitió el mismo mensaje), y esa proporción sube con cada intento si nadie detecta la frustración. Cada caso que llega a una persona cuesta US$ 3,50.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/04-flujos-y-respaldo.html#04-lab-2

> **En la práctica.** **El IVR telefónico como lección.** Durante años, los menús telefónicos de «marque 1» atraparon a los clientes en bucles de «opción no válida» sin salida visible. Las buenas prácticas de atención al cliente terminaron por pedir lo que este capítulo recomienda para el chat: una forma clara de llegar a una persona y no repetir indefinidamente el mismo mensaje. El chat heredó la tecnología del IVR; conviene no heredar también sus vicios.

## El flujo de «reportar una falla» del asistente, de la especificación al árbol

Con todas las piezas, el flujo de Pía queda así. Primero, la vista de secuencia: quién le habla a quién y en qué orden, cuando todo sale bien.

*Diagrama: **Flujo de «reportar una falla» paso a paso.** Los participantes están arriba: Laura, Pía y tres sistemas (identidad, monitoreo de red y mesa de ayuda). El tiempo corre hacia abajo y cada flecha numerada es un mensaje. Las fases de la derecha separan verificar (①–③), diagnosticar (④–⑦) y registrar (⑧–⑫). Las notas en naranja marcan dónde se desvían los flujos de excepción de la especificación: si la mesa de ayuda no responde, el caso pasa a una persona en lugar de quedarse colgado.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/04-flujos-y-respaldo.html#04-diagrama-4))

Después, la vista de árbol, que es la que se construye y se prueba. El laboratorio siguiente trae el flujo completo y un borrador con los huecos típicos de un flujo sin especificar. Recórrelo como cliente y deja que el validador te diga lo que falta.

> **Laboratorio interactivo: Editor de flujos: arma «reportar una falla» y recórrelo como cliente**
>
> Carga el «borrador con huecos» y mira el árbol: los nodos con borde punteado y un «?» debajo tienen ramas sin destino, y la flecha naranja punteada es una vuelta atrás. Corrige cada rama eligiendo su destino en la tabla de abajo, hasta que el validador no marque problemas. Después usa «Recorrer como cliente»: elige respuestas como si fueras Laura (en los nodos de sistema, eliges lo que responde el sistema) y comprueba que todo camino termina en una salida.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/04-flujos-y-respaldo.html#04-lab-1

Si recorres el borrador, vas a dar con los tres huecos que aparecen en casi todos los flujos reales: una acción sin rama de fallo (el sistema de tickets caído), una pregunta con una respuesta sin destino (la dirección que no coincide) y una vuelta atrás sin límite (la guía de reinicio que vuelve a preguntar lo mismo una y otra vez). Ninguno es un problema de inteligencia artificial. Todos se ven en una especificación bien hecha antes de escribir una línea de código.

Lo que te llevas de este capítulo: **cada flujo especificado antes de construirse, con sus caminos de excepción y un respaldo que termina en una persona.**

### Pruébate

- **¿Qué seis tipos de nodo tiene un flujo de Pía?**
  Respuesta: Mensaje, pregunta, condición, acción con un sistema, salida de éxito y salida humana.
- **¿Por qué toda acción con un sistema necesita al menos dos ramas?**
  Respuesta: Porque el sistema puede fallar o no responder. Si solo existe la rama de éxito, el día que el sistema se cae la conversación queda colgada.
- **Un flujo hace 4 preguntas seguidas de 3 respuestas cada una. ¿Cuántos caminos tiene y qué harías?**
  Respuesta: 3 × 3 × 3 × 3 = 81 caminos. Se reduce con subflujos reutilizables, llenando espacios en vez de ramificar cuando los datos no dependen entre sí y sacando las decisiones de negocio a tablas.
- **¿En qué se diferencian un flujo alterno y uno de excepción?**
  Respuesta: El alterno es una variante válida del camino principal (hay avería masiva, ya funciona tras reiniciar). El de excepción es lo que pasa cuando algo falla (la verificación no pasa, el sistema no responde).
- **¿Por qué no se responde «no entendí» cuando el cliente pide cambiar el titular y el bot no puede hacerlo?**
  Respuesta: Porque es un fallo de capacidad, no de comprensión: el bot entendió. Hay que reconocer el pedido, decir que no lo puede hacer y ofrecer el camino correcto.
- **¿Qué cuatro escalones tiene el respaldo progresivo de Pía?**
  Respuesta: Reformular con un ejemplo, ofrecer opciones con botones, acotar a una pregunta de sí o no y escalar a una persona con lo que el cliente escribió.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es BPMN y en qué se diferencia un diagrama BPMN de un diagrama de flujo simple?
   Pista: busca «BPMN 2.0 notación de procesos».
2. ¿Quién propuso los casos de uso en la ingeniería de software y cómo se dibujan en UML?
   Pista: busca «Ivar Jacobson casos de uso UML».
3. ¿Qué es la complejidad ciclomática y cómo mide cuántos caminos independientes tiene un programa?
   Pista: busca «complejidad ciclomática McCabe».
4. ¿Por qué el análisis de sentimiento falla con la ironía y el sarcasmo?
   Pista: busca «sentiment analysis sarcasm detection».
5. ¿Qué es un autómata finito y qué relación tiene con los grafos de estados y transiciones?
   Pista: busca «autómata finito determinista».

### Para saber más

- [Flowchart syntax, de Mermaid](https://mermaid.js.org/syntax/flowchart.html) · la sintaxis para escribir flujos como texto y versionarlos
- [Error-Message Guidelines, de Nielsen Norman Group](https://www.nngroup.com/articles/error-message-guidelines/) · las reglas clásicas para mensajes de error, que valen igual en un chat
- [Conversation design, de Google](https://developers.google.com/assistant/conversation-design/welcome) · incluye cómo diseñar los errores y los reintentos de una conversación
