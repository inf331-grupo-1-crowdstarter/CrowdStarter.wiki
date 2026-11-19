# Entrega 3
### CrowdStarter — Pruebas de interfaz e integración continua

En esta entrega incorporamos pruebas de extremo a extremo (**E2E**) para comprobar los flujos principales de CrowdStarter desde un navegador. Las pruebas complementan las verificaciones de Django y se integran al pipeline de Jenkins.

El objetivo es detectar errores visibles para el usuario, conservar los resultados y notificar al equipo cuando una ejecución termina correctamente o falla.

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

**Versión entregada:** rama `main`, commit [`3afa261`](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/commit/3afa261d9dce24dd7602b73f248d13620154a892), con resultado exitoso de Jenkins en [main #4](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/main/4/). La integración final se realizó mediante el [PR #49](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/pull/49).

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

**Archivos:** [Casos E2E](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/3afa261d9dce24dd7602b73f248d13620154a892/e2e/test_critical_flows.py) · [Fixtures y BASE_URL](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/3afa261d9dce24dd7602b73f248d13620154a892/e2e/conftest.py).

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

Los casos cubren registro, acceso, campañas, aportes, historial, panel, comentarios y actualizaciones. La búsqueda E2E comprueba coincidencias de texto y ausencia de resultados. Las pruebas Django complementan la cobertura de validaciones y permisos.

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

Sin la variable, se utiliza un puerto libre automáticamente. Si se define, admite HTTP, `localhost` o `127.0.0.1`, y un puerto explícito entre 1 y 65535. El puerto debe estar libre; si está ocupado, las pruebas fallan al iniciar su servidor.

Esta implementación configura el servidor aislado de PyTest; no conecta las fixtures con una aplicación ya desplegada. El navegador y el servidor deben poder comunicarse en el mismo entorno local. Tampoco se deben definir direcciones contradictorias mediante `--liveserver` o `DJANGO_LIVE_TEST_SERVER_ADDRESS`.

### 4.4 Reportes y capturas

```bash
python -m pytest e2e -v --junitxml=reports/e2e-junit.xml --html=reports/e2e.html --self-contained-html
```

El XML registra los resultados y el HTML permite revisarlos en el navegador. Si falla la ejecución de un caso y su página está disponible, el hook guarda una captura en `reports/screenshots/`.

---

## 5. Integración con CI/CD

### 5.1 Etapas del pipeline

El [Jenkinsfile de esta revisión](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/3afa261d9dce24dd7602b73f248d13620154a892/Jenkinsfile) incluye:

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

El Jenkinsfile declara `githubPush()` y el trabajo multibranch detecta ramas y Pull Requests. GitHub envía los eventos mediante un webhook hacia Jenkins, expuesto con Ngrok. La evidencia incluye un evento de apertura del PR #45 que programa su build y un evento push que inicia la ejecución de la rama de demostración.

`PLAYWRIGHT_BROWSERS_PATH` guarda Chromium bajo el directorio de Jenkins. El servidor y el navegador se ejecutan en el agente Linux, que dispone de Python y las dependencias necesarias. Las etapas de instalación y ejecución de Chromium terminaron correctamente en PR-46 #1.

**BASE_URL en CI:** el entorno del Jenkinsfile define `BASE_URL = 'http://127.0.0.1:8016'`. PyTest inicia en esa dirección su servidor temporal con datos aislados. El puerto debe estar disponible; al ejecutar trabajos distintos en paralelo se deben utilizar puertos diferentes. `disableConcurrentBuilds()` evita concurrencia dentro del mismo job.

### 5.3 Notificaciones y revisión de fallos

El pipeline configura mensajes de éxito y fallo en `#ci-crowdstarter`, con nombre del trabajo, número de ejecución, rama y enlace al build. En caso de fallo incluye también el acceso a los artefactos.

Para revisar un error se consulta la etapa que falló, su salida de consola, el reporte JUnit/HTML y la captura disponible. La sección 6 presenta el fallo de la rama de demostración y PR-50 #1, la recuperación de PR-50 #4 y el éxito de PR-46 #1.

---

## 6. Evidencias

### 6.1 Pipeline y resultados de Jenkins

La ejecución **PR-46 #1**, sobre el commit `bdcad27`, completó las etapas de limpieza, instalación de dependencias y navegador, verificación de Django, pruebas y publicación de resultados. El build muestra como causa **Branch indexing** y una duración total de **3 minutos y 1 segundo**.

![Resumen del build PR-46 con commit y artefactos](images/entrega-3/jenkins-pr46-resumen.jpg)

![Etapas aprobadas y envío de notificación Slack](images/entrega-3/jenkins-pr46-etapas.jpg)

El reporte JUnit presenta **165 pruebas aprobadas**, sin fallos ni omisiones: **153 pruebas de aplicación y 12 E2E**. La vista de resultados indica una duración agregada de 2 minutos y 34 segundos; la duración del build también incluye preparación y publicación.

![Reporte Jenkins con 153 pruebas de aplicación y 12 E2E aprobadas](images/entrega-3/jenkins-pr46-165-pruebas.jpg)

Los artefactos publicados son `pytest.xml`, `e2e-junit.xml` y `e2e.html`. El checkout identifica el commit ejecutado y el registro del pipeline muestra las variables `BASE_URL` y `PLAYWRIGHT_BROWSERS_PATH`, junto con la limpieza de `reports/`.

[Ver checkout y commit](images/entrega-3/jenkins-pr46-checkout.jpg) · [Ver variables y limpieza](images/entrega-3/jenkins-variables-limpieza.jpg) · [Abrir artefactos de PR-46 #1](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/PR-46/1/artifact/reports/).

### 6.2 Ejecución automática

El registro del webhook muestra la recepción del evento de apertura del **PR #45**, la detección del Jenkinsfile y la programación del build. En la rama `feature/entrega-3-e2e-v2`, la ejecución **#1** muestra explícitamente **Push event to branch** como causa de inicio. Estas evidencias demuestran la activación del pipeline a partir de cambios en GitHub.

![Evento de GitHub que programa el build del PR-45](images/entrega-3/jenkins-evento-github-pr45.jpg)

![Build iniciado por push con una prueba E2E fallida](images/entrega-3/jenkins-fallo-push.jpg)

### 6.3 Fallo E2E y recuperación

En el commit [`f3054db`](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/commit/f3054db17e78efc8e1abdbfa7847b0e8de240ae6), el caso `test_e2e01_register_and_login` omitió completar la confirmación de contraseña. La validación del formulario impidió el registro y la página permaneció en `/registro/`. La aserción esperaba una redirección a `/login/`, por lo que la prueba falló y Jenkins marcó el build como fallido.

![Detalle de la aserción fallida y dirección BASE_URL](images/entrega-3/jenkins-error-registro.jpg)

![Captura del navegador con confirmación de contraseña vacía](images/entrega-3/e2e-registro-confirmacion-vacia.jpg)

La ejecución conservó los reportes y la captura del caso. Slack notificó el fallo de la rama y de **PR-50 #1**, con enlaces al build y a los artefactos.

![Slack notifica el fallo E2E de la rama y PR-50](images/entrega-3/slack-fallo-e2e.jpg)

La corrección del commit [`76830bb`](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/commit/76830bbf6daaa39ac26bfb4992e711c035f586eb) restableció el llenado de `#id_password2`. La [comparación entre ambas revisiones](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/compare/f3054db17e78efc8e1abdbfa7847b0e8de240ae6...76830bbf6daaa39ac26bfb4992e711c035f586eb) muestra ese cambio. **PR-50 #4** terminó sin fallos y Slack notificó el éxito. Esta ejecución de recuperación fue iniciada manualmente por una integrante; la automatización por push se acredita con el build anterior.

![PR-50 número 4 aprobado después de corregir el caso](images/entrega-3/jenkins-recuperacion-pr50.jpg)

![Slack confirma la recuperación del PR-50](images/entrega-3/slack-recuperacion-pr50.jpg)

### 6.4 Ejecuciones registradas

| Trabajo | Revisión | Resultado | Inicio registrado |
|---|---|---|---|
| [PR-46 #1](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/PR-46/1/) | `bdcad27` | Éxito; 165 pruebas aprobadas | Indexación de ramas |
| [feature/entrega-3-e2e-v2 #1](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/feature%252Fentrega-3-e2e-v2/1/) | `f3054db` | Fallo del caso de registro | Evento push |
| [PR-50 #4](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/PR-50/4/) | `76830bb` | Éxito después de la corrección | Inicio manual |
| [main #4](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/main/4/) | `3afa261` | Estado exitoso publicado en GitHub | No especificado en el estado de GitHub |

[Registro del estado de main](https://raw.githubusercontent.com/wiki/inf331-grupo-1-crowdstarter/CrowdStarter/images/entrega-3/github-main-estado.json) · [Registro del estado del PR #46](https://raw.githubusercontent.com/wiki/inf331-grupo-1-crowdstarter/CrowdStarter/images/entrega-3/github-pr46-estado.json).

Los enlaces de Jenkins requieren que el servicio y Ngrok estén activos y pueden solicitar autenticación. Las capturas de resultados se conservan en la wiki para su consulta independiente del servidor.

### 6.5 Validación local

Las ejecuciones locales del 19 de noviembre utilizaron Python 3.13 y Chrome en modo headless. Se verificaron tanto BASE_URL explícita como la selección automática del puerto.

| Verificación | Resultado | Duración |
|---|---|---|
| Django `check` | Sin problemas detectados | — |
| E2E con BASE_URL | 12 aprobadas | 22,97 s |
| Suite completa con puerto automático | 165 aprobadas | 62,59 s |

[JUnit local E2E](https://raw.githubusercontent.com/wiki/inf331-grupo-1-crowdstarter/CrowdStarter/images/entrega-3/e2e-base-url.xml) · [JUnit local de la suite completa](https://raw.githubusercontent.com/wiki/inf331-grupo-1-crowdstarter/CrowdStarter/images/entrega-3/suite-completa.xml).

### 6.6 Gestión del trabajo en Jira

El trabajo se organizó en el [tablero KAN](https://sebastiancastillollanos13.atlassian.net/jira/software/projects/KAN/boards/1), con tareas priorizadas, responsables y estimaciones en Story Points. Las siete tareas suman **23 SP**. La captura final del tablero muestra las siete tareas en **Finalizado**, sin tareas por hacer ni en curso.

| Tarea | Trabajo | SP | Estado registrado |
|---|---|---|---|
| [KAN-18](https://sebastiancastillollanos13.atlassian.net/browse/KAN-18) | Implementar 12 pruebas E2E con Playwright | 5 | Finalizado |
| [KAN-19](https://sebastiancastillollanos13.atlassian.net/browse/KAN-19) | Configurar BASE_URL y validar la suite local | 2 | Finalizado |
| [KAN-20](https://sebastiancastillollanos13.atlassian.net/browse/KAN-20) | Integrar y verificar E2E en Jenkins | 5 | Finalizado |
| [KAN-21](https://sebastiancastillollanos13.atlassian.net/browse/KAN-21) | Reunir evidencia de fallo, recuperación y Slack | 3 | Finalizado |
| [KAN-22](https://sebastiancastillollanos13.atlassian.net/browse/KAN-22) | Completar y publicar wiki Entrega 3 | 3 | Finalizado |
| [KAN-23](https://sebastiancastillollanos13.atlassian.net/browse/KAN-23) | Grabar y publicar video Entrega 3 | 3 | Finalizado |
| [KAN-24](https://sebastiancastillollanos13.atlassian.net/browse/KAN-24) | Revisar PR y verificar versión final integrada | 2 | Finalizado |

![Tablero Kanban de la Entrega 3](images/entrega-3/jira-entrega3-tablero.png)

La siguiente captura, registrada durante el desarrollo, respalda las estimaciones en Story Points; sus estados son anteriores al cierre mostrado arriba.

![Estimaciones en Story Points](images/entrega-3/jira-estimaciones-sp.jpg)

La versión final se concentra en `main`. El trabajo se realizó mediante ramas y Pull Requests. Para esta entrega se adaptó el flujo anterior y `develop` dejó de utilizarse como rama de integración.

---

## 7. Problemas encontrados y soluciones

| Problema | Solución aplicada |
|---|---|
| El caso de registro no completaba la confirmación de contraseña | Se restauró el llenado de `#id_password2`; Jenkins pasó de un build fallido a una ejecución aprobada |
| La dirección del servidor de pruebas no se configuraba por variable de entorno | Se incorporó la lectura y validación de BASE_URL y su definición en Jenkins, conservando datos temporales |
| Los reportes de una ejecución anterior podían permanecer en el workspace | Se agregó una etapa inicial que limpia `reports/` antes de generar resultados nuevos |
| Los enlaces de Slack utilizaban localhost y solo funcionaban en el equipo de Jenkins | En las notificaciones de la demostración y en esta documentación se utiliza la dirección pública de Ngrok |
| Las ramas main y develop habían acumulado diferencias | La integración final se concentró en main mediante el PR #49 y se verificó su estado exitoso en Jenkins |

---

## 8. Limitaciones y mejoras futuras

Jenkins depende de la disponibilidad del equipo anfitrión y del túnel Ngrok. Un agente permanente permitiría mantener accesibles los builds y atender eventos sin depender de ese equipo.

La suite utiliza Chromium en CI y un puerto local configurado. Como mejoras futuras se consideran ejecutar en otros navegadores, ampliar los casos negativos y utilizar puertos independientes si se habilita concurrencia entre distintos trabajos.
