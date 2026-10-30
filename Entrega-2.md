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
| **KAN-13** | Panel del creador | Implementada y aprobada |
| **KAN-14** | Historial de aportes |  Implementada y aprobada |
| **KAN-15** | Comentarios en campañas | Implementada y probada |
| **KAN-16** | Actualizaciones del creador | Implementada y aprobada |
| **KAN-17** | Mejoras de interfaz y experiencia de usuario *(Task)* | Implementada y aprobada |
 
**KAN-13** — El panel busca facilitar el acceso a las campañas creadas y a sus datos principales, evitando que el usuario tenga que revisar cada publicación por separado.

**KAN-14** — Su propósito es entregar al usuario un registro de sus contribuciones y facilitar la revisión de los movimientos efectuados en la plataforma.

**KAN-15**  — Permite leer comentarios públicamente y publicarlos en campañas activas mediante una cuenta autenticada. También contempla la eliminación de comentarios propios.

**KAN-16** — Incorpora publicaciones de novedades para que los creadores informen sobre el avance de sus campañas.

> **Documentación:** Los casos de prueba detallados se agregaron en la carpeta `docs/` del repositorio.

---

## 2. Arquitectura e integración

### 2.1 Componentes

CrowdStarter utiliza **Django** para la lógica de la aplicación y **SQLite** durante el desarrollo local. La interfaz está construida con plantillas HTML, Bootstrap y estilos CSS propios.

El código se almacena en GitHub. Jenkins, ejecutado en un contenedor Docker, corre las verificaciones automatizadas y registra sus resultados. Slack informa al equipo del resultado de cada ejecución.

### 2.2 Flujo de integración

```mermaid
flowchart TD
    A["Desarrollador"] -->|Push / Pull Request| B["GitHub"]
    B -->|Webhook| C["Ngrok (URL pública)"]
    C --> D["Jenkins (contenedor Docker)"]
    D --> E["Instalar dependencias"]
    E --> F["Verificar Django"]
    F --> G["Ejecutar PyTest"]
    G --> H["Verificar migraciones"]
    H --> I["Publicar reporte JUnit"]
    D -->|Estado del build| B
    D -->|Notificación| J["Slack"]
```

Ngrok proporciona una dirección pública para que GitHub pueda enviar el webhook a Jenkins, que corre en una red local. Las notificaciones a Slack y el estado de los builds hacia GitHub salen directamente desde Jenkins, sin pasar por Ngrok.

**Infraestructura utilizada:**

| Componente | Dónde corre | Detalle |
|---|---|---|
| Aplicación Django | Entorno local de cada integrante | SQLite en desarrollo |
| Jenkins | Docker Desktop sobre Windows | Imagen `jenkins/jenkins:lts` personalizada con Python 3.13, `python3-pip` y `python3-venv`. Los datos persisten en el volumen `jenkins_home` |
| Ngrok | PC donde corre Jenkins | Túnel `ngrok http 8080` con dominio gratuito |
| GitHub | Nube | Repositorio y webhook |
| Slack | Nube | Workspace `CrowdStarter-Grupo1`, canal `#ci-crowdstarter`, bot `Jenkins CI` |

**Limitación:** como Jenkins corre en un PC local, este debe estar encendido, con Docker Desktop y Ngrok activos, para que el webhook funcione. Una mejora futura es migrarlo a una VM en la nube.

### 2.3 Integraciones

| Integración | Función | Cómo se configuró | Evidencia |
|---|---|---|---|
| GitHub → Jenkins | Enviar eventos del repositorio mediante webhook | Webhook con payload `https://<url-ngrok>/github-webhook/`, eventos *push* y *pull request* | Captura de Recent Deliveries con respuesta 200 |
| Jenkins → GitHub | Asociar el resultado (verde/rojo) a ramas y Pull Requests | Credencial con token de GitHub y job Multibranch Pipeline | Captura de un PR o commit con check |
| Jenkins → Slack | Notificar éxito o fallo de cada ejecución | Plugin Slack Notification, app `Jenkins CI` con token de bot guardado como credencial y `slackSend` en el bloque `post` | Captura de mensajes ✅ y ❌ |

---

## 3. Pipeline de Jenkins

El archivo `Jenkinsfile`, ubicado en la raíz del repositorio, define las verificaciones automatizadas. Se usa un job **Multibranch Pipeline**, que detecta ramas y Pull Requests y ejecuta el `Jenkinsfile` de cada una.

### 3.1 Etapas del pipeline

| Etapa | Acción |
|---|---|
| **Obtención del código** | Automática: Jenkins descarga la rama o el PR antes de la primera etapa |
| **1. Instalar dependencias** | Crear un entorno virtual (`venv`) e instalar `requirements.txt` |
| **2. Verificar Django** | `python manage.py check` para validar la configuración |
| **3. Ejecutar pruebas** | `python -m pytest -v` con reporte `reports/pytest.xml` |
| **4. Verificar migraciones** | `makemigrations --check --dry-run`: falla si hay cambios en los modelos sin su migración |

Bloques `post` (se ejecutan al terminar el pipeline):

| Bloque | Acción |
|---|---|
| **always** | Publicar el reporte JUnit en Jenkins |
| **success / failure** | Enviar un mensaje ✅ o ❌ al canal de Slack |

Opciones del pipeline: `timestamps()`, `disableConcurrentBuilds()` y `timeout` de 15 minutos.

**Nota:** el reporte JUnit se publica siempre, incluso si falla una etapa posterior. Si solo falla *Verificar migraciones*, el reporte mostrará todas las pruebas en verde, pero el build quedará ❌ y Slack avisará del fallo.

### 3.2 Ejecuciones registradas

| Trabajo | Ejecución | Resultado |
|---|---|---|
| crowdstarter / main | #4 | ✅ 97 pruebas, 0 fallos (disparado por Branch indexing) |
| crowdstarter / a | #3 | ❌ (describir el motivo del fallo) |
| (completar) | (número) | (resultado, idealmente un build disparado por *GitHub push*) |

### 3.3 Configuración y ejecución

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

1. Con Ngrok activo, hacer un commit pequeño en una rama.
2. Verificar que aparezca un build nuevo sin intervención manual, cuyo origen diga *Started by GitHub push*.
3. En GitHub → Settings → Webhooks → **Recent Deliveries**, confirmar un evento `push` con respuesta 200.

___
## 4. Pruebas automatizadas

### 4.1 Estrategia

Las pruebas se desarrollan utilizando **PyTest** y **pytest-django**. Se consideran escenarios correctos, entradas inválidas, valores límite y controles de permisos.

También se ejecutan pruebas de regresión para comprobar que las nuevas funcionalidades no afecten las existentes.

Los casos detallados de cada historia de usuario se documentan en `docs/`.

### 4.2 Pruebas por funcionalidad

| Código | Funcionalidad | Documentación |
|---|---|---|
| KAN-13 | Panel del creador |  |
| KAN-14 | Historial de aportes |  |
| KAN-15 | Comentarios en campañas |  |
| KAN-16 | Actualizaciones del creador |  |

### 4.3 Resultados

| Verificación | Resultado |
|---|---|
| Simulación local de integración con KAN-15 | 117 pruebas aprobadas |
| Notificaciones exitosas a Slack | Confirmadas |

---

## 5. Problemas encontrados y soluciones

| Problema | Solución o estado |
|---|---|
| Diferencias entre `main` y `develop` | Se preparó una sincronización mediante una rama y un Pull Request. |
| Django no encontraba `css/app.css` | Se incorporó la carpeta `static` a `STATICFILES_DIRS`. |
| Imagen de ejemplo agregada accidentalmente | Se retiró del cambio de sincronización. |

---

## 6. Evidencias

Las siguientes capturas permiten revisar la configuración y los resultados de la entrega.

| Evidencia | Descripción |
|---|---|
| **Jenkins** | Configuración del proyecto y trabajos disponibles |
| **Webhook de GitHub** | Configuración y entregas recientes |
| **Jenkinsfile** | Etapas definidas para el pipeline |
| **Pipeline exitoso** | Ejecución completa sin errores |
| **Resultados de PyTest** | Pruebas ejecutadas y aprobadas |
| **Slack** | Notificaciones enviadas por Jenkins CI |
| **Funcionalidades** | Capturas de KAN-13, KAN-14, KAN-15 y KAN-16 |
| **Jira Kanban** | Estado de las historias de usuario y tareas |

### Jenkins y resultados

**[INSERTAR CAPTURA: pipeline exitoso]**

**[INSERTAR CAPTURA: resultados de pruebas]**

### GitHub y webhook

**[INSERTAR CAPTURA: webhook y estado de un Pull Request]**

### Notificaciones en Slack

**[INSERTAR CAPTURA: mensajes de Jenkins CI]**

### Funcionalidades y Jira

**[INSERTAR CAPTURAS: funcionalidades implementadas y tablero Kanban]**

---

## Conclusión

Durante esta entrega avanzamos tanto en el desarrollo de CrowdStarter como en la automatización de sus pruebas.

La incorporación de Jenkins permite ejecutar verificaciones de manera más ordenada y mantener un registro de los resultados. La integración con Slack también facilita la comunicación, ya que el equipo puede recibir notificaciones sobre el estado de los trabajos.

Otro aspecto importante fue el trabajo con ramas y Pull Requests. Al desarrollar varias funcionalidades en paralelo, tuvimos que revisar diferencias entre ramas y comprobar que los cambios pudieran integrarse sin afectar el proyecto.

El proyecto ya cuenta con ejecuciones exitosas de Jenkins y evidencia de notificaciones enviadas a Slack.Esto representa un avance respecto de la primera entrega y deja una base para continuar incorporando funcionalidades con un proceso de integración más controlado.