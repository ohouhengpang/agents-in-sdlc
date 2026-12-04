---
title: "Lección 8 - Crea y fusiona la PR de la funcionalidad"
description: "Revisa juntos el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas; después, autoriza Agent Merge solo tras la revisión."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas se han guardado en una misma rama. Ahora toca revisarlo todo y abrir una solicitud de incorporación de cambios. Fusionaste tú mismo la PR de las valoraciones con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las actualizaciones de instrucciones, la habilidad y el agente de QA en varias PR. Para simplificar el taller, has mantenido todo el flujo de trabajo de filtrado y calidad en una misma sesión y rama, y lo incluirás en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- inspeccionarás la PR completa de la funcionalidad y las pruebas de verificación;
- autorizarás Agent Merge solo después de la revisión y confirmarás que la PR se ha fusionado.

## Escenario

Durante el trabajo de filtrado has usado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR, pero mantener bajo el control del desarrollador la autorización para fusionarla.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud de incorporación de cambios en la aplicación GitHub Copilot. Al habilitarlo, la sesión de la aplicación lee la solicitud y resuelve lo que la bloquea: corrige fallos en las comprobaciones de integración continua (CI), responde a comentarios de revisión y hace un rebase de la rama cuando sea necesario. La fusionará en cuanto GitHub lo permita. Funciona en segundo plano, sigue funcionando tras reiniciar la aplicación y se desactiva cuando la PR se fusiona.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de esa responsabilidad, pero su capacidad para editar código y fusionar todavía requiere tu autorización explícita. Revisa las acciones permitidas y el trabajo antes de conceder permiso para fusionar.

## Usa Agent Merge para gestionar la PR

Ya has creado y revisado todo el código. Ahora deja que Agent Merge gestione el proceso de la PR.

1. En el selector de agentes, selecciona **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción en el menú desplegable no lo inicia por sí solo.

El proceso de Agent Merge empieza. Hará lo siguiente:

- Crear una solicitud de incorporación de cambios con un título y una descripción.
- Si has iniciado la sesión desde una incidencia, incluir una referencia a la incidencia relacionada en el cuerpo de la descripción.
- Hacer un rebase de la rama o resolver posibles conflictos con la rama de destino.
- Supervisar la integración continua para comprobar que se superen todas las comprobaciones.
- Supervisar la PR para detectar comentarios de otros desarrolladores o de la revisión de código de Copilot. Realizará cambios para responder a esos comentarios.
- Opcionalmente, fusionar la PR automáticamente cuando todo se haya completado correctamente.

Dejaremos que Agent Merge también fusione la PR cuando se superen todas las comprobaciones.

5. Revisa el diff de la PR y las pruebas de verificación antes de conceder permiso para fusionarla.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Confirma que la opción **Merge pull request** está marcada.
8. Pide explícitamente al agente que fusione la PR:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el progreso y resuelve los impedimentos que indique. Antes de continuar, confirma que el estado de la PR sea **Merged**. Tener habilitado el permiso de fusión o un agente en ejecución no confirma que la fusión haya terminado.

> [!IMPORTANT]
> Agent Merge no omite las protecciones del repositorio ni los permisos que falten. Resuelve esos impedimentos antes de continuar.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo: generar, probar y validar código, y ahora gestionar el proceso de la solicitud de incorporación de cambios. En esta lección:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- inspeccionaste la PR completa de la funcionalidad y las pruebas de verificación;
- autorizaste Agent Merge solo después de la revisión y confirmaste que la PR se había fusionado.

A continuación, [usarás un lienzo existente y crearás uno de clasificación][next-lesson] para explorar una forma más completa de examinar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
