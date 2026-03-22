# ¿Qué son las Skills?
[Docs - agents Skills](https://agentskills.io/home)

archivos Markdown reutilizables que enseñan a Claude Code a gestionar tareas específicas automáticamente. En lugar de repetir las instrucciones cada vez que le pides a Claude que revise una solicitud de extracción o escriba un mensaje de confirmación, escribes una habilidad una sola vez y Claude la aplica cada vez que surge la tarea. El vídeo explica qué son las habilidades, dónde se encuentran y cómo se comparan con otras opciones de personalización de Claude Code.

## Conclusiones clave
Las habilidades son carpetas de instrucciones que Claude Code puede descubrir y usar para realizar tareas con mayor precisión. Cada habilidad reside en un SKILL.mdarchivo con un nombre y una descripción en su anteproyecto.
Claude utiliza la descripción para relacionar las habilidades con las solicitudes. Cuando le pides a Claude que haga algo, compara tu solicitud con las descripciones de habilidades disponibles y activa las que coinciden.
Las habilidades personales se incorporan ~/.claude/skillsy te acompañan en todos los proyectos. Las habilidades del proyecto se almacenan .claude/skillsen un repositorio y se comparten con cualquiera que lo clone.
Las habilidades se cargan bajo demanda ; a diferencia de CLAUDE.md (que se carga en cada conversación) o los comandos de barra (que requieren una invocación explícita), las habilidades se activan automáticamente cuando Claude reconoce la situación.
Si te encuentras explicándole lo mismo a Claude repetidamente , esa es una habilidad que aún no se ha desarrollado por completo.
Cada vez que le explicas a Claude los estándares de codificación de tu equipo, te repites. En cada revisión de solicitud de extracción, vuelves a describir cómo quieres que se estructuren los comentarios. En cada mensaje de confirmación, le recuerdas a Claude tu formato preferido. Las habilidades solucionan esto.

Una habilidad es un archivo Markdown que le enseña a Claude cómo hacer algo una sola vez. Luego, Claude aplica ese conocimiento automáticamente siempre que sea necesario.

## ¿Qué habilidades son?
Las habilidades son carpetas de instrucciones y recursos que Claude Code puede descubrir y usar para realizar tareas con mayor precisión. Cada habilidad reside en un SKILL.mdarchivo con un nombre y una descripción en su anteproyecto.



La descripción es el criterio que utiliza Claude para decidir si usar la habilidad. Cuando le pides a Claude que revise una solicitud de cambio, la compara con las descripciones de habilidades disponibles y encuentra la que corresponde. Claude lee tu solicitud, la compara con todas las descripciones de habilidades disponibles y activa las que coinciden.

Así es como se ve el metadato de una habilidad:

---
name: pr-review
description: Reviews pull requests for code quality. Use when reviewing PRs or checking code changes.
---
Debajo de la sección preliminar, se escriben las instrucciones propiamente dichas: la lista de verificación para la revisión, las preferencias de formato o cualquier otra cosa que Claude necesite saber para esa tarea.

## Donde residen las habilidades

Puedes almacenar las habilidades en diferentes lugares según quién las necesite:

Tus habilidades personales se guardan en ~/.claude/skills(tu directorio personal). Estas te acompañarán en todos tus proyectos: tu estilo de mensajes de confirmación, tu formato de documentación, cómo te gusta que se explique el código.
Las habilidades del proyecto se encuentran .claude/skillsen el directorio raíz de tu repositorio. Cualquiera que clone el repositorio obtendrá estas habilidades automáticamente. Aquí se almacenan los estándares del equipo, como las directrices de marca de tu empresa, las fuentes preferidas y los colores para el diseño web.
En Windows, las habilidades personales residen en C:/Users/<your-user>/.claude/skills.

Las habilidades del proyecto se integran en el control de versiones junto con tu código, de modo que todo el equipo las comparte.

## Habilidades vs. CLAUDE.md vs. Comandos de barra
Claude Code ofrece varias formas de personalizar el comportamiento. Las habilidades son únicas porque son automáticas y específicas para cada tarea. A continuación, se muestra una comparación:

Los archivos CLAUDE.md se cargan en cada conversación. Si quieres que Claude siempre use el modo estricto de TypeScript, debes especificarlo en CLAUDE.md.
Las habilidades se cargan bajo demanda cuando coinciden con tu solicitud. Claude solo carga inicialmente el nombre y la descripción, para que no ocupen toda la ventana de contexto. Tu lista de verificación de revisión de PR no necesita estar en contexto mientras depuras; se carga cuando solicitas una revisión.
Los comandos con barra inclinada requieren que los escribas explícitamente. Las habilidades no. Claude las aplica cuando reconoce la situación.
Cuando Claude encuentre una habilidad que coincida con tu solicitud, la verás cargarse en la terminal:



## Cuándo usar las habilidades
Las habilidades funcionan mejor para el conocimiento especializado que se aplica a tareas específicas:

Estándares de revisión de código que sigue tu equipo
Formatos de mensajes de confirmación que prefiera
Directrices de marca para su organización
Plantillas de documentación para tipos específicos de documentos
Listas de verificación para la depuración de frameworks específicos
La regla general es sencilla: si te encuentras explicándole lo mismo a Claude repetidamente, esa es una habilidad que aún no has desarrollado por escrito.

## Crear una habilidad
Desarrollaremos una habilidad personal que le enseñará a Claude a redactar descripciones de relaciones públicas con un formato coherente. Al ser una habilidad personal, se guardará en tu directorio personal y funcionará en todos tus proyectos.

Primero, crea un directorio para tu habilidad dentro de la carpeta de habilidades. El nombre del directorio debe coincidir con el nombre de tu habilidad:

mkdir -p ~/.claude/skills/pr-description
Luego, crea un SKILL.mdarchivo dentro de ese directorio. El archivo tiene dos partes separadas por guiones de encabezado:

---
name: pr-description
description: Writes pull request descriptions. Use when creating a PR, writing a PR, or when the user asks to summarize changes for a pull request.
---

When writing a PR description:

1. Run `git diff main...HEAD` to see all changes on this branch
2. Write a description following this format:

## What
One sentence explaining what this PR does.

## Why
Brief context on why this change is needed

## Changes
- Bullet points of specific changes made
- Group related changes together
- Mention any files deleted or renamed
El nombre identifica tu habilidad. La descripción le indica a Claude cuándo usarla; este es el criterio de coincidencia. Todo lo que aparece después del segundo conjunto de guiones son las instrucciones que Claude sigue al activar la habilidad.



## Poniendo a prueba tus habilidades
Claude Code carga las habilidades al iniciar, así que reinicia tu sesión después de crear una. Puedes verificar que esté disponible consultando la lista de habilidades disponibles.



Deberías ver tu habilidad en la lista. Para probarla, realiza algunos cambios en una rama y escribe algo como "escribe una descripción de PR para mis cambios". Claude indicará que está usando la habilidad de descripción de PR, revisará las diferencias y escribirá una descripción siguiendo tu plantilla (siempre con el mismo formato).

## Cómo funciona la comparación de habilidades
Cuando se inicia Claude Code, escanea cuatro ubicaciones en busca de habilidades, pero solo carga el nombre y la descripción , no el contenido completo. Este es un detalle importante.

Cuando envías una solicitud, Claude compara tu mensaje con las descripciones de todas las habilidades disponibles. Por ejemplo, "explicar qué hace esta función" coincidiría con una habilidad descrita como "explicar código con diagramas visuales" porque la intención se superpone.

Una vez que encuentra una coincidencia, Claude te pide que confirmes la carga de la habilidad. Este paso de confirmación te permite saber qué contexto está utilizando Claude. Tras tu confirmación, Claude lee el SKILL.mdarchivo completo y sigue sus instrucciones.

## Prioridad de habilidades
Si clonas un repositorio que tiene una habilidad con el mismo nombre que una de tus habilidades personales, ¿cuál prevalece? Existe un orden de prioridad claro:

Empresa : configuración administrada, máxima prioridad
Personal — su directorio personal ( ~/.claude/skills)
Proyecto : el .claude/skillsdirectorio dentro de un repositorio
Complementos : complementos instalados, prioridad más baja
Esto permite a las organizaciones aplicar estándares mediante habilidades empresariales, a la vez que posibilita la personalización individual. Si su empresa cuenta con una habilidad empresarial de "revisión de código" y usted crea una habilidad personal de "revisión de código" con el mismo nombre, la versión empresarial tendrá prioridad.

Para evitar conflictos, utilice nombres descriptivos. En lugar de simplemente "revisión", utilice algo como "revisión frontend" o "revisión backend".

## Actualización y eliminación de habilidades
Para actualizar una habilidad, edita su SKILL.md archivo. Para eliminarla, borra su directorio. Reinicia Claude Code después de realizar cualquier cambio para que surta efecto.

## Habilidades de configuración y de archivos múltiples
el conjunto completo de campos de metadatos, cómo escribir descripciones que se activen de forma fiable, cómo restringir el acceso a las herramientas para flujos de trabajo sensibles a la seguridad y cómo organizar habilidades extensas en varios archivos mediante la divulgación progresiva. Aprenderás a optimizar la eficiencia de tus habilidades sin dejar de admitir casos de uso complejos.

### Conclusiones clave
namey descriptionson obligatorios , allowed-toolsy modelson complementos opcionales pero potentes.
Una buena descripción responde a dos preguntas : ¿Qué hace la habilidad? ¿Cuándo debería usarla Claude?
allowed-toolsRestringe las herramientas que Claude puede usar cuando la habilidad está activa, lo cual resulta útil para flujos de trabajo de solo lectura o que requieren seguridad.
Divulgación progresiva : mantenga SKILL.md por debajo de 500 líneas y enlace a archivos de soporte (referencias, scripts, recursos) que Claude lea solo cuando sea necesario.
Los scripts se ejecutan sin cargar su contenido en el contexto ; solo la salida consume tokens, lo que mantiene el contexto eficiente.
Una habilidad básica funciona con solo un nombre y una descripción, pero existen varias técnicas avanzadas que pueden hacer que tus habilidades sean mucho más efectivas en Claude Code. Analicemos los campos clave, las mejores prácticas para las descripciones, las restricciones de las herramientas y cómo estructurar habilidades más complejas.

## Campos de metadatos de habilidades
El estándar abierto de habilidades de agente admite varios campos en el encabezado SKILL.md. Dos son obligatorios y el resto son opcionales:

- Nombre (obligatorio): identifica tu habilidad. Usa solo letras minúsculas, números y guiones. Máximo 64 caracteres. Debe coincidir con el nombre de tu directorio.

- Descripción (obligatorio): Indica a Claude cuándo usar la habilidad. Máximo 1024 caracteres. Este es el campo más importante porque Claude lo usa para emparejar.

- allowed-tools (opcional): restringe las herramientas que Claude puede usar cuando la habilidad está activa.
modelo (opcional) — Especifica qué modelo de Claude usar para la habilidad.
Cómo escribir descripciones eficaces
Sé explícito con tus instrucciones. Si alguien te dijera "tu trabajo es ayudar con los documentos", no sabrías qué hacer, y Claude piensa igual.

Una buena descripción responde a dos preguntas:

## ¿Qué hace la habilidad?
 - ¿Cuándo debería usarlo Claude?
Si tu habilidad no se activa cuando esperas, intenta añadir más palabras clave que coincidan con la forma en que formulas tus solicitudes. La descripción es lo que Claude utiliza para decidir si una habilidad es relevante, así que el lenguaje es importante.

## Restringir herramientas con allowed-tools
A veces se necesita una habilidad que solo permita leer archivos, sin modificarlos. Esto resulta útil para flujos de trabajo que requieren alta seguridad, tareas de solo lectura o cualquier situación en la que se necesiten medidas de protección.

En este ejemplo, el allowed-toolscampo está configurado como Read, Grep, Glob, Bash. Cuando esta habilidad está activa, Claude solo puede usar esas herramientas sin pedir permiso; no puede editar ni escribir.


---
name: codebase-onboarding
description: Helps new developers understand the system works.
allowed-tools: Read, Grep, Glob, Bash
model: sonnet
---

Si se omite allowed-toolspor completo, la habilidad no restringe nada. Claude utiliza su modelo de permisos habitual.

## Divulgación progresiva
Las habilidades comparten la ventana de contexto de Claude con tu conversación. Cuando Claude activa una habilidad, carga el contenido de ese archivo SKILL.md en el contexto. Pero a veces necesitas referencias, ejemplos o scripts de utilidad de los que depende la habilidad.

Intentar meter todo en un archivo de 2000 líneas tiene dos problemas: ocupa mucho espacio en la ventana de contexto y no es fácil de mantener.

La divulgación progresiva resuelve este problema. Mantén las instrucciones esenciales en SKILL.md y coloca el material de referencia detallado en archivos separados que Claude consultará solo cuando sea necesario.

El estándar abierto sugiere organizar su directorio de habilidades con:

## scripts/ — Código ejecutable
Referencias/ — Documentación adicional
recursos/ — Imágenes, plantillas u otros archivos de datos
Luego, en SKILL.md, enlace a los archivos de soporte con instrucciones claras sobre cuándo cargarlos:

En este ejemplo, Claude architecture-guide.mdsolo lee cuando alguien pregunta sobre el diseño del sistema. Si preguntan dónde agregar un componente, nunca carga ese archivo. Es como tener un índice en la ventana de contexto en lugar del documento completo.

Una buena regla general: mantén SKILL.md por debajo de las 500 líneas . Si superas ese límite, considera si el contenido debería dividirse en archivos de referencia separados.

## Uso eficiente de scripts
Los scripts en tu directorio de habilidades pueden ejecutarse sin cargar su contenido en el contexto. El script se ejecuta y solo la salida consume tokens. La instrucción clave que debes incluir en tu archivo SKILL.md es indicarle a Claude que ejecute el script, no que lo lea .

Esto es particularmente útil para:

Validación del entorno
Transformaciones de datos que deben ser consistentes
Operaciones que son más fiables como código probado que como código generado.

## Habilidades frente a otras características del Código Claude
Claude Code ofrece varias opciones de personalización, y elegir la incorrecta puede generar complejidad innecesaria. Este video explica cuándo usar skills frente a CLAUDE.md, subagentes, hooks y servidores MCP. Aprenderás las diferencias clave entre cada opción y cómo se complementan en un entorno de desarrollo típico.

### Conclusiones clave
CLAUDE.md se carga en cada conversación y es ideal para estándares de proyectos siempre activos. Las habilidades se cargan bajo demanda y son ideales para la experiencia específica de la tarea.
Los subagentes se ejecutan en contextos aislados; úselos para tareas delegadas. Las habilidades añaden conocimiento a su conversación actual.

Los hooks se activan mediante eventos (se disparan al guardar archivos o al llamar a herramientas). Las habilidades se activan mediante solicitudes (se activan según lo que pidas).
Los servidores MCP proporcionan herramientas externas e integraciones, una categoría completamente diferente a la de las habilidades.

Cada característica se ocupa de su propia especialidad; combínelas en lugar de forzar todo a un solo enfoque.
Claude Code ofrece varias opciones de personalización: Habilidades, CLAUDE.md, subagentes, hooks y servidores MCP. Cada una resuelve diferentes problemas, y saber cuándo usar cada una evita crear algo incorrecto. Analicemos cada una.

## CLAUDE.md vs SKILLS.md
El archivo CLAUDE.md se carga en todas las conversaciones, siempre. Si quieres que Claude use el modo estricto de TypeScript en tu proyecto, inclúyelo en tu archivo CLAUDE.md.

Las habilidades se cargan bajo demanda. Cuando Claude asocia una solicitud con una habilidad, las instrucciones de esa habilidad se incorporan a la conversación. Tu lista de verificación para la revisión de solicitudes de extracción no necesita estar en contexto cuando escribes código nuevo; se activa cuando solicitas una revisión.



Utilice CLAUDE.md para:

- Estándares que se aplican a todo el proyecto
- Restricciones como "nunca modificar el esquema de la base de datos"
- Preferencias del framework y estilo de codificación
- Utilice sus habilidades para:
    - Experiencia específica en la tarea
    - Conocimiento que solo es relevante a veces.
    - Procedimientos detallados que entorpecerían cada conversación.
    
## Habilidades vs. Subagentes

Las habilidades añaden conocimiento a tu conversación actual. Cuando una habilidad se activa, sus instrucciones se integran al contexto existente.

Los subagentes operan en un contexto aparte. Reciben una tarea, la procesan de forma independiente y devuelven los resultados. Están aislados de la conversación principal.

Utilice subagentes cuando:
- Quieres delegar una tarea a un contexto de ejecución separado.
- Necesitas un acceso a herramientas diferente al de la conversación principal.
- Quieres aislar el trabajo delegado de tu contexto principal.

Utilice sus habilidades cuando:

- Quieres mejorar el conocimiento de Claude para la tarea actual.
- La experiencia se aplica a lo largo de toda la conversación.

## Habilidades vs. Hooks
Los hooks se activan ante eventos. Un hook podría ejecutar un linter cada vez que Claude guarda un archivo, o validar la entrada antes de ciertas llamadas a herramientas. Se basan en eventos.

Las habilidades se activan según las solicitudes. Se activan en función de lo que pidas.

Utilice Hooks para:

- Operaciones que deberían ejecutarse cada vez que se guarde un archivo.
- Validación antes de realizar llamadas a herramientas específicas
- Efectos secundarios automatizados de las acciones de Claude

Utilice sus habilidades para:

- Conocimientos que influyen en cómo Claude gestiona las solicitudes.
- Pautas que influyen en el razonamiento de Claude

## Uniendo todas las piezas

Una configuración típica podría incluir:

- CLAUDE.md — estándares de proyecto siempre activos
- Habilidades : conocimientos especializados específicos para cada tarea que se cargan bajo demanda.
- Hooks : operaciones automatizadas que se activan mediante eventos.
- Subagentes : contextos de ejecución aislados para el trabajo delegado.
- Servidores MCP : herramientas externas e integraciones

Cada uno se especializa en un área específica. No fuerces todo a usar habilidades cuando otra opción se ajuste mejor; además, puedes usar varias a la vez. Las habilidades proporcionan experiencia automática específica para cada tarea, CLAUDE.md se utiliza para instrucciones permanentes, los subagentes se ejecutan en contextos aislados, los hooks se activan ante eventos y MCP proporciona herramientas externas.

Utiliza las habilidades cuando tengas conocimientos que Claude deba aplicar automáticamente cuando el tema sea relevante, y combínalas con otras funciones para una personalización integral.

## Compartir habilidades
Las habilidades se vuelven mucho más valiosas cuando se comparten entre un equipo u organización. Este video cubre los tres métodos principales de distribución: confirmaciones de repositorio, complementos y configuración administrada por la empresa, y explica cómo configurar subagentes personalizados para usar habilidades. Aprenderá qué enfoque se adapta mejor a cada escenario y cómo manejar un detalle importante: los subagentes no heredan las habilidades automáticamente.

### Conclusiones clave
Las habilidades del proyecto se .claude/skillscomparten automáticamente a través de Git: cualquiera que clone el repositorio las obtiene.

Los plugins permiten distribuir habilidades entre repositorios a través de mercados para un uso más amplio por parte de la comunidad.

Los entornos gestionados por la empresa implementan habilidades en toda la organización con la máxima prioridad, lo que resulta ideal para estándares y cumplimiento obligatorios.
Los subagentes no ven automáticamente tus habilidades ; debes enumerarlas explícitamente en skillsel campo de metadatos de un agente personalizado.

Los agentes integrados (Explorador, Planificador, Verificador) no pueden acceder a las habilidades en absoluto ; solo los subagentes personalizados definidos en .claude/agentspueden
Las habilidades se vuelven mucho más valiosas cuando se comparten. Una habilidad de revisión de solicitudes de extracción que solo tú uses es útil, pero esa misma habilidad compartida con todo tu equipo estandariza la revisión de código y crea una experiencia consistente en toda la organización. Veamos las diferentes maneras en que puedes distribuir habilidades.

## Cómo añadir habilidades a tu repositorio
El método más sencillo para compartir es añadir las habilidades directamente a tu repositorio. Colócalas en .claude/skills, y cualquiera que clone el repositorio obtendrá esas habilidades automáticamente, sin necesidad de instalación adicional.

Cuando se envían actualizaciones, todos las reciben en la siguiente solicitud. Este enfoque funciona bien para:

- Estándares de codificación del equipo
- Flujos de trabajo específicos del proyecto
- Habilidades que hacen referencia a la estructura de tu código base

El .claude directorio contiene tus agentes, hooks, habilidades y configuraciones, todo ello controlado por versiones y compartido con el equipo a través de los flujos de trabajo habituales de Git.

## Distribución de habilidades a través de complementos
Los plugins son una forma de ampliar Claude Code con funcionalidades personalizadas diseñadas para ser compartidas entre equipos y proyectos. En tu proyecto de plugin, crea un skillsdirectorio con una estructura de archivos similar a la del .claudedirectorio principal: cada habilidad tendrá su propia carpeta con un SKILL.mdarchivo dentro.

Una vez que distribuyas tu plugin en un mercado, otros usuarios podrán descubrirlo e instalarlo en Claude Code por sí mismos.

Este enfoque es el más adecuado cuando tus habilidades no están demasiado centradas en un proyecto específico y pueden ser útiles para miembros de la comunidad más allá de tu equipo inmediato.

Implementación empresarial mediante configuración administrada
Los administradores pueden implementar habilidades en toda la organización mediante la configuración administrada. Las habilidades empresariales tienen la máxima prioridad: anulan las habilidades personales, de proyecto y de complemento con el mismo nombre.


El archivo de configuración administrada admite funciones como strictKnownMarketplacescontrolar desde dónde se pueden instalar los complementos:

"strictKnownMarketplaces": [
  {
    "source": "github",
    "repo": "acme-corp/approved-plugins"
  },
  {
    "source": "npm",
    "package": "@acme-corp/compliance-plugins"
  }
]

Esta es la opción correcta para estándares obligatorios, requisitos de seguridad, flujos de trabajo de cumplimiento y prácticas de codificación que deben ser consistentes en toda la organización. La palabra clave aquí es "debe".

## Habilidades y subagentes
Esto es algo que sorprende a la gente: los subagentes no ven automáticamente tus habilidades. Cuando delegas una tarea a un subagente, comienza con un contexto nuevo y limpio.

Hay distinciones importantes que comprender:

- Los agentes integrados (como Explorer, Plan y Verify) no pueden acceder a las habilidades en absoluto.
- Los subagentes personalizados que definas pueden usar habilidades, pero solo cuando las enumeres explícitamente.
- Las habilidades se cargan cuando el subagente comienza, no bajo demanda como en la conversación principal.
- Para crear un subagente personalizado con habilidades, agregue un archivo markdown de agente en .claude/agents. Puede usar el /agentscomando en Claude Code para crear uno de forma interactiva:



El archivo de agente generado incluye un skillscampo que enumera las habilidades que se deben cargar. Así es como se ve el encabezado:

---
name: frontend-security-accessibility-reviewer
description: "Use this agent when you need to review frontend code for accessibility..."
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch, Skill...
model: sonnet
color: blue
skills: accessibility-audit, performance-check
---

Al delegar en este subagente, este tendrá ambas habilidades cargadas y las aplicará a cada revisión. Primero, asegúrese de que las habilidades existan en su .claude/skillsdirectorio; luego, cree un nuevo subagente o agregue el skillscampo al archivo Markdown de un agente existente.

Este patrón funciona muy bien cuando:

- Desea delegar tareas de forma aislada y con experiencia específica.
- Los distintos subagentes necesitan distintas habilidades (revisor de frontend frente a revisor de backend).
- Desea hacer cumplir los estándares en el trabajo delegado sin depender de indicaciones.

## Habilidades para la resolución de problemas
Cuando las habilidades no funcionan como se espera, el problema suele encasillarse en algunas categorías predecibles. Este video analiza cada una de ellas —desde habilidades que no se activan hasta conflictos de prioridad y fallos en tiempo de ejecución— y ofrece un enfoque sistemático para la resolución de problemas. También aprenderá sobre la herramienta de validación de habilidades y cómo usarla claude --debugpara diagnosticar problemas de carga.

### Conclusiones clave
Empieza con la herramienta de validación de habilidades : detecta problemas estructurales antes de que tengas que dedicar tiempo a depurar otras cosas.

Si una habilidad no se activa , la causa casi siempre es la descripción; agregue frases de activación que coincidan con la forma en que realmente formula las solicitudes.

Si una habilidad no se carga , verifique que SKILL.mdesté dentro de un directorio con nombre (no en la raíz de las habilidades) y que el nombre del archivo sea exactamenteSKILL.md
Si se utiliza la habilidad incorrecta , sus descripciones son demasiado similares; hágalas más distintas.
Para errores de tiempo de ejecución , verifique las dependencias, los permisos de archivo ( chmod +x) y los separadores de ruta (use barras diagonales en todas partes).

Cuando las habilidades no funcionan, el problema suele estar englobado en una de estas categorías: la habilidad no se activa, no se carga, presenta conflictos o falla durante la ejecución. La buena noticia es que la mayoría de las soluciones son bastante sencillas.

## Utilice el validador de habilidades
Lo primero que debes intentar es el comando verificador de habilidades del agente. Los pasos de instalación varían según el sistema operativo, pero usar uves la forma más sencilla de configurarlo rápidamente.

Una vez instalado, navegue hasta su directorio de habilidades o ejecute el comando desde cualquier lugar. El validador detectará problemas estructurales antes de que usted pierda tiempo depurando otros aspectos.

## La habilidad no se activa
Tu habilidad existe y pasa la validación, pero Claude no la usa cuando esperas. La causa casi siempre reside en la descripción.

Claude utiliza la coincidencia semántica, por lo que tu solicitud debe coincidir con el significado de la descripción. Si no hay suficiente coincidencia, no habrá resultado. Esto es lo que debes hacer:

Comprueba tu descripción y compárala con la forma en que realmente formulas las solicitudes.
Añade frases que los usuarios realmente dirían.

Prueba con variaciones como "ayúdame a analizar esto", "¿por qué es lento?", "haz que esto sea más rápido".
Si alguna variación no se activa, agregue esas palabras clave a su descripción.
La habilidad no se carga

Si tu habilidad no aparece cuando le preguntas a Claude "¿qué habilidades están disponibles?", verifica estos requisitos estructurales:

- El SKILL.mdarchivo debe estar dentro de un directorio con nombre, no en la raíz de habilidades.
- El nombre del archivo debe ser exactamente SKILL.md: todo en mayúsculas en "SKILL", y en minúsculas en "md".
- Ejecuta el comando claude --debugpara ver los errores de carga. Busca mensajes que mencionen el nombre de tu habilidad. A veces, esto por sí solo te indicará directamente dónde está el problema.

## Se utiliza la habilidad equivocada
Si Claude usa la habilidad equivocada o parece confundido entre ellas, probablemente tus descripciones sean demasiado parecidas. Hazlas distintas. Ser lo más específico posible no solo ayuda a Claude a decidir cuándo usar tu habilidad, sino que también evita conflictos con otras habilidades de nombre similar.

## Conflictos de prioridad de habilidades
Si tu habilidad personal está siendo ignorada, es posible que una habilidad empresarial o de mayor prioridad tenga el mismo nombre.

Por ejemplo, si existe una habilidad empresarial de "revisión de código" y usted también tiene una habilidad personal de "revisión de código", la empresarial siempre prevalecerá. Sus opciones:

- Cambia el nombre de tu habilidad por algo más distintivo (este suele ser el camino más fácil).
- Habla con tu administrador sobre la habilidad empresarial.
- Las habilidades del complemento no aparecen
- ¿Instalaste un plugin pero no ves sus habilidades? Borra la caché, reinicia Claude Code y vuelve a instalarlo.

Si después de eso las habilidades aún no aparecen, es posible que la estructura del plugin sea incorrecta. Es entonces cuando la herramienta de validación demuestra su valía.

## Errores de tiempo de ejecución
La habilidad se carga pero falla durante la ejecución. Algunas causas comunes:

- Dependencias faltantes: Si tu skill utiliza paquetes externos, debes instalarlos. Agrega la información de dependencias a la descripción de tu skill para que Claude sepa qué se necesita.
-Problemas de permisos: Los scripts necesitan permiso de ejecución. Ejecútalos chmod +xen cualquier script al que haga referencia tu habilidad.
- Separadores de ruta: utilice barras diagonales en todas partes, incluso en Windows.

## Lista de verificación para la solución rápida de problemas
- ¿No funciona? Mejora tu descripción y añade frases que desencadenen la conversación.
- ¿No carga? Comprueba la ruta, el nombre del archivo y la sintaxis YAML.
- ¿Se utilizó la habilidad incorrecta? Haga que las descripciones sean más distintas entre sí.
- ¿Te están vigilando? Revisa la jerarquía de prioridades y cámbiale el nombre si es necesario.
- ¿Faltan funcionalidades del plugin? Borra la caché y vuelve a instalarlo.
- ¿Fallo en tiempo de ejecución? Compruebe las dependencias, los permisos y las rutas.