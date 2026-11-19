# Entrega 3
### CrowdStarter — Pruebas de interfaz e integración continua

En esta entrega incorporamos pruebas de extremo a extremo (**E2E**) para comprobar los flujos principales de CrowdStarter desde un navegador. Las pruebas complementan las verificaciones de Django y se integran al pipeline de Jenkins.

El objetivo es detectar errores visibles para el usuario, conservar los resultados y notificar al equipo cuando una ejecución termina correctamente o falla.

> **Estado de la entrega:** 12 E2E y 165 pruebas completas aprobadas localmente. Jenkins aprobó el commit `bdcad27` en **PR-46 #1**, con notificación en Slack. Las siete tareas de Jira están registradas. Quedan por completar el video, los logs detallados de CI y la verificación de la versión final integrada.

---

## 1. Objetivo de la Entrega 3

Agregar pruebas de interfaz a la aplicación existente y ejecutarlas automáticamente en Jenkins ante cambios en el repositorio. La ejecución debe informar éxito o fallo, conservar evidencia y notificar el resultado a Slack.

| Área | Herramientas |
|---|---|
| Aplicación | Python, Django y SQLite |
| Pruebas de interfaz | Playwright y pytest-playwright |
| Pruebas existentes y datos temporales | PyTest y pytest-django |
| Reportes | JUnit XML y pytest-html |
| Integración continua | Jenkins |
| Acceso externo a Jenkins | Ngrok |
| Notificaciones | Slack |
| Gestión del trabajo | GitHub, Pull Requests y Jira Kanban |

El alcance es comprobar las funcionalidades existentes mediante **12 casos E2E**. No se incorporan nuevas funcionalidades de negocio como parte de estos cambios.

**Código fuente:** [Repositorio CrowdStarter](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter).

**Cambios de configuración:** [PR #46 — BASE_URL y limpieza de reportes](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/pull/46).

---

## 2. Herramienta E2E elegida

### 2.1 Playwright

La suite utiliza Playwright con Python y PyTest. Esta combinación permite integrar los casos de navegador con el entorno de pruebas que ya utiliza el proyecto, interactuar con formularios y enlaces, verificar resultados visibles y guardar capturas cuando falla una prueba.

Los casos emplean selectores por etiquetas, roles, texto e identificadores de campos. Las comprobaciones utilizan `expect` para esperar condiciones como la aparición de un mensaje o un cambio de dirección, sin pausas fijas entre acciones.

El equipo no había utilizado Playwright antes de esta entrega. Se incorpora como alternativa a Selenium, de acuerdo con la condición de la pauta sobre el uso de una herramienta nueva.

### 2.2 Datos y aislamiento

`pytest-django` prepara una base de datos temporal. Las fixtures crean usuarios ficticios, categorías y campañas para cada escenario. Se utilizan un creador, otro usuario y visitantes sin sesión para comprobar distintos permisos.

El servidor `live_server` se inicia durante las pruebas y comparte esa base temporal. Los casos usan acceso transaccional para que el navegador vea los datos preparados. No hace falta iniciar la aplicación con `runserver` ni cargar manualmente datos en la base de desarrollo.

Las campañas de las fixtures tienen una fecha límite de 30 días desde la ejecución. Los aportes son simulados y no usan una pasarela de pago real. PyTest y sus fixtures administran el cierre del servidor, los contextos del navegador y los recursos de prueba.

**Archivos:** [Casos E2E](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/a3783998c4d2bfbf97cbdee741e906c5bf496a77/e2e/test_critical_flows.py) · [Fixtures y BASE_URL](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/a3783998c4d2bfbf97cbdee741e906c5bf496a77/e2e/conftest.py).

---

## 3. Set de pruebas E2E

Cada caso prepara sus datos y realiza las acciones evaluadas mediante el navegador.

| Caso | Escenario y acciones | Resultado esperado |
|---|---|---|
| **E2E-01** | Registrar un usuario nuevo e iniciar sesión con sus credenciales | Confirmación de registro, acceso al inicio y opción de cerrar sesión visible |
| **E2E-02** | Intentar iniciar sesión con credenciales incorrectas | Mensaje de correo o contraseña incorrectos |
| **E2E-03** | Crear una campaña como borrador y publicarla | Mensajes de creación y publicación; estado activo visible |
| **E2E-04** | Consultar como visitante el listado y la dirección de un borrador | El borrador no aparece y su detalle responde 404 |
| **E2E-05** | Buscar una campaña por texto y repetir con un texto sin coincidencias | La campaña aparece en la primera búsqueda y se informa la ausencia de resultados en la segunda |
| **E2E-06** | Aportar 100 a una campaña de otro usuario y consultar el historial | Confirmación del aporte; campaña y monto visibles en el historial |
| **E2E-07** | Aportar el monto necesario para alcanzar la meta | Estado financiado visible y botón de aporte ausente |
| **E2E-08** | Abrir una campaña propia como creador | No se muestra el botón para aportar |
| **E2E-09** | Editar el título y eliminar una campaña propia sin aportes | Título actualizado y campaña ausente después de confirmar la eliminación |
| **E2E-10** | Abrir el panel del creador con una campaña activa y un borrador | Ambas campañas aparecen en el panel |
| **E2E-11** | Publicar y eliminar un comentario propio | El comentario aparece al publicar y desaparece al eliminar |
| **E2E-12** | Publicar, editar y eliminar una actualización como creador | El contenido aparece, cambia su título y desaparece al eliminar |

Los casos cubren registro, acceso, campañas, aportes, historial, panel, comentarios y actualizaciones. La búsqueda E2E comprueba texto; no se presenta como cobertura completa de todos los filtros o de todas las validaciones y permisos, que también cuentan con pruebas Django.

---

## 4. Cómo ejecutar local

### 4.1 Preparar el entorno

Requisitos: Git, Python 3.13 o superior y las dependencias del navegador. Desde la carpeta del proyecto, en Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m playwright install chromium
```

En PowerShell, la activación del entorno es:

```powershell
.\.venv\Scripts\Activate.ps1
```

En Linux, si faltan bibliotecas del sistema para Chromium, deben instalarse en el equipo o la imagen de Jenkins. Un administrador puede prepararlas con `python -m playwright install-deps chromium`.

### 4.2 Verificaciones y pruebas

```bash
python manage.py check
python manage.py makemigrations --check --dry-run
python -m pytest campaigns/tests -v
python -m pytest e2e -v
```

Para ejecutar la suite completa:

```bash
python -m pytest -v
```

El navegador se ejecuta sin ventana por defecto. Para observar los casos localmente:

```bash
python -m pytest e2e -v --headed
```

### 4.3 Configuración de BASE_URL

`BASE_URL` permite elegir la dirección del servidor temporal de pruebas. En Linux:

```bash
BASE_URL=http://127.0.0.1:8016 python -m pytest e2e -v
```

En PowerShell:

```powershell
$env:BASE_URL = "http://127.0.0.1:8016"
python -m pytest e2e -v
Remove-Item Env:BASE_URL
```

Sin la variable, se utiliza un puerto libre automáticamente. Si se define, admite HTTP, `localhost` o `127.0.0.1`, y un puerto explícito entre 1 y 65535. No admite rutas adicionales, credenciales, consultas ni fragmentos. El puerto debe estar libre; si está ocupado, las pruebas fallan al iniciar su servidor.

Esta implementación configura el servidor aislado de PyTest; no conecta las fixtures con una aplicación ya desplegada. El navegador y el servidor deben poder comunicarse en el mismo entorno local. Tampoco se deben definir direcciones contradictorias mediante `--liveserver` o `DJANGO_LIVE_TEST_SERVER_ADDRESS`.

### 4.4 Reportes y capturas

```bash
python -m pytest e2e -v --junitxml=reports/e2e-junit.xml --html=reports/e2e.html --self-contained-html
```

El XML registra los resultados y el HTML permite revisarlos en el navegador. Si falla la ejecución de un caso y su página está disponible, el hook guarda una captura en `reports/screenshots/`. Un error al iniciar el navegador puede impedir generar una captura; en ese caso se debe revisar el registro del error.

---

## 5. Integración con CI/CD

### 5.1 Etapas del pipeline

El [Jenkinsfile de esta revisión](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/bdcad275f59318f337048b1cf9bf9b117febdf7a/Jenkinsfile) incluye:

| Etapa | Acción |
|---|---|
| **1. Limpiar reportes anteriores** | Eliminar `reports/` dentro del workspace para no publicar resultados antiguos |
| **2. Instalar dependencias** | Crear el entorno virtual e instalar `requirements.txt` |
| **3. Instalar navegador** | Instalar Chromium mediante Playwright |
| **4. Verificar Django** | Ejecutar `check`, comprobar migraciones pendientes y aplicar migraciones |
| **5. Pruebas unitarias e integración** | Ejecutar `campaigns/tests` y generar `reports/pytest.xml` |
| **6. Pruebas E2E/UI** | Ejecutar los 12 casos y generar XML, HTML y capturas de fallos |
| **7. Publicar y notificar** | Recoger JUnit, archivar reportes y enviar el resultado a Slack |

El pipeline tiene un límite de 20 minutos, registra marcas de tiempo y evita ejecuciones concurrentes del mismo trabajo. Una prueba fallida devuelve un código de error y hace fallar la etapa; las etapas siguientes no continúan normalmente. El bloque `post` intenta publicar los resultados disponibles incluso si la ejecución falla.

### 5.2 Disparadores y entorno

El Jenkinsfile declara `githubPush()`. Para demostrar el inicio automático también deben estar operativos el webhook, Ngrok y el descubrimiento de la rama o PR en Jenkins. Una ejecución iniciada con **Build Now** sirve para diagnosticar, pero no demuestra el disparo automático desde GitHub.

`PLAYWRIGHT_BROWSERS_PATH` guarda los navegadores bajo el directorio de Jenkins. El agente también necesita las bibliotecas del sistema de Chromium. El build PR-46 #1 está aprobado; el detalle del entorno y de sus etapas requiere consultar la consola de Jenkins autenticándose.

**BASE_URL en CI:** el Jenkinsfile define `BASE_URL = 'http://127.0.0.1:8016'` desde el commit `bdcad27`. Las pruebas utilizan esa dirección para iniciar su servidor temporal. El puerto debe estar libre y el navegador debe poder acceder al servidor desde el mismo entorno. El commit que contiene esta configuración obtuvo un estado exitoso en PR-46 #1. Distintos jobs deben evitar compartir ese puerto al ejecutarse a la vez.

### 5.3 Notificaciones y revisión de fallos

El pipeline configura mensajes de éxito y fallo en `#ci-crowdstarter`, con nombre del trabajo, número de ejecución, rama y enlace al build. En caso de fallo incluye también el acceso a los artefactos.

Para revisar un error se consulta la etapa que falló, su salida de consola, el reporte JUnit/HTML y la captura disponible. Las capturas de la sección 6 muestran mensajes de fallo y éxito del PR #45 y el éxito del PR #46.

---

## 6. Evidencias

### 6.1 Verificaciones locales

El 19 de noviembre de 2026 se ejecutaron las pruebas en una copia temporal, con Python 3.13 y Chrome local en modo headless (`--browser-channel chrome`). El código E2E probado coincide con el commit `a378399`; el commit posterior `64089cd` solo modifica la limpieza del pipeline.

| Verificación | Resultado | Duración |
|---|---|---|
| `python manage.py check` | Sin problemas detectados | — |
| E2E con `BASE_URL=http://127.0.0.1:8016` | **12 aprobadas**, sin fallos, errores ni omisiones | 22,97 s |
| Suite completa sin BASE_URL, con puerto automático | **165 aprobadas**, sin fallos, errores ni omisiones | 62,59 s |
| Configuraciones inválidas o contradictorias | 7 combinaciones rechazadas correctamente | — |

**Registros reales:** [JUnit E2E con BASE_URL](https://raw.githubusercontent.com/wiki/inf331-grupo-1-crowdstarter/CrowdStarter/images/entrega-3/e2e-base-url.xml) · [JUnit suite completa](https://raw.githubusercontent.com/wiki/inf331-grupo-1-crowdstarter/CrowdStarter/images/entrega-3/suite-completa.xml).

Estos resultados corresponden a ejecuciones locales con Chrome. No sustituyen la comprobación de Chromium en el agente Jenkins. Los XML contienen las marcas de tiempo y tiempos de cada caso; el resumen anterior usa la duración mostrada por PyTest.

### 6.2 Ejecuciones de Jenkins

| Trabajo | Resultado comprobado | Evidencia |
|---|---|---|
| **PR-46 #1** | **Éxito** sobre `bdcad275f59318f337048b1cf9bf9b117febdf7a` | Estado `SUCCESS` de `continuous-integration/jenkins/pr-head` en GitHub y mensaje de Slack |
| **PR-45 #1** | Fallo notificado en Slack | Captura de la sección 6.3; causa pendiente de revisar en los logs |
| **PR-45 #2** y posteriores visibles | Éxito notificado en Slack | Captura de la sección 6.3; falta vincular la corrección con la causa del fallo anterior |

**Build aprobado:** [PR-46 #1 en Jenkins](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/PR-46/1/). El acceso requiere autenticación y que Ngrok esté activo.

**Registro del estado consultado en GitHub:** [Resultado del PR #46](https://raw.githubusercontent.com/wiki/inf331-grupo-1-crowdstarter/CrowdStarter/images/entrega-3/github-pr46-estado.json). GitHub registra la actualización de éxito el 19 de noviembre de 2026 a las 19:50:39 UTC (16:50:39 en Santiago).

![Slack confirma que PR-46 número 1 pasó](images/entrega-3/slack-pr46-aprobado.png)

El resultado exitoso corresponde al commit con BASE_URL y limpieza de reportes. No se trasladan los conteos locales al build: faltan la consola y los reportes de Jenkins para documentar su cantidad exacta de pruebas, sus etapas y su causa de inicio. El estado exitoso por sí solo no prueba que el disparador haya sido un evento automático de GitHub.

### 6.3 Notificaciones de Slack disponibles

Las capturas compartidas muestran un fallo de `PR-45 #1` y ejecuciones posteriores aprobadas, incluida `PR-45 #2`, además de resultados exitosos de otras ramas. Confirman la recepción de avisos de éxito y fallo en Slack; todavía falta revisar los logs para atribuir el fallo a una prueba E2E y relacionarlo con su corrección.

![Slack: fallo del PR-45 y ejecuciones posteriores aprobadas](images/entrega-3/slack-fallo-y-exitos.png)

![Slack: notificaciones adicionales de ejecuciones aprobadas](images/entrega-3/slack-exitos-adicionales.png)

Estas dos capturas corresponden a ejecuciones anteriores al PR #46. Sus enlaces usan `localhost:8080`, que solo funciona en el equipo donde corre Jenkins. El enlace mediante Ngrok al PR #46 se incluye en la sección 6.2.

### 6.4 Capturas para completar

Se incorporarán aquí las capturas reales de esta entrega, con su fecha, commit y enlace al build:

- Pipeline completo con la etapa E2E y el resumen de pruebas.
- Fallo controlado y captura generada por el caso fallido.
- Ejecución exitosa después de la corrección.
- Vista de las estimaciones en Story Points de las tareas de Jira.

Las notificaciones de Slack, el estado del PR #46 en GitHub y el tablero Jira ya se incluyen en esta página.

No se reutilizan las capturas de la Entrega 2 como evidencia de estas pruebas E2E.

---

## 7. Problemas encontrados y soluciones

| Problema | Solución o estado |
|---|---|
| El reporte guardado del 17 de noviembre muestra 11 casos aprobados y uno fallido por omitir la confirmación de contraseña | El código actual completa ambos campos y la nueva ejecución local aprobó los 12 casos. El reporte anterior no se presenta como resultado de la versión actual |
| La dirección del servidor no se podía elegir con BASE_URL | Se incorporó lectura y validación de la variable, conservando la base temporal y el puerto automático cuando no se define |
| Posible publicación de resultados antiguos si un build falla antes de ejecutar las pruebas | Se agregó una etapa inicial que limpia `reports/`; el commit que la incluye tiene un build aprobado en PR-46 #1 |
| El entorno restringido de la revisión impedía iniciar Chrome | La comprobación se repitió en el entorno local con permiso para iniciar el navegador y terminó correctamente |
| Jenkins no estaba accesible mediante la dirección documentada de Ngrok | El servicio volvió a estar accesible y PR-46 #1 aprobó. La consulta de logs sigue requiriendo autenticación |

---

## 8. Pendientes / mejoras futuras

### 8.1 Video de la entrega

**Pendiente de incorporar el enlace al video de Entrega 3.**

El video debe explicar la herramienta y su configuración, mostrar uno o dos flujos de navegador, el inicio automático de Jenkins, los reportes, un fallo controlado con su recuperación y las notificaciones a Slack. También debe describir los problemas encontrados y cómo se resolvieron.

### 8.2 Control de versiones

La configuración de BASE_URL y la limpieza de reportes se publicaron en la rama `feature/e2e-base-url`, mediante los commits `a378399` y `64089cd`. El commit `bdcad27` añade explícitamente BASE_URL al entorno del Jenkinsfile. El [PR #46](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/pull/46) propone integrarlos en `develop`.

El flujo del proyecto utiliza `develop` para desarrollar y revisar funcionalidades y `main` para integrarlas. Antes de cerrar la entrega falta verificar la versión final integrada y su ejecución en Jenkins.

### 8.3 Seguimiento con Kanban

Las siete tareas de la entrega están registradas en el [tablero KAN](https://sebastiancastillollanos13.atlassian.net/jira/software/projects/KAN/boards/1). La captura compartida muestra los siguientes estados; se conserva lo observado sin dar por terminadas tareas que continúan abiertas.

| Tarea | Trabajo | Estado en la captura |
|---|---|---|
| [KAN-18](https://sebastiancastillollanos13.atlassian.net/browse/KAN-18) | Implementar 12 pruebas E2E con Playwright | Finalizado |
| [KAN-19](https://sebastiancastillollanos13.atlassian.net/browse/KAN-19) | Configurar BASE_URL y validar la suite local | Finalizado |
| [KAN-20](https://sebastiancastillollanos13.atlassian.net/browse/KAN-20) | Integrar y verificar E2E en Jenkins | En curso |
| [KAN-21](https://sebastiancastillollanos13.atlassian.net/browse/KAN-21) | Reunir evidencia de fallo, recuperación y Slack | En curso |
| [KAN-22](https://sebastiancastillollanos13.atlassian.net/browse/KAN-22) | Completar y publicar wiki Entrega 3 | En curso |
| [KAN-23](https://sebastiancastillollanos13.atlassian.net/browse/KAN-23) | Grabar y publicar video Entrega 3 | Por hacer |
| [KAN-24](https://sebastiancastillollanos13.atlassian.net/browse/KAN-24) | Revisar PR y verificar versión final integrada | Por hacer |

![Tablero Jira: siete tareas de la Entrega 3](images/entrega-3/jira-entrega3-tablero.png)

El equipo eligió Story Points para estimar. Los valores no son visibles en esta captura; falta una vista del campo de estimación para documentarlos. Los enlaces a Jira pueden requerir acceso al proyecto.

### 8.4 Verificaciones para cerrar la entrega

- Conservar los logs y reportes del build aprobado y verificar su causa de inicio automático.
- Relacionar el fallo de PR-45 #1 con una prueba E2E y la corrección de un build posterior.
- Incorporar una vista de las estimaciones en SP y actualizar el tablero al cerrar cada tarea.
- Grabar y publicar el video obligatorio y añadir su enlace.
- Integrar los cambios mediante revisión y verificar el commit final entregado.
