# AI Agents — El mapa completo antes del código

> LangChain, LangGraph, LangSmith, RAG y MCP: qué es cada uno, qué problema resuelve, y por qué existe.
> Para ingenieros de Python que entienden el código pero no el porqué.

---

## El problema

Puedes leer el código de un proyecto agéntico y entender qué hace cada línea. Lo que no entiendes es **por qué** se está usando cada cosa.

Por qué hay un *checkpointer*. Por qué el estado se separa del contexto. Por qué hay un grafo en lugar de una función. Por qué existen dos librerías que parecen hacer lo mismo.

No es falta de capacidad. La literatura del campo —incluidos los buenos libros— está organizada **por herramienta**: un capítulo para cada una, en orden. Ese formato es excelente para profundizar y deficiente para orientarse, porque nunca pone las piezas lado a lado para explicar de qué naturaleza es cada una y qué problema hizo que existiera.

Este documento hace exactamente eso.

## Qué es esto

Un propedéutico: el equipaje conceptual que necesitas **antes** de escribir —o antes de entender— una sola línea de código agéntico.

No enseña a construir. Enseña a orientarse. Al terminarlo, la documentación oficial y los libros técnicos dejan de ser una selva y pasan a ser profundización.

**Al terminar podrás:**

1. Explicar qué es una aplicación agéntica y en qué se diferencia de un chatbot
2. Dado un problema, decir si necesita un agente, RAG, una cadena, o solo una llamada al modelo — y defender por qué
3. Ver código de un framework de orquestación y saber qué bloque estás mirando
4. Decir para qué sirve cada una de las cinco herramientas sin confundirlas
5. Entrar a un proyecto real sin preguntar «¿por qué se usa un checkpointer aquí?»

Ese es el criterio de éxito, y es falsable. Si alguna de las cinco no se cumple, el documento falló — y quiero saberlo.

## Qué NO es

- No es un tutorial. No hay instalación, ni setup, ni versiones de librerías.
- No enseña a escribir código de producción.
- No cubre fine-tuning, despliegue, ni evaluación formal de agentes.
- No te va a permitir diseñar arquitecturas agénticas de forma independiente. Eso es otra capa.

## Cómo leerlo

**Son unas tres horas de atención real**, y los bloques se leen en orden: cada uno se apoya en el anterior. El Bloque 1 construye una cadena de problemas encadenados de la que emerge todo lo demás; saltárselo hace que el resto se sienta arbitrario.

| Formato | Archivo |
|---|---|
| Markdown (se lee directo aquí en GitHub, con los diagramas) | [`PROPEDEUTICO_Aplicaciones_Agenticas_v1.1.md`](PROPEDEUTICO_Aplicaciones_Agenticas_v1.1.md) |
| Word (para leer sin conexión, imprimir o anotar) | [`PROPEDEUTICO_Aplicaciones_Agenticas_v1.1.docx`](PROPEDEUTICO_Aplicaciones_Agenticas_v1.1.docx) |
| Versión web con índice navegable | [titan-sw.com/blog/ai-agents-mapa](https://titan-sw.com/blog/ai-agents-mapa/) |

## Qué contiene

| Bloque | Contenido |
|---|---|
| **0 — Preliminares** | Para quién es, qué logra, qué no cubre, y por qué este campo confunde más de lo normal |
| **1 — El problema antes de la solución** | Siete escalones evolutivos, cada uno con *qué resuelve / qué problema crea*. De aquí emergen los ocho bloques |
| **2 — El modelo mental completo** | Los ocho bloques en detalle, la definición de agente, la desambiguación de términos, y quién controla qué |
| **3 — Cinco herramientas, cinco naturalezas** | Por qué LangChain, LangGraph, RAG, MCP y LangSmith no se parecen: son cinco disciplinas distintas bajo una marca |
| **4 — Cuatro sistemas de principio a fin** | Documentación, operaciones, análisis y triage. Cada uno con una forma distinta |
| **5 — Cuándo NO usar un agente** | Los criterios para no construir de más. Incluye cuándo no usar modelos de lenguaje en absoluto |
| **Apéndice** | Glosario, los errores conceptuales más comunes, y el mapa de ruta de formación |

## El material de producción

El [brief editorial](BRIEF_Propedeutico_Agentico_v1.1.md) también está aquí. Es la especificación con la que se escribió el documento: principios pedagógicos, alcance negativo, criterio de éxito, y las decisiones de por qué el contenido está estructurado así.

Lo incluyo porque el método es tan reutilizable como el contenido. Si quieres producir algo parecido para otro dominio técnico, ahí está el andamiaje.

## Dime dónde te falló

Si terminaste y alguna de las cinco pruebas de arriba no se cumplió, esa es la información que más sirve. Abre un issue diciendo **cuál falló y en qué parte te perdiste**.

No busco felicitaciones: busco los puntos donde el mapa está mal dibujado, para corregirlos. Si te sirvió, también dilo — sirve para saber qué conservar.

## Qué sigue

Este documento es la Capa 1 de un programa más grande. Las siguientes se publicarán aquí conforme se escriban.

| Capa | Contenido | Pregunta que responde | Estado |
|---|---|---|---|
| **1 — Propedéutico** | Este documento | ¿Qué existe y por qué? | ✅ Publicado |
| 2 — Patrones | Cada pieza en su forma mínima de uso | ¿Cómo se ve esto en código? | Pendiente |
| 3 — Sistema completo | Un sistema pequeño end-to-end | ¿Cómo se conecta todo? | Pendiente |
| 4 — Modos de falla | Dónde se rompe y cómo se detecta | ¿Qué sale mal en la realidad? | Pendiente |
| 5 — Escala empresarial | Gobernanza, cumplimiento, legado, costo | ¿Cómo cambia en una organización grande? | Pendiente |
| 6 — Marco de decisión | Criterios arquitectónicos defendibles | ¿Qué elijo y cómo lo justifico? | Pendiente |

Las capas 4, 5 y 6 requieren experiencia de construcción real. Se pueden estudiar, pero los criterios que resisten preguntas difíciles se ganan construyendo. Las voy a escribir conforme las viva, no antes.

## Licencia

[CC BY 4.0](LICENSE) — libre para usar, adaptar, traducir y redistribuir, incluso comercialmente, con atribución.

Tómalo. Si le sirve a tu equipo, úsalo para entrenarlos.

---

**Miguel Ángel Villafuerte Fernández**
Director de Innovación · Titán SW
[ma@titan-sw.com](mailto:ma@titan-sw.com) · [titan-sw.com](https://titan-sw.com)
