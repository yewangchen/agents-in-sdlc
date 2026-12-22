---
slug: es-es/real-world-development/app
title: "Aplicación GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación GitHub Copilot](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** es una aplicación de escritorio basada en Copilot CLI que integra el desarrollo con agentes en un espacio de trabajo centrado. Añade sesiones de agentes en paralelo, modos de sesión intercambiables, canvases compartidos y administración nativa de incidencias y solicitudes de incorporación de cambios de GitHub, incluido **Agent Merge**, que guía las PR durante las actualizaciones de ramas, los comentarios de revisión, las correcciones de integración continua (CI) y la combinación.

El taller sigue un flujo continuo de Tailspin Toys:

1. Prepara el proyecto, instala la aplicación, conecta el repositorio y explora el espacio de trabajo y el backlog.
2. Añade una valoración por estrellas, revisa el resultado en el navegador y combina manualmente tu primera solicitud de incorporación de cambios (PR).
3. Parte de la incidencia de filtrado, define el enfoque en modo **Plan**, impleméntalo en modo **Autopilot** y revísalo en modo **Interactive**.
4. Actualiza las instrucciones del repositorio y aplícalas al filtrado.
5. Personaliza la habilidad existente `quality-checks` y úsala para ejecutar las comprobaciones del proyecto.
6. Añade el servidor Model Context Protocol (MCP) de Playwright y utilízalo para explorar el filtrado en un navegador.
7. Crea un agente personalizado de control de calidad (QA) y úsalo para revisar requisitos, cobertura y pruebas de verificación.
8. Revisa el cambio completo del filtrado y usa Agent Merge para la segunda PR.
9. Comprueba si Canvas está disponible. Después, usa Database Explorer y crea y prueba un canvas de clasificación basado en el repositorio. Si no están disponibles las funciones necesarias, registra el bloqueo y usa la alternativa de solo lectura o continúa con el repaso.

Para centrar el taller, crearás dos PR: una para las valoraciones por estrellas y otra para el filtrado, las instrucciones, la habilidad, el perfil QA y las pruebas. Inicia cada una desde `main` actualizado. El flujo de filtrado y calidad comparte una sesión, un árbol de trabajo y una rama para que aproveches el trabajo previo al explorar las herramientas. El ejercicio final de Canvas continúa en su propia sesión para centrarse en crear y probar una experiencia compartida sin repetir el flujo de PR.

## Lecciones

| Lección | Tema | Descripción |
|--------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Instala Node.js y crea tu copia del proyecto Tailspin Toys |
| [1. Instala la aplicación Copilot][ex1] | Configuración | Instala la aplicación, conecta el proyecto y explora el espacio de trabajo |
| [2. Añade valoraciones por estrellas: un logro rápido][ex2] | Primer cambio | Muestra las valoraciones existentes y el estado sin valoración; después, combina la primera PR |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica la funcionalidad desde su incidencia, créala con Autopilot y revísala en Interactive |
| [4. Guía a Copilot con instrucciones personalizadas][ex4] | Contexto | Explora y actualiza las instrucciones y aplícalas al filtrado |
| [5. Personaliza y usa una habilidad de comprobaciones de calidad][ex5] | Comprobaciones repetibles | Explora la habilidad, cambia el formato del informe y ejecútala |
| [6. Valida la funcionalidad con Playwright MCP][ex6] | Observación en navegador | Configura MCP desde Customize e inspecciona el filtrado |
| [7. Crea y usa un agente QA][ex7] | Requisitos y cobertura | Crea y selecciona un perfil especializado y reúne las pruebas finales de verificación |
| [8. Crea y combina la PR de la funcionalidad][ex8] | Revisión y combinación | Revisa el filtrado, las instrucciones, la habilidad, el perfil QA y las pruebas; después, usa Agent Merge |
| [9. Explora y crea canvases][ex9] | Colaboración | Usa Database Explorer y crea y prueba un canvas de clasificación del repositorio |
| [10. Repaso y próximos pasos][ex10] | Resumen | Repasa el flujo de trabajo, los artefactos y los recursos adicionales |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Un equipo con **macOS, Linux o Windows**
- [ ] [Git instalado][install-git] en tu equipo

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis mediante [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye el agente, MCP, la revisión de código y Copilot CLI que se usan en este taller, así que puedes completar todos los entornos con él.

> [!NOTE]
> La aplicación Copilot se ejecuta en tu equipo, no en un Codespace. En el [ejercicio de requisitos previos][ex0] instalarás Node.js y crearás una copia del proyecto antes de instalar la aplicación.

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**. Es una directiva independiente de la de Copilot CLI.

## Primeros pasos

**[Empieza por los requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
