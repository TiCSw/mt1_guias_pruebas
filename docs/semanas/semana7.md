# Proyecto · Semana 7: Generación de datos

> **Resumen.** Cada integrante extiende sus escenarios E2E de la **versión rc** con tres estrategias de generación de datos, _data pool a-priori_, _data pool_ dinámico y pseudo-aleatoria, con treinta escenarios generados por integrante; el equipo reporta los defectos que detectan, compara las estrategias y actualiza su estrategia de pruebas. Entrega un _release_ del repositorio (`semana-7`), el reporte de generación de datos y la estrategia de pruebas. Las [reglas de juego](reglas) del proyecto aplican a esta semana.

## Contexto

Los escenarios E2E de _TSDC_ ya se ejecutan sobre la versión rc, pero cada uno prueba un solo conjunto de datos. Los formularios de la ABP reciben entradas de todo tipo y _TSDC_ necesita saber cómo se comportan ante datos válidos, inválidos y en sus límites. Su equipo multiplicará los escenarios existentes con estrategias de generación de datos para encontrar defectos en la validación de entradas.

## Objetivos de aprendizaje

1. Diseñar las clases de equivalencia y los límites de los datos a partir del modelo de dominio de la estrategia de pruebas.
2. Implementar las estrategias _data pool a-priori_, _data pool_ dinámico y pseudo-aleatoria en escenarios E2E existentes.
3. Definir el resultado esperado de cada partición de los datos y validarlo en las pruebas.
4. Identificar defectos de la ABP en el manejo de datos y comparar las tres estrategias con base en sus resultados.

## Preparación

1. Levante la ABP desde la raíz del repositorio con `npm run abp:up`. Esta semana se usa la **versión rc**, publicada en la URL `ABP_RC_URL` del archivo `.env`.
2. Parta de los escenarios de la versión rc del _release_ `semana-6-rc`, en las dos herramientas.
3. Instale cada dependencia de generación de datos en el módulo que la usa, desde la raíz del repositorio: `npm install --save-dev <paquete> --workspace e2e/misw-4103-<módulo>`. El `package.json` de la raíz no cambia.

## Actividades

1. **Clases y límites.** Con el modelo de dominio de su estrategia de pruebas, identifique los campos de la ABP que reciben datos en sus escenarios y diseñe sus clases de equivalencia y sus límites.
2. **Particiones.** Cada partición se identifica como `APR-###`, `DIN-###` o `ALE-###` según su estrategia y se declara en los datos con su resultado esperado. Un escenario generado se identifica como `ESC-## / <partición>`.
3. **Estrategias.** Cada integrante genera treinta escenarios con las tres estrategias, en la proporción que decida: los datos del _data pool a-priori_ quedan en el repositorio, los del _data pool_ dinámico se generan durante la ejecución con un servicio que usa la llave de la variable `DIN_KEY`, y los pseudo-aleatorios salen de la semilla de la variable `ALE_SEED`.
4. **Escenarios generados.** Cada escenario generado conserva el identificador de su escenario y los patrones _Page Object_ y _Given-When-Then_, y valida el resultado esperado de su partición. La salida de la ejecución muestra el identificador del escenario generado cada vez que una prueba usa un dato y, en los escenarios `DIN` y `ALE`, también el dato generado. Las [preguntas frecuentes](#preguntas-frecuentes) muestran ejemplos.
5. **Configuración.** Las pruebas obtienen la URL de la ABP del archivo `.env` y las credenciales del administrador del archivo `.env.sesion`, como indica el `README.md` de cada módulo; ningún otro archivo contiene esos valores. `npm run <módulo>:test`, desde la raíz del repositorio y sin variables ni pasos adicionales, ejecuta sobre la versión rc todos los escenarios generados del módulo. Cree el archivo `.env.secrets` en la raíz del repositorio con dos variables: `DIN_KEY`, la llave del servicio del _data pool_ dinámico, y `ALE_SEED`, la semilla de la pseudo-aleatoria. El archivo está en `.gitignore` y no se sube al repositorio: el equipo entrega su contenido a los tutores en su entrega de Coursera.
6. **Ejecución.** Ejecute los escenarios generados sobre la versión rc. Cada escenario prepara sus propios datos y no depende de que otro se ejecute antes ni de datos de ejecuciones anteriores. Cada prueba termina como exitosa o como fallida (una aserción detectó un resultado distinto del esperado, o la ABP lanzó una excepción no controlada); una prueba que se interrumpe por otra causa está mal implementada.
7. **Defectos.** Cada escenario generado fallido señala un posible defecto de la ABP: confírmelo y repórtelo en los _issues_ del repositorio con la plantilla **Reporte Incidencia**, con cada escenario generado que lo detecta. Los escenarios generados deben detectar al menos dos defectos distintos de la ABP por integrante del equipo.
8. **Documentación.** Actualice el `README.md` de cada módulo con la configuración de cada estrategia (archivos de datos y servicio) y los comandos que ejecutan los escenarios generados.
9. **Reporte.** Elabore el reporte de generación de datos con la [plantilla del reporte de generación de datos](https://thesoftwaredesignlab.github.io/AutTestingCourseraBook/templates/reporte-generacion-datos.docx): las particiones con sus escenarios generados, los resultados de cada herramienta y estrategia, las ventajas y las desventajas de cada estrategia, observadas al implementar o ejecutar sus escenarios generados, y cuándo debe usar _TSDC_ cada una.
10. **Estrategia.** Actualice la estrategia de pruebas con la [plantilla de la estrategia de pruebas](https://thesoftwaredesignlab.github.io/AutTestingCourseraBook/templates/estrategia-pruebas.docx): aplique la retroalimentación de la estrategia de la semana 6, incorpore la generación de datos a la tabla TNT y al plan, y registre cada cambio en la lista de cambios. El documento que se entrega es la estrategia completa, con esas mejoras incluidas. Grabe un video de cinco minutos o menos en el que el equipo explica su tabla de decisiones actualizada, publíquelo en un servicio que los tutores puedan abrir (por ejemplo, YouTube u OneDrive de Uniandes) y enlácelo en la identificación de la estrategia.
11. **Entrega.** Publique un [_release_](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release) del repositorio con el _tag_ `semana-7`.

### Restricciones de la actividad

- **Escenarios**: no se pueden probar funcionalidades que cualquier escenario necesita o que son demasiado básicas: iniciar sesión, cerrar sesión, registrarse (_sign up_), recuperar la contraseña o navegar entre las secciones de Ghost Admin. Iniciar sesión es una precondición de los escenarios, no un escenario.
- **Escenarios generados**: extienden los escenarios de la semana 6, con sus mismos identificadores; no se crean escenarios nuevos. Los datos generados alimentan las entradas que prueba el escenario, no sus precondiciones: un inicio de sesión o un registro cuyo único propósito es habilitar el escenario no es un escenario generado.
- **Herramientas**: cualquier herramienta de generación de datos, siempre que la generación sea reproducible y se ejecute con los scripts de la raíz del repositorio.
- **Resultados**: los reportes y demás resultados de cada módulo quedan dentro de su carpeta, en las rutas que indica su `README.md`. No se agregan a los nombres de las carpetas o de los archivos fechas, horas ni otros datos de la ejecución: cada ejecución sobrescribe la anterior.

## Entregables

| Entregable | Formato | Contenido |
|---|---|---|
| Código de las pruebas | _Release_ `semana-7` del repositorio del equipo | Los escenarios generados en los dos módulos, con sus archivos de datos, sus generadores y sus `README.md` actualizados |
| Incidencias | _Issues_ del repositorio del equipo | Una incidencia por defecto, con la plantilla **Reporte Incidencia** y cada escenario generado que lo detecta |
| Reporte de generación de datos | PDF, con la plantilla del reporte de generación de datos | El reporte completo, con el contenido y el orden de la plantilla |
| Estrategia de pruebas | PDF, con la plantilla de la estrategia de pruebas | La estrategia completa, actualizada |
| Llaves | Texto, en la entrega de la semana | El contenido de `.env.secrets`: `DIN_KEY` y `ALE_SEED` |

El repositorio contiene solo el código y los datos necesarios para ejecutar las pruebas, en archivos de texto plano: ni documentos, ni imágenes, ni videos, ni dependencias, ni resultados de ejecución, ni llaves.

## Criterios de evaluación

La evaluación sigue las [reglas de juego](reglas) del proyecto, incluidas sus _fatalities_.

### 1. Escenarios generados [45 puntos]

- **1.1 Escenarios generados [45 puntos].** Cada integrante tiene treinta escenarios generados `ESC-## / <partición>` distintos, a partir de sus escenarios de la semana 6, con las tres estrategias. Cada uno aparece en la salida de `npm run <módulo>:test` sobre la versión rc, tiene su partición declarada en el repositorio con su resultado esperado, conserva los patrones _Page Object_ y _Given-When-Then_, valida ese resultado y termina como exitoso, o como fallido con su defecto reportado en una incidencia que cita el escenario generado. Los del _data pool a-priori_ toman sus datos de un archivo de datos o de una tabla de ejemplos del repositorio; los del _data pool_ dinámico muestran en la salida el dato que generan durante la ejecución, que cambia de una ejecución a otra; los pseudo-aleatorios muestran en la salida el dato que generan a partir de la semilla de `ALE_SEED`, que se repite en dos ejecuciones.

### 2. Defectos [10 puntos]

- **2.1 Defectos [10 puntos].** Los escenarios generados detectan al menos dos defectos distintos de la ABP por integrante del equipo. Cada defecto está reportado en una incidencia del repositorio, creada dentro del plazo con todas las secciones de la plantilla **Reporte Incidencia** diligenciadas, que cita cada escenario generado fallido que lo detecta.

### 3. Reporte de generación de datos [28 puntos]

- **3.1 Particiones [17 puntos].** La tabla de particiones tiene cada escenario generado de la ejecución en una sola fila, con su campo, la clase de equivalencia o el límite que representa y su resultado esperado, y las particiones de un mismo escenario representan clases o límites distintos.
- **3.2 Ventajas y desventajas [6 puntos].** El reporte presenta las ventajas y las desventajas de cada estrategia, cada una con el escenario generado, la incidencia o el dato de su implementación o de su ejecución que la muestran.
- **3.3 Recomendación [5 puntos].** La recomendación dice cuándo usa _TSDC_ cada estrategia y lo justifica con sus resultados: escenarios generados, incidencias y datos de sus ejecuciones.

### 4. Estrategia de pruebas [17 puntos]

- **4.1 Generación de datos en la tabla TNT [4 puntos].** La tabla TNT incluye las pruebas con las tres estrategias de generación de datos, y su asignación las relaciona con los objetivos y las funcionalidades que cubren, con su justificación.
- **4.2 Generación de datos en el plan [4 puntos].** El plan incluye las actividades de generación de datos de la semana 7, con las filas TNT que ejecutan, sus horas y sus recursos, y las horas de cada integrante siguen sumando las de su recurso humano.
- **4.3 Retroalimentación [5 puntos].** La estrategia atiende cada comentario de la retroalimentación de la estrategia de la semana 6 marcado como «Descuento».
- **4.4 Lista de cambios [4 puntos].** La lista de cambios tiene cada cambio de esta entrega con la sección, qué cambió y su motivo, y cada cambio motivado por esta semana cita el resultado de la generación de datos que lo justifica.

## Preguntas frecuentes

### ¿Cómo se ve un escenario generado en Cypress?

Si cada dato es una prueba propia, el nombre de la prueba agrega la partición:

```javascript
// cypress/fixtures/esc-07.json: [{ "particion": "APR-001", "titulo": "…", "esperado": "…" }, …]
registros.forEach(({ particion, titulo, esperado }) => {
  it(`ESC-07 Crear una publicación (${particion})`, () => {
    // Given, When y Then con las clases de pages/, usando titulo y esperado
  });
});
```

Si una prueba recorre varios datos, imprime la pareja al usar cada uno con una tarea que escribe en la terminal; en `DIN` y `ALE`, la línea lleva también el dato generado:

```javascript
// La tarea log se registra en setupNodeEvents de cypress.config.js.
cy.task("log", `ESC-07 ${particion} ${JSON.stringify(dato)}`);
```

### ¿Y en Kraken?

Un `Scenario Outline` ejecuta cada fila de `Examples` como un escenario propio, y su nombre incluye la columna de la partición:

```gherkin
Scenario Outline: ESC-27 Crear una etiqueta (<particion>)
  Given …
  When I create a tag named "<nombre>"
  Then I should see "<esperado>"

  Examples:
    | particion | nombre   | esperado              |
    | APR-001   | Noticias | la etiqueta se guarda |
```

En `DIN` y `ALE`, el paso que genera el dato imprime la pareja y el dato con `console.log`, por ejemplo `ESC-27 ALE-002 {"nombre":"…"}`.
