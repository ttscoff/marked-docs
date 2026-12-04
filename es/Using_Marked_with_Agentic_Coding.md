<!-- MT-DRAFT: machine translation; human review required -->

#
# <%= @title %>

Marked es un excelente compañero para los flujos de trabajo modernos de "codificación agente" donde las herramientas de inteligencia artificial generan planes, refactorizan el código y siguen actualizando la documentación mientras trabaja. Al permitir que Marked observe su proyecto o carpetas de planificación, obtendrá una vista en vivo y legible de lo que sus agentes de codificación toquen a continuación, sin tener que buscar en su editor o árbol de archivos.

## Observando la carpeta de su proyecto o plan [watching-your-project-or-plan-folder]

En lugar de abrir un solo archivo, puede señalar Marcado en una carpeta completa que usa para planos, notas preliminares o documentación generada por IA:

- Mantenga una carpeta dedicada a "planes" o "notas" en su proyecto.
- Configure su agente de codificación (o usted mismo) para guardar allí documentos de diseño, desgloses de tareas y notas de estado.
- Abre esa carpeta en Marcados.

Una vez que Marked esté observando una carpeta, mostrará automáticamente el **archivo modificado más recientemente**. A medida que su agente crea o actualiza archivos Markdown, ya sea un nuevo plan de implementación o un registro de progreso actualizado, Marked cambia al documento nuevo o modificado y actualiza la vista previa al instante.

Esto funciona especialmente bien con herramientas agentes como Cursor, Claude y Copilot que regeneran continuamente especificaciones, listas de tareas pendientes o notas de arquitectura mientras itera sobre una característica.

## Revisar lotes grandes de archivos generados por IA [reviewing-ai-generated-files]

Cuando un agente de IA produce una carpeta entera de archivos — documentos generados, informes de revisión de código, resúmenes de pruebas o planes de varios pasos — a menudo conviene leerlos en orden, en lugar de saltar al último archivo guardado. Active la **revisión de carpeta** eligiendo **Historia > Revisar esta carpeta** en una ventana de carpeta observada (o desde cualquier archivo suelto dentro de esa carpeta).

En el modo de revisión:

- Marked abre el primer archivo sin revisar en el orden natural del Finder y se queda en él aunque los agentes sigan escribiendo otros archivos de la carpeta.
- Pulse **⌃⌘↩** (**Historia > Marcar como revisado y siguiente**) para marcar el archivo actual y avanzar al siguiente sin revisar.
- El título de la ventana y la barra lateral de revisión llevan el progreso (por ejemplo, `42 / 118`), y puede filtrar la barra lateral para mostrar Todos, Sin revisar o Revisados.
- Si un agente edita un archivo que ya había marcado, Marked lo señala con un guion en la casilla de la barra lateral y lo cuenta de nuevo como sin revisar, para que no se le pase un resultado regenerado.

Consulte [Revisar una carpeta](Folder_Watching.html#review-a-folder) para los detalles.

## Desplazarse hasta el primer cambio [scrolling-to-the-first-change]

Cuando *Desplazarse para editar* está habilitado en las preferencias de Marked, la vista previa no solo se recarga, sino que **se desplaza directamente a la primera área modificada** del archivo cuando se actualiza.

Eso significa que puedes:

- Deje que su asistente de IA reescriba secciones de un plan o documento de diseño.
- Mira a Marked recargar el archivo tan pronto como se guarda.
- Aterriza automáticamente cerca de las primeras líneas modificadas, en lugar de buscar manualmente lo que cambió.

Combinado con la supervisión de carpetas, esto facilita ver exactamente qué están haciendo sus agentes con sus documentos, incluso cuando realizan ediciones incrementales y frecuentes.

## Diagramas con Mermaid.js [diagrams-with-mermaidjs]

Marked también tiene **compatibilidad con Mermaid.js habilitada de forma predeterminada**, por lo que los diagramas de secuencia, diagramas de flujo y diagramas de arquitectura que sus agentes generan usando bloques de código de Mermaid se representarán limpiamente en la vista previa. Cuando su asistente de IA genera código vallado como:

````
```mermaid
flowchart TD
  Agent -->|edits plan| File
  File -->|saved| Marked
  Marked -->|updates preview| You
```
````

Marked lo convertirá automáticamente en un diagrama interactivo con estilo, brindándole una vista visual de flujos de trabajo complejos, flujos de datos o diseños de sistemas creados por herramientas como Cursor, Claude, Copilot y otros asistentes de codificación agentes.

## Ejemplos de flujos de trabajo de codificación agente [example-agentic-coding-workflows]

- **Cursor + Marcado**: mantenga una carpeta `plans/` o `notes/` en su repositorio donde Cursor escribe planes de implementación paso a paso. Apunte Marcado en esa carpeta para ver siempre el plan más reciente, renderizado de forma limpia, a medida que acepta y aplica las ediciones en el editor.

- **Claude + Marked**: utilice Claude para generar documentos de diseño, ADR y planes de refactorización en una carpeta de proyecto compartida. Marked abre automáticamente la salida de Markdown más reciente para que puedas leerla y anotarla como una especificación viva.

- **Copilot y otros asistentes de codificación de IA + Marked**: ya sea que estés usando GitHub Copilot, Copilot Workspace, ChatGPT u otras herramientas de agente que escriben Markdown, guardar su salida en una carpeta supervisada te brinda una vista previa siempre actualizada y de alta calidad en Marked.

Al combinar la visualización de carpetas con *Desplazarse para editar*, Marked convierte los planes y notas generados por IA en un centro de control rápido y legible para sus sesiones de codificación, especialmente cuando se apoya en flujos de trabajo agentes y asistencia continua de herramientas como Cursor, Claude y Copilot.

Para que el agente abra esos archivos por sí mismo, instala el skill descrito en [Integración con IA](AI_Integration.html).
