---
titulo: "La base de conocimiento del bot"
curso: "Cómo construir chatbots empresariales"
posicion: "Capítulo 07 de 17"
url: https://aaramirez.github.io/chatbots-empresariales/07-base-de-conocimiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La base de conocimiento del bot

*Un modelo de lenguaje redacta muy bien lo que le pongas delante. Si le pones un artículo viejo, redacta muy bien una política vencida. Este capítulo trata del contenido que alimenta al bot: cómo se escribe, se divide, se aprueba y se mantiene vigente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/07-base-de-conocimiento.html.

Laura le pregunta a Pía: «si pago hoy, ¿cuándo me reconectan el servicio?». No es una pregunta sobre su cuenta; es una pregunta sobre una **política** de Servicios Ejemplo. La respuesta correcta no está en la facturación ni en el CRM: está escrita en algún documento. Si ese documento está bien escrito, vigente y aprobado, Pía responde bien. Si hay dos documentos que dicen cosas distintas, Pía puede responder cualquiera de las dos, con la misma seguridad.

En el capítulo 5 viste que las políticas y condiciones no las decide el modelo, sino «un artículo oficial y vigente». Este capítulo trata de ese artículo: el contenido que forma la **base de conocimiento** (*knowledge base*) del bot.

## Por qué un FAQ estático no escala a una conversación

La primera base de conocimiento de casi todas las empresas es la página de **preguntas frecuentes** (*FAQ, Frequently Asked Questions*) del sitio web: una lista de veinte preguntas con su respuesta, escrita para que una persona la lea de arriba abajo. Para un bot, ese formato se queda corto por tres razones.

- **Las personas no preguntan con las palabras del FAQ.** El FAQ dice «Plazos de reactivación del servicio»; Laura escribe «si pago hoy, ¿cuándo vuelve el internet?». Un bot que busca la pregunta exacta no la encuentra.
- **Las respuestas del FAQ suponen contexto.** «Se aplica lo dicho en el punto anterior» o «ver condiciones» funcionan en una página que se lee entera, no en un pedazo de texto que el bot saca suelto.
- **Nadie es dueño del FAQ.** Lo escribió alguien de mercadeo hace dos años, cobranza cambió la política el mes pasado y nadie actualizó la página. El FAQ dice una cosa, el sistema hace otra y el bot repite lo que dice el FAQ.

> **Imagínalo así.** Piensa en la diferencia entre el folleto que te dan en una agencia y el manual que usa la persona de la ventanilla. El folleto tiene diez preguntas y una foto bonita; se imprime una vez y se reparte durante meses. El manual tiene una ficha por trámite, con la fecha de la última actualización, quién la aprobó y qué hacer en cada caso. Cuando cambia una regla, se cambia la ficha y se retira la vieja. El bot necesita el manual, no el folleto.

## Cómo se busca y cómo se escribe para que se encuentre

Para responder con contenido, los bots actuales usan **RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación): ante una pregunta, un buscador encuentra los pedazos de contenido más parecidos, y el modelo redacta la respuesta usando solo esos pedazos y citándolos. Cómo funciona por dentro (los *embeddings*, los índices vectoriales, cómo se elige cuántos pedazos traer) está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html). Aquí interesa lo que casi siempre se descuida: **el contenido mismo**.

*Diagrama: **Dónde decide el contenido en una respuesta con RAG.** Arriba, los participantes: Laura, Pía, el buscador y la base de conocimiento. La pregunta (①) se convierte en una búsqueda (②); el buscador trae los tres fragmentos más parecidos (③ y ④); el modelo redacta solo con ellos y cita el artículo (⑤). Las notas naranjas marcan los tres puntos donde un contenido mal escrito arruina la respuesta aunque el modelo sea excelente: el fragmento correcto no se parece a la pregunta, el fragmento traído está cortado a la mitad, o vienen dos fragmentos que se contradicen.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/07-base-de-conocimiento.html#07-diagrama-1))

El buscador no entiende la política: compara textos. Trae los **fragmentos** (*chunks*) que más se parecen a la pregunta, y el modelo no ve nada más. De ahí sale la regla que guía todo el capítulo: **el bot solo puede responder bien lo que el buscador puede encontrar entero**.

## Una respuesta por artículo, títulos que son preguntas y fragmentos que se entienden solos

Antes de entrar al buscador, cada documento se divide en fragmentos. Esa división se llama **fragmentación** (*chunking*), y hay varias formas de hacerla: por tamaño fijo (cada 500 caracteres, por ejemplo), por tamaño con **solapamiento** (*overlap*, cada fragmento repite el final del anterior para no cortar ideas), por párrafo, o por sección. Ninguna técnica salva un documento mal escrito, pero un documento bien escrito se fragmenta bien casi de cualquier forma.

Tres reglas de redacción hacen la diferencia:

1. **Una respuesta por artículo** (o por sección). Un artículo que mezcla reconexión, pagos parciales y recargos produce fragmentos que hablan de todo un poco. Uno que responde una sola pregunta produce fragmentos que responden esa pregunta.
2. **Títulos que son preguntas**, escritos como las escribe un cliente. «¿Cuánto tarda la reconexión después de pagar?» se parece mucho más a lo que escribe Laura que «Reactivación: plazos operativos». Muchos equipos agregan, además, dos o tres formas alternativas de preguntar lo mismo.
3. **Fragmentos que se entienden solos** (*self-contained*). Cada sección repite lo que necesita para entenderse sin el resto: el producto, el caso, la condición. «Se reconecta en 24 horas» no sirve suelto; «El servicio de internet suspendido por falta de pago se reconecta hasta 24 horas después de que el pago se acredita» sí.

Así queda un artículo escrito para el bot:

```
# ¿Cuánto tarda la reconexión después de pagar?
También se pregunta: ¿cuándo vuelve mi internet si pago hoy?
                     ¿pagué y sigo sin servicio?

El servicio de internet o TV suspendido por falta de pago se reconecta
hasta 24 horas después de que el pago se acredita. Los pagos con enlace
o tarjeta se acreditan al momento; las transferencias, hasta el día
hábil siguiente.

Si pasaron más de 24 horas desde que el pago se acreditó y el servicio
sigue suspendido, el caso se atiende como una falla.

Dueño: Cobranza · Vigente desde: 2026-03-01 · Próxima revisión: 2026-09-01
Versión: 3 · Aprobó: jefa de Cobranza
```

El laboratorio siguiente te deja ver el efecto con el mismo contenido escrito de dos formas y cortado de cuatro.

> **Laboratorio interactivo: Fragmentación: el mismo artículo, cortado de cuatro formas**
>
> Elige cómo se escribe el artículo de políticas (un texto corrido o una sección por pregunta) y cómo se corta (tamaño fijo, tamaño con solapamiento, por párrafo o por sección). Para cada una de las cinco preguntas de clientes, mira qué fragmento trae el buscador y si contiene la respuesta completa, una parte o nada. Con tamaño fijo, mueve el tamaño y mira dónde se cortan las respuestas.
>
> El buscador trae los 2 fragmentos que más se parecen a cada pregunta. En verde, las partes de la respuesta que encontró.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/07-base-de-conocimiento.html#07-lab-1

Lo que muestra el laboratorio vale para cualquier herramienta: la técnica de corte importa, pero importa más que el texto ya venga dividido en respuestas completas. Por eso los equipos que mejor funcionan no le piden al equipo técnico «un mejor algoritmo de fragmentación»: le piden a cada área que escriba sus artículos con este formato, y luego prueban el resultado con **preguntas reales de clientes**, no leyendo el documento.

### Práctica (en el navegador): Reescribe un FAQ para el bot

Vas a convertir un texto escrito para leer de corrido en fragmentos que se entienden solos. Abre cualquier asistente de IA gratuito (cualquiera sirve) y pega este pedido.

```
Reescribe este texto como artículos de una base de
conocimiento para un chatbot. Reglas: un artículo por
pregunta; el título es la pregunta como la haría un
cliente; agrega dos formas alternativas de preguntarla;
cada artículo debe entenderse solo, sin "ver arriba".
No inventes datos que no estén en el texto.

Texto: "Reactivación y pagos. Una vez acreditado el pago,
el servicio se reactiva dentro de las 24 h. Ver arriba
los medios de pago: las transferencias demoran un día
hábil. No se admiten pagos parciales salvo convenio con
Cobranza. Lo anterior aplica también a TV."
```

1. Cuenta cuántos artículos salieron y qué pregunta responde cada uno.
2. Toma un artículo cualquiera, tápale el título y léelo: ¿se entiende de qué servicio y en qué caso habla?
3. Busca si el asistente agregó algo que no estaba en el texto original (un plazo, un medio de pago, un número de teléfono).

**Qué observar:** el texto original tenía al menos tres respuestas mezcladas (plazo de reconexión, demora de las transferencias y pagos parciales) y dos referencias que solo funcionan en la página completa («ver arriba», «lo anterior»). Los artículos nuevos deberían nombrar el servicio en cada uno. Si el asistente inventó un dato, acabas de ver por qué todo contenido generado pasa por la aprobación de su dueño antes de publicarse.

## Fuentes de verdad: un dueño por tema, vigencia y qué hacer cuando dos fuentes se contradicen

Una **fuente de verdad** (*source of truth*) es el documento o sistema que manda sobre un tema: si otro dice algo distinto, el otro está mal. El problema de las empresas no es que no tengan fuentes de verdad, sino que tienen varias que creen serlo: la política de cobranza, el FAQ del sitio, el guion de los agentes, una presentación de mercadeo y un correo del gerente.

La base de conocimiento resuelve eso con tres reglas:

- **Un dueño por tema.** Cada tema tiene un área responsable con nombre: la reconexión es de Cobranza, los planes y precios son de Producto, la instalación es de Operaciones. Solo el dueño aprueba lo que se publica de su tema.
- **Vigencia explícita.** Cada artículo dice desde cuándo vale, hasta cuándo (si se sabe) y cuándo se revisa. Un artículo sin fecha de revisión es un artículo que nadie va a revisar.
- **Jerarquía para los conflictos.** Si dos fuentes se contradicen, gana la del dueño del tema; entre dos del mismo dueño, la vigente más reciente; y si nada vigente responde, el bot dice que no lo sabe y ofrece una persona. Además, todo conflicto detectado se avisa a los dueños: el bot no debe ser el lugar donde la empresa descubre sus contradicciones, pero a veces lo es.

*Diagrama: **La ficha de un artículo y la jerarquía de fuentes.** A la izquierda, un artículo de la base de conocimiento con sus metadatos: la pregunta, las formas alternativas, la respuesta y, abajo, el dueño, la vigencia, la versión y el estado de aprobación. A la derecha, el orden en que se resuelve un conflicto: primero se descartan los artículos no aprobados o vencidos, después gana el del dueño del tema y, entre dos del mismo dueño, el más reciente. Si no queda ninguno, la respuesta es «no lo sé» y un traspaso.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/07-base-de-conocimiento.html#07-diagrama-2))

Esos metadatos no son burocracia: el buscador los usa. Antes de buscar por parecido, se **filtran** los fragmentos por estado (solo aprobados), por vigencia (solo los que valen hoy) y, si hace falta, por público (un artículo interno para agentes no se le muestra a un cliente). Así, un artículo vencido puede seguir guardado para la historia, pero nunca llega al modelo.

> **Laboratorio interactivo: Dos fuentes que se contradicen**
>
> Hay dos artículos sobre la reconexión: el de Cobranza dice «hasta 24 horas» y una página de una campaña de Mercadeo dice «en 4 horas». Cambia la fecha de hoy, las fechas de vigencia, el dueño y el estado de cada uno, y activa o desactiva las reglas de la base de conocimiento. Mira qué fragmentos llegan al modelo, qué responde Pía y qué artículo cita.
>
> Se usa en la página: https://aaramirez.github.io/chatbots-empresariales/07-base-de-conocimiento.html#07-lab-2

## Curaduría y versionado: quién aprueba, cómo se publica y cómo se audita

El contenido del bot se trata como el código: tiene un ciclo de vida, versiones y un registro de cambios. A ese trabajo se le llama **curaduría** (*content curation*).

*Diagrama: **El ciclo de vida de un artículo.** De izquierda a derecha: un borrador lo escribe el área o el diseñador conversacional; pasa una revisión de forma (que se entienda solo y tenga título de pregunta) y una aprobación del dueño del tema; se prueba en un entorno de pruebas con preguntas reales; se publica con versión y fecha. Desde ahí, dos caminos vuelven al principio: la revisión periódica, cuando llega su fecha, y el cambio de la política, que obliga a una versión nueva. Abajo, a la derecha, el retiro: la versión vieja se marca como vencida, se saca del índice y se guarda para auditoría.* ([ver el diagrama](https://aaramirez.github.io/chatbots-empresariales/07-base-de-conocimiento.html#07-diagrama-3))

Los pasos que más se olvidan son dos. El primero es **probar antes de publicar**: un artículo nuevo puede «robarle» preguntas a otro que estaba bien, porque se parece más a ellas. Por eso cada cambio se prueba con un juego de preguntas reales que deben seguir encontrando el artículo correcto (en el capítulo 15 se verá como prueba de regresión). El segundo es **retirar lo viejo**: publicar la versión nueva no borra la anterior del índice. Si nadie la retira, las dos conviven y el buscador elige cualquiera.

Para auditar, cada respuesta del bot guarda qué artículo y qué versión citó. Así, si un cliente reclama «el bot me dijo cuatro horas», se puede saber qué texto leyó el modelo ese día, quién lo aprobó y desde cuándo estaba publicado. Las herramientas varían: un gestor de contenidos con flujo de aprobación, la base de conocimiento de la propia plataforma del bot o simples archivos de texto en un repositorio con historial. Lo que no varía es el principio: **nada se publica sin dueño, versión y fecha**.

### Práctica (en la terminal): Compara dos versiones de un artículo

Vas a crear dos versiones de un artículo y a pedirle al sistema que muestre exactamente qué cambió, como lo hace un repositorio con historial. Los comandos crean dos archivos pequeños, `v1.txt` y `v2.txt`, en la carpeta donde estés; puedes borrarlos al terminar.

```
# Windows (PowerShell)
Set-Content v1.txt "La reconexión se hace hasta 24 horas después del pago.","Dueño: Cobranza. Vigente desde 2026-03-01. Versión 3."
Set-Content v2.txt "La reconexión se hace hasta 4 horas después del pago.","Dueño: Cobranza. Vigente desde 2026-12-01. Versión 4."
Compare-Object (Get-Content v1.txt) (Get-Content v2.txt)

# macOS y Linux
printf 'La reconexión se hace hasta 24 horas después del pago.\nDueño: Cobranza. Vigente desde 2026-03-01. Versión 3.\n' > v1.txt
printf 'La reconexión se hace hasta 4 horas después del pago.\nDueño: Cobranza. Vigente desde 2026-12-01. Versión 4.\n' > v2.txt
diff -u v1.txt v2.txt
```

1. Ejecuta las tres líneas de tu sistema.
2. En Windows, las líneas con `<=` son de la versión 1 y las de `=>`, de la versión 2. En macOS y Linux, las que empiezan con `-` son de la versión 1 y las de `+`, de la versión 2.
3. Cambia en `v2.txt` solo la fecha, vuelve a comparar y mira qué línea aparece ahora.

**Qué observar:** la comparación muestra solo las líneas que cambiaron, con su versión de origen. En una base de conocimiento, esa diferencia es lo que revisa el dueño antes de aprobar, y lo que se consulta cuando alguien pregunta «¿qué decía el bot el mes pasado y por qué?». Un cambio de 24 a 4 horas en una política es una línea; sin historial, sería imposible saber cuándo pasó.

## Datos vivos frente a contenido: la deuda se consulta al sistema

No todo lo que sabe el bot debe estar en la base de conocimiento. Hay dos clases de información, y mezclarlas es uno de los errores más caros:

| Contenido (va a la base de conocimiento) | Datos vivos (se consultan al sistema en cada conversación) |
|---|---|
| cuánto tarda la reconexión | si el servicio de Laura está suspendido |
| qué medios de pago se aceptan | cuánto debe Laura y cuándo vence |
| qué incluye cada plan | qué plan tiene Laura y si puede cambiarlo |
| cómo se reporta una falla | si hay una avería en su zona y el estado de su ticket |
| horario de atención de las agencias | si hay agentes disponibles en este momento |

La regla de la columna derecha es tajante: **un dato que cambia por cliente o por minuto nunca se copia a un documento**. Si alguien exporta una tabla de saldos al índice del bot «para que responda más rápido», el bot responderá con el saldo de ayer, y lo hará con seguridad. La deuda se pregunta a la facturación, en vivo y con la identidad verificada, como en el capítulo 5. Lo mismo vale para los precios y las promociones: aunque parezcan contenido, cambian con campañas y fechas, y conviene que salgan del catálogo de productos, no de un párrafo.

La mejor respuesta suele combinar las dos columnas. «Si pago hoy, ¿cuándo me reconectan?» se responde con el artículo (hasta 24 horas después de acreditado el pago) y con el dato vivo (tu pago de hoy con enlace ya está acreditado). El artículo da la regla; el sistema dice cómo se aplica a Laura.

> **Un caso real.** Un operador de servicios de la región que carga en el bot todos los documentos que encuentra (manuales internos, presentaciones, el FAQ viejo y el nuevo) suele ver en la primera semana respuestas con plazos distintos para la misma pregunta. El arreglo que funciona no es técnico: es nombrar un dueño por tema, sacar del índice todo lo que no tenga dueño y fecha, y volver a cargar solo lo aprobado. La base queda más chica y responde mejor.

## Caso Air Canada: el bot que inventó una política y la empresa que tuvo que cumplirla

En el capítulo 1 viste el resultado del caso. Aquí interesa cómo se produjo, porque es una lección de base de conocimiento.

En noviembre de 2022, tras la muerte de su abuela, un pasajero le preguntó al chatbot de Air Canada por la tarifa especial por duelo. El bot le respondió que podía comprar el pasaje a precio normal y pedir el descuento después, dentro de los 90 días siguientes. En la misma respuesta, el bot incluyó un enlace a la página oficial de la política de duelo, que decía lo contrario: el descuento no se aplicaba a viajes ya realizados. El pasajero confió en el bot, viajó y pidió la diferencia. La aerolínea se negó.

En febrero de 2024, el tribunal civil de Columbia Británica falló a favor del pasajero. La aerolínea argumentó que el chatbot era una entidad separada, responsable de sus propios actos, y que el pasajero debió leer la página enlazada. El tribunal no lo aceptó: el chatbot es parte del sitio de la empresa, la empresa responde por toda la información de su sitio, y el cliente no tenía por qué saber que una parte del sitio era más confiable que otra. Ordenó pagar la diferencia más intereses y costos.

> **En la práctica.** **Lo que el caso enseña sobre el contenido.** El bot tenía a mano la fuente correcta: la enlazó. Pero su respuesta no salió de esa fuente, o salió de otra que decía otra cosa. Tres controles de este capítulo habrían cortado la cadena: que las políticas se respondan **solo** con un artículo aprobado y vigente, citado y con el texto de la respuesta pegado a él; que cuando el bot no encuentre una fuente que responda exactamente, diga que no lo sabe y ofrezca una persona; y que los conflictos entre fuentes se detecten y se corrijan antes de que un cliente los encuentre. Ninguno de los tres depende de un modelo más inteligente.

Lo que te llevas de este capítulo: **el contenido del bot es un producto con dueño, fuente autorizada, vigencia y versiones.**

### Pruébate

- **¿Por qué un FAQ escrito para leerse de corrido funciona mal en un bot con RAG?**
  Respuesta: Porque los clientes no preguntan con sus palabras, sus respuestas suponen el contexto de la página («ver arriba») y casi nunca tiene un dueño que lo mantenga vigente. El buscador saca pedazos sueltos que no se entienden solos.
- **¿Qué tres reglas de redacción ayudan más a que un artículo se recupere bien?**
  Respuesta: Una respuesta por artículo, títulos que son preguntas como las haría un cliente (con formas alternativas) y fragmentos que se entienden solos.
- **Dos artículos dicen plazos distintos de reconexión. ¿Cómo se decide cuál usa el bot?**
  Respuesta: Se descartan los no aprobados y los vencidos; gana el del dueño del tema; entre dos del mismo dueño, el vigente más reciente. Si no queda ninguno, el bot dice que no lo sabe y ofrece una persona, y el conflicto se avisa a los dueños.
- **¿Por qué publicar la versión nueva de un artículo no basta?**
  Respuesta: Porque la versión vieja sigue en el índice si nadie la retira, y el buscador puede traer cualquiera de las dos. El retiro es un paso explícito del ciclo de vida.
- **¿Por qué la deuda de Laura no va en la base de conocimiento?**
  Respuesta: Porque cambia por cliente y por minuto. Una copia en un documento queda vieja enseguida y el bot la repetiría con seguridad. Se consulta en vivo a la facturación, con identidad verificada.
- **En el caso Air Canada, ¿qué argumentó la aerolínea y qué decidió el tribunal?**
  Respuesta: La aerolínea dijo que el chatbot era una entidad separada y que el cliente debió leer la página enlazada. El tribunal decidió que la empresa responde por toda la información de su sitio, chatbot incluido, y ordenó pagar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es BM25 y cómo decide un buscador por palabras qué documento se parece más a una pregunta?
   Pista: busca «BM25 ranking function».
2. ¿Qué es la similitud del coseno y por qué se usa para comparar *embeddings*?
   Pista: busca «cosine similarity vectores».
3. ¿Qué es la búsqueda híbrida y qué agrega un paso de reclasificación (*reranking*) después de buscar?
   Pista: busca «hybrid search reranking RAG».
4. ¿Qué es la tergiversación negligente (*negligent misrepresentation*) y por qué fue la figura que usó el tribunal en el caso Air Canada?
   Pista: busca «negligent misrepresentation common law».
5. ¿Qué es un gestor de contenidos «sin cabeza» (*headless CMS*) y por qué sirve para publicar el mismo contenido en un sitio y en un bot?
   Pista: busca «headless CMS».

### Para saber más

- [Moffatt v. Air Canada](https://en.wikipedia.org/wiki/Moffatt_v._Air_Canada) · el caso completo, con los argumentos de las dos partes
- [Chunking strategies for LLM applications, de Pinecone](https://www.pinecone.io/learn/chunking-strategies/) · las técnicas de fragmentación, con sus ventajas y límites
- [Retrieval-augmented generation](https://en.wikipedia.org/wiki/Retrieval-augmented_generation) · un panorama de RAG, sus variantes y sus límites
