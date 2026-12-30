# Proyecto · Semana 8: Estrategia de pruebas final

> **Resumen.** El equipo entrega la versión final de la estrategia de pruebas que construyó y ejecutó entre las semanas 3 y 7 (EP1), con su reporte final y el código que la ejecuta, y diseña una segunda estrategia (EP2) para funcionalidades de la ABP distintas de las de EP1. Entrega un _release_ del repositorio (`semana-8`), EP1 final, el reporte final de EP1 y EP2. Las [reglas de juego](reglas) del proyecto aplican a esta semana.

## Contexto

El CTO de _TSDC_ ha seguido los avances semanales del equipo y, al ver los beneficios de la automatización de pruebas, pide la versión final de la estrategia de pruebas (EP1) con sus resultados y hallazgos. Además, crea una nueva división de automatización de pruebas y nombra a los integrantes del equipo como sus automatizadores _senior_. La primera tarea de la división es diseñar una segunda estrategia de pruebas (EP2) que aumente la cobertura de la ABP.

## Objetivos de aprendizaje

1. Consolidar una estrategia de pruebas con las técnicas aplicadas durante el proyecto.
2. Analizar los resultados de cada técnica de una estrategia de pruebas frente al esfuerzo que se le asignó.
3. Diseñar una estrategia de pruebas bajo nuevas restricciones de alcance, personal y presupuesto, con base en los resultados de la anterior.

## Actividades

1. **Código de EP1.** Verifique que los módulos de `reconocimiento/`, `e2e/` y `vrt/` conservan las semillas, los escenarios, las capturas y los escenarios generados de las semanas 4 a 7, y que se ejecutan con los scripts de la raíz del repositorio como lo documenta su `README.md`.
2. **EP1 final.** Actualice la estrategia de pruebas con la [plantilla de la estrategia de pruebas](https://thesoftwaredesignlab.github.io/AutTestingCourseraBook/templates/estrategia-pruebas.docx): aplique la retroalimentación de la estrategia de la semana 7, incluya las cinco técnicas del proyecto (pruebas exploratorias, reconocimiento, pruebas E2E, regresión visual y generación de datos) en la tabla TNT y en el plan, y registre cada cambio en la lista de cambios. El documento que se entrega es la estrategia completa, con esas mejoras incluidas. Grabe un video de cinco minutos o menos en el que el equipo explica su tabla de decisiones actualizada, publíquelo en un servicio que los tutores puedan abrir (por ejemplo, YouTube u OneDrive de Uniandes) y enlácelo en la identificación de la estrategia.
3. **Reporte final de EP1.** Elabore el reporte con la [plantilla del reporte final de EP1](https://thesoftwaredesignlab.github.io/AutTestingCourseraBook/templates/reporte-final-ep1.docx): los resultados de cada técnica, con sus horas en el plan de EP1, sus pruebas ejecutadas, sus defectos y sus incidencias, y su análisis: si _TSDC_ debe mantenerla, ampliarla, reducirla o descartarla, y por qué.
4. **EP2.** Diseñe EP2 con la misma [plantilla de la estrategia de pruebas](https://thesoftwaredesignlab.github.io/AutTestingCourseraBook/templates/estrategia-pruebas.docx), dentro de las [restricciones de EP2](#restricciones-de-ep2). Sus funcionalidades se identifican a partir de `FUN-06`, y sus decisiones se sustentan en el reporte final de EP1. Grabe un video de cinco minutos o menos en el que el equipo explica su tabla de decisiones, publíquelo como el de EP1 y enlácelo en la identificación de EP2.
5. **Entrega.** Publique un [_release_](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release) del repositorio con el _tag_ `semana-8`.

### Restricciones de EP2

- **Alcance**: funcionalidades de la ABP distintas de las de EP1, sin iniciar sesión, cerrar sesión, registrarse (_sign up_), recuperar la contraseña ni navegar entre las secciones de Ghost Admin; solo pruebas funcionales, en los niveles de sistema y aceptación.
- **Duración**: una semana de diseño y ocho de implementación y ejecución, `Semana 1` a `Semana 9` en el plan.
- **Recursos humanos**: los integrantes del equipo son automatizadores _senior_, y la división contrata dos automatizadores _junior_ por cada _senior_. Cada persona es un recurso humano y trabaja ocho horas al día, cinco días a la semana. El equipo define el perfil y el costo de cada cargo; no hay límite de presupuesto para la contratación.
- **Recursos computacionales**: todas las pruebas se ejecutan en servicios de un proveedor en la nube, con un presupuesto total de 1000 USD.
- **_Outsourcing_**: no se permite.

## Entregables

| Entregable | Formato | Contenido |
|---|---|---|
| Código de EP1 | _Release_ `semana-8` del repositorio del equipo | Los módulos de `reconocimiento/`, `e2e/` y `vrt/` con sus `README.md` actualizados |
| EP1 final | PDF, con la plantilla de la estrategia de pruebas | La estrategia completa, actualizada |
| Reporte final de EP1 | PDF, con la plantilla del reporte final de EP1 | El reporte completo, con el contenido y el orden de la plantilla |
| EP2 | PDF, con la plantilla de la estrategia de pruebas | La estrategia completa |

El repositorio contiene solo el código y los datos necesarios para ejecutar las pruebas, en archivos de texto plano: ni documentos, ni imágenes, ni videos, ni dependencias, ni resultados de ejecución, ni llaves.

## Criterios de evaluación

La evaluación sigue las [reglas de juego](reglas) del proyecto, incluidas sus _fatalities_.

### 1. Código de EP1 [20 puntos]

- **1.1 Reconocimiento [5 puntos].** El _release_ `semana-8` contiene los módulos del _monkey_ y del _ripper_ con la semilla de cada integrante de la semana 4, y se ejecutan con los scripts de la raíz del repositorio.
- **1.2 Pruebas E2E [5 puntos].** El _release_ `semana-8` contiene los dos módulos E2E con los escenarios de cada integrante de las semanas 5 y 6, con sus patrones _Page Object_ y _Given-When-Then_, y se ejecutan sobre la versión rc con los scripts de la raíz del repositorio.
- **1.3 Regresión visual [5 puntos].** El _release_ `semana-8` contiene el módulo de regresión visual y las capturas de cada paso de los escenarios de la semana 6, y la comparación se ejecuta con los scripts de la raíz del repositorio.
- **1.4 Generación de datos [5 puntos].** El _release_ `semana-8` contiene los escenarios generados de cada integrante de la semana 7, con sus particiones, y se ejecutan con los scripts de la raíz del repositorio.

### 2. EP1 final [20 puntos]

- **2.1 Técnicas en la tabla TNT [5 puntos].** La tabla TNT incluye las pruebas exploratorias, el reconocimiento, las pruebas E2E, la regresión visual y la generación de datos, y su asignación las relaciona con los objetivos y las funcionalidades que cubren, con su justificación.
- **2.2 Técnicas en el plan [5 puntos].** El plan tiene las actividades que ejecutan las filas TNT de las cinco técnicas, con sus semanas, sus horas y sus recursos, y las horas de cada integrante siguen sumando las de su recurso humano.
- **2.3 Retroalimentación [5 puntos].** La estrategia atiende cada comentario de la retroalimentación de la estrategia de la semana 7 marcado como «Descuento».
- **2.4 Lista de cambios [5 puntos].** La lista de cambios tiene cada cambio de esta entrega con la sección, qué cambió y su motivo, y cada cambio motivado por esta semana cita el resultado del reporte final de EP1 que lo justifica.

### 3. Reporte final de EP1 [15 puntos]

- **3.1 Análisis por técnica [15 puntos].** Cada técnica tiene su decisión (mantener, ampliar, reducir o descartar), justificada con sus resultados frente a sus horas en el plan de EP1 y frente a las demás técnicas, con las incidencias que encontró.

### 4. EP2 [45 puntos]

- **4.1 Funcionalidades [3 puntos].** Las funcionalidades cumplen las restricciones de EP2 y tienen identificador desde `FUN-06`, nombre y una descripción que indica qué hace el usuario y qué resultado observable obtiene.
- **4.2 Objetivos [8 puntos].** Cada objetivo es SMART: dice qué se prueba de sus funcionalidades, con qué métrica y valor meta, y en qué semana se comprueba, y la tabla TNT y el plan le asignan las pruebas que necesita.
- **4.3 Tabla TNT [5 puntos].** Cada fila combina un nivel de sistema o de aceptación, una técnica y un tipo de prueba funcional, sin repetir la combinación de otra fila.
- **4.4 Asignación [3 puntos].** Cada fila de la tabla TNT se relaciona con los objetivos y las funcionalidades que cubre, con su justificación, y todo objetivo y toda funcionalidad tienen filas TNT.
- **4.5 Recursos computacionales [4 puntos].** Cada recurso es un servicio de un proveedor en la nube, con el supuesto o el cálculo de su costo, su fuente en las referencias y su costo total, y el total no supera 1000 USD.
- **4.6 Recursos humanos [5 puntos].** Cada integrante es un recurso _senior_ y hay dos recursos _junior_ por cada _senior_, cada uno con su perfil, el supuesto o el cálculo de su costo a ocho horas al día durante las nueve semanas, su fuente en las referencias y su costo total.
- **4.7 Plan [9 puntos].** El plan distribuye el esfuerzo de las semanas 1 a 9: cada actividad tiene las semanas en que se hace, sus horas y los recursos humanos y computacionales que usa, sin _outsourcing_; las horas de cada persona suman las de su recurso humano, y toda fila de la tabla TNT está en alguna actividad.
- **4.8 Decisiones [5 puntos].** Cada decisión dice qué se decidió, se sustenta en un resultado del reporte final de EP1 o en un dato de EP2 que aparece en la fuente que cita, y nombra la alternativa descartada con su motivo. La grabación de las decisiones explica lo mismo que la tabla.
- **4.9 Riesgos [3 puntos].** Cada riesgo indica la parte de la estrategia que afecta, una señal observable y la mitigación del equipo.
