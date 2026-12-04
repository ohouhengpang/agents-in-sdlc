---
title: "Lección 10 - Repaso y próximos pasos"
description: "Repasa el flujo de trabajo de la aplicación Copilot, los dos hitos de PR, los ejercicios con lienzos y las prácticas de calidad reutilizables; después, explora otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has usado la aplicación GitHub Copilot en un flujo de trabajo continuo con Tailspin Toys. En concreto:

- conectaste un repositorio, exploraste el espacio de trabajo de la aplicación y la lista de tareas pendientes inicial, y probaste un chat rápido;
- iniciaste una sesión centrada en las valoraciones con estrellas, revisaste el resultado en el lienzo del navegador y fusionaste manualmente tu primera solicitud de incorporación de cambios (PR);
- partiste de la incidencia de filtrado, definiste el enfoque en el modo **Plan**, lo implementaste en el modo **Autopilot** y lo revisaste en el modo **Interactive**;
- orientaste al agente con instrucciones personalizadas, personalizaste la habilidad existente `quality-checks` y la usaste para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadiste el servidor Playwright Model Context Protocol (MCP) y lo usaste para explorar el filtrado en un navegador real;
- creaste y seleccionaste un agente personalizado de control de calidad (QA) para evaluar los requisitos, la cobertura, los resultados de la habilidad y las pruebas del navegador;
- revisaste todos los cambios de filtrado y autorizaste **Agent Merge** para la segunda PR;
- usaste el lienzo existente **Database Explorer** y, después, creaste y probaste un lienzo de triaje respaldado por el repositorio.

## Lo que has publicado

El taller tiene dos hitos de PR, cada uno en su propia rama basada en la versión actualizada de `main`:

1. **Valoraciones con estrellas:** mostrar el valor existente de `starRating` y un estado explícito para los juegos sin valorar en las tarjetas.
2. **Filtrado y flujo de trabajo de calidad:** implementar el filtrado, actualizar las instrucciones y aplicarlas a la funcionalidad, personalizar el informe de `quality-checks`, crear un perfil de QA e incluir las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su PR, usaste la misma sesión, el mismo árbol de trabajo y la misma rama. Agrupamos ese trabajo en una PR para simplificar el taller. Después usaste **Database Explorer** y creaste un lienzo de triaje respaldado por el repositorio sin repetir el flujo de trabajo de la PR.

## Distintos tipos de verificación

Comprobaste el código de varias formas: con pruebas automatizadas, mediante tu propia inspección en el navegador y con la exploración del navegador que realizó Copilot a través de MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos, y presentó los resultados en el formato nuevo. QA reunió esos resultados con una revisión de los requisitos y de la cobertura de las pruebas antes de la PR.

Las pruebas nuevas deben cubrir carencias reales; una ejecución de QA que no necesite pruebas nuevas también puede ser correcta. Las herramientas que faltan, las comprobaciones omitidas y los fallos son bloqueos visibles, no resultados satisfactorios. Revisa el código y las pruebas antes de autorizar la fusión, y actualiza las pruebas afectadas después de hacer cambios.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas influyen en el trabajo de Copilot. En este taller actualizaste instrucciones, personalizaste una habilidad, creaste un perfil de QA, configuraste un servidor MCP y creaste un lienzo. Reutiliza estas personalizaciones en distintas sesiones y ajústalas a medida que cambien las necesidades del equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen roles especializados, los servidores MCP conectan herramientas externas y los lienzos proporcionan espacios interactivos compartidos. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Adapta el **modo y el modelo** a la tarea. Usa **Plan** para pensar un enfoque antes de empezar a implementarlo, **Interactive** para colaborar en cambios concretos y **Autopilot** solo para tareas bien delimitadas y aisladas. Elige un modelo más rápido para ediciones rutinarias y otro más capaz, con mayor capacidad de razonamiento, para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Describir con claridad *qué* quieres crear, *por qué* y *cómo* influye de forma significativa en el resultado. Los chats rápidos son útiles para delimitar una idea antes de convertirla en una sesión completa.

## Más cosas que puedes explorar

Ya has completado el flujo de trabajo principal. Aquí tienes otras funciones que puedes probar:

- [**Automatizaciones**][using-automations] para tareas periódicas o puntuales, como resumir el trabajo reciente. Revisa la programación, los permisos y el alcance antes de adoptar una; crear una automatización es un paso posterior, no forma parte de este taller.
- El **patito de goma** para explicar un problema y obtener comentarios útiles antes de empezar.
- [`/chronicle`][chronicle] para generar una narración de lo ocurrido en una sesión.
- [Usar tu propia clave (BYOK)][byok] para utilizar modelos de tu proveedor, incluidos modelos locales mediante Ollama, Foundry Local o LM Studio.
- [Enlaces profundos][deep-links] para abrir la aplicación directamente en un repositorio, una sesión o un prompt.

## Próximos pasos

La mejor forma de mejorar con cualquier herramienta es seguir usándola. Úsala para código de producción, proyectos personales o esa pequeña aplicación que tienes en mente desde hace años y aún no has creado. Comparte lo que aprendas con el equipo y aprende de sus experiencias. Y, como siempre, explora la documentación.

Si quieres explorar más el ecosistema de GitHub Copilot, consulta el [recorrido de VS Code][vscode-harness], el [recorrido de Copilot CLI][cli-harness] o el [recorrido del agente en la nube][cloud-harness].

## Recursos

- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Primeros pasos con la aplicación GitHub Copilot][getting-started]
- [Personalizar la aplicación GitHub Copilot][customize]
- [Usar automatizaciones][using-automations]
- [Trabajar con extensiones de lienzo][canvas-docs]

[vscode-harness]: ../../vscode/
[cli-harness]: ../../cli/
[cloud-harness]: ../../cloud/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[customize]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[using-automations]: https://docs.github.com/copilot/how-tos/github-copilot-app/using-automations
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[chronicle]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle
[byok]: https://docs.github.com/copilot/how-tos/github-copilot-app/use-byok-models
[deep-links]: https://docs.github.com/copilot/how-tos/github-copilot-app/open-with-deep-links
