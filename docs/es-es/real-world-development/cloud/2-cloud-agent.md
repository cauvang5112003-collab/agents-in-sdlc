---
title: "Ejercicio 2: agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: instrucciones personalizadas][previous-lesson] |
|:--|

Es probable que casi todas las organizaciones tengan deuda técnica: incidencias de seguridad pendientes, código heredado que necesita actualizarse o solicitudes de funcionalidades que llevan tiempo en el backlog. El agente en la nube de GitHub Copilot puede actualizar código y añadir funcionalidad de forma autónoma. Al terminar, crea una solicitud de incorporación de cambios (PR) en borrador para que la revise un desarrollador. Así puedes delegar tareas tediosas y centrarte en el trabajo de mayor alcance.

Con el agente en la nube explorarás:

- cómo personalizar el entorno de generación de código.
- cómo asegurarte de que las operaciones se realicen de forma segura.
- la importancia de delimitar claramente las incidencias.
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere resolver parte de su deuda técnica. Los contratistas que crearon la primera versión del sitio dejaron la documentación en mal estado: de hecho, no hay documentación. El primer objetivo es añadir comentarios TSDoc a todas las funciones exportadas.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles de cada juego, aunque por ahora no se necesita una implementación refinada. También hay incidencias de mayor prioridad, por lo que este trabajo se puede delegar al agente en la nube para que se realice de forma asíncrona.

## Introducción al agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede trabajar en segundo plano de forma parecida a un desarrollador. Puedes, por ejemplo, [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Cuando se le asigna, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, configura un entorno y empieza a trabajar. Puedes consultar la sesión mientras está en curso o una vez terminada. Cuando la solución esté lista para revisión, Copilot te mencionará en la PR.

## La importancia de acotar bien las instrucciones

GitHub Copilot no hace magia ni elimina la necesidad de pensar. Incluso las tareas aparentemente sencillas pueden ser complejas; por eso, [define cuidadosamente el alcance de las tareas para el agente en la nube][cloud-agent-best-practices]. Utilízalo como compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian al incorporar IA generativa.

## Instrucciones personalizadas de este repositorio

En ejercicios anteriores has visto cómo las instrucciones personalizadas guían a Copilot. Si ya completaste el ejercicio práctico de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción. Si no, revísalo ahora. Antes de asignar trabajo al agente, consulta en modo de solo lectura los archivos incluidos en el repositorio para poder reconocer su efecto más adelante.

- En `.github/copilot-instructions.md`, revisa **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- En `.github/instructions/unit-tests.instructions.md`, fíjate en el frontmatter `applyTo`, que limita su aplicación a archivos `**/*.test.ts`.

Cuando asignes al agente la incidencia `Code lacks documentation`, comprueba si la PR incluye comentarios TSDoc, convenciones de TypeScript y encabezados de comentarios: son requisitos de estos archivos de instrucciones. Volveremos a señalarlos al revisar las PR.

## Configura el entorno de desarrollo del agente

El agente en la nube utiliza [GitHub Actions][github-actions] como entorno de trabajo. Puedes personalizarlo con un [flujo de configuración especial][setup-workflow], definido en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que empiece a trabajar. Así puede acceder a las herramientas y dependencias necesarias. El flujo ya está configurado para instalar Node.js y las dependencias, los navegadores de Playwright para las pruebas de extremo a extremo y la base de datos SQLite migrada y con datos iniciales:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Define los permisos mínimos necesarios para *tus pasos*. Copilot recibirá su propio token para sus operaciones.
    permissions:
      # Si quieres clonar el repositorio como parte de los pasos de configuración, por ejemplo, para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo clonas en estos pasos, Copilot lo hará automáticamente cuando terminen.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend y la aplicación: Node.js (ahora toda la aplicación utiliza Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga los datos iniciales en SQLite local para que la compilación y las pruebas dispongan de datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier otro flujo de GitHub, pero hay un par de aspectos clave:

- Incluye un único trabajo llamado `copilot-setup-steps`, que se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en la PR.
- El activador `workflow_dispatch` permite ejecutar manualmente el flujo desde la pestaña **Actions** para comprobar que funciona.

## Añade documentación

La mayoría de los proyectos tienen información desactualizada o carecen de documentación. Este tipo de deuda técnica reduce la productividad y dificulta el mantenimiento y la incorporación de nuevos desarrolladores. Copilot puede crear documentación, así que vamos a asignarle una incidencia para que genere los comentarios necesarios.

1. En una nueva pestaña del navegador, ve al repositorio en github.com.
2. Selecciona **Issues** y, después, **New issue**.
3. Selecciona **Blank issue**.
4. Escribe `Code lacks documentation` en **Title**.
5. Escribe lo siguiente en **Description**:

    ```plaintext
    Nuestra organización exige que las funciones y los métodos incluyan comentarios de documentación TSDoc cuando sean útiles. Desafortunadamente, las actualizaciones recientes no han seguido esta norma. Debemos actualizar el código existente para incluir comentarios de documentación allí donde aclaren el comportamiento.
    ```

6. Selecciona **Create** para crear la incidencia. En el panel derecho, selecciona **Assign to Copilot** para abrir el cuadro de asignación y, después, selecciona **Assign**.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

    ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

7. Abre la pestaña **Pull Requests** y selecciona la PR nueva, que tendrá un título parecido a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento y actualiza la página.
8. Al cabo de unos minutos, Copilot debería crear una lista de tareas.

> [!NOTE]
> Es posible que la lista tarde varios minutos en aparecer en la PR. Copilot está preparando el entorno —ejecuta el flujo descrito anteriormente—, analizando el proyecto y determinando el mejor enfoque.

9. Revisa la lista y las tareas que Copilot va a realizar.
10. Desplázate por la cronología de la PR. Deberías ver una actualización que indica que Copilot ha empezado a trabajar en la incidencia.
11. Selecciona el botón **View session**.

    ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que tengas que actualizar la página para ver el indicador actualizado.

12. Observa la sesión en directo para ver cómo Copilot explora el código y comprende el estado del proyecto, se detiene a pensar y decidir un plan y, después, crea código.

El proceso puede tardar varios minutos. El agente en la nube está diseñado para trabajar de forma asíncrona, de modo que puedas centrarte en otras tareas. Aprovecharemos esa característica asignándole otra tarea mientras trabajamos en una funcionalidad de la aplicación.

## Añade una sección de juegos relacionados

Una ventaja del agente en la nube es que permite repartir el trabajo. Aunque la sección de juegos relacionados no tarde mucho en implementarse, podemos dedicar ese tiempo a otras tareas. Asígnasela al agente:

1. Vuelve al repositorio en github.com y selecciona **Issues** y **New issue**.
2. Selecciona **Blank issue**.
3. Escribe `Show related games on the game details page` en **Title**.
4. Escribe lo siguiente en **Description**:

    ```markdown
    Queremos ayudar a las personas a descubrir más juegos mostrando juegos relacionados en la página de detalles de cada uno. El equipo de diseño quiere explorar la experiencia de usuario y realizar algunas pruebas de aceptación. Nuestros requisitos son:

   - Añade un helper de acceso a datos en `src/lib/` que devuelva otros juegos de la misma categoría que un juego determinado, excluyendo ese juego
   - Muestra una sección «Related games» en la página de detalles del juego que utilice el helper
   - Gestiona el caso en el que un juego no tenga juegos relacionados
   - Deben crearse pruebas unitarias para el nuevo helper
   - Before creating the PR, ensure all tests pass
    ```

5. Selecciona **Create** para crear la incidencia. En el panel derecho, selecciona **Assign to Copilot** para abrir el cuadro de asignación y, después, selecciona **Assign**.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

Poco después aparecerá el emoji de ojos 👀 en el primer comentario de la incidencia para indicar que Copilot está trabajando en ella.

![Copilot utiliza el emoji de ojos para indicar que está trabajando en una incidencia](../../../_images/ex4-issue-eyes-emoji.png)

Copilot está trabajando en tu segunda solicitud. Como el agente en la nube trabaja de forma parecida a un desarrollador, no hace falta supervisarlo activamente: revisa el resultado cuando termine. Ahora puedes crear y utilizar agentes personalizados.

## Resumen y siguientes pasos

En esta lección has explorado el [agente en la nube de GitHub Copilot][copilot-agents]. Puedes asignarle incidencias para que trabaje de forma asíncrona: por ejemplo, para resolver deuda técnica, crear funcionalidades o migrar código entre frameworks.

Has aprendido a personalizar el entorno, proteger las operaciones, delimitar las incidencias y asignarlas a Copilot. Mientras el agente trabaja, puedes crear y utilizar agentes personalizados. El [agente en la nube también puede utilizar servidores MCP][cloud-agent-mcp] e instrucciones personalizadas, que ya hemos explorado en otros módulos.

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
