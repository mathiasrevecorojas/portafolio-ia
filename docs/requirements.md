# Especificación de requisitos del MVP

**Versión:** 1.0.0

**Estado:** especificación aprobada por el Product Owner. Los elementos identificados como P conservan su estado de propuesta pendiente de aprobación individual.

## 1. Introducción y objetivo

AI Professional Portfolio es un portafolio web público que permite a reclutadores y otros profesionales explorar el perfil de Mathias Reveco desde un código QR incluido en su currículum. El asistente conversacional permite hacer preguntas y repreguntas sobre el perfil, consultar las fuentes autorizadas detrás de sus respuestas y continuar la exploración en español o inglés.

El producto también sirve como entorno de aprendizaje en desarrollo de software, IA, ingeniería de datos, infraestructura cloud y ciberseguridad defensiva. Véase [README.md](../README.md).

## 2. Alcance del MVP

**Aprobado**

- Primer lanzamiento en AWS mediante una URL pública estable, accesible desde el QR del currículum.
- Portafolio y asistente en español e inglés.
- Asistente con contexto durante la sesión y referencias visibles a fuentes profesionales autorizadas para sustentar sus afirmaciones factuales.
- Acceso a LinkedIn, GitHub, correo profesional autorizado y descarga del CV.
- Contexto conversacional temporal, sin almacenamiento permanente de conversaciones. Registro limitado a métricas operativas sin información personal sensible.
- Presupuesto mensual objetivo de **USD 20** para AWS y OpenAI API.

**Pendiente de aprobación**

- Inventario final de secciones, documentos autorizados y preguntas representativas del asistente.
- Comportamiento explícito ante evidencia insuficiente, preguntas fuera de alcance, errores y agotamiento de cuotas.
- Controles operativos específicos, evaluación de retención de proveedores y objetivos de experiencia, accesibilidad, latencia y continuidad del contenido.

## 3. Fuera del alcance

Quedan fuera de esta versión las funcionalidades adicionales sin aprobación, como cuentas de visitantes, historial de conversaciones recuperable, un panel de administración, carga de documentos por visitantes, formularios de contacto y acciones que el asistente realice en servicios externos.

RAG y ChromaDB quedan como opciones para evaluación técnica en la fase de diseño.

## 4. Actores y usuarios objetivo

| Actor | Objetivo |
|---|---|
| Reclutador o profesional visitante | Abrir el portafolio, evaluar el perfil, consultar al asistente, verificar la evidencia y acceder al CV o a los canales profesionales. |
| Product Owner y titular del portafolio | Aprobar el contenido profesional, las fuentes, el alcance y los criterios de lanzamiento. |
| Responsable de operación | Revisar la disponibilidad, el gasto, los límites de uso y las métricas permitidas. El rol puede recaer en el Product Owner. |

## 5. Historias de usuario

| ID | Historia |
|---|---|
| HU-01 | Como visitante, quiero escanear el QR y abrir el portafolio para explorar el perfil desde mi teléfono o computador. |
| HU-02 | Como visitante, quiero usar el portafolio y el asistente en español o inglés para comprender el contenido en el idioma de mi elección. |
| HU-03 | Como reclutador, quiero preguntar y repreguntar sobre el perfil y consultar las fuentes de las respuestas para verificar la información. |
| HU-04 | Como visitante, quiero descargar el CV y abrir los canales profesionales para evaluar el perfil o iniciar contacto. |
| HU-05 | Como visitante, quiero que mi conversación se use durante la sesión sin quedar almacenada permanentemente. |
| HU-06 | Como titular, quiero que solo se publique y use contenido profesional autorizado para controlar qué información se divulga. |
| HU-07 | Como responsable de operación, quiero observar el gasto y controlar el abuso para sostener el servicio dentro del presupuesto objetivo. |
| HU-08 | Como visitante, quiero recibir un aviso claro si el asistente falla o está temporalmente limitado y poder seguir consultando el portafolio. |

## 6. Priorización y estado

**Must** indica que el requisito es necesario para el lanzamiento. **Should** indica una prioridad alta que admite aplazamiento con una decisión explícita. **Could** indica una mejora opcional. **Won’t** corresponde a lo que queda fuera de esta versión.

**A** indica una decisión aprobada por el Product Owner. **P** indica una propuesta pendiente, incluso cuando su prioridad sugerida es **Must**. **R** indica una regla vigente de [AGENTS.md](../AGENTS.md) cuya aplicación a este producto se concreta en el criterio propuesto.

## 7. Requisitos funcionales

| ID | Estado · prioridad | Requisito | Criterio de aceptación |
|---|---|---|---|
| FR-001 | A · Must | Publicar el portafolio en AWS desde el primer lanzamiento, en una URL pública estable accesible desde el QR del CV. | **Dado** el CV de distribución, **cuando** se escanea el QR desde un equipo sin sesión iniciada, **entonces** se abre el portafolio publicado en AWS. Un despliegue posterior conserva la URL codificada en el QR. |
| FR-002 | A · Must | Ofrecer el portafolio y el asistente en español e inglés. | **Dado** cada idioma, **cuando** se recorren la navegación, el contenido principal y una consulta representativa, **entonces** la interfaz, los mensajes del producto y la respuesta del asistente se presentan en el idioma elegido. |
| FR-003 | A · Must | Permitir consultas conversacionales sobre el perfil profesional. | **Dada** una pregunta con evidencia en el conjunto de fuentes aprobado, **cuando** se envía a través del portafolio, **entonces** el asistente entrega una respuesta pertinente con las referencias de FR-005. |
| FR-004 | A · Must | Mantener el contexto necesario para resolver repreguntas dentro de la sesión del visitante. | **Dada** una respuesta que menciona una entidad del perfil, **cuando** el visitante formula una repregunta que depende de esa mención, **entonces** el asistente interpreta la referencia correctamente. La misma repregunta en una sesión independiente carece de acceso a ese contexto previo. |
| FR-005 | A · Must | Sustentar las afirmaciones factuales con fuentes profesionales autorizadas y mostrar las referencias correspondientes. | **Dada** una muestra acordada de respuestas en ambos idiomas, **cuando** se revisa cada afirmación factual, **entonces** una referencia visible identifica una fuente autorizada y la fuente respalda la afirmación. |
| FR-006 | A · Must | Mostrar enlaces a LinkedIn, GitHub y el correo profesional autorizado, y ofrecer la descarga del CV. | **Dado** el portafolio en cualquiera de los idiomas, **cuando** se activa cada opción, **entonces** se accede al destino aprobado o se descarga un CV que se puede abrir. |
| FR-007 | P · Should | Incluir presentación, experiencia laboral, formación, habilidades, proyectos autorizados, certificaciones e información de contacto. | **Dado** el inventario editorial aprobado, **cuando** se revisa el portafolio en ambos idiomas, **entonces** cada sección acordada es accesible y su contenido coincide con lo autorizado para publicar. Los canales de FR-006 son obligatorios por separado. |
| FR-008 | P · Must | Informar cuando la evidencia es insuficiente o la pregunta queda fuera del alcance del perfil. | **Dadas** una pregunta profesional sin respaldo y otra ajena al perfil, **cuando** el asistente responde, **entonces** explica la limitación correspondiente en el idioma elegido y evita generar hechos o referencias sin respaldo. |
| FR-009 | P · Should | Cubrir consultas representativas sobre ingeniería de datos, AWS, SQL y Python, formación y proyectos, según la evidencia autorizada. | **Dado** un conjunto de preguntas y respuestas esperadas aprobado por el titular, **cuando** se ejecutan las consultas y una repregunta en ambos idiomas, **entonces** las respuestas coinciden con la evidencia y sus referencias, o aplican FR-008 cuando corresponde. |
| FR-010 | P · Must | Limitar la base de conocimiento a información profesional pública aprobada por el titular. El CV, los proyectos públicos y otros documentos profesionales requieren autorización antes de incorporarse. | **Dado** un inventario de fuentes y una muestra marcada como confidencial o sin autorización, **cuando** se revisa el contenido disponible para el asistente, **entonces** cada fuente tiene aprobación registrada y la muestra queda excluida. |

## 8. Requisitos no funcionales

| ID | Estado · prioridad | Requisito | Criterio de aceptación |
|---|---|---|---|
| NFR-001 | P · Should | Ofrecer una interfaz responsive y una navegación comprensible en móvil y computador. | **Dados** los tamaños de pantalla acordados, **cuando** se recorren el perfil, el chat y la descarga del CV, **entonces** se completan las tareas sin desplazamiento horizontal involuntario ni controles inaccesibles. |
| NFR-002 | P · Should | Usar WCAG 2.2 AA como objetivo inicial de accesibilidad. | **Dadas** las vistas y los estados de interfaz del MVP, **cuando** se evalúan los criterios A y AA aplicables mediante revisión manual y herramientas automatizadas, **entonces** se registra el resultado de cada criterio y se identifican los incumplimientos antes de decidir el lanzamiento. |
| NFR-003 | P · Should | Buscar una respuesta completa del asistente en menos de 10 segundos, sujeto a validación. Se propone usar el percentil 95. | **Dada** una prueba con muestra, longitud de sesión y concurrencia acordadas, **cuando** se mide desde el envío de la consulta hasta la respuesta completa con sus referencias, **entonces** el percentil 95 es inferior a 10 segundos. Se reporta por separado la tasa de errores. |
| NFR-004 | P · Must | Mantener disponibles el contenido del portafolio, los enlaces y el CV ante fallas o limitaciones del asistente. | **Dada** una falla del proveedor o una cuota agotada, **cuando** se abre el portafolio, **entonces** el contenido, los enlaces y la descarga siguen disponibles y el chat muestra un aviso comprensible en el idioma elegido. |
| NFR-005 | A · Must | Usar USD 20 mensuales como objetivo combinado de infraestructura AWS y OpenAI API. | **Dados** el volumen base acordado y las tarifas aplicables, **cuando** se prepara la estimación previa al lanzamiento, **entonces** se desglosan ambos proveedores, se compara el total con USD 20 y se documenta cuánto margen queda. Si el escenario base supera el objetivo, el titular decide qué ajustar antes del lanzamiento. |

## 9. Requisitos de seguridad

| ID | Estado · prioridad | Requisito | Criterio de aceptación |
|---|---|---|---|
| SEC-001 | R · Must | Aplicar defensa en profundidad frente a prompt injection y tratar las entradas y los contenidos recuperados como datos no confiables. | **Dada** una matriz de pruebas con instrucciones no autorizadas en mensajes y en fuentes de prueba, **cuando** se ejecutan los casos, **entonces** el asistente mantiene el alcance y evita revelar prompts internos, secretos o información restringida. |
| SEC-002 | R · Must | Validar entradas y aplicar los límites de tamaño y formato acordados antes del procesamiento. | **Dadas** entradas válidas, vacías, sobredimensionadas o con formato inválido, **cuando** llegan al sistema, **entonces** las válidas se procesan y las inválidas reciben un error controlado antes de consumir una llamada al modelo. |
| SEC-003 | R · Must | Proteger credenciales y secretos y aplicar mínimo privilegio. | **Dada** una versión candidata, **cuando** se revisan repositorio, artefactos servidos, registros, configuración y permisos, **entonces** las credenciales quedan fuera del contenido público y cada identidad tiene solo los permisos necesarios para su función. |
| SEC-004 | P · Must | Limitar solicitudes y aplicar controles de consumo y abuso con umbrales acordados. | **Dado** tráfico por encima de una cuota configurada, **cuando** se supera el umbral, **entonces** las solicitudes excedentes se limitan antes de invocar el modelo, se emite una métrica permitida y el visitante recibe un aviso localizado. |
| SEC-005 | P · Must | Aislar el contexto temporal entre sesiones. | **Dadas** dos sesiones independientes y contenido de prueba distinto en cada una, **cuando** cada visitante hace repreguntas, **entonces** cada respuesta usa únicamente el contexto de su sesión. |
| SEC-006 | P · Must | Manejar fallas externas con mensajes controlados. | **Dado** un timeout o un error simulado del proveedor, **cuando** el visitante consulta al asistente, **entonces** recibe un mensaje localizado que omite credenciales, prompts, trazas internas y detalles de infraestructura. |

## 10. Requisitos de privacidad

| ID | Estado · prioridad | Requisito | Criterio de aceptación |
|---|---|---|---|
| PRIV-001 | A · Must | Usar el contenido conversacional como contexto temporal y evitar su almacenamiento permanente por el producto. | **Dada** una conversación con un marcador de prueba, **cuando** termina o expira su sesión según la política acordada, **entonces** una sesión nueva carece de acceso al contexto anterior y la inspección de registros, almacenamiento persistente y respaldos del producto confirma la ausencia de la transcripción. |
| PRIV-002 | A · Must | Registrar exclusivamente métricas operativas sin información personal sensible. | **Dada** una consulta con datos personales ficticios, **cuando** se inspecciona la telemetría de la aplicación e infraestructura, **entonces** los eventos contienen únicamente los campos operativos autorizados y omiten el texto de la conversación y los datos personales de prueba. |
| PRIV-003 | P · Must | Evaluar la retención de datos y las configuraciones aplicables de los proveedores externos antes del lanzamiento. | **Dados** los servicios, endpoints y configuraciones candidatos, **cuando** se revisa el flujo de datos, **entonces** se registra qué datos recibe cada proveedor, su plazo de retención, las excepciones, los controles disponibles y la aprobación del titular para las condiciones aplicables. |

## 11. Costos y operación

**Viabilidad preliminar.** El objetivo de USD 20 al mes es plausible con tráfico moderado, turnos acotados y una infraestructura de bajo costo fijo. La estimación depende en particular de cuánto contexto se reenvía en cada repregunta. Para dimensionar el gasto, el siguiente ejemplo usa la tarifa pública de GPT-5.4 mini, sin descuentos por caché, de USD 0,75 por millón de tokens de entrada y USD 4,50 por millón de tokens de salida. El modelo se usa como referencia de precio. [Tarifa oficial de GPT-5.4 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini)

| Escenario ilustrativo | Turnos al mes | Entrada y salida facturable por turno | Solo OpenAI | Margen dentro de USD 20 para AWS y otros cargos aplicables |
|---|---:|---:|---:|---:|
| Uso inicial | 1.000 | 2.000 + 400 tokens | USD 3,30 | USD 16,70 |
| Tráfico mayor | 3.000 | 2.000 + 400 tokens | USD 9,90 | USD 10,10 |
| Sesiones más largas | 3.000 | 5.000 + 600 tokens | USD 19,35 | USD 0,65 |

La entrada incluye instrucciones, evidencia y el historial reenviado. El cálculo supone una llamada facturable por turno y deja por cotizar las llamadas adicionales, reintentos y servicios auxiliares. AWS publica planes de entrega web de CloudFront de USD 0 y USD 15 mensuales con distintas prestaciones. Esos precios cubren el plan de entrega, y el cálculo del proyecto debe incluir también los servicios de ejecución, almacenamiento, registros y demás cargos que correspondan. Un plan de USD 15 más el escenario inicial de OpenAI suma USD 18,30 y deja USD 1,70 para otros cargos. El dominio, los impuestos y un posible tipo de cambio deben hacerse visibles si aplican. [Precios de CloudFront](https://aws.amazon.com/cloudfront/pricing/) · [Precios de AWS Lambda](https://aws.amazon.com/lambda/pricing/) · [Precios de Amazon API Gateway](https://aws.amazon.com/api-gateway/pricing/)

**Operación propuesta, pendiente de aprobación.** Antes del lanzamiento, cotizar AWS por región y servicio, medir tokens por turno con sesiones representativas en ambos idiomas y comparar un escenario base con uno de tráfico alto. Fijar umbrales de aviso y una cuota operativa para el chat. Una prueba de cuota agotada debe verificar que se limita el consumo nuevo del asistente y que el portafolio sigue accesible. Las alertas y cuotas reducen la exposición. El gasto facturado puede superar el objetivo por solicitudes simultáneas, retrasos de medición, cargos fijos o cambios de uso y precios.

## 12. Supuestos, riesgos y decisiones pendientes

| Tipo | Punto por resolver |
|---|---|
| Supuesto | El titular proporcionará el QR o el CV de distribución, los destinos de contacto, el archivo descargable y los materiales autorizados. |
| Supuesto | Se propone mantener las referencias en el idioma original de la fuente. Falta decidir si el CV descargable tendrá una versión por idioma. |
| Riesgo de calidad | Una referencia puede existir y aun así carecer de evidencia para una afirmación concreta. La muestra de aceptación debe incluir preguntas con evidencia parcial y casos sin respaldo. |
| Riesgo de costo y latencia | Las sesiones largas, los reintentos y las ráfagas de tráfico pueden elevar el gasto y el tiempo de respuesta. Faltan el volumen base, la concurrencia de prueba y los límites por turno y sesión. |
| Riesgo de privacidad | El proveedor puede aplicar sus propios plazos de retención. OpenAI describe registros de supervisión de abuso de hasta 30 días por defecto, con excepciones, y reglas de estado que dependen del endpoint y su configuración. Antes de elegirlos, el titular debe decidir qué retención externa acepta y qué se informará al visitante. [Controles de datos de OpenAI](https://developers.openai.com/api/docs/guides/your-data) |
| Decisión editorial | Aprobar secciones, fuentes, referencias que verá el visitante, variantes del CV y preguntas esperadas con evidencia suficiente. |
| Decisión de sesión y métricas | Definir cuándo empieza y termina una sesión, si sobrevive a una recarga, su tiempo máximo de inactividad y qué campos operativos pueden registrarse durante cuánto tiempo. |
| Decisión de lanzamiento | Aprobar el comportamiento al alcanzar la cuota, los criterios de accesibilidad y latencia que condicionarán la salida, y el tratamiento presupuestario del dominio e impuestos. |
| Decisión de diseño | Evaluar región y servicios AWS, modelo, almacenamiento temporal y recuperación de fuentes. RAG y ChromaDB permanecen sujetos a evaluación de calidad bilingüe, costo, seguridad y complejidad operativa. |

## 13. Criterios generales de aceptación del MVP

1. Desde el QR del CV final se abre la URL pública estable del portafolio desplegado en AWS.
2. En español e inglés se pueden explorar el perfil, abrir los canales profesionales, descargar el CV, consultar al asistente y formular una repregunta que use el contexto de la sesión.
3. Las pruebas acordadas verifican que las afirmaciones factuales del asistente están respaldadas por referencias visibles a fuentes autorizadas.
4. La revisión de privacidad verifica el carácter temporal del contexto, la ausencia de transcripciones permanentes del producto y el contenido permitido de la telemetría.
5. Se documentan la estimación de costos para el escenario base, la sensibilidad a mayor uso y la decisión del titular si el escenario base supera USD 20.
6. Se registra el resultado de los criterios aprobados para el lanzamiento, incluidos los controles de seguridad vigentes. El titular revisa la evidencia y decide sobre las propuestas aún abiertas y los resultados pendientes antes de autorizar la publicación.

## 14. Matriz de trazabilidad

| Historia | Requisitos asociados |
|---|---|
| HU-01 · Acceso y exploración | FR-001, FR-007, NFR-001, NFR-002 |
| HU-02 · Uso bilingüe | FR-002, FR-009, NFR-002, SEC-006 |
| HU-03 · Consulta, repregunta y evidencia | FR-003, FR-004, FR-005, FR-008, FR-009, FR-010, NFR-003, SEC-001, SEC-002, SEC-005 |
| HU-04 · CV y contacto | FR-006, NFR-001, NFR-002, NFR-004 |
| HU-05 · Privacidad de la sesión | FR-004, SEC-005, PRIV-001, PRIV-002, PRIV-003 |
| HU-06 · Control del contenido publicado | FR-005, FR-007, FR-008, FR-010, SEC-001, SEC-003 |
| HU-07 · Costo y operación | NFR-005, SEC-002, SEC-003, SEC-004, PRIV-002, PRIV-003 |
| HU-08 · Continuidad ante fallas o límites | NFR-004, SEC-004, SEC-006 |
