---
titulo: "El proyecto: del descubrimiento al bot estable en producción"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 17 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El proyecto: del descubrimiento al bot estable en producción

*Ya tienes todas las piezas de Pía: la conversación, la plataforma, los canales, los flujos, la seguridad, el costo, las métricas y las pruebas. Falta el orden. Este capítulo arma el proyecto que las lleva a producción: las fases, el equipo, el piloto, las compuertas y la decisión honesta de escalar, reducir o cerrar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html.

Durante dieciséis capítulos construiste a Pía pieza por pieza. En la vida real nadie la construye en ese orden. Un lunes, la gerencia de Servicios Ejemplo dice «queremos un asistente en WhatsApp para fin de año», y a partir de ahí hay que decidir qué se hace primero, quién lo hace, cuándo se prueba con clientes y, sobre todo, con qué evidencia se decide seguir. Ese orden es un **proyecto de implementación** (*implementation project*), y es lo que separa a los bots que llegan a producción de los que se quedan en una demo bonita.

Este capítulo cuenta el curso otra vez, pero como proyecto: en qué fase se usa cada capítulo, quién lo hace y qué compuerta hay que pasar antes de seguir. Al final, Pía queda estable en producción, y tú, con un mapa para hacerlo con tu propio bot.

> **Imagínalo así.** Piensa en abrir un restaurante. Antes de cocinar, alguien mira el barrio, cuenta cuánta gente pasa y decide el menú corto con el que abrir. Se arma la cocina y se prueban los platos con amigos. Hay una noche de apertura suave, con pocas mesas y el chef mirando cada plato que sale. Solo después se abre al público, y durante las primeras semanas el dueño está ahí todas las noches. Si a los tres meses el local no cubre sus costos, se cambia el menú o se cierra, aunque la decoración sea preciosa. Un bot de empresa sigue el mismo camino, con los mismos momentos de verdad.

## Las fases y cómo se solapan

Un proyecto de chatbot pasa por seis **fases** (*phases*). Cada una tiene una pregunta que responder y un producto que entregar:

| Fase | Pregunta | Lo que entrega | Capítulos del curso |
|---|---|---|---|
| **Descubrimiento** (*discovery*) | ¿qué pedidos, con qué sistemas y qué riesgo? | motivos con volumen, línea base, inventario de sistemas, alcance | 1, 2 |
| **Diseño** (*design*) | ¿cómo conversa y qué hace en cada caso? | guía de voz, especificaciones, flujos, paquete de traspaso | 3, 4, 9, 10 |
| **Construcción** (*build*) | ¿cómo se arma y se conecta? | plataforma, canales, integraciones, conocimiento, guardrails | 5, 6, 7, 8, 11, 12, 16 |
| **Piloto** (*pilot*) | ¿funciona con clientes reales acotados? | resultados contra la línea base | 13, 14, 15 |
| **Despliegue** (*rollout*) | ¿aguanta al crecer? | expansión por tramos con vigilancia | 15 |
| **Operación** (*operations*) | ¿sigue funcionando cada semana? | métricas, mejoras, versiones, comité | 13, 14, 15 |

En el papel parecen una cadena. En la práctica **se solapan**, por dos razones. La primera: no se construye todo antes de probar nada; se diseña un flujo, se construye, se prueba y se aprende, y lo aprendido cambia el diseño del siguiente. La segunda: el bot crece por **olas** (*waves*). Mientras la primera ola de Pía (deuda, pago, falla y estado del ticket) está en piloto, la segunda (ventas y prospectos, capítulo 10) ya está en diseño, y cuando la primera pasa a operación, nunca sale de ahí.

*Diagrama: **Las fases del proyecto de Pía en el tiempo.** El eje horizontal son los meses. Cada barra es una fase con su color; arriba, la primera ola, y abajo, la segunda. Fíjate en tres cosas: el diseño y la construcción se cruzan, porque cada flujo se prueba apenas existe; el diseño de la segunda ola empieza mientras la primera está en piloto; y la operación, en gris de medición, es la única barra que no termina. Los rombos son las compuertas: el momento en que alguien con autoridad decide, con evidencia, si se pasa a la fase siguiente.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html#17-diagrama-1))

Una **compuerta** (*gate*) es un punto de decisión con criterios escritos de antemano: qué tiene que estar listo y qué métricas tienen que cumplirse para seguir. No es una reunión de avance; es el lugar donde un proyecto puede decir que no. La mayoría de los fracasos públicos del capítulo 1 se saltaron al menos una.

## Descubrimiento: procesos reales, sistemas a integrar y el alcance del MVP

El descubrimiento es la fase que más se acorta y la que más cuesta después. Su trabajo es mirar cómo se atiende **hoy**, no cómo dice el manual que se atiende. En Servicios Ejemplo dura tres semanas y tiene tres frentes.

**Los procesos reales.** El equipo escucha llamadas, se sienta junto a Carla y Andrés una mañana entera y cuenta los motivos de contacto de los últimos tres meses. Descubre lo que viste en el capítulo 1: cuatro motivos (cuánto debo, cómo pago, no tengo servicio y estado de mi caso) se llevan la mayor parte del volumen. Y descubre cosas que ningún documento decía: que los agentes consultan dos sistemas distintos para saber si un pago está aplicado, o que el recargo por atraso se explica de tres maneras según quién atiende.

**Los sistemas a integrar.** Cada pedido de la primera ola necesita uno o varios sistemas. El inventario dice, para cada uno, qué necesita Pía, si existe una API, quién es el dueño y qué riesgo tiene:

| Sistema | Lo que necesita Pía | ¿Hay API? | Dueño | Riesgo |
|---|---|---|---|---|
| Identidad | verificar con un código de un solo uso | sí | seguridad | alto |
| Facturación | saldo, facturas y pagos en proceso | sí, solo lectura | finanzas | alto |
| Pasarela de pagos | enlaces y avisos por webhook | sí | finanzas | alto |
| Mesa de ayuda | crear y consultar tickets | parcial: no emite eventos | operaciones | medio |
| Monitoreo de red | averías masivas por zona | no: hay que construirla | red | medio |
| CRM | datos del cliente y su historia | sí | atención | medio |

Dos filas de esa tabla cambian el plan. La mesa de ayuda no avisa cuando un ticket cambia, así que los avisos proactivos del capítulo 11 se mueven a la segunda ola. Y el monitoreo no tiene API: sin ella, Pía no sabe si hay una avería masiva y abriría mil tickets por la misma caída. Esa integración pasa a ser la primera tarea de construcción.

**El alcance del MVP.** El **producto mínimo viable** (*MVP, Minimum Viable Product*) es la versión más pequeña que entrega valor real y permite aprender. Para Pía es la primera ola, en el widget web para clientes ya autenticados y en WhatsApp, con la prueba de idoneidad del capítulo 1 como filtro. Tan importante como lo que entra es lo que queda **fuera de alcance** por escrito: ventas, reclamos de cobro (siempre a una persona), cambios de plan y traslados. Escribirlo evita que el alcance crezca solo en cada reunión.

El descubrimiento termina con un documento corto: los motivos con su volumen, la **línea base** de cada uno (capítulo 14), el inventario de sistemas, el alcance y lo que queda fuera, los riesgos y las **condiciones de apagado** (*stop conditions*): qué resultado detiene el proyecto, escrito antes de empezar, cuando todavía nadie está enamorado de él.

## El equipo del proyecto y los roles que quedan después

Un chatbot de empresa no lo construye «el de sistemas». Lo construye un equipo pequeño y mixto, y una parte de ese equipo se queda para siempre, porque el bot no se termina: se opera.

| Rol | Durante el proyecto | Después, en operación |
|---|---|---|
| **Patrocinador** (*sponsor*) | consigue el presupuesto y destraba decisiones entre áreas | revisa el caso de negocio cada trimestre |
| **Dueño del bot** (*product owner*) | decide el alcance, prioriza y preside las compuertas | preside el comité y responde por Pía de punta a punta |
| **Diseño conversacional** | guía de voz, especificaciones y flujos | mejora flujos con lo que dice la revisión semanal |
| **Integración y plataforma** | conecta canales y sistemas, arma los entornos | guardia técnica, versiones y costo |
| **Ingeniería de IA** | instrucciones, modelos, guardrails y evaluación | vigila la calidad del modelo y los cambios de proveedor |
| **Dueños de contenido** | curan la base de conocimiento de su área | mantienen su contenido vigente en autoservicio |
| **Calidad y equipo rojo** | baterías de pruebas y ataques | corren la regresión en cada cambio |
| **Analítica** | instrumentación, línea base y tablero | el ciclo de mejora del capítulo 14 |
| **Seguridad y cumplimiento** | revisan datos personales, pagos y riesgos | aprueban los cambios de riesgo alto |
| **Operación de atención** | agentes y supervisores prueban el traspaso | reciben los casos y avisan primero cuando algo anda mal |

*Diagrama: **El equipo que construye y el equipo que se queda.** A la izquierda, los roles del proyecto; a la derecha, el equipo de operación permanente. Las flechas sólidas son los roles que pasan completos a la operación; las punteadas, los que se quedan con menos dedicación. Abajo, en naranja, la línea que separa un presupuesto de construcción (*build*) de uno de operación (*run*): un proyecto que solo financia la izquierda deja un bot sin nadie que lo mantenga, y en pocas semanas el contenido envejece y el bot se degrada.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html#17-diagrama-2))

La última columna de la tabla es la que más se olvida en el presupuesto. Un bot sin dueños de contenido responde con la promoción del mes pasado; sin analítica, nadie ve la falsa contención; sin guardia técnica, un webhook caído deja pagos sin registrar toda una noche. El costo de esa operación también entra en el costo total por resolución del capítulo 13.

## MVP y piloto con usuarios reales y acotados

El MVP es **qué** se construye; el **piloto** (*pilot*) es **cómo** se prueba con clientes reales sin exponer a todos. Un piloto bien hecho es un experimento, y como todo experimento tiene cuatro piezas escritas antes de empezar:

1. **La cohorte** (*cohort*): quiénes participan. Pía empieza con empleados de Servicios Ejemplo que también son clientes, después con el 5 % de los clientes que escriben por WhatsApp en una región. La asignación es estable, como en la práctica del capítulo 15.
2. **La salida humana visible.** Durante el piloto, «hablar con una persona» está a un toque en cada mensaje. Un piloto que esconde la salida mide lo que el cliente soporta, no lo que el bot resuelve.
3. **Las métricas y sus umbrales**: resolución correcta, recontacto a siete días, escape, CSAT con su tasa de respuesta, costo por resolución y el **trabajo humano oculto** (*hidden human work*), las horas que los agentes pasan arreglando lo que el bot dejó a medias, que no aparecen en ningún tablero si nadie las cuenta.
4. **La decisión al final**: escalar, reducir el alcance, mantener como copiloto de los agentes o cerrar. Las cuatro son resultados legítimos de un piloto.

La comparación se hace contra la región que todavía no tiene a Pía, que hace de grupo de control (capítulo 14). Sin ese control, una baja de llamadas en diciembre puede ser Pía o puede ser que en diciembre siempre llaman menos.

## Despliegue por tramos e *hypercare*

Si el piloto pasa su compuerta, Pía crece. Pero no de golpe: por **tramos** (*stages*), y cada tramo cambia solo una cosa a la vez, para saber qué causó lo que pase después:

- **Por intención**: primero las cuatro de la primera ola; ventas solo cuando la primera ola está estable.
- **Por canal**: el widget web autenticado primero, porque la identidad ya viene resuelta; WhatsApp después.
- **Por segmento**: hogares antes que pequeños negocios, cuyas cuentas tienen más servicios y más excepciones.
- **Por porcentaje**: dentro de cada tramo, 5 %, 25 %, 50 % y 100 %, como en el capítulo 15.

Después de cada expansión viene un período de **hypercare** (vigilancia intensiva), de una a dos semanas, en que el equipo trabaja como si cada conversación fuera la primera: revisión diaria de una muestra en vez de semanal, guardia técnica extendida, umbrales de alerta más estrictos, una reunión corta cada mañana con atención para recoger lo que vieron los agentes y el interruptor de apagado a mano. El hypercare termina con criterios, no con el calendario: cuando las métricas del tramo se estabilizan y no hay incidentes abiertos de severidad alta, el tramo pasa a operación normal.

> **Un caso real.** Un operador de servicios de la región que amplía su bot de la web a WhatsApp suele descubrir en la primera semana de hypercare algo que el piloto no mostró: en WhatsApp los clientes mandan audios y fotos de la factura, y el bot solo sabía leer texto. Sin la revisión diaria, esas conversaciones habrían pasado un mes como «abandonos» en el tablero. La práctica que funciona es que el primer día de cada tramo nuevo alguien lea conversaciones al azar cada pocas horas, y que cada sorpresa se vuelva un caso de prueba antes del siguiente tramo.

## El plan de 90 días en seis tramos y las compuertas antes de producción

Todo lo anterior cabe en un ritmo que se repite en los proyectos que llegan bien a producción: noventa días desde la idea hasta una decisión informada, en seis tramos, cada uno con su compuerta. No es una ley; es un ritmo que obliga a tener evidencia antes de gastar más.

*Diagrama: **El plan de 90 días de Pía.** Una línea de tiempo de izquierda a derecha con seis tramos: elegir (días 1 a 15), fundamentar (16 a 30), probar e integrar (31 a 50), pilotar (51 a 70), decidir (71 a 85) y operar o escalar (86 a 90). Debajo de cada tramo, lo que debe quedar hecho; al final de cada uno, un rombo con su compuerta y la pregunta que la abre. La compuerta de «decidir» tiene cuatro salidas: escalar, reducir el alcance, mantener como copiloto o cerrar. Solo la primera lleva al último tramo.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html#17-diagrama-3))

| Días | Tramo | Lo que debe quedar hecho | Compuerta |
|---|---|---|---|
| 1 a 15 | **Elegir** | intención repetible y medible, dueño de negocio y de riesgo, línea base, condiciones de apagado | ¿hay dueño, línea base y condición de apagado? |
| 16 a 30 | **Fundamentar** | contenido curado con vigencia, respuestas prohibidas, límites de autoridad, diseño del traspaso, conjunto de evaluación con casos normales, límite y ataques | ¿la fuente es autorizada y el traspaso está diseñado? |
| 31 a 50 | **Probar e integrar** | prototipo integrado en el entorno de pruebas, baterías y red team, ensayo de caída de un sistema y de reversión | ¿pasa la batería y la reversión funciona? |
| 51 a 70 | **Pilotar** | cohorte acotada con salida humana visible, medición de resolución, recontacto, incidentes y trabajo oculto | ¿los resultados superan la línea base sin daños? |
| 71 a 85 | **Decidir** | comparación contra la línea base y los umbrales del día 1, decisión documentada con su evidencia | ¿escalar, reducir, copiloto o cerrar? |
| 86 a 90 | **Operar o escalar** | despliegue progresivo, manual de operación (*runbook*), guardia, tablero, auditoría mensual | ¿está lista la operación permanente? |

> **Laboratorio interactivo: Plan de 90 días: ubica las actividades y mira qué compuerta queda sin cumplir**
>
> Cada actividad del proyecto de Pía tiene un selector: ubícala en uno de los seis tramos. Empieza con el «plan apurado», el que suele proponerse en la primera reunión, y mira qué compuertas se caen y por qué. Luego corrígelo actividad por actividad hasta que las seis compuertas queden en verde, o toca «Ver la ubicación sugerida».
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html#17-lab-1

El laboratorio muestra el patrón del plan apurado: casi siempre se cae la primera compuerta, porque nadie midió la línea base ni escribió cuándo se apaga el bot. Sin línea base, el tramo «decidir» no tiene contra qué comparar, y la decisión se toma por entusiasmo.

## El scorecard de inversión: escalar, reducir o cerrar un piloto

En el tramo «decidir», el comité necesita algo más que un tablero: un **scorecard de inversión** (*investment scorecard*), una tabla que puntúa el piloto en diez dimensiones con la evidencia que hay, no con la que se espera. Cada dimensión vale de 0 a 3: **0** si no existe, **1** si es un supuesto sin evidencia, **2** si se probó en el piloto y **3** si se probó en producción, con clientes reales a escala.

| Dimensión | Pregunta de evidencia | Mínimo para escalar |
|---|---|---|
| Problema | ¿hay línea base y un resultado que el bot puede mover? | 2 |
| Repetibilidad | ¿las intenciones y sus excepciones están medidas? | 2 |
| Autoridad | ¿las fuentes y las reglas tienen dueño, permisos y vigencia? | 3 |
| Calidad | ¿supera la línea base por intención y por segmento? | 2 |
| Seguridad | ¿los daños graves están dentro de lo tolerable? | 3 |
| Traspaso | ¿pasa rápido, con contexto y con agentes disponibles? | 3 |
| Economía | ¿el costo total por resolución mejora frente al canal actual? | 2 |
| Adopción | ¿los clientes lo eligen y vuelven sin que los obliguen? | 2 |
| Operación | ¿hay guardia, monitoreo, reversión y soporte? | 2 |
| Gobierno | ¿hay dueño, comité y evidencia auditable? | 2 |

La regla es la del capítulo 1, ahora con dinero: **los riesgos no se promedian**. Un cero en autoridad, seguridad o traspaso bloquea la decisión, aunque el total sea alto. Y el comité mira, además, cuatro números que resumen todo el curso: la **resolución correcta de punta a punta** (capítulo 14), el **costo total por resolución** con los agentes incluidos (capítulo 13), la **repetición o escape** a otro canal y el **daño ponderado**, los errores contados por su gravedad y por a cuántos clientes afectaron.

> **Laboratorio interactivo: Scorecard de inversión: puntúa el piloto y mira la decisión**
>
> Puntúa las diez dimensiones de 0 a 3 con los deslizadores, o carga uno de los tres pilotos preparados: Pía después de su piloto, un asistente que promete hacerlo todo y un asistente anunciado antes de estar listo. Las barras muestran cada puntaje contra su mínimo; abajo, la decisión que corresponde y la dimensión que la frena.
>
> 0 = no existe · 1 = supuesto sin evidencia · 2 = probado en el piloto · 3 = probado en producción. Autoridad, seguridad y traspaso son críticas: un cero bloquea y para escalar piden 3.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html#17-lab-2

### Práctica (en el navegador): Puntúa dos casos públicos con el scorecard

Vas a leer la evidencia pública de un éxito y de un fracaso y a puntuarlos con las diez dimensiones. Solo necesitas el navegador; los textos están en inglés y el traductor del navegador sirve.

1. Abre [el comunicado de Bank of America sobre los diez años de Erica](https://newsroom.bankofamerica.com/content/newsroom/press-releases/2025/08/a-decade-of-ai-innovation--bofa-s-virtual-assistant-erica-surpas.html). Anota qué cifras da y en qué dimensiones del scorecard cae cada una (adopción, calidad, operación).
2. Abre [el artículo de Wikipedia sobre M, el asistente de Facebook](https://en.wikipedia.org/wiki/M_(virtual_assistant)). Busca cuántos usuarios tuvo, cómo se resolvían los pedidos y por qué se cerró.
3. Puntúa los dos casos de 0 a 3 en las diez dimensiones. Donde no haya evidencia pública, pon 1 (supuesto), no 2.
4. Anota también el nivel de evidencia de cada fuente, con los criterios del capítulo 1.

**Qué observar:** Erica junta evidencia en adopción y en operación sostenida durante años, pero casi toda la publica el propio banco (nivel B, con corroboración de prensa en algunos hitos): por eso tus puntajes de calidad y economía quedan en supuesto. En M, la dimensión que se cae primero es la economía: un asistente que intenta hacerlo todo depende de personas detrás de escena, y su costo crece con cada usuario nuevo. Fíjate en que el scorecard no premia la ambición ni la fama: premia la evidencia.

## Lo que repiten los éxitos y los anti-patrones de los fracasos

Los casos públicos que recorrieron el curso se parecen mucho entre sí cuando se los ordena. Los que funcionan repiten unas pocas decisiones; los que fracasan, unos pocos errores.

> **En la práctica.** **Tres éxitos con el mismo patrón.** **Erica, de Bank of America**, lanzada en 2018, llevaba en 2025 más de 3.000 millones de interacciones y unos 50 millones de usuarios desde su lanzamiento, según el banco. Funciona dentro de una aplicación donde la identidad ya está resuelta, combina información con acciones reales y creció por capacidades durante años, no en un lanzamiento único. **Ceba, de Commonwealth Bank of Australia**, nació en 2018 con más de 200 tareas bancarias acotadas, y el banco documentó después cómo compara cada respuesta generada con el contenido recuperado de sus fuentes, dentro de su gestión de riesgo de modelos. **El asistente interno de Morgan Stanley** no atiende clientes: ayuda a los asesores a buscar en un corpus aprobado de documentos, y el asesor conserva la decisión y la relación; el banco informó que la gran mayoría de sus equipos de asesores lo adoptó. Los tres empezaron angostos, con fuente autorizada, identidad resuelta y una persona responsable de lo que se decide.

> **En la práctica.** **Dos fracasos con causas de proyecto, no de tecnología.** **M, de Facebook** (2015-2018), prometía hacer cualquier cosa desde Messenger: reservar, comprar, organizar. Nunca pasó de unos 10.000 usuarios de prueba y, después de su cierre, la prensa especializada informó que el sistema automático había respondido como mucho el 30 % de los pedidos: el resto lo resolvían personas detrás de escena. Un alcance de «haz cualquier cosa» genera una cola infinita de excepciones, y el costo crece con cada usuario. **Nadia**, el asistente de la agencia australiana del seguro nacional por discapacidad, se presentó con gran atención y la voz de una actriz famosa; según la prensa, en 2017 ya se habían invertido más de 3,5 millones de dólares australianos sin fecha de lanzamiento, y el proyecto se estancó sin llegar a desplegarse a escala. La interfaz era cuidada; faltaban la integración con los sistemas de la agencia, la calidad de los datos y un dueño con presupuesto para operarlo.

| Lo que repiten los éxitos | El anti-patrón de los fracasos | El capítulo que lo trata |
|---|---|---|
| empezar angosto, por intención | prometer «haz cualquier cosa» | 1 |
| identidad resuelta antes del dato | conversar sin saber quién escribe | 12 |
| fuente autorizada con dueño | responder de memoria | 7 |
| acción en el sistema, con reglas | redactar compromisos | 5, 11 |
| salida humana con contexto | esconder la salida para «contener» | 9 |
| medir resolución y costo total | celebrar volumen y contención | 13, 14 |
| probar, versionar y liberar por etapas | lanzar y olvidar | 15 |
| presupuesto de operación desde el día 1 | presupuesto solo para construir | 17 |
| anunciar después de la compuerta | anunciar antes de estar listo | 17 |

Las dos últimas filas son de este capítulo. Ninguna exige un modelo mejor; exigen un proyecto mejor.

## Pía de punta a punta

Este es el final del recorrido. Pía nació en el capítulo 1 como una idea con tres ingredientes (contexto real, acción verificable y salida humana) y una regla: empezar por pocos pedidos repetibles. Diecisiete capítulos después tiene todo lo que hace falta para atender a Laura un martes cualquiera: sabe quién le escribe, consulta su deuda en vivo, le cobra sin tocar su tarjeta, abre un ticket con los datos justos, le pasa la conversación a Carla con el contexto completo cuando hay un reclamo, cuesta lo que vale, se mide por lo que resuelve y cambia cada semana sin romperse.

*Diagrama: **Pía de punta a punta: el curso como proyecto.** Cada fila es una capa de Pía, del canal (arriba) a la medición (abajo), con los colores que mantuvo todo el curso. Las columnas son las fases del proyecto: descubrimiento, diseño, construcción, piloto, despliegue y operación. En cada celda, el número del capítulo que se usa en esa fase para esa capa. Mira la columna de operación: casi todas las capas siguen activas ahí. Un bot de empresa se construye una vez y se opera para siempre.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html#17-diagrama-4))

Para ver todo junto en movimiento, el último laboratorio del curso recorre un día de Pía en producción. Cada evento enciende las piezas del curso que responden.

> **Laboratorio interactivo: Un día de Pía en producción**
>
> Elige un evento del día, de las 7:58 a las 23:00, y mira qué piezas de Pía responden y en qué capítulo se construyó cada una. Los capítulos que intervienen se encienden en el mapa del curso. Recorre los ocho eventos: abajo se cuenta cuántos capítulos del curso trabajaron en un solo día.
>

>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/17-el-proyecto-de-implementacion.html#17-lab-3

Lo que te llevas de este capítulo, y del curso: **un piloto angosto con compuertas explícitas, que escala por intención y por segmento solo si mantiene calidad y margen.**

### Pruébate

- **¿Por qué las fases de un proyecto de chatbot se solapan en vez de ir una detrás de otra?**
  Respuesta: Porque cada flujo se prueba apenas existe y lo aprendido cambia el diseño del siguiente, y porque el bot crece por olas: mientras una ola está en piloto, la siguiente se diseña, y la operación nunca termina.
- **¿Qué tres cosas debe dejar escritas el descubrimiento antes de construir?**
  Respuesta: La línea base de cada motivo, el alcance con lo que queda fuera y las condiciones de apagado. Además, el inventario de sistemas con su API, su dueño y su riesgo.
- **¿Qué diferencia hay entre un MVP y un piloto?**
  Respuesta: El MVP es qué se construye: la versión más pequeña que da valor y permite aprender. El piloto es cómo se prueba con clientes reales acotados, como un experimento con cohorte, salida humana visible, métricas con umbrales y una decisión al final.
- **¿Qué es el hypercare y cuándo termina?**
  Respuesta: Un período de vigilancia intensiva después de cada expansión: revisión diaria, guardia extendida, umbrales más estrictos y el interruptor a mano. Termina cuando las métricas del tramo se estabilizan y no hay incidentes graves abiertos, no por calendario.
- **Un piloto tiene 3 en problema, calidad, economía y adopción, pero 0 en traspaso. ¿Qué decide el scorecard?**
  Respuesta: Lo bloquea. Los riesgos no se promedian: un cero en autoridad, seguridad o traspaso impide escalar aunque el total sea alto.
- **¿Qué tienen en común los fracasos de M y de Nadia, según el capítulo?**
  Respuesta: Que sus causas fueron de proyecto: alcance sin límite y trabajo humano oculto en M; anuncio antes de la compuerta, integración y datos sin resolver y sin dueño con presupuesto de operación en Nadia.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la matriz RACI y cómo se usa para repartir responsabilidades entre las áreas de un proyecto?
   Pista: busca «matriz RACI responsable aprobador consultado informado».
2. ¿Qué es un manual de operación (*runbook*) y qué secciones suele tener?
   Pista: busca «runbook operaciones plantilla».
3. ¿Qué son los objetivos de nivel de servicio (SLO) y en qué se diferencian de un acuerdo de nivel de servicio (SLA)?
   Pista: busca «SLO SLI SLA diferencias».
4. ¿Qué es el costo total de propiedad (TCO) y qué costos de un sistema suelen quedar fuera de los presupuestos iniciales?
   Pista: busca «costo total de propiedad software».
5. ¿Qué es la gestión del cambio organizacional y por qué los agentes de atención la viven distinto que la gerencia cuando llega un bot?
   Pista: busca «gestión del cambio organizacional modelo ADKAR».

### Para saber más

- [A decade of AI innovation: BofA's virtual assistant Erica](https://newsroom.bankofamerica.com/content/newsroom/press-releases/2025/08/a-decade-of-ai-innovation--bofa-s-virtual-assistant-erica-surpas.html) · las cifras de Erica según el banco, para leerlas con los niveles de evidencia
- [M (virtual assistant), en Wikipedia](https://en.wikipedia.org/wiki/M_(virtual_assistant)) · el asistente que prometía hacer cualquier cosa
- [No launch date in sight for govt's Nadia virtual assistant (iTnews)](https://www.itnews.com.au/news/no-launch-date-in-sight-for-govts-nadia-virtual-assistant-464164) · el asistente que se anunció antes de estar listo
- [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html) · la estrategia de adopción de la IA en toda la empresa, con su portafolio y su gobierno: el siguiente nivel después de un bot
