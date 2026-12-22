---
title: "Primeros pasos con GitHub Copilot CLI"
description: "Haz un recorrido guiado desde el terminal por GitHub Copilot CLI creando y publicando un Space Quiz."
slug: es-es/first-steps/copilot-cli
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Haz un recorrido práctico y apto para principiantes por GitHub Copilot CLI. Crearás un Space Quiz lleno de color desde una carpeta vacía y aprenderás el flujo de trabajo desde el terminal: crea y revisa diffs antes de que Git escriba cambios, ejecuta sesiones en paralelo, planifica antes de editar y crea y combina la solicitud de incorporación de cambios sin salir del shell.

El taller dura aproximadamente entre 60 y 90 minutos. El proyecto utiliza un único archivo HTML sin dependencias de entorno de ejecución, para que puedas centrarte en aprender a usar la CLI y sus flujos de trabajo con agentes.

> [!NOTE]
> Este taller lo creó [James Montemagno][james] y se adaptó a partir de [First Steps with GitHub Copilot][source-lab]. El contenido original está disponible con la [licencia MIT][source-license].

## Lecciones

| Lección | Tema | Qué harás |
| ------ | ----- | ---------------- |
| [0. Requisitos previos y configuración][lesson-0] | Configuración | Comprueba los requisitos previos, instala Copilot CLI, inicia sesión y elige un modelo |
| [1. Crea el cuestionario][lesson-1] | Desarrollo | Crea el cuestionario desde el terminal y haz un cambio concreto |
| [2. Guarda las instrucciones del proyecto][lesson-2] | Instrucciones | Genera y adapta las instrucciones del agente con `/init` |
| [3. Publica el proyecto][lesson-3] | Publicación | Inicializa, confirma y publica mediante un mensaje o manualmente |
| [4. Trabaja en incidencias en paralelo][lesson-4] | Implementación | Crea un backlog, añade una incidencia al chat, revisa con `/diff` e inicia otra sesión en un árbol de trabajo |
| [5. Planifica antes de editar][lesson-5] | Planificación | Usa `/plan` para acordar el enfoque de otra incidencia |
| [6. Descubre qué puede ver el agente][lesson-6] | Contexto | Inspecciona y restablece el contexto con `/context` y `/clear` |
| [7. Reanuda una sesión y conéctate de forma remota][lesson-7] | Reanudación | Sal de una sesión y vuelve a ella con `/resume`; opcionalmente, síguela desde otro dispositivo con `/remote` |
| [8. Crea, revisa y combina][lesson-8] | Revisión | Crea y combina una solicitud con `/pr create` y `/pr agentmerge` |
| [9. Delega trabajo][lesson-9] | Delegación | Delega una funcionalidad nueva con `/delegate` y sigue una sesión en la nube |
| [10. Revisión y próximos pasos][lesson-10] | Revisión | Repasa el flujo de trabajo y continúa aprendiendo |

## Primeros pasos

[Empieza con la lección 0: Requisitos previos y configuración][lesson-0].

[james]: https://github.com/jamesmontemagno
[source-lab]: https://github.com/jamesmontemagno/first-steps-with-github-copilot
[source-license]: https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE
[lesson-0]: 0-prerequisites/
[lesson-1]: 1-build/
[lesson-2]: 2-project-instructions/
[lesson-3]: 3-publish/
[lesson-4]: 4-issues-and-sessions/
[lesson-5]: 5-plan-mode/
[lesson-6]: 6-context/
[lesson-7]: 7-resume-and-remote/
[lesson-8]: 8-pull-request/
[lesson-9]: 9-delegate/
[lesson-10]: 10-review/
