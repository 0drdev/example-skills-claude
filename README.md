# ¿Qué son las Skills?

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

## Reflexión sobre la lección

Piensa en tus interacciones más recientes con Claude Code. ¿Qué instrucciones te encontraste repitiendo? ¿Cómo te habría ahorrado tiempo alguna habilidad?

Analice el flujo de trabajo de su equipo. ¿Qué estándares o procesos se beneficiarían más al ser codificados como habilidades?