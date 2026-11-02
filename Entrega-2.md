# CrowdStarter — Entrega 2
### Integración Continua y Despliegue Continuo (CI/CD)

En esta entrega ampliamos las funcionalidades de **CrowdStarter** e incorporamos **Jenkins** para automatizar las verificaciones del proyecto.

El objetivo es detectar errores antes de integrar cambios, conservar los resultados de las pruebas y facilitar la comunicación entre los integrantes del equipo.

---

## 1. Resumen de la entrega

| Área | Herramientas |
|---|---|
| Aplicación web | Python, Django, Bootstrap |
| Pruebas automatizadas | PyTest, pytest-django |
| Control de versiones | Git y GitHub |
| Integración continua | Jenkins |
| Acceso externo a Jenkins | Ngrok |
| Notificaciones | Slack |
| Gestión del trabajo | Jira Kanban |

El desarrollo continúa utilizando ramas independientes y Pull Requests hacia `develop`. Jenkins permite verificar las versiones del proyecto mediante las instrucciones definidas en el `Jenkinsfile`.
### Funcionalidades desarrolladas

| Código | Descripción | Estado |
|---|---|---|
| **KAN-13** | Panel del creador | Implementada; PR #36 integrado |
| **KAN-14** | Historial de aportes | Implementada; PR #37 integrado |
| **KAN-15** | Comentarios en campañas | Implementada y probada |
| **KAN-16** | Actualizaciones del creador | Implementada y probada |
| **KAN-17** | Mejoras de interfaz y experiencia de usuario *(Task)* | Integrada mediante PR #39 |
 
**KAN-13** — El panel busca facilitar el acceso a las campañas creadas y a sus datos principales, evitando que el usuario tenga que revisar cada publicación por separado.

**KAN-14** — Su propósito es entregar al usuario un registro de sus contribuciones y facilitar la revisión de los movimientos efectuados en la plataforma.

**KAN-15**  — Permite leer comentarios públicamente y publicarlos en campañas activas mediante una cuenta autenticada. También contempla la eliminación de comentarios propios.

**KAN-16** — Incorpora publicaciones de novedades para que los creadores informen sobre el avance de sus campañas.

**KAN-17** — Actualiza la interfaz, navegación y formularios, incorpora categorías y subcategorías y añade la comprobación de migraciones al pipeline.

> **Documentación:** [Casos de prueba y evidencias en docs](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/tree/codex/docs-entrega-2/docs), preparados en el PR #40.

**Código fuente:** [Repositorio CrowdStarter](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter).

---

## 2. Arquitectura e integración continua

### 2.1 Componentes

CrowdStarter utiliza **Django** para la lógica de la aplicación y **SQLite** durante el desarrollo local. La interfaz está construida con plantillas HTML, Bootstrap y estilos CSS propios.

El código se almacena en GitHub. Jenkins ejecuta las verificaciones automatizadas y registra sus resultados, mientras que Slack permite informar al equipo sobre las ejecuciones.

### 2.2 Flujo de integración

```mermaid
flowchart TD
    A["Desarrollador"] -->|Push / Pull Request| B["GitHub"]
    B -->|Webhook| C["Ngrok"]
    C --> D["Jenkins"]
    D --> E["Preparar entorno"]
    E --> F["Verificar Django"]
    F --> G["Ejecutar PyTest"]
    G --> M["Verificar migraciones"]
    M --> H["Publicar resultados"]
    D -->|Notificación| I["Slack"]
```
Ngrok proporciona una dirección pública para que GitHub pueda enviar el webhook a Jenkins, que corre en una red local. El estado de los builds hacia GitHub y las notificaciones a Slack salen directamente desde Jenkins, sin pasar por Ngrok.

**Infraestructura utilizada:**

La aplicación utiliza Django y SQLite en desarrollo. Jenkins ejecuta cada build en un entorno virtual Python (`venv`) creado dentro del workspace: instala las dependencias de `requirements.txt` y ejecuta las verificaciones. `pytest-django` prepara una base de datos independiente para las pruebas, por lo que no se usa la base de desarrollo.

Jenkins corre en un contenedor Docker con una imagen personalizada que agrega Python 3, `pip` y soporte para entornos virtuales. Usa los plugins Pipeline, JUnit, Timestamper, GitHub Branch Source y Slack Notification.

| Dato del entorno | Información |
|---|---|
| Aplicación | Django + SQLite; corre en el entorno local de cada integrante y en el pipeline solo para pruebas (sin despliegue en servidor) |
| Jenkins | Contenedor Docker en Docker Desktop sobre Windows; imagen `jenkins/jenkins:lts` personalizada; puerto 8080; datos en el volumen `jenkins_home`; URL pública vía Ngrok |
| Agente | El mismo contenedor de Jenkins (`agent any`), Linux (Debian) con Python 3.13 |
| Ngrok | Se usa para el webhook; destino `localhost:8080`; comando `ngrok http 8080` |

**Limitación:** Jenkins depende de que el PC esté encendido, con Docker Desktop y Ngrok activos. Si Ngrok está apagado, el webhook falla (`ERR_NGROK_3200`) y los builds solo se ejecutan por el escaneo periódico. Una mejora futura es migrar Jenkins a una VM en la nube.

### 2.3 Integraciones

| Integración | Función | Evidencia |
|---|---|---|
| GitHub → Jenkins | Enviar eventos del repositorio mediante webhook | [Captura del webhook](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/wiki/Evidencia-del-Flujo-de-Integraci%C3%B3n#integraci%C3%B3n-github--jenkins) |
| Jenkins → GitHub | Asociar verificaciones a ramas y Pull Requests | [Captura de un PR](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/wiki/Evidencia-del-Flujo-de-Integraci%C3%B3n#integraci%C3%B3n-jenkins--github) |
| Jenkins → Slack | Notificar el resultado de las ejecuciones | [Captura de Slack](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/wiki/Evidencia-del-Flujo-de-Integraci%C3%B3n#integraci%C3%B3n-jenkins--slack) |


---

## 3. Pipeline de Jenkins

El [Jenkinsfile](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/3e24902/Jenkinsfile) define las verificaciones automatizadas. El alcance actual es **integración continua**; no contiene una etapa de despliegue automático.

### 3.1 Etapas del pipeline

| Etapa | Acción |
|---|---|
| **1. Obtener código** | Recuperar la versión del proyecto |
| **2. Preparar entorno** | Instalar dependencias desde `requirements.txt` |
| **3. Verificar Django** | Comprobar la configuración de la aplicación |
| **4. Ejecutar pruebas** | Ejecutar PyTest |
| **5. Verificar migraciones** | Ejecutar `makemigrations --check --dry-run` |
| **6. Publicar resultados** | Registrar resultados en formato JUnit |
| **7. Notificar** | Informar el resultado mediante Slack |

El pipeline limita cada ejecución a 15 minutos, registra marcas de tiempo y evita ejecuciones concurrentes del mismo trabajo. Los errores de los comandos detienen las etapas siguientes. La publicación JUnit admite un reporte ausente si el proceso falla antes de generar resultados.

Slack recibe mensajes configurados para éxito y fallo en `#ci-crowdstarter`, con trabajo, número de build, rama y enlace. La recepción de mensajes de éxito y fallo se muestra en las capturas de Slack de la sección 6.

### 3.2 Ejecuciones registradas

Las siguientes ejecuciones se identificaron en las notificaciones de Jenkins recibidas en Slack:

| Trabajo | Ejecución | Resultado |
|---|---|---|
| `main` | [#9](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/main/9/) | Éxito, notificado en Slack |
| `PR-40` — Documentación | [#1](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/PR-40/1/) | Éxito, notificado en Slack |
| `feature/KAN-17-Mejora-Interfaz` | [#1](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/feature%252FKAN-17-Mejora-Interfaz/1/) | Éxito, notificado en Slack |
| `PR-28` | [#1](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/PR-28/1/) | Fallo, notificado en Slack |
| `PR-29` | [#1](https://chitchat-think-confining.ngrok-free.dev/job/crowdstarter/job/PR-29/1/) | Fallo, notificado en Slack |

Los enlaces corresponden a los builds indicados en Slack; su disponibilidad depende de que Jenkins y el túnel Ngrok estén activos.


### 3.3 Configuración y ejecución

El pipeline puede consultarse desde la interfaz de Jenkins, donde se muestra el historial de ejecuciones y el resultado de cada etapa.

**Para iniciar Jenkins:**

1. Abrir Docker Desktop y esperar a que el motor esté activo.
2. Ejecutar en PowerShell:
   ```powershell
   docker start jenkins
   ```
   Si el contenedor no existe:
   ```powershell
   docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins-custom
   ```
3. Abrir `http://localhost:8080`.
4. En otra terminal, ejecutar `ngrok http 8080` y dejarla abierta.

**Para ejecutar el pipeline manualmente:**

En Jenkins, abrir el job `crowdstarter`, elegir la rama y presionar **Build Now** (▶). Para detectar ramas nuevas, usar **Scan Repository Now**.

**Para comprobar el webhook:**

1. Iniciar Jenkins y mantener Ngrok activo.
2. Hacer un commit pequeño en una rama de trabajo y publicarlo mediante `git push`.
3. En GitHub → Settings → Webhooks → Recent Deliveries, comprobar que el evento `push` recibió una respuesta HTTP 200.
4. Verificar que Jenkins inició automáticamente una ejecución para ese mismo commit y revisar su causa de inicio.
5. Comprobar el resultado en GitHub y la notificación correspondiente en Slack.

La configuración del webhook y los filtros de ramas deben comprobarse en GitHub y Jenkins; no están definidos únicamente por el Jenkinsfile.


---

## 4. Pruebas automatizadas

### 4.1 Estrategia

Las pruebas se desarrollan utilizando **PyTest** y **pytest-django**. Se consideran escenarios correctos, entradas inválidas, valores límite y controles de permisos.

También se ejecutan pruebas de regresión para comprobar que las nuevas funcionalidades no afecten las existentes.

Los casos detallados de cada historia de usuario se documentan en `docs/`.

### 4.2 Pruebas por funcionalidad

| Código | Funcionalidad | Documentación |
|---|---|---|
| KAN-13 | Panel del creador | [Casos y resultados](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/codex/docs-entrega-2/docs/Pruebas_KAN-13_KAN-14.md) |
| KAN-14 | Historial de aportes | [Casos y resultados](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/codex/docs-entrega-2/docs/Pruebas_KAN-13_KAN-14.md) |
| KAN-15 | Comentarios en campañas | [Casos y resultados](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/codex/docs-entrega-2/docs/KAN-15-casos-de-prueba.md) |
| KAN-16 | Actualizaciones del creador | [Casos y resultados](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/codex/docs-entrega-2/docs/KAN-16-casos-de-prueba.md) |

### 4.3 Resultados

| Verificación | Resultado |
|---|---|
| KAN-13, pruebas específicas locales | 5 aprobadas |
| KAN-14, pruebas específicas locales | 6 aprobadas |
| KAN-15, pruebas locales | 20 específicas y 117 en su suite completa |
| KAN-16, pruebas locales | 25 específicas y 122 en su suite completa |
| Recepción de notificaciones Slack | Éxitos confirmados. |

Jenkins ejecuta `python -m pytest -v --junitxml=reports/pytest.xml` con la configuración de `pytest.ini`. Una ejecución correcta de todas las etapas es el resultado esperado; una prueba fallida o error de configuración debe impedir considerar válido el build.

---

## 5. Problemas encontrados y soluciones

| Problema | Solución o estado |
|---|---|
| Diferencias entre `main` y `develop` | Se preparó una sincronización mediante una rama y un Pull Request. |
| Django no encontraba `css/app.css` | Se incorporó la carpeta `static` a `STATICFILES_DIRS`. |
| Imagen de ejemplo agregada accidentalmente | Se retiró del cambio de sincronización. |

---

## 6. Evidencias

Las evidencias se organizan por el flujo de integración, los resultados de pruebas, las funcionalidades y su seguimiento.

### 6.1 Automatización e integraciones

**GitHub → Jenkins**

El webhook está configurado para eventos `push` y `pull_request`. La captura muestra una última entrega exitosa al destino expuesto mediante Ngrok.

![Webhook de GitHub configurado para push y Pull Request](https://github.com/user-attachments/assets/2f235038-9b1c-4990-a9bd-c1a36ba39edd)

Jenkins utiliza el [pipeline definido en el repositorio](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter/blob/3e24902/Jenkinsfile). Los trabajos y enlaces a sus ejecuciones se encuentran en la sección 3.2. La captura del webhook no identifica por sí sola qué build se inició.

**Jenkins → Slack: ejecución exitosa**

Los mensajes confirman la recepción de resultados exitosos para `main #9`, `PR-40 #1`, KAN-17 y la rama de documentación, con enlaces a sus builds.

![Notificaciones de ejecuciones exitosas](images/entrega-2/slack-exitos-main-kan17-docs.jpg)

**Jenkins → Slack: ejecución fallida**

Los avisos de `PR-28 #1` y `PR-29 #1` muestran que también se notifican los fallos. Su causa se consulta en los logs de cada build.

![Notificaciones de ejecuciones fallidas](images/entrega-2/slack-fallos-pr28-pr29.jpg)

### 6.2 Resultado de la suite completa

La ejecución **local del 01/11/2026** sobre `origin/main`, commit `24c7756a9c352eb64ea39791f39203f60e331526`, obtuvo **153 pruebas aprobadas en 34,54 segundos**, sin fallos.

Se ejecutó `python -m pytest -v --color=no` sobre una copia aislada del código, sin modificar la base de desarrollo.

![Suite completa: 153 pruebas aprobadas](images/entrega-2/pytest-final.jpg)

La imagen presenta un extracto del registro real en HTML. Es evidencia de una ejecución local, no de Jenkins. [Consultar el registro completo](https://raw.githubusercontent.com/wiki/inf331-grupo-1-crowdstarter/CrowdStarter/images/entrega-2/pytest-final.txt).

### 6.3 Funcionalidades implementadas

Las capturas muestran la interfaz con KAN-17 integrado, utilizando datos ficticios de demostración.

**KAN-13 — Panel del creador**

El panel reúne las campañas del creador, incluidos los borradores, con su recaudación, meta y accesos para ver, editar o eliminar.

![Panel del creador — KAN-13](images/entrega-2/kan13-panel.jpg)

**KAN-14 — Historial de aportes**

El historial muestra los aportes del usuario, su monto y fecha, junto con el enlace a la campaña correspondiente.

![Historial de aportes — KAN-14](images/entrega-2/kan14-historial.jpg)

**KAN-15 — Comentarios en campañas**

La sección permite consultar comentarios y muestra el formulario de publicación y la opción de eliminar un comentario propio.

![Comentarios — KAN-15](images/entrega-2/kan15-comentarios.jpg)

**KAN-16 — Actualizaciones del creador**

El detalle presenta los avances de la campaña y las acciones del creador para publicar, editar y eliminar actualizaciones.

![Actualizaciones del creador — KAN-16](images/entrega-2/kan16-actualizaciones.jpg)

**KAN-17 — Interfaz y formularios**

La página de inicio presenta los accesos principales y las campañas. El formulario incorpora los campos de categoría y subcategoría.

![Página de inicio — KAN-17](images/entrega-2/kan17-inicio.jpg)

![Formulario de campaña — KAN-17](images/entrega-2/kan17-formulario.jpg)

### 6.4 Seguimiento en Jira

El tablero muestra **KAN-13, KAN-14, KAN-15, KAN-16 y KAN-17 en Finalizado**, sin elementos en Por hacer ni En curso en la vista capturada.

![Tablero Kanban con las cinco historias y tareas finalizadas](images/entrega-2/jira-kanban-finalizado.png)

---

## 7. Video y organización del trabajo

### 7.1 Video de la entrega

**[Ver video de la Entrega 2](https://youtu.be/hXCo6FFA-T8)**

### 7.2 Control de versiones e integración

Las funcionalidades se desarrollaron en ramas independientes, identificadas por su historia o tarea de Jira. Los cambios se presentaron mediante Pull Requests para revisar las modificaciones y consultar los resultados de Jenkins antes de integrarlos.

Durante el desarrollo se trabajó con `main` y `develop`. Las diferencias entre ambas ramas se abordaron mediante una rama de sincronización y un Pull Request. La versión con KAN-13, KAN-14, KAN-16 y las mejoras de KAN-17 se incorporó a `main` mediante los PR #36, #37, #38 y #39, respectivamente.

El historial de commits y Pull Requests permite relacionar cada modificación con su funcionalidad y conservar la trazabilidad de las integraciones.

### 7.3 Seguimiento con Kanban

Las historias y tareas se organizaron en Jira mediante las columnas **Por hacer**, **En curso** y **Finalizado**. Cada elemento identifica la funcionalidad y permite consultar su avance.

El tablero incluido en la sección 6.4 muestra KAN-13, KAN-14, KAN-15, KAN-16 y KAN-17 en **Finalizado**. Las pruebas y capturas de cada funcionalidad complementan este seguimiento.

---

## Conclusión

Durante esta entrega avanzamos tanto en el desarrollo de CrowdStarter como en la automatización de sus pruebas.

La incorporación de Jenkins permite ejecutar verificaciones de manera más ordenada y mantener un registro de los resultados. La integración con Slack también facilita la comunicación, ya que el equipo puede recibir notificaciones sobre el estado de los trabajos.

Otro aspecto importante fue el trabajo con ramas y Pull Requests. Al desarrollar varias funcionalidades en paralelo, tuvimos que revisar diferencias entre ramas y comprobar que los cambios pudieran integrarse sin afectar el proyecto.

El proyecto ya cuenta con ejecuciones exitosas de Jenkins y evidencia de notificaciones enviadas a Slack.Esto representa un avance respecto de la primera entrega y deja una base para continuar incorporando funcionalidades con un proceso de integración más controlado.
