# Proyecto · Semana 6: Pruebas de regresión visual

> **Resumen.** Cada integrante hace que sus diez escenarios E2E de la semana 5 tomen una captura después de cada paso, los ejecuta en la **versión base** de la ABP, los migra a la **versión rc** y reporta los defectos visuales que encuentra al comparar las dos versiones; el equipo compara las capturas con una herramienta de regresión visual y actualiza su estrategia. Entrega dos _releases_ del repositorio (`semana-6-base` y `semana-6-rc`), el reporte de regresión visual y la estrategia de pruebas. Las [reglas de juego](reglas) del proyecto aplican a esta semana.

## Contexto

_TSDC_ va a liberar la versión rc de la ABP. Antes de hacerlo necesita saber qué cambia en la
interfaz respecto a la versión base y si esos cambios son intencionales o defectos. Su equipo
reutilizará los escenarios E2E de la semana anterior para capturar la interfaz paso a paso en las dos
versiones, los migrará a la versión rc y comparará las capturas de forma automática y reproducible.

## Objetivos de aprendizaje

1. Instrumentar pruebas E2E para producir evidencia visual por paso.
2. Migrar una suite de pruebas E2E a una nueva versión de la ABP conservando sus patrones.
3. Automatizar la comparación visual entre dos versiones de la ABP.
4. Identificar defectos visuales y analizar el aporte de la regresión visual a la estrategia de pruebas.

## Preparación

1. Levante la ABP desde la raíz del repositorio con `npm run abp:up`: la **versión base** queda en la URL `ABP_URL` y la **versión rc** en la URL `ABP_RC_URL` del archivo `.env`.
2. Agregue el módulo de regresión visual con el _workflow_ **Setup VRT** del repositorio (_Actions → Run workflow_): `backstopjs`, `pixelmatch` o `resemblejs`.
3. Instale y prepare el módulo desde la raíz del repositorio: `npm run <módulo>:install` y `npm run <módulo>:prepare`, y lea su `README.md`.

## Actividades

1. **Escenarios.** Los escenarios de esta semana son los de la semana 5, con sus mismos identificadores, de acuerdo con las [restricciones de la actividad](#restricciones-de-la-actividad). Cada integrante trabaja sobre sus diez escenarios.
2. **Capturas en la versión base.** En la rama `main`, que al empezar la semana coincide con el _release_ `semana-5`, cada integrante hace que sus escenarios tomen una captura después de cada llamada a un método de sus clases de _Page Object_. Las capturas se guardan en `screenshots/base/<herramienta>/ESC-##/NN.png` en la raíz del repositorio, donde `<herramienta>` es el nombre del módulo (`cypress`, `playwright`, `puppeteer` o `kraken`) y `NN` el número del paso en el orden de ejecución. Ejecute los escenarios sobre la versión base.
3. **_Release_ de la versión base.** Cuando todos los escenarios tomen sus capturas, cree desde `main` una rama para la versión base y publique desde ella un [_release_](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release) con el _tag_ `semana-6-base`.
4. **Migración a la versión rc.** De vuelta en `main`, cada integrante migra sus escenarios a la versión rc: las pruebas usan la URL `ABP_RC_URL`, se adaptan a los cambios de la interfaz, conservan los patrones _Page Object_ y _Given-When-Then_ y guardan sus capturas en `screenshots/rc/<herramienta>/ESC-##/NN.png`. El paso `NN` de un escenario en la versión rc es el mismo paso `NN` de la versión base.
5. **Ejecución en la versión rc.** Ejecute los escenarios sobre la versión rc. Cada escenario prepara sus propios datos y no depende de que otro se ejecute antes ni de datos de ejecuciones anteriores. Cada prueba termina como exitosa o como fallida (una aserción detectó un resultado distinto del esperado, o la ABP lanzó una excepción no controlada); una prueba que se interrumpe por otra causa está mal implementada.
6. **Defectos.** Cada prueba fallida en la versión rc señala un posible defecto de la ABP: confírmelo y repórtelo en los _issues_ del repositorio con la plantilla **Reporte Incidencia**, con el identificador de cada escenario que lo detecta.
7. **Comparación visual.** Implemente en el módulo de regresión visual la comparación de la captura de cada paso de cada escenario en la versión base con la del mismo paso en la versión rc. `npm run <módulo>:test`, desde la raíz del repositorio y sin intervención manual, escribe en `screenshots/reporte/` el reporte HTML `index.html` y el archivo `resultados.json`: una lista con un elemento por paso comparado, con `herramienta`, `escenario`, `paso`, `porcentaje` (de 0 a 100) y las rutas `base`, `rc` y `diferencias` de sus tres imágenes. Documente en el `README.md` del módulo cómo se ejecuta la comparación.
8. **Configuración.** Las pruebas obtienen las URL de la ABP del archivo `.env` y las credenciales del administrador del archivo `.env.sesion`, como indica el `README.md` de cada módulo; ningún otro archivo contiene esos valores. Las capturas y el reporte de la comparación quedan en `screenshots/`, y los demás resultados de cada módulo, dentro de su carpeta.
9. **Defectos visuales.** Cada integrante revisa en el reporte de la comparación los pasos de sus escenarios y reporta al menos dos defectos visuales distintos de la versión rc, cada uno en una incidencia con la plantilla **Reporte Incidencia** que cita el escenario y el paso e incluye la captura de la versión base, la de la versión rc y la imagen de diferencias.
10. **Reporte.** Elabore el reporte de regresión visual con la [plantilla del reporte de regresión visual](https://thesoftwaredesignlab.github.io/AutTestingCourseraBook/templates/reporte-regresion-visual.docx): los resultados de cada herramienta, los defectos visuales de cada integrante, las ventajas y las desventajas de la regresión visual observadas en la comparación, y cuándo debe usarla _TSDC_.
11. **Estrategia.** Actualice la estrategia de pruebas con la [plantilla de la estrategia de pruebas](https://thesoftwaredesignlab.github.io/AutTestingCourseraBook/templates/estrategia-pruebas.docx): aplique la retroalimentación de la estrategia de la semana 5, incorpore la regresión visual a la tabla TNT y al plan, y registre cada cambio en la lista de cambios. El documento que se entrega es la estrategia completa, con esas mejoras incluidas. Grabe un video de cinco minutos o menos en el que el equipo explica su tabla de decisiones actualizada, publíquelo en un servicio que los tutores puedan abrir (por ejemplo, YouTube u OneDrive de Uniandes) y enlácelo en la identificación de la estrategia.
12. **Entrega.** Publique desde `main` un _release_ con el _tag_ `semana-6-rc`.

### Restricciones de la actividad

- **Escenarios**: no se pueden probar funcionalidades que cualquier escenario necesita o que son demasiado básicas: iniciar sesión, cerrar sesión, registrarse (_sign up_), recuperar la contraseña o navegar entre las secciones de Ghost Admin. Iniciar sesión es una precondición de los escenarios, no un escenario.
- **Capturas y reportes**: las rutas `screenshots/<versión>/<herramienta>/ESC-##/NN.png` y `screenshots/reporte/` son fijas. No se agregan a los nombres de las carpetas o de los archivos fechas, horas ni otros datos de la ejecución: cada ejecución sobrescribe la anterior.

## Entregables

| Entregable | Formato | Contenido |
|---|---|---|
| Código de la versión base | _Release_ `semana-6-base` del repositorio del equipo | Los escenarios de la semana 5, con sus capturas por paso sobre la versión base |
| Código de la versión rc | _Release_ `semana-6-rc` del repositorio del equipo | Los escenarios migrados a la versión rc, con sus capturas por paso, y el módulo de regresión visual con su comparación y su `README.md` |
| Incidencias | _Issues_ del repositorio del equipo | Una incidencia por defecto, con la plantilla **Reporte Incidencia** y el escenario que lo detecta |
| Reporte de regresión visual | PDF, con la plantilla del reporte de regresión visual | El reporte completo, con el contenido y el orden de la plantilla |
| Estrategia de pruebas | PDF, con la plantilla de la estrategia de pruebas | La estrategia completa, actualizada |

El repositorio contiene solo el código necesario para ejecutar las pruebas, en archivos de texto plano: ni documentos, ni imágenes, ni videos, ni dependencias, ni resultados de ejecución.

## Criterios de evaluación

La evaluación sigue las [reglas de juego](reglas) del proyecto, incluidas sus _fatalities_.

### 1. Escenarios [35 puntos]

- **1.1 Capturas por paso [15 puntos].** Cada escenario guarda una captura después de cada llamada a un método de sus clases de _Page Object_ en `screenshots/<versión>/<herramienta>/ESC-##/NN.png`, sobre la versión base en el _release_ `semana-6-base` y sobre la versión rc en el _release_ `semana-6-rc`.
- **1.2 Escenarios en la versión rc [20 puntos].** Cada integrante tiene sus diez escenarios de la semana 5 en la versión rc, con sus mismos identificadores. Cada escenario cumple las restricciones de la actividad, usa la URL `ABP_RC_URL`, conserva los patrones _Page Object_ y _Given-When-Then_, y termina como exitoso, o como fallido con su defecto reportado en una incidencia que cita su identificador.

### 2. Regresión visual [25 puntos]

- **2.1 Comparación [15 puntos].** `npm run <módulo>:test`, desde la raíz del repositorio y sin intervención manual, compara la captura de cada paso de cada escenario en la versión base con la del mismo paso en la versión rc, y registra cada comparación en `screenshots/reporte/resultados.json` con su porcentaje de diferencia y su imagen de diferencias.
- **2.2 Reporte HTML [10 puntos].** `screenshots/reporte/index.html` presenta las comparaciones agrupadas por herramienta y escenario, y para cada paso muestra la captura de la versión base, la de la versión rc, la imagen de diferencias y el porcentaje de diferencia.

### 3. Reporte de regresión visual [22 puntos]

- **3.1 Defectos visuales [16 puntos].** Cada integrante presenta al menos dos defectos visuales distintos de la versión rc en sus escenarios, cada uno con su nombre, su descripción y el enlace a su incidencia, creada dentro del plazo con la plantilla **Reporte Incidencia**, que cita el escenario y el paso e incluye la captura de la versión base, la de la versión rc y la imagen de diferencias.
- **3.2 Ventajas y desventajas [4 puntos].** El reporte presenta las ventajas y las desventajas de la regresión visual, cada una con el defecto, la incidencia o el dato de la comparación que la muestran.
- **3.3 Recomendación [2 puntos].** La recomendación dice cuándo debe usar _TSDC_ la regresión visual y lo justifica con los resultados de la comparación: defectos, incidencias y datos de su ejecución.

### 4. Estrategia de pruebas [18 puntos]

- **4.1 Regresión visual en la tabla TNT [4 puntos].** La tabla TNT incluye la regresión visual, y su asignación la relaciona con los objetivos y las funcionalidades que cubre, con su justificación.
- **4.2 Regresión visual en el plan [4 puntos].** El plan incluye las actividades de migración a la versión rc y de regresión visual de la semana 6, con las filas TNT que ejecutan, sus horas y sus recursos, y las horas de cada integrante siguen sumando las de su recurso humano.
- **4.3 Retroalimentación [5 puntos].** La estrategia atiende cada comentario de la retroalimentación de la estrategia de la semana 5 marcado como «Descuento».
- **4.4 Lista de cambios [5 puntos].** La lista de cambios tiene cada cambio de esta entrega con la sección, qué cambió y su motivo, y cada cambio motivado por esta semana cita el resultado de la regresión visual o de la migración a la versión rc que lo justifica.
