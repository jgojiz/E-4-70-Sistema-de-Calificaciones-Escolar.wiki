En esta Wiki se explica la metodología y herramientas de trabajo del equipo 4, grupo 70, Ciclo 3 MisiónTIC 2022 para desarrollar la propuesta **Sistema de Calificaciones Escolar**.

# Metodología de trabajo
## Repositorio del proyecto
Este repositorio será utilizado para el proyecto del sitio web, con stack MEVN. La arquitectura o modelo de trabajo será MVC - Model, View, Controller.

Model: MySQL
View: Con HTML, CSS, Javascript.
Controller: Javascript

## Reuniones
El equipo tendrá reuniones de trabajo semanales en la noche adicionales al evento "Daily Scrum" con el tutor, por plataforma Google Meets. Seguimiento con tutor (Scrum Master) diario por Meets y Discord (Servidor MisionTIC G59-G70).

## Implementación SCRUM
Mediante la funcionalidad de las pestañas Issues y Projects de Github se implementa la metodología SCRUM. Fuente - [Using GitHub for Agile Software Development](https://www.youtube.com/playlist?list=PL-DdwrWUDZnP-VXXLxP2eg7QcTsMav_6s&ab_channel=EducationAutomation).

Cada Issue creada será una historia de usuario con etiquetas que corresponden a *"user story"* y la sección del proyecto a que pertenecen; es decir que el apartado Issues se convierte en el **Backlog del proyecto** al filtrarse por la etiqueta *"user story"*.

Cada Sprint será un proyecto en el apartado Projects, con plantilla de Kanban Automatizado:  
1. La primera columna será donde se ubicarán las historias de usuarios o Issues priorizadas para ese Sprint en particular; es decir, esta columna será el **Sprint Backlog**.
2. La columna **To do** agregará las tareas que componen cada una de las historias de usuario del Sprint Backlog. Estas tareas serán convertidas en Issues con la etiqueta *"task"* para diferenciarlas en el Backlog del proyecto de las *"user story"* (pestaña Issues). Adicionalmente tendrán asociada en su descripción un enlace a la *"user story"* a la que pertenecen mediante la referenciación del número único del Issue del Backlog asignado automáticamente por Github. Todas estas tareas serán asignadas a un miembro del equipo.
3. Cuando el miembro del equipo comience a trabajar en la tarea que le fue asignada, deberá ubicar la tarjeta de *"task"* en la columna **In Progress** para señalar que está trabajando en ella. Luego, cuando considere que ha acabado con la tarea la moverá a la columna **Para Aprobar** donde se esperará aprobación del ________.
4. Una vez aprobado el ejercicio, la tarjeta se moverá a la última columna, **Done** donde se cerrará la Issue para dar por terminado el flujo de trabajo para esa tarea. Si no se aprueba se deben dejar observaciones en la tarea y devolver a **To do**.
5. Cuando todas las tareas definidas para un *"user story"* se completan, se mueva esa tarjeta del **Sprint Backlog** a la columna **Done** para marcar su desarrollo completo. Cuando todas las historias de un sprint se completan, se presenta el incremento de valor en el **Sprint Review**.

