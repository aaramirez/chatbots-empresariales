---
titulo: "Tabla de contenido"
curso: "Cómo construir chatbots empresariales"
url: https://aaramirez.github.io/chatbots-empresariales/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 17 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/chatbots-empresariales/temario.html.

## Parte 1 · El mapa

Antes de diseñar nada: qué es un chatbot de empresa, qué problemas conviene darle y qué forma de entender el lenguaje necesita cada uno.

### 01. Qué es un chatbot empresarial

La diferencia entre un bot de preguntas frecuentes y uno que conoce al cliente, actúa sobre los sistemas y sabe cuándo ceder.

- Del bot de preguntas frecuentes al asistente que actúa: contexto real, acción verificable y salida humana
- Expectativas realistas: lo que un bot resuelve bien y lo que nunca debió prometer
- Casos de uso por área: atención, ventas, cobranza, soporte técnico y procesos internos
- La prueba de idoneidad: valor, repetibilidad, fuente autorizada, riesgo, nivel de acción, traspaso, economía y dueño
- Informar, recomendar, decidir o ejecutar: cada nivel pide controles distintos
- Qué cuenta como éxito y como fracaso, y cómo leer la evidencia de un caso público
- El asistente de la empresa de servicios que se construye en todo el curso

**Laboratorios**

- La prueba de idoneidad: puntúa ocho pedidos candidatos y mira cuáles conviene automatizar primero y cuáles no
- Mapa de casos por área: ubica doce pedidos de clientes en su área y su nivel de acción, y mira qué controles pide cada uno

**Lo que te llevas:** Empezar por pocos pedidos repetibles, con fuente autorizada, acción verificable y salida humana.

### 02. Cuatro formas de entender: reglas, NLU, LLM y agentes

Los cuatro paradigmas de bot, lo que gana y lo que arriesga cada uno, y por qué los maduros los combinan.

- Bots de reglas: menús, palabras clave y máquinas de estado para procesos cortos que no admiten error
- NLU clásico: intenciones, entidades, ejemplos de entrenamiento y umbral de confianza
- El catálogo de intenciones: granularidad, solapamientos y la intención «fuera de alcance»
- LLM generativo: lenguaje libre, resúmenes y respuestas abiertas sobre la base de conocimiento, con más riesgo y más costo
- LLM frente a NLU: no es una decisión binaria
- Agentes conversacionales: tareas de varios pasos que dependen de resultados intermedios
- Cuándo usar cada uno y el anticipo del patrón híbrido

**Laboratorios**

- Clasificador de intenciones en vivo: escribe un mensaje y mira la intención, las entidades y la confianza; mueve el umbral y mira cuántos caen en «no entendí»
- El mismo pedido resuelto por un bot de reglas, uno de NLU, un LLM y un agente: pasos, aciertos, riesgos y costo de cada uno

**Lo que te llevas:** Elegir el paradigma por tramo de la conversación, no por moda: reglas donde no se puede fallar y lenguaje libre donde aporta.

## Parte 2 · Diseñar la conversación

Una conversación se diseña igual que una pantalla: con objetivos, voz propia, flujos documentados y un plan para cuando algo sale mal.

### 03. Principios de diseño conversacional, tono y primer mensaje

Claridad, brevedad y un objetivo por turno; una personalidad coherente con la marca; y un saludo que dice qué puede hacer el bot.

- Qué es el diseño conversacional y quién lo hace en el equipo
- Los principios: claridad, brevedad, un objetivo por turno y confirmación progresiva
- Botones o texto libre: cuándo guiar y cuándo dejar escribir
- Personalidad y tono de marca: la guía de voz, lo que el bot dice y lo que nunca dice
- El mismo tono en todos los canales y en todos los flujos, aunque los escriban áreas distintas
- El primer mensaje: presentarse como bot, decir qué puede hacer y ofrecer siempre una salida
- Cuando el cliente vuelve: saludo para nuevos y para conocidos

**Laboratorios**

- Guía de voz: el mismo mensaje en tres personalidades, con las reglas de estilo que marcan lo que rompe el tono
- Primer mensaje: elige qué promete, qué opciones muestra y si se presenta como bot, y mira el recorrido de 100 usuarios simulados

**Lo que te llevas:** Un objetivo por turno, una voz definida por escrito y un primer mensaje que fija expectativas.

### 04. Flujos, especificación de casos de uso y manejo de errores

De la intención al flujo estructurado, documentado antes de construirlo, y con un camino para cuando el bot no entiende o no puede.

- Del pedido del usuario al flujo: nodos, ramas, condiciones y salidas
- Árboles de decisión: hasta dónde crecen antes de volverse inmanejables
- Especificar un caso de uso: actor, precondiciones, flujo principal, flujos alternos y de excepción, criterio de éxito
- Los tres fallos distintos: no entiende, no puede y el usuario se frustra
- El respaldo progresivo: reformular, ofrecer opciones, acotar la pregunta y escalar
- Cuántos reintentos antes de pasar a una persona
- El flujo de «reportar una falla» del asistente, de la especificación al árbol

**Laboratorios**

- Editor de flujos con árbol: arma el flujo de «reportar una falla» con nodos y ramas, y recórrelo como cliente
- Respaldo: escribe mensajes que el bot no entiende, ajusta reintentos, reformulación y escalamiento, y mira cuántas conversaciones se pierden

**Lo que te llevas:** Cada flujo especificado antes de construirse, con sus caminos de excepción y un respaldo que termina en una persona.

## Parte 3 · La plataforma por dentro

El cerebro del bot: las capas que llevan un mensaje del canal al sistema de negocio, el gestor que decide qué sigue y el conocimiento con el que responde.

### 05. Las capas de la plataforma y el patrón híbrido

Canal, comprensión, orquestación, lógica de negocio e integración; reglas en el borde y LLM en el centro; un solo cerebro para todos los canales.

- Las capas: canal, comprensión, orquestación, lógica de negocio, integración y sistemas de la empresa
- La arquitectura de referencia multicanal: adaptadores por canal y un solo cerebro conversacional
- El patrón híbrido: reglas para el esqueleto del proceso y LLM para comprender y redactar dentro de cada estado
- Lo que el LLM nunca decide: montos, descuentos y compromisos contractuales
- La llamada a una función como puente entre el modelo y el negocio, validada por reglas (el mecanismo está en Aplicaciones con IA)
- El respaldo determinista cuando el modelo duda o su respuesta no pasa la validación
- Construir, comprar o combinar la plataforma: criterios, costo total, dependencia del proveedor y salida

**Laboratorios**

- Sigue un mensaje de WhatsApp capa por capa, desde el webhook hasta el sistema de cobranza y de vuelta
- Patrón híbrido: marca qué estados del flujo de pago van con reglas y cuáles con LLM, y mira cómo cambian el riesgo y el costo
- Construir o comprar: ajusta volumen, canales, integraciones y equipo, y mira qué opción sale mejor a tres años

**Lo que te llevas:** Reglas en el borde, modelo en el centro y un solo cerebro detrás de todos los canales.

### 06. El gestor de diálogo, el contexto multiturno y la sesión

El componente que decide qué pasa después, cómo recuerda lo dicho hace tres turnos y qué se guarda de cada conversación.

- El gestor de diálogo: máquina de estados, grafo de nodos o pila de flujos activos
- Políticas de transición: deterministas o basadas en un modelo
- Interrupciones y cambios de tema: dejar el pago a la mitad para preguntar por un plan, y volver
- El contexto multiturno: espacios por llenar, referencias como «¿y la del mes pasado?» y correcciones
- Sesión y estado: qué se guarda, dónde, por cuánto tiempo y cuándo expira
- Memoria de corto y de largo plazo del cliente, y lo que nunca se debe recordar (las capas de memoria por dentro están en Aplicaciones con IA)
- La traza de cada decisión: intención, estado y acción, para auditar y depurar

**Laboratorios**

- Gestor de diálogo visible: conversa con el asistente y mira la máquina de estados; interrumpe el pago con otra pregunta y mira la pila de flujos
- Contexto multiturno: borra o conserva cada pieza del estado y mira qué preguntas de seguimiento deja de entender el bot

**Lo que te llevas:** Un estado explícito de la conversación, que sobrevive a interrupciones y deja traza de cada decisión.

### 07. La base de conocimiento del bot

Un bot que responde con RAG es tan bueno como el contenido que tiene detrás: cómo se escribe, se divide, se aprueba y se mantiene al día.

- Por qué un FAQ estático no escala a una conversación
- Cómo funciona el RAG está en Aplicaciones con IA; aquí, cómo se escribe el contenido para que se recupere bien
- Una respuesta por artículo, títulos que son preguntas y fragmentos que se entienden solos
- Fuentes de verdad: un dueño por tema, vigencia y qué hacer cuando dos fuentes se contradicen
- Curaduría y versionado: quién aprueba, cómo se publica un cambio y cómo se audita
- Datos vivos frente a contenido: la deuda se consulta al sistema, nunca a un documento
- Caso Air Canada: el bot que inventó una política y la empresa que tuvo que cumplirla

**Laboratorios**

- Divide un artículo de políticas en fragmentos de distintas formas y mira qué recupera el bot ante cinco preguntas
- Dos fuentes que se contradicen: cambia fechas de vigencia y dueños, y mira qué responde el asistente y qué cita

**Lo que te llevas:** El contenido del bot es un producto con dueño, fuente autorizada, vigencia y versiones.

## Parte 4 · Canales, personas y flujos del negocio

El bot vive donde están los clientes, trabaja junto a los agentes humanos y atiende a todas las áreas, no solo a soporte.

### 08. WhatsApp, Telegram, Instagram, la web y la omnicanalidad

Cada canal tiene sus reglas, sus límites y su ventana de sesión, y el cliente espera cambiar de uno a otro sin empezar de cero.

- WhatsApp Business Platform: la ventana de 24 horas, las plantillas por categoría y su aprobación
- WhatsApp: verificación del negocio, niveles de calidad, límites de envío, catálogos y webhooks firmados
- Telegram Bot API: comandos, teclados en línea y bots frente a canales
- Instagram Messaging API: mensajes directos, respuestas a comentarios y sus límites
- El widget web: modo anónimo o autenticado, persistencia, disparadores de apertura y contexto de la página
- Elegir el primer canal y diseñar para el más limitado
- Omnicanalidad: una identidad del cliente y una conversación que sigue al cambiar de canal
- Caso Vodafone: crecer canal por canal empezando por facturación

**Laboratorios**

- La ventana de 24 horas: mueve el reloj y mira qué mensajes salen libres y cuáles necesitan una plantilla aprobada
- El mismo menú en WhatsApp, Telegram, Instagram y el widget: botones, listas y límites de cada canal
- Cambio de canal: empieza en la web, sigue en WhatsApp y mira qué contexto se conserva y qué se pierde

**Lo que te llevas:** Un adaptador por canal, un solo cerebro y una identidad del cliente que cruza canales.

### 09. Escalamiento y traspaso a un humano con el contexto

Cuándo el bot debe ceder, cómo entrega el caso para que nadie repita nada y dónde lo recibe el agente.

- Los disparadores: pedido explícito, respaldo repetido, política del negocio, baja confianza y límite de autoridad
- Cola y prioridad según el motivo, y qué se le dice al cliente mientras espera
- El paquete de traspaso: identidad y cómo se verificó, resumen, datos recogidos e intentos fallidos
- Resumir con un modelo y dejar la transcripción completa a mano
- Mismo canal, mensaje de transición y el regreso al bot cuando el agente termina
- La bandeja unificada: todas las conversaciones de todos los canales en una sola vista
- Fuera de horario y sin agentes disponibles
- Casos IRS y Klarna: la salida humana siempre visible y la recalibración después de automatizar

**Laboratorios**

- Traspaso a humano: provoca cada disparador y mira el paquete de contexto que recibe el agente
- Bandeja unificada: atiende como agente tres conversaciones de canales distintos y devuelve una al bot

**Lo que te llevas:** Escalar con motivo registrado y entregar el caso completo, para que el cliente no repita nada.

### 10. Atención, enrutamiento entre áreas, prospectos y ventas

Los flujos que informan, derivan y venden: consultas generales, el área correcta para cada pedido, la captura de prospectos y el cierre en el chat.

- Atención y consultas generales: planes, oficinas, horarios y preguntas frecuentes
- Enrutamiento entre áreas: detectar a quién le toca y pasar el contexto sin reiniciar
- Pedidos que caen entre dos áreas y qué hacer con ellos
- Prospección: calificar el interés, pedir solo los datos necesarios y el consentimiento
- Entregar el prospecto a ventas: integración con el CRM en ambos sentidos y sin duplicados
- Vender en el chat: presentar planes, comparar, catálogos y cerrar la venta
- Lo que el bot de ventas no promete: precios y condiciones siempre de la fuente oficial

**Laboratorios**

- Enrutamiento: clasifica 20 mensajes de clientes por área y mira los que caen entre dos
- Captura de prospectos: califica a un visitante del sitio y mira el registro que llega al CRM, con y sin duplicados

**Lo que te llevas:** Cada pedido al área correcta con su contexto, y cada prospecto al CRM sin perder ni duplicar datos.

### 11. Consultar la deuda, cobrar y abrir tickets: el bot que actúa

Los flujos transaccionales del asistente y sus integraciones: cobranza, pasarela de pagos y mesa de ayuda, con reintentos y confirmaciones.

- El flujo de pago paso a paso: intención sensible, verificación, saldo en tiempo real, cobro, confirmación y auditoría
- Integración con facturación y cobranza: saldo, vencimientos y recargos, nunca de una caché
- Integración con la pasarela: enlace de pago, conciliación por webhook y pagos rechazados o pendientes
- Tickets: crear uno con los datos justos y consultar el estado de uno existente
- Integración con la mesa de ayuda y avisos proactivos cuando el ticket cambia
- Patrones de integración de un bot: síncrono o asíncrono, tiempos de espera, reintentos y qué decirle al cliente mientras tanto (webhooks e idempotencia a fondo en Backend y APIs)
- El agente de varios pasos: verificar, consultar y generar el enlace con herramientas (el *tool calling* por dentro está en Aplicaciones con IA)
- Caso Lemonade: automatizar dentro del proceso transaccional real

**Laboratorios**

- Simulador de conversación de pago: verifica, consulta, genera el enlace y recibe el webhook; inyecta un pago rechazado o un webhook duplicado y mira qué hace el bot
- Ticket de punta a punta: créalo desde el chat, cambia su estado en la mesa de ayuda y mira el aviso que recibe el cliente

**Lo que te llevas:** Datos vivos del sistema de origen, acciones confirmadas por el sistema y nunca una conversación que queda colgada.

## Parte 5 · Seguro, económico y medido

Un bot que funciona no basta: tiene que proteger al cliente y a la empresa, costar lo que vale y demostrar con datos que resuelve.

### 12. Identidad, pagos seguros y guardrails

Quién está del otro lado antes de mostrar un saldo, cómo cobrar sin tocar la tarjeta y cómo evitar que el bot diga lo que no debe.

- Verificación de identidad en el chat: nivel por intención, verificación escalonada, vigencia y límite de intentos
- Pagos en el chat y PCI DSS: nunca pedir la tarjeta como texto, enlaces hospedados y tokenización
- Guardrails: de entrada, de salida y de acción, y los marcos para implementarlos
- Alucinaciones: responder solo con fuente, citar y decir «no sé» (caso NYC MyCity)
- Moderación y datos personales: qué no dice el bot y cómo se enmascaran los datos en los registros
- Inyección de prompts y *jailbreak* en un bot público: cómo funciona el ataque está en Aplicaciones con IA; aquí, los límites de autoridad del bot
- Secretos y credenciales del bot, y límites de uso contra el abuso y la fuerza bruta
- Dominios de alto riesgo: casos NEDA Tessa y DoNotPay

**Laboratorios**

- Verificación escalonada: pide tu saldo y luego cambiar tus datos, y mira qué factor exige cada intención y cuánto dura
- Filtro de datos personales: escribe un mensaje con una tarjeta y un documento, y mira qué queda en el registro
- Guardrails en capas: activa o desactiva cada capa y lanza diez intentos de manipular al asistente

**Lo que te llevas:** Verificar justo antes del dato sensible, cobrar fuera del chat y acotar por escrito lo que el bot puede decir y hacer.

### 13. El costo por conversación

Qué compone el costo de cada conversación, cómo se baja sin perder calidad y cómo se vigila el gasto.

- Los componentes: tokens de entrada y de salida, llamadas a herramientas, modelo por turno, embeddings y moderación
- Medir por conversación, no en promedio: por canal, por flujo y por área
- Optimizar instrucciones e historial: resumir, recortar y no reenviar lo que no hace falta
- Un modelo según la tarea: los turnos simples a modelos pequeños y los difíciles a los grandes (el enrutado entre modelos está en Aplicaciones con IA)
- Caché de respuestas y de instrucciones: no pagar dos veces por la misma pregunta
- El costo del canal: conversaciones y plantillas de WhatsApp
- Presupuestos, alertas y límites por conversación y por canal
- Costo total por resolución correcta, con los agentes humanos incluidos (caso Walmart Jetblack)

**Laboratorios**

- Calculadora de costo por conversación: mueve turnos, historial, herramientas, modelo por turno y caché, y mira el costo de mil conversaciones
- Presupuesto en vivo: un pico de tráfico, las alertas que saltan y el límite que lo frena

**Lo que te llevas:** Costo medido por conversación y por resolución, con un modelo según la tarea y un presupuesto que avisa.

### 14. Contención, desvío y satisfacción: medir y mejorar

Las métricas que dicen si el bot resuelve, las conversaciones que fallan sin queja y el ciclo que convierte datos en cambios.

- Contención: la fórmula y la falsa contención del bot que cierra sin resolver
- Desvío: cuántos contactos dejó de recibir el canal caro, con una línea base
- CSAT al cierre, y por qué responden pocos y no siempre los mismos
- Resolución correcta de punta a punta, recontacto a siete días y escape a otro canal
- Detectar conversaciones fallidas: abandono, repeticiones, frustración y escalamientos tardíos
- Revisar registros de conversación: muestreo, etiquetado y patrones de falla (las trazas y la observabilidad están en Aplicaciones con IA)
- La mejora continua: de la falla al cambio de flujo, de contenido o de proceso

**Laboratorios**

- Tablero de contención: mueve el umbral de escalamiento y mira contención, falsa contención, CSAT y recontacto al mismo tiempo
- Detector de conversaciones fallidas: revisa un lote de conversaciones, ajusta las señales y mira cuáles se escapaban

**Lo que te llevas:** Medir resolución correcta y recontacto, no solo contención, y convertir cada falla en un cambio.

## Parte 6 · Cambiar sin romper y llevarlo a producción

El bot cambia todas las semanas y lo quieren cambiar muchas áreas: se prueba, se versiona, se gobierna y se lanza por etapas.

### 15. Pruebas, versiones de flujos y gobierno de cambios

Probar conversaciones, romper el bot antes que un usuario, desplegar por etapas y decidir quién cambia qué.

- Probar flujos conversacionales: pruebas funcionales, de regresión y la plantilla de un caso de prueba
- Red teaming y pruebas adversariales antes de cada versión (casos Microsoft Tay y DPD)
- Entornos de pruebas y de producción para un bot
- Versionar todo lo que cambia el comportamiento: flujos, instrucciones, umbrales y contenido
- Despliegue progresivo, *feature flags* y reversión de un clic
- Gobierno de cambios: dueño por área, autoservicio y aprobación de alto riesgo
- El comité de gobierno: dueño del bot, dueños de contenido, tecnología, cumplimiento y la autoridad para apagarlo

**Laboratorios**

- Batería de pruebas: cambia una instrucción del asistente, corre la regresión y mira qué flujos se rompieron
- Red teaming: ataca la versión nueva con una lista de pruebas adversariales y decide si sale
- Despliegue progresivo: libera al 5 % del tráfico, mira las métricas y decide avanzar o revertir

**Lo que te llevas:** Todo cambio versionado, probado contra regresiones y ataques, liberado por etapas y aprobado por su dueño.

### 16. Prompts para generar un chatbot de producción

De la especificación de un caso de uso a un flujo generado con errores manejados, traspaso a humano, pruebas y métricas.

- Lo que separa un bot de demostración de uno que atiende clientes reales
- El archivo de instrucciones del bot: tono, límites de autoridad, sistemas que consulta y datos que no muestra (el método general está en Ingeniería de software)
- Prompt para un flujo desde su especificación: caminos felices, errores, reintentos y respaldo
- Prompt para el traspaso a humano con el contexto completo
- Prompt para una acción con el sistema: identidad verificada, confirmación y registro
- Prompt para las pruebas de conversación y los casos adversariales
- Prompt para las métricas: contención, desvío, satisfacción y costo por conversación
- Revisar lo generado: recorrer el flujo en el simulador antes de publicarlo

**Laboratorios**

- El mismo flujo «consultar mi deuda» generado con un prompt corto y con uno completo: prueba un cliente sin identidad, un sistema caído y un cliente molesto
- Lista de criterios del bot: marca lo que trae cada versión y mira qué conversaciones terminarían mal

**Prácticas**

- Pide a un asistente el flujo «reportar una falla» con el prompt del capítulo y recórrelo con tres clientes distintos. Qué observar: en cuál pasa a un humano y con qué contexto

**Lo que te llevas:** Un flujo no está listo hasta que maneja el error, sabe cuándo pasar a un humano y se puede medir.

### 17. El proyecto: del descubrimiento al bot estable en producción

Las fases, el equipo y los controles que llevan la idea a producción, con lo que enseñan los éxitos y los fracasos públicos.

- Las fases y cómo se solapan: descubrimiento, diseño, construcción, piloto, despliegue y operación
- Descubrimiento: procesos reales, sistemas a integrar y el alcance del MVP
- El equipo del proyecto y los roles que quedan después
- MVP y piloto con usuarios reales y acotados
- Despliegue por tramos e *hypercare*: vigilancia intensiva después de cada expansión
- El plan de 90 días en seis tramos y las compuertas antes de producción
- El scorecard de inversión: escalar, reducir o cerrar un piloto
- Lo que repiten los éxitos (Erica, CommBank, Morgan Stanley) y los anti-patrones de los fracasos (Facebook M, Nadia)

**Laboratorios**

- Plan de 90 días: ubica las actividades del asistente en los seis tramos y mira qué compuerta queda sin cumplir
- Scorecard de inversión: puntúa las diez dimensiones de un piloto y mira si se escala, se reduce o se cierra

**Lo que te llevas:** Un piloto angosto con compuertas explícitas, que escala por intención y por segmento solo si mantiene calidad y margen.
