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
| **KAN-13** | Panel del creador |  |
| **KAN-14** | Historial de aportes |  |
| **KAN-15** | Comentarios en campañas | Implementada y probada |
| **KAN-16** | Actualizaciones del creador | Implementada y probada |
| **KAN-17** | Mejoras de interfaz y experiencia de usuario *(Task)* |  |
 
**KAN-13** — El panel busca facilitar el acceso a las campañas creadas y a sus datos principales, evitando que el usuario tenga que revisar cada publicación por separado.

**KAN-14** — Su propósito es entregar al usuario un registro de sus contribuciones y facilitar la revisión de los movimientos efectuados en la plataforma.

**KAN-15**  — Permite leer comentarios públicamente y publicarlos en campañas activas mediante una cuenta autenticada. También contempla la eliminación de comentarios propios.

**KAN-16** — Incorpora publicaciones de novedades para que los creadores informen sobre el avance de sus campañas.

> **Documentación:** Los casos de prueba detallados se agregaron en la carpeta `docs/` del repositorio.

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
    G --> H["Publicar resultados"]
    D -->|Notificación| I["Slack"]
```

Ngrok proporciona una dirección pública para acceder a Jenkins cuando este se encuentra en una red local.

**Infraestructura utilizada:** 

### 2.3 Integraciones

| Integración | Función | Evidencia |
|---|---|---|
| GitHub → Jenkins | Enviar eventos del repositorio mediante webhook | Captura del webhook |
| Jenkins → GitHub | Asociar verificaciones a ramas y Pull Requests | Captura de un PR |
| Jenkins → Slack | Notificar el resultado de las ejecuciones | Captura de Slack |


---

## 3. Pipeline de Jenkins

El archivo `Jenkinsfile`, ubicado en el repositorio, define las verificaciones automatizadas.

### 3.1 Etapas del pipeline

| Etapa | Acción |
|---|---|
| **1. Obtener código** | Recuperar la versión del proyecto |
| **2. Preparar entorno** | Instalar dependencias desde `requirements.txt` |
| **3. Verificar Django** | Comprobar la configuración de la aplicación |
| **4. Ejecutar pruebas** | Ejecutar PyTest |
| **5. Publicar resultados** | Registrar resultados en formato JUnit |
| **6. Notificar** | Informar el resultado mediante Slack |

### 3.2 Ejecuciones registradas

Se cuenta con evidencia de las siguientes ejecuciones exitosas:

| Trabajo | Ejecución | Resultado |
|---|---|---|


### 3.3 Configuración y ejecución

El pipeline puede consultarse desde la interfaz de Jenkins, donde se muestra el historial de ejecuciones y el resultado de cada etapa.

**Para iniciar Jenkins:**

**Para ejecutar el pipeline manualmente:**

**Para comprobar el webhook:**


---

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
| KAN-17 | Verificaciones de interfaz *(Task)* |  |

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