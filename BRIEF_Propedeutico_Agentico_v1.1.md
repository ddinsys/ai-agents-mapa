# Brief — Propedéutico de Aplicaciones Agénticas

## "Aplicaciones Agénticas desde cero — sin jerga, con ejemplos reales"

### Documento de especificación editorial

**Versión:** 1.1
**Fecha:** Agosto 2026
**Estado:** Aprobado — documento producido, brief actualizado contra el resultado real
**Precedente metodológico:** Curso Propedéutico Kafka (Titán SW, Junio 2026)

---

## 1. Propósito

Documento de referencia para producir el **Propedéutico de Aplicaciones Agénticas**, la Capa 1 de un programa de formación en ingeniería de agentes de IA.

**El problema que resuelve:** un ingeniero de software competente en Python que se enfrenta por primera vez al ecosistema agéntico (LangChain, LangGraph, LangSmith, RAG, MCP) puede leer y entender el código, pero no entiende *por qué* se está usando cada cosa. La literatura disponible —incluidos los libros técnicos del campo— está organizada por herramienta, capítulo tras capítulo, lo cual es excelente para profundidad y deficiente para orientación: nunca pone las piezas lado a lado para explicar de qué naturaleza es cada una y qué problema hizo que existiera.

**Objetivo pedagógico:** un ingeniero de Python con nivel aceptable, sin conocimiento previo de aplicaciones agénticas, al terminar este curso puede:

- Explicar qué es una aplicación agéntica y en qué se diferencia de un chatbot
- Entender una conversación técnica sobre agentes sin perderse
- Identificar, dado un problema, si necesita un agente, RAG, una cadena de pasos, o solo una llamada al modelo
- Saber qué hace cada herramienta del ecosistema y qué NO hace
- Entrar a un proyecto agéntico real comprendiendo qué está mirando

**Lo que NO logra al terminar este curso:**

- Diseñar arquitecturas agénticas de forma independiente
- Escribir código de producción
- Operar sistemas agénticos sin supervisión
- Tomar decisiones arquitectónicas defendibles ante un cliente

**Duración objetivo:** 3 horas de lectura (aproximadamente 3.5 si se incluye la sección opcional de equivalencias con React).

> Nota sobre la duración: el propedéutico de Kafka fueron 2 horas para una sola herramienta con un solo modelo mental. Aquí son cinco herramientas con naturalezas conceptuales distintas, más ocho conceptos transversales. Tres horas es el mínimo honesto.

---

## 2. Relación con el MCA (Modelo de Composición Agéntica)

El MCA v1.0 —documento previo con ocho bloques que describen las piezas de una aplicación agéntica— **no se descarta: se integra como el Bloque 2 de este documento**.

El cambio sustantivo es que los ocho bloques dejan de presentarse como catálogo declarado y pasan a **emerger** de una cadena de problemas encadenados (Bloque 1). Cada bloque nace porque el escalón anterior creó un problema que ese bloque resuelve.

Con esto se corrige la debilidad estructural del MCA v1.0: era una taxonomía correcta pero sin justificación de por qué esas ocho categorías y no otras. Al derivarlas, la pregunta se responde sola.

**Consecuencia sobre el nombre:** "Modelo de Composición Agéntica" describía en exceso lo que el documento hacía. Como Bloque 2 de un propedéutico —el mapa de piezas dentro de un currículum mayor— el nombre queda proporcionado a su alcance real.

---

## 3. Fuente y método

**Precedente metodológico:** este curso replica los mecanismos pedagógicos del Curso Propedéutico Kafka de Titán SW, que llevó a un aprendiz de cero a comprensión funcional en tres días.

Los siete mecanismos identificados en ese precedente, que se replican aquí:

1. **La evolución como motor narrativo** — cada escalón con formato *qué resuelve / qué problema crea*; el problema de un escalón justifica el siguiente
2. **Corrección explícita de terminología ambigua** — el caso `offset` → *número de mensaje* / *marcador*
3. **Repetición estructural, no de contenido** — un esqueleto de capas instanciado varias veces; el patrón se hace explícito *después* de mostrarlo
4. **Errores conceptuales nombrados como errores** — anticipar el malentendido vacuna contra él
5. **Alcance negativo militante** — decir que no con rigor es lo que mantiene el documento en su duración objetivo
6. **Criterio de éxito verificable** — pruebas falsables, no aspiraciones
7. **Analogía sostenida** — analogías que se anclan y se reutilizan, no una colección de metáforas sueltas

**Diferencia crítica de dominio:** Kafka es determinista y tiene un solo modelo mental. El dominio agéntico es no determinista y agrupa cinco disciplinas de ingeniería distintas bajo una marca común. Esto obliga a dos adaptaciones: una analogía por herramienta en lugar de una analogía maestra, y la incorporación del no determinismo y el costo como conceptos de primer orden que el propedéutico de Kafka no necesitó.

---

## 4. Estructura del documento

### Bloque 0 — Preliminares
- 0.1 Para quién es este documento
- 0.2 Qué lograrás al terminar
- 0.3 Qué NO cubre
- 0.4 Nota sobre terminología: por qué este campo confunde más de lo normal

### Bloque 1 — El problema antes de la solución
Los siete escalones evolutivos. Cada uno con formato *qué resuelve / qué problema crea*. Sin código.

- 1.1 Llamada directa al LLM → nace el bloque **Modelo**
- 1.2 Prompt con contexto pegado a mano → aparece la restricción de ventana de contexto
- 1.3 RAG → nace el bloque **Datos y contexto**
- 1.4 Cadena de pasos fijos → nace el bloque **Orquestación** (nivel 1)
- 1.5 Herramientas → nace el bloque **Herramientas**
- 1.6 El agente: ciclo razonar–actuar–observar → nacen **Memoria** y **Observabilidad**
- 1.7 Multi-agente → nace **Orquestación** (nivel 2)
- 1.8 Lo que atraviesa todo: **Seguridad** e **Interfaz**
- 1.9 Qué bloque nació en cada escalón — **aquí emerge el MCA**

### Bloque 2 — El modelo mental completo (el MCA)
Cada bloque con la secuencia: analogía → término técnico → fragmento mínimo de código como aterrizaje.

- 2.1 Modelo — incluye temperatura, max tokens, alucinaciones
- 2.2 Estado y memoria
- 2.3 Orquestación
- 2.4 Herramientas
- 2.5 Datos y contexto
- 2.6 Control y seguridad — incluye prompt injection
- 2.7 Observabilidad
- 2.8 Interfaz — **con peso real**: la aplicación que el usuario ve
- 2.9 Qué es un agente — definición explícita
- 2.10 Desambiguación de términos — tabla con ejemplos ilustrativos
- 2.11 Quién controla qué — tabla de perillas por herramienta
- 2.12 Equivalencias con React — sección opcional para lectores con perfil frontend
- 2.13 Los ocho bloques en movimiento — diagrama de flujo en versión conceptual y versión completa

### Bloque 3 — Cinco herramientas, cinco naturalezas distintas
- 3.1 Por qué esto confunde: cinco disciplinas bajo una marca
- 3.2 LangChain — composición de funciones
- 3.3 LangGraph — máquina de estados
- 3.4 RAG — recuperación de información
- 3.5 MCP — protocolo de integración
- 3.6 LangSmith — instrumentación
- 3.7 Cómo se relacionan entre sí · qué NO hace cada una

### Bloque 4 — Los cuatro sistemas de principio a fin
- 4.1 a 4.4 — Los cuatro verticales híbridos, seis capas cada uno
- 4.5 El patrón que se repite: el ciclo, no la topología
- 4.6 Los ocho bloques en proporciones distintas — tabla comparativa

### Bloque 5 — Criterio: cuándo NO usar un agente
Versión corta, de encuadre. Los modos de falla detallados corresponden a la capa siguiente.

- 5.1 Cuándo basta una llamada al modelo
- 5.2 Cuándo basta RAG sin agente
- 5.3 Cuándo basta una cadena de pasos fijos
- 5.4 Cuándo un agente único basta y multi-agente es sobre-ingeniería
- 5.5 Cuándo nada de esto aplica y necesitas software tradicional
- 5.6 La pregunta correcta que se le hace al cliente

### Apéndice
- A.1 Glosario
- A.2 Los errores conceptuales más comunes
- A.3 Mapa de ruta de formación — qué sigue después de este documento

---

## 5. Los cuatro verticales híbridos

Cada vertical es un **arquetipo técnico anclado en una industria concreta**. Se eligieron porque estresan bloques distintos del MCA — no son el mismo sistema en cuatro ropajes.

| # | Arquetipo | Industria | Qué estresa | Qué NO necesita |
|---|---|---|---|---|
| 1 | Asistente de documentación | Manufactura — manuales, políticas, procedimientos de planta | Datos/RAG, Modelo, Interfaz | Herramientas, multi-agente |
| 2 | Agente de operaciones | Logística — crear tickets, agendar, actualizar estatus | Herramientas, Seguridad, HITL, Memoria | RAG complejo |
| 3 | Analista multi-paso | Fintech — preguntas de negocio que requieren descomposición | Orquestación, Observabilidad, costo y latencia | Acciones irreversibles |
| 4 | Triage y delegación | Retail — clasificar solicitudes entrantes y enrutarlas | Orquestación nivel 2, clasificación | Estado profundo |

**Estructura de seis capas para cada vertical:**

1. **La pantalla** — qué ve el usuario, dónde hace clic, qué escribe
2. **Qué necesita saber el sistema** — contexto de sesión y datos recuperados
3. **Qué tiene que decidir** — el punto de decisión y quién lo toma
4. **Qué acciones ejecuta** — herramientas invocadas, con qué permisos
5. **Qué controles aplican** — guardrails, autorización, aprobación humana
6. **Qué ve el humano al final** — la respuesta, su forma, su latencia

**Diferencia crítica respecto al precedente de Kafka, que debe declararse en el documento:** en Kafka los cuatro verticales compartían topología idéntica y solo cambiaba el dominio. Aquí no: cada arquetipo tiene topología distinta, y ese es precisamente el aprendizaje.

Por lo tanto, la sección 4.5 ("el patrón que se repite") no puede afirmar que la topología se repite. Lo que se repite es:

- El ciclo **percibir → decidir → actuar → observar**
- El hecho de que los ocho bloques están siempre presentes, pero en **proporciones muy distintas**

Un asistente de documentación tiene el bloque de Herramientas casi vacío. Un agente de operaciones lo tiene lleno y el de Datos casi vacío. Esa asimetría es el hallazgo pedagógico del bloque 4.

---

## 6. Terminología — desambiguación oficial

En este dominio la ambigüedad terminológica es mayor que en Kafka. Varios términos centrales significan tres cosas distintas según quién hable, y el aprendiz que se confunde tiende a creer que el problema es suyo.

| Término | Significado A | Significado B | Significado C | Cómo se usa en este curso |
|---|---|---|---|---|
| **Agente** | El modelo con un prompt | El ciclo razonar–actuar–observar | Un nodo dentro de un sistema multi-agente | **B**. Los otros dos se nombran distinto |
| **Contexto** | La ventana de tokens del modelo | El objeto inmutable de sesión (rol, permisos) | La información recuperada por RAG | Se dice explícitamente cuál en cada mención |
| **Memoria** | Historial de la conversación | Estado que fluye en la ejecución | Conocimiento persistente entre sesiones | Los tres se nombran por separado, nunca "memoria" a secas |
| **Cadena / Chain** | El patrón de composición | La clase concreta de la librería | La marca comercial | **A**, con aclaración explícita |
| **Herramienta / Tool** | La función de Python | La declaración que ve el modelo | El servidor MCP que la expone | Se distinguen los tres niveles |
| **Estado** | Los datos del turno actual | El checkpoint persistido | La posición en el grafo | Se distinguen |

**Apuesta editorial:** *agente* y *contexto* son el equivalente del `offset` de Kafka en este dominio. Son los que producen más confusión silenciosa. Ambos van acompañados de ejemplo ilustrativo, no solo de definición.

**Principio heredado:** el término técnico se introduce DESPUÉS de que el concepto tiene una analogía donde anclarse.

---

## 7. Los ocho conceptos transversales

Conceptos que no son un bloque del MCA pero atraviesan todo el documento. Se listan con su ubicación para evitar que se dispersen o se repitan.

| # | Concepto | En qué consiste | Dónde va |
|---|---|---|---|
| 1 | **Tokens y ventana de contexto** | El modelo tiene un límite finito de cuánto puede ver a la vez. Es la restricción física del dominio. Prerrequisito de casi todo lo demás | Bloque 1 (1.2) |
| 2 | **No determinismo** | El mismo input puede producir distinto output. Cambia qué significa probar y depurar | Bloque 1 (1.1) |
| 3 | **Alucinaciones** | El modelo genera contenido falso con apariencia convincente cuando tiene un hueco de conocimiento | Bloque 1 (1.1) y Bloque 2.1 |
| 4 | **Temperatura** | Control de aleatoriedad en la selección de tokens. Quién lo controla y por qué algunos modelos lo rechazan | Bloque 2.1 |
| 5 | **Max tokens** | Límite de longitud de la respuesta generada. No confundir con ventana de contexto | Bloque 2.1 |
| 6 | **Latencia y costo por ejecución** | Cada llamada al modelo cuesta tiempo y dinero. Convierte decisiones de arquitectura en decisiones de negocio | Se menciona donde aparece; se consolida en Bloque 5 |
| 7 | **Acumulación de error** | Si cada paso acierta 95%, diez pasos encadenados dan ~60%. Argumento cuantitativo para acotar la longitud de las cadenas | Bloque 5 |
| 8 | **Prompt injection** | Instrucciones del sistema y entrada del usuario viajan en el mismo canal de texto; el modelo no distingue de forma confiable | Bloque 2.6 |

**Conceptos deliberadamente excluidos** (y por qué):

- **Streaming de respuesta** — es de interfaz, se menciona en una línea en 2.8
- **Top-p, top-k, penalizaciones** — con temperatura basta para transmitir la idea de control de aleatoriedad; los demás confunden más de lo que aportan a este nivel
- **Fine-tuning** — se menciona en una línea al hablar de RAG, como la alternativa que no se usa y por qué
- **Caching de prompts** — optimización; corresponde a la capa siguiente
- **Evaluación formal de agentes** — importante y difícil; por eso merece tratamiento propio en la capa siguiente. Aquí se nombra como "existe y es difícil"

---

## 8. Principios pedagógicos — no negociables

**Heredados del precedente de Kafka:**

- **P1 — Primero el problema, luego la solución.** Nunca presentar una herramienta antes de presentar el dolor que resuelve.
- **P2 — Analogía primero, término técnico después.**
- **P3 — Los cuatro verticales como hilo conductor.** No inventar ejemplos abstractos.
- **P4 — Sin jerga que no comunica.** "Orquestación de flujos agénticos" ✗ · "Quién decide qué paso sigue" ✓
- **P5 — Las ambigüedades del campo se nombran explícitamente.** Si la terminología usa la misma palabra para dos cosas, se dice y se usa alternativa clara.

**Propios de este dominio:**

- **P6 — Cada bloque nace de un problema del escalón anterior.** Nada se presenta como catálogo.
- **P7 — El código aparece solo como aterrizaje conceptual, nunca como tutorial.** Máximo ~10 líneas, siempre precedido de la analogía. El propedéutico es conceptual con toque de introducción.
- **P8 — El no determinismo se nombra desde el principio, no se esconde.**
- **P9 — El costo (tokens, latencia) se menciona cada vez que una decisión de diseño lo afecta.**
- **P10 — La interfaz nunca se omite.** Un diagrama que conecta "Usuario" directamente con "LLM" es incorrecto y confunde: entre ambos hay una aplicación real con pantalla, backend, sesión y autenticación. Todo vertical abre por la pantalla.
- **P11 — Las analogías dependientes de un perfil van marcadas como opcionales.** Una analogía con React ayuda muchísimo a quien viene de frontend y no dice nada a quien no. Ese tipo de material se incluye —porque para el lector correcto es el mejor asidero disponible— pero se marca explícitamente como saltable, y nunca sustituye a la analogía universal en el cuerpo del texto.
- **P12 — Cuando un diagrama simplificado es útil pero incorrecto, se muestran ambas versiones.** No se elige entre claridad y precisión: se presenta la versión simple, se explica qué esconde, y se presenta la completa. La diferencia entre ambas se convierte en material pedagógico en lugar de quedar como inconsistencia.
- **P13 — Toda analogía declara dónde se rompe.** Conocer el límite de una analogía es tan útil como conocer la correspondencia; sin ese límite, la analogía se extiende a terreno donde ya no aplica.

---

## 9. Alcance negativo — lo que NO entra

- Instalación, setup y configuración de entorno
- Versiones específicas de librerías y APIs (envejecen y no son conceptuales)
- Fine-tuning y entrenamiento de modelos
- Comparativa de proveedores de modelos
- Matemáticas de embeddings — basta con "representa significado como vector"
- Evaluación formal de agentes
- Despliegue, infraestructura y DevOps
- Frameworks alternativos (CrewAI, AutoGen, etc.) — mención de una línea máximo
- Referencias a cualquier proyecto específico, cliente o empresa
- Estrategia comercial o modelo de negocio

---

## 10. Formato y distribución

| Aspecto | Definición |
|---|---|
| Formato primario | Markdown — compatible con GitHub, diagramas SVG incrustados |
| Formato secundario | .docx para distribución interna; PDF si se requiere |
| Diagramas | SVG integrados en el documento, no imágenes externas. En la versión .docx se convierten a PNG de alta resolución |
| Figuras producidas | 5 — mapa mental del MCA, interfaz completa, flujo conceptual, flujo completo, relación entre herramientas |
| Destino | Repositorio público en GitHub + entrada de blog + publicación en LinkedIn |
| Licencia | Abierta — libre para uso educativo |

**Nota de producción:** el Markdown con SVG incrustado se lee directo en GitHub sin descargar nada. Esa es la razón de la decisión de formato.

---

## 11. Audiencia objetivo

**Primaria:** ingeniero de software con nivel aceptable de Python, sin conocimiento previo de aplicaciones agénticas, que necesita entrar al campo con comprensión y no solo con capacidad de copiar código.

**Secundaria:** cualquier persona técnica que haya empezado a trabajar con estas herramientas y sienta que entiende el código pero no el porqué de las decisiones.

**No es para:** ingenieros con experiencia en sistemas agénticos que buscan documentación de referencia técnica.

---

## 12. Criterio de éxito

El propedéutico funciona si un ingeniero de Python competente, sin conocimiento previo, después de 3 horas de lectura puede:

1. Explicarle a alguien no técnico qué es una aplicación agéntica y en qué se diferencia de un chatbot
2. Dado un problema, decir si necesita un agente, RAG, una cadena, o solo una llamada al modelo — y defender por qué
3. Ver código de un framework de orquestación y saber qué bloque del MCA está mirando
4. Decir para qué sirve cada una de las cinco herramientas sin confundirlas
5. Entrar a un proyecto real sin preguntar "¿por qué se usa un checkpointer aquí?"

Si no pasa esas cinco pruebas, el documento necesita más trabajo editorial.

---

## 13. Qué garantiza este documento y qué no

Declaración honesta de alcance, para evitar sobrepromesa:

**Lo que sí garantiza:** al terminar, la literatura técnica del campo (libros y documentación oficial) deja de ser una selva y pasa a ser profundización. El vocabulario y el mapa conceptual quedan cubiertos con margen.

**Lo que no garantiza:** comprender por qué un proyecto específico eligió una opción concreta entre las disponibles. Ese conocimiento vive en la documentación de ese proyecto y en la experiencia de haberlo construido.

**El salto real que produce:** de *"no entiendo qué estoy haciendo"* a *"entiendo qué estoy haciendo y puedo preguntar con precisión por qué se eligió esta opción"*.

---

## 14. Mapa de ruta de formación

Este documento es la Capa 1 de un programa mayor. Las capas siguientes se declaran para dar contexto, no como compromiso de entrega inmediata.

| Capa | Contenido | Pregunta que responde | Prerrequisito |
|---|---|---|---|
| **1 — Propedéutico** | Este documento | ¿Qué existe y por qué? | Python a nivel aceptable |
| **2 — Patrones** | Cada pieza en su forma mínima de uso | ¿Cómo se ve esto en código? | Capa 1 |
| **3 — Sistema completo** | Un sistema pequeño end-to-end | ¿Cómo se conecta todo? | Capa 2 |
| **4 — Modos de falla** | Dónde se rompe y cómo se detecta | ¿Qué sale mal en la realidad? | Haber construido la Capa 3 |
| **5 — Escala empresarial** | Gobernanza, cumplimiento, integración con legado, costo a escala | ¿Cómo cambia esto en una organización grande? | Capa 4 |
| **6 — Marco de decisión** | Criterios arquitectónicos defendibles | ¿Qué elijo y cómo lo justifico? | Experiencia acumulada |

Las capas 4, 5 y 6 requieren experiencia de construcción real. Declararlas sin haberla pagado produciría criterios que no resisten preguntas de seguimiento.

---

## 15. Plan de producción

Documentos totales del proyecto editorial: **dos**.

| # | Documento | Estado |
|---|---|---|
| 1 | Brief (este documento) | Completo |
| 2 | Propedéutico de Aplicaciones Agénticas | Completo — v1.1, ~15,600 palabras, 6 bloques más apéndice, 5 figuras |

**Método de producción acordado:** el Bloque 1 se escribe completo y se valida antes de continuar. Es el corazón narrativo y define el tono de todo lo demás; si funciona, el resto es ejecución, y si no funciona, conviene descubrirlo en ocho páginas y no en sesenta.

---

## 16. Evolución del brief

**v1.0 (Agosto 2026)** — Especificación editorial inicial, redactada antes de producir el documento. Definió propósito, estructura, verticales, terminología, conceptos transversales, principios pedagógicos P1 a P10, alcance negativo y criterio de éxito.

**v1.1 (Agosto 2026)** — Actualización posterior a la producción del documento. El brief se revisó contra el resultado real y se le incorporó lo que se descubrió al escribir. Todo el contenido de la v1.0 se conserva íntegro; esta versión solo agrega.

Lo que se agregó:

| Adición | Origen |
|---|---|
| Secciones 2.12 y 2.13 en la estructura | El documento creció más allá de lo previsto en el Bloque 2 |
| Principio P11 — analogías opcionales por perfil | Las equivalencias con React resultaron valiosas para lectores de frontend, pero inútiles para quien no conoce React |
| Principio P12 — dos versiones de un diagrama | Un diagrama simplificado resultó útil y a la vez incorrecto; mostrar ambas versiones y explicar la diferencia resultó mejor que elegir |
| Principio P13 — declarar dónde se rompe una analogía | Descubierto al escribir la sección de React: el límite de la analogía enseña tanto como la correspondencia |
| Detalle de figuras y formato de diagramas | Se produjeron 5 figuras; el .docx requiere conversión a PNG |
| Estado del documento en el plan de producción | El propedéutico pasó de pendiente a completo |

**Principio de versionado de este proyecto editorial:** las versiones nuevas solo agregan. Nada de una versión previa se elimina, reescribe ni resume para compensar contenido nuevo. Cuando un dato factual cambia (por ejemplo, el estado de producción de un documento), se actualiza y se registra el cambio en esta sección.

---

*Brief del Propedéutico de Aplicaciones Agénticas · v1.1 · Agosto 2026*
*Precedente metodológico: Curso Propedéutico Kafka — Titán SW, Junio 2026*
