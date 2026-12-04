---
title: "Lección 8 - Crea y fusiona el PR de la función"
description: "Revisa los filtros, las instrucciones, la habilidad, el perfil de QA y las pruebas; después crea el PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación de los filtros, las actualizaciones de instrucciones, la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Ahora toca revisarlos en conjunto y abrir un pull request. Tú mismo fusionaste el pull request (PR) de valoración con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones, la habilidad y el agente de QA en varios PR. Para simplificar el taller, has mantenido todo el trabajo de filtrado y calidad en una conversación y una rama, y lo incluirás en un solo PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de fusión;
- inspeccionarás todos los cambios de la función y las pruebas de verificación;
- crearás el PR de filtrado;
- activarás Agent Merge solo después de revisarlo y confirmarás su fusión.

## Escenario

Has usado Copilot para planificar, implementar y verificar una función de filtrado. Tailspin Toys quiere automatizar el trabajo restante del PR y mantener el control del desarrollador sobre la autorización de la fusión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para integrar un pull request. Cuando lo activas, Copilot resuelve los bloqueos del PR —por ejemplo, corrige comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y vuelve a aplicar los cambios cuando sea necesario— y, si el repositorio lo permite, activa la fusión automática de GitHub.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de esa tarea. Revisa el trabajo y confirma que está listo antes de activarlo.

## Usa Agent Merge para gestionar el PR

Con todo el código creado, revísalo, crea el PR y deja que Agent Merge gestione el resto.

1. Vuelve a Codespace.
2. Escribe `/agent` para abrir el cuadro de diálogo de agentes.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea un PR nuevo con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará la integración continua del PR. Cuando todo salga bien, lo fusionará.
7. Confirma que Copilot muestra un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si se bloquea, revisa el motivo indicado y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación, y ahora el proceso del pull request. En esta lección:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de fusión;
- inspeccionaste los cambios completos de la función y las pruebas de verificación;
- creaste el PR de filtrado;
- activaste Agent Merge después de la revisión y confirmaste que el PR se fusionó.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto y los modelos, compartir sesiones y delegar tareas opcionalmente a un agente en la nube.

## Recursos

- [Gestiona pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
