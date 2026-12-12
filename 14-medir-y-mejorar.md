---
titulo: "Contención, desvío y satisfacción: medir y mejorar"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 14 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/14-medir-y-mejorar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contención, desvío y satisfacción: medir y mejorar

*Un tablero que dice «78 % de contención» puede estar celebrando a clientes que se rindieron. Este capítulo arma las métricas que dicen si Pía resuelve de verdad, encuentra las conversaciones que fallan sin que nadie se queje y convierte cada falla en un cambio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/14-medir-y-mejorar.html.

Pía lleva tres meses atendiendo. Consulta deudas, envía enlaces de pago, abre tickets y pasa a Carla o a Andrés los casos que no le tocan. La gerencia pregunta lo obvio: ¿funciona? Y en la reunión aparecen tres respuestas distintas. Atención dice que el bot «contiene» el 78 % de las conversaciones. Cobranza dice que las llamadas por «cuánto debo» casi no bajaron. Y el equipo de Pía muestra una encuesta con 4,6 de 5 estrellas.

Las tres cifras pueden ser ciertas a la vez, y ninguna responde la pregunta. Este capítulo enseña a medir lo que importa: si el cliente quedó **resuelto de verdad**, si dejó de usar el canal caro y si volvió por lo mismo. En el capítulo 1 viste por qué la contención engaña; aquí la vas a calcular, a desarmar y a acompañar de las métricas que la vuelven honesta.

> **Imagínalo así.** Piensa en un médico de guardia que mide su trabajo por cuántos pacientes salen del consultorio sin ser enviados al especialista. Si despacha a todos con un analgésico, su «tasa de contención» es perfecta. La pregunta que lo delata es otra: ¿cuántos volvieron a la semana con el mismo dolor? Medir un bot es lo mismo: no basta con contar quién salió; hay que saber quién se curó.

## Contención: la fórmula y la falsa contención

La **contención** (*containment rate*) es la proporción de conversaciones que terminan sin pasar a una persona:

```
contención = conversaciones terminadas sin traspaso ÷ conversaciones con una intención reconocida
```

El denominador ya es una decisión. Si se cuentan los «hola» que nunca escribieron nada más, la contención sube sola, porque nadie los traspasó. Por eso Servicios Ejemplo cuenta solo las conversaciones en las que la comprensión reconoció al menos una intención del catálogo (capítulo 2). También se decide qué hacer con una conversación que pasó a Carla pero volvió a Pía para cerrar el pago (capítulo 9): cuenta como traspasada, porque una persona trabajó en ella.

El problema es el numerador. «Terminó sin traspaso» incluye cuatro historias muy distintas:

1. Laura pidió su saldo, lo recibió y pagó. **Resuelta.**
2. Laura pidió su saldo, Pía no la entendió dos veces y Laura cerró WhatsApp. **Abandono.**
3. Laura recibió una respuesta incorrecta sobre su recargo, dijo «ok» y llamó al día siguiente. **Escape a otro canal.**
4. Laura pidió hablar con una persona, Pía no le ofreció la salida y Laura se rindió. **Rendición.**

Las cuatro suman a la contención. Solo la primera es un éxito. A las otras tres se les llama **falsa contención** (*false containment*): conversaciones que el tablero cuenta como resueltas por el bot y que el cliente vivió como un fracaso.

*Diagrama: **Qué cuenta cada métrica en 10.000 conversaciones de Pía.** La barra del centro reparte un mes de conversaciones según cómo terminaron: en verde, las que Pía resolvió; en naranja, la falsa contención (abandonos, escapes a otro canal y rendiciones); en azul, las que pasaron a una persona, resueltas o no. Las llaves de arriba muestran lo que suma la contención: verde y naranja juntos. Las de abajo, lo que suman la resolución correcta (verde más las resueltas por una persona) y el recontacto a siete días (los que volvieron por lo mismo, de cualquier tramo). La misma barra da números muy distintos según qué tramos sume cada fórmula.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/14-medir-y-mejorar.html#14-diagrama-1))

La falsa contención no se ve en el registro de la conversación: hay que buscarla fuera de ella, en lo que el cliente hizo después. Por eso la contención se publica siempre con su acompañante, la resolución correcta, que se explica más abajo. Una contención alta con una resolución baja no es un bot eficiente: es un bot que esconde trabajo, y ese trabajo llega después, más caro, al teléfono.

## Desvío: cuántos contactos dejó de recibir el canal caro

La contención mide lo que pasa **dentro** del bot. El **desvío** (*deflection*) mide lo que pasa **fuera**: cuántos contactos dejó de recibir el canal caro (el centro de llamadas, las agencias, el correo) gracias a que el bot existe. Es la métrica que más le interesa a finanzas, porque es la que mueve el costo, y también la más fácil de inflar.

La trampa más común es suponer que cada conversación de Pía es una llamada menos. No lo es. Muchas personas que hoy le escriben «¿cuánto debo?» a Pía nunca habrían llamado: habrían esperado la factura o mirado el portal. Esa **demanda inducida** (*induced demand*) es buena para el cliente, pero no ahorra una sola llamada.

Para medir el desvío hace falta una **línea base** (*baseline*): cuántos contactos habría recibido el canal caro sin el bot. Servicios Ejemplo la arma así:

| Paso | Qué se hace | Ejemplo con «cuánto debo» |
|---|---|---|
| 1. Volumen antes | llamadas por ese motivo en los meses previos al lanzamiento | 9.000 al mes |
| 2. Ajuste por clientes | el volumen esperado crece con la base de clientes | +5 %: 9.450 esperadas |
| 3. Ajuste por temporada | los meses de facturación anual o de cortes traen más llamadas | noviembre, +10 %: 10.400 esperadas |
| 4. Volumen real | llamadas por ese motivo después del lanzamiento | 7.100 |
| 5. Desvío | (esperadas − reales) ÷ esperadas | 3.300 llamadas, 32 % |

Ese 32 % se compara con las 6.500 conversaciones de Pía sobre el mismo motivo: la mitad desvió una llamada y la otra mitad era demanda nueva. Las dos mitades tienen valor, pero solo una paga el proyecto.

La mejor línea base no es un cálculo: es un **grupo de control** (*control group*). Si Pía se lanza primero en una región y la otra sigue sin bot unas semanas, la diferencia entre las dos regiones, descontada la que ya había antes, es el desvío más creíble que se puede mostrar. Es la misma lógica del ensayo del asistente Pounce de la Universidad Estatal de Georgia que viste en el capítulo 1. El costo de cada llamada desviada y de cada conversación del bot está en el capítulo 13.

## CSAT al cierre: por qué responden pocos y no siempre los mismos

La **satisfacción del cliente** (*CSAT, Customer Satisfaction Score*) se pregunta al cierre de la conversación, con un toque: «¿Te ayudé con lo que necesitabas?» y dos botones, o una escala de 1 a 5. Se calcula como la proporción de respuestas positivas sobre las respuestas recibidas.

La palabra clave es **recibidas**. En un bot, responde la encuesta una minoría, a menudo menos de uno de cada diez. Y esa minoría no se parece al resto, por tres razones:

- **Solo la ve quien llega al cierre.** El cliente que abandonó en el segundo turno nunca vio la pregunta. La encuesta mide a los sobrevivientes, y los sobrevivientes son los que mejor la pasaron.
- **Responden los extremos.** Quien quedó muy contento o muy molesto contesta más que quien quedó indiferente.
- **La pregunta cambia la respuesta.** «¿Te ayudé?» justo después de un pago aprobado recibe más «sí» que la misma pregunta después de un «no puedo darte un descuento».

Por eso el 4,6 de la reunión no dice mucho por sí solo. Se lee con su **tasa de respuesta** (cuántos contestaron sobre cuántos llegaron al cierre) y **por segmentos**: por flujo, por canal y por quién resolvió, Pía o una persona. Un CSAT de cobranza mezclado con uno de ventas promedia dos cosas que no se parecen.

### Práctica (en la terminal): El margen de error de una encuesta con pocas respuestas

Vas a calcular cuánto puede moverse un CSAT del 82 % por puro azar, según cuántas personas respondieron. Usas la aproximación normal del intervalo de confianza al 95 %: 1,96 × raíz de p × (1 − p) ÷ n. Windows lo hace con PowerShell; macOS y Linux, con awk.

```
# Windows (PowerShell)
1.96 * [math]::Sqrt(0.82 * 0.18 / 600) * 100
1.96 * [math]::Sqrt(0.82 * 0.18 / 120) * 100
1.96 * [math]::Sqrt(0.82 * 0.18 / 30) * 100

# macOS y Linux
awk 'BEGIN { print 1.96 * sqrt(0.82 * 0.18 / 600) * 100 }'
awk 'BEGIN { print 1.96 * sqrt(0.82 * 0.18 / 120) * 100 }'
awk 'BEGIN { print 1.96 * sqrt(0.82 * 0.18 / 30) * 100 }'
```

1. Ejecuta las tres líneas: son 600, 120 y 30 respuestas con el mismo 82 % positivo.
2. Anota cada resultado como «82 % ± tantos puntos».
3. Imagina que el flujo de pagos tuvo 30 respuestas este mes y el mes pasado tuvo 78 %. ¿Puedes afirmar que mejoró?

**Qué observar:** con 600 respuestas el margen ronda ±3 puntos; con 120, ±7; con 30, casi ±14. Un CSAT por flujo con pocas respuestas se mueve de un mes a otro sin que nada haya cambiado. Y ojo: el margen solo mide el azar de quiénes respondieron. No corrige el sesgo de que respondan los sobrevivientes y los extremos: ese sesgo no baja aunque lleguen mil respuestas.

## Resolución correcta de punta a punta, recontacto y escape

La **resolución correcta de punta a punta** (*end-to-end resolution*) responde la pregunta que de verdad importa: ¿la necesidad del cliente quedó atendida, y bien? Es la métrica más honesta y la más cara de medir, porque no sale de una sola fuente. Servicios Ejemplo la arma con tres evidencias:

| Evidencia | De dónde sale | Ejemplo |
|---|---|---|
| El sistema lo confirma | la facturación, la pasarela o la mesa de ayuda | el pago de F-2207 quedó registrado; el ticket 5512 se cerró y no se reabrió |
| El cliente no volvió por lo mismo | el **recontacto** en cualquier canal | Laura no escribió ni llamó por su factura en siete días |
| Una persona lo revisó | una muestra etiquetada a mano | la respuesta sobre el recargo coincide con la política vigente |

El **recontacto a siete días** (*7-day recontact*) es el porcentaje de clientes que vuelven por el **mismo motivo**, por **cualquier canal**, dentro de siete días. Las dos palabras en negrita son la parte difícil. «Mismo motivo» exige que el bot, el centro de llamadas y la mesa de ayuda clasifiquen los contactos con la misma lista de motivos. «Cualquier canal» exige reconocer a Laura en WhatsApp, en el teléfono y en la agencia como la misma persona: la identidad omnicanal del capítulo 8. Sin esas dos piezas, el recontacto se mide solo dentro del bot y se pierde justo lo que interesa.

El **escape** (*escape rate*) es un caso particular: el cliente deja la conversación con Pía y en pocas horas aparece en el canal caro. Es la señal más directa de falsa contención, y se mide cruzando la hora en que terminó la conversación con la hora de la llamada.

*Diagrama: **De dónde salen las métricas.** A la izquierda, las fuentes de eventos, cada una con su color: las conversaciones de Pía y de los agentes (orquestación), el centro de llamadas, la mesa de ayuda y la facturación (sistemas). En el centro, el almacén de eventos donde todo se une por dos llaves: el cliente, con su identidad omnicanal, y el motivo, con una sola lista para todos los canales. A la derecha, en gris de medición, lo que sale de esa unión: las métricas del tablero (contención, desvío, resolución correcta, recontacto, escape y CSAT) y las señales de falla que alimentan la cola de revisión. Si falta una de las dos llaves, el recontacto y el escape no se pueden calcular.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/14-medir-y-mejorar.html#14-diagrama-2))

El laboratorio siguiente junta todo. Mueves el **umbral de escalamiento** de Pía, la confianza mínima con la que sigue atendiendo sola antes de pasar a una persona, y miras las métricas a la vez. Un umbral bajo hace que Pía se quede con casi todo; uno alto, que pase casi todo.

> **Laboratorio interactivo: Tablero de contención: mueve el umbral de escalamiento**
>
> Mueve el umbral y mira las cuatro curvas a la vez: contención, falsa contención, resolución correcta y recontacto a siete días. Luego baja la capacidad de los agentes: cuando la cola se llena, los traspasos esperan, algunos clientes se van y la resolución cae también por ese lado. Busca el umbral que da la mayor resolución correcta y compáralo con el que da la mayor contención. Fíjate en el CSAT medido y en el que se obtendría si respondieran todos.
>
> Modelo del ejemplo, 10.000 conversaciones al mes: cada conversación llega con una confianza de Pía; con confianza alta, Pía la resuelve casi siempre, y con confianza baja, pocas veces. Las personas resuelven el 90 %, pero si los traspasos superan su capacidad, la mitad del exceso se cansa de esperar y se va. De la falsa contención, el 55 % vuelve por lo mismo en siete días. Responden la encuesta el 9 % de los resueltos por Pía, el 12 % de los atendidos por personas y solo el 2 % de la falsa contención.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/14-medir-y-mejorar.html#14-lab-1

La lección del laboratorio es que la contención **siempre** sube cuando Pía escala menos, y que la resolución correcta **no**: tiene un máximo en el medio. A la izquierda de ese máximo, Pía se queda con conversaciones que no sabe resolver; a la derecha, pasa a las personas casos que sí resolvía y llena la cola. El número que se optimiza es la resolución correcta, con el recontacto como alarma. La contención se reporta, pero no se persigue.

## Detectar conversaciones fallidas: abandono, repeticiones, frustración y escalamientos tardíos

La mayoría de las conversaciones que fallan no dejan una queja. El cliente no califica, no reclama, no pide una persona: se va. Para encontrar esas **fallas silenciosas** (*silent failures*) se buscan señales en el propio registro de la conversación, que se calculan solas sobre cada una:

| Señal | Qué se mira | Por qué indica falla |
|---|---|---|
| Abandono a mitad de flujo | la conversación termina en un estado que esperaba una respuesta | el cliente dejó el pago o el ticket a medias |
| Repetición | la misma intención dos o más veces en la conversación | la primera respuesta no sirvió |
| Respaldo repetido | dos o más «no te entendí» (capítulo 4) | la comprensión no alcanzó |
| Frustración | «no entiendes», «otra vez», mayúsculas, signos repetidos | el cliente lo dice, aunque no pida nada |
| Escalamiento tardío | pidió una persona después de muchos turnos | la salida humana llegó tarde o estaba escondida |
| Recontacto | volvió por lo mismo en siete días | la señal más fuerte, pero llega una semana después |

Ninguna señal es perfecta. «No, gracias, eso era todo» tiene un «no» y no es frustración. Un cliente que repite su número de cuenta porque Pía se lo pidió no está repitiendo una intención. Por eso las señales se validan contra una muestra que alguien revisó a mano: se mide cuántas de las conversaciones marcadas eran fallas de verdad (precisión) y cuántas de las fallas de verdad quedaron marcadas (cobertura). Una señal que marca todo satura la cola de revisión; una que marca poco deja escapar lo que importa.

> **Laboratorio interactivo: Detector de conversaciones fallidas**
>
> Tienes doce conversaciones de Pía. Activa o desactiva cada señal y ajusta sus umbrales: el detector marca las conversaciones sospechosas. Cuando estés conforme, toca «Revelar la revisión manual» y mira cuántas fallas atrapaste, cuántas falsas alarmas mandaste a la cola y cuáles se escaparon. Prueba sin la señal de recontacto y luego con ella.
>
> Una señal en su máximo queda apagada: repetición 5, respaldo 4 y turno 11 no marcan nada en este lote.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/14-medir-y-mejorar.html#14-lab-2

> **En la práctica.** **McDonald's y la toma de pedidos por voz, 2021-2024.** La cadena probó durante unos tres años, junto con IBM, un sistema de voz que tomaba los pedidos en la ventanilla de autoservicio de más de cien restaurantes de Estados Unidos. En 2024 circularon en redes sociales videos de pedidos absurdos, como cientos de nuggets agregados sin que el cliente los pidiera, y en junio de ese año la empresa anunció que terminaba la prueba (según medios como CNBC, con confirmación de la propia empresa). Más allá de la tecnología, la lección para medir es incómoda: las fallas que se volvieron públicas eran del tipo que un detector simple atrapa (el cliente corrige una y otra vez, el pedido no coincide con lo que dijo). Si una empresa se entera de sus fallas por los videos de los clientes, su medición llegó tarde.

## Revisar registros de conversación: muestreo, etiquetado y patrones de falla

Las métricas dicen **cuánto** falla Pía. Para saber **por qué**, alguien tiene que leer conversaciones. No todas: una **muestra** (*sample*) bien elegida. Servicios Ejemplo revisa cada semana unas doscientas, de tres montones:

- **Al azar**, para tener una foto honesta de lo normal. Sin este montón, el equipo solo ve problemas y pierde la proporción.
- **Marcadas por las señales**, para entender las fallas que el detector encontró.
- **Por flujo nuevo o cambiado**, para vigilar lo que se publicó esa semana (capítulo 15).

Cada conversación revisada recibe una **etiqueta** (*label*) de una lista corta y fija, para que las semanas se puedan comparar:

| Etiqueta | Qué pasó | Quién la arregla |
|---|---|---|
| No entendió | la intención o el dato no se reconoció | diseño conversacional, catálogo de intenciones |
| No pudo | un sistema falló, tardó o no tenía la función | integración (capítulo 11) |
| Contenido | la respuesta era vieja, incompleta o contradictoria | el dueño del tema en la base de conocimiento (capítulo 7) |
| Flujo | el camino era confuso, largo o sin salida | diseño conversacional (capítulo 4) |
| Traspaso | la persona llegó tarde o sin contexto | atención (capítulo 9) |
| Proceso | el bot hizo lo correcto, pero la política o el sistema de la empresa causan el problema | el área dueña del proceso |

Dos personas que etiquetan la misma conversación no siempre coinciden. Por eso, de vez en cuando, dos revisores etiquetan el mismo lote y se mide cuánto coinciden; si coinciden poco, la lista de etiquetas está mal definida. Y los registros que se revisan llevan los datos personales enmascarados, como se vio en el capítulo 12. Cómo se guardan y se consultan las trazas de cada paso del modelo, con sus herramientas de observabilidad, está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

### Práctica (en el navegador): Calcula las métricas de veinte conversaciones en una hoja de cálculo

Vas a calcular contención, falsa contención, resolución correcta y recontacto con datos inventados de Pía. Necesitas cualquier hoja de cálculo en línea (Google Sheets, Excel en la web o LibreOffice). Copia el bloque y pégalo en la celda A1; si todo queda en una columna, usa «Dividir texto en columnas» con la coma como separador.

```
id,traspaso,resuelta,volvio_7d,csat
1,no,si,no,positivo
2,no,si,no,
3,no,no,si,
4,si,si,no,positivo
5,no,si,no,positivo
6,no,no,no,
7,no,si,no,
8,si,no,si,negativo
9,no,si,no,positivo
10,no,no,si,negativo
11,no,si,no,
12,si,si,no,
13,no,si,no,positivo
14,no,no,si,
15,no,si,no,
16,no,si,no,positivo
17,si,si,no,positivo
18,no,no,no,
19,no,si,no,
20,no,si,si,
```

1. Contención: cuenta las filas con `traspaso` = no y divide por 20. Con fórmula: `=CONTAR.SI(B2:B21;"no")/20` (en inglés, `=COUNTIF(B2:B21,"no")/20`; algunas configuraciones usan coma en lugar de punto y coma).
2. Falsa contención: cuenta las filas con `traspaso` = no y `resuelta` = no (`CONTAR.SI.CONJUNTO`, en inglés `COUNTIFS`).
3. Resolución correcta: filas con `resuelta` = si y `volvio_7d` = no, sobre 20.
4. CSAT: respuestas «positivo» sobre respuestas no vacías. Anota también cuántas respondieron.

**Qué observar:** la contención da 80 %, pero 5 de esas 16 conversaciones no resolvieron nada, y la resolución correcta queda en 65 %. La fila 20 está marcada como resuelta y aun así el cliente volvió: por eso el recontacto entra en la resolución correcta. El CSAT da 78 % con solo 9 respuestas de 20, y no hay ninguna de los clientes que se fueron sin resolver y sin volver (filas 6 y 18). Es el sesgo del sobreviviente, en una hoja de cálculo.

## La mejora continua: de la falla al cambio de flujo, de contenido o de proceso

Medir sin cambiar nada es caro y no sirve. Lo que convierte las métricas en un bot mejor es un **ciclo de mejora continua** (*continuous improvement loop*) con ritmo fijo, dueños con nombre y una regla: cada patrón de falla termina en un cambio o en una decisión explícita de no cambiar.

*Diagrama: **El ciclo semanal de mejora de Pía.** Seis estaciones en círculo, en el sentido del reloj: medir (el tablero), detectar (las señales), revisar (la muestra etiquetada), priorizar (por volumen y por daño), cambiar y verificar. En la estación «cambiar», tres salidas con sus colores: un cambio de flujo o de comprensión (orquestación), un cambio de contenido (conocimiento) y un cambio de proceso que no es del bot (reglas). Todo cambio pasa por las pruebas y el despliegue del capítulo 15 antes de volver a medirse. En el centro, la pregunta que gobierna el ciclo: ¿bajó el recontacto del motivo que se tocó?* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/14-medir-y-mejorar.html#14-diagrama-3))

Tres ejemplos de Servicios Ejemplo muestran las tres salidas:

- **Cambio de flujo.** El detector marca muchas repeticiones en «cuánto debo» los días 1 de cada mes. La revisión muestra que los clientes escriben «la factura nueva» y Pía responde con la vieja, ya pagada. Se agrega un ejemplo al catálogo y una pregunta de aclaración en el flujo.
- **Cambio de contenido.** El recontacto por «recargo» es el doble que el de cualquier otro motivo. La respuesta de Pía explicaba el recargo con un artículo de hace un año. El dueño del tema lo actualiza y lo versiona (capítulo 7).
- **Cambio de proceso.** Muchas conversaciones de «no tengo internet» se abandonan durante una avería masiva: Pía hace bien su trabajo, pero el cliente quiere saber cuándo vuelve el servicio y nadie le avisa. La solución no está en el bot: operaciones empieza a publicar la hora estimada de reparación, y Pía la lee del monitoreo de la red.

El tercer ejemplo es el más valioso y el que más se olvida. Un bot conversa con miles de clientes al día, y su registro es el mejor **sensor** que tiene la empresa de lo que confunde o molesta a sus clientes. Un equipo que solo arregla al bot desperdicia la mitad de lo que aprende.

Cada cambio se verifica igual que se detectó: con la misma métrica, del mismo motivo, antes y después. Si el cambio al artículo del recargo no bajó el recontacto por recargo en tres semanas, el problema estaba en otra parte y se vuelve a revisar. Cómo se prueba y se libera el cambio sin romper otra cosa es el tema del capítulo 15.

> **Un caso real.** Un operador de servicios de la región que arma su primer tablero de chatbot suele empezar con la contención como meta del trimestre, y suele descubrir el problema en la reunión de cierre: la contención subió diez puntos y las llamadas no bajaron. Al revisar una muestra encuentran que el bot había aprendido a «cerrar» conversaciones con un menú final sin salida humana. La corrección que funciona no es técnica: cambiar la meta a resolución correcta con recontacto, dejar la contención como dato informativo y revisar cada semana una muestra al azar además de la marcada.

Lo que te llevas de este capítulo: **medir resolución correcta y recontacto, no solo contención, y convertir cada falla en un cambio.**

### Pruébate

- **¿Por qué una contención alta no prueba que el bot resuelva?**
  Respuesta: Porque cuenta toda conversación que terminó sin traspaso, y ahí entran los abandonos, los escapes a otro canal y las rendiciones. Esa falsa contención solo se ve fuera de la conversación: en el recontacto, en el escape y en la revisión de muestras.
- **Pía tuvo 6.500 conversaciones por «cuánto debo» y las llamadas por ese motivo bajaron en 3.300 frente a la línea base. ¿Qué pasó con las otras 3.200?**
  Respuesta: Son demanda inducida: clientes que le escribieron a Pía pero que sin el bot no habrían llamado. Tienen valor para el cliente, pero no desvían contactos del canal caro.
- **¿Por qué el CSAT de un bot tiende a verse mejor de lo que es?**
  Respuesta: Porque solo lo responden quienes llegan al cierre (los que abandonaron nunca ven la pregunta), responden más los extremos y la tasa de respuesta es baja. Se lee con su tasa de respuesta y por segmentos.
- **¿Qué dos piezas de la plataforma hacen falta para medir el recontacto a siete días?**
  Respuesta: Una identidad del cliente que lo reconozca en todos los canales y una sola lista de motivos que usen el bot, el centro de llamadas y la mesa de ayuda.
- **¿Por qué la resolución correcta tiene un máximo al mover el umbral de escalamiento, mientras la contención solo sube?**
  Respuesta: Con un umbral bajo, el bot se queda con conversaciones que no sabe resolver; con uno alto, pasa a las personas casos que sí resolvía y llena la cola, y la espera hace que algunos se vayan. La contención siempre sube al escalar menos, pero la resolución cae en los dos extremos.
- **El recontacto por «sin servicio» sube durante las averías masivas aunque Pía responda bien. ¿Qué tipo de cambio corresponde?**
  Respuesta: Un cambio de proceso, fuera del bot: publicar la hora estimada de reparación desde operaciones para que Pía la lea del monitoreo y la comunique.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método de diferencias en diferencias y por qué sirve para medir el efecto de un cambio cuando no se puede asignar al azar quién lo recibe?
   Pista: busca «difference in differences» y «tendencias paralelas».
2. ¿Qué es el intervalo de Wilson y por qué se prefiere a la aproximación normal cuando hay pocas respuestas o porcentajes cercanos a 0 o a 100?
   Pista: busca «Wilson score interval».
3. ¿Qué es el coeficiente kappa de Cohen y por qué no basta con el porcentaje de coincidencia entre dos etiquetadores?
   Pista: busca «acuerdo entre evaluadores kappa».
4. ¿Qué es el CES (*Customer Effort Score*) y en qué se diferencia del CSAT?
   Pista: busca «Customer Effort Score».
5. ¿Qué es el muestreo estratificado y cómo se reparte el tamaño de la muestra entre estratos de distinto tamaño?
   Pista: busca «muestreo estratificado asignación proporcional».

### Para saber más

- [Participation bias (Wikipedia)](https://en.wikipedia.org/wiki/Participation_bias) · por qué los que responden una encuesta no se parecen a los que no responden
- [McDonald's to end IBM AI drive-thru test (CNBC)](https://www.cnbc.com/2024/06/17/mcdonalds-to-end-ibm-ai-drive-thru-test.html) · el fin de la prueba de pedidos por voz
- [Survivorship bias (Wikipedia)](https://en.wikipedia.org/wiki/Survivorship_bias) · el sesgo de medir solo a quienes llegaron al final
