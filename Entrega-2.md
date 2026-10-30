# Entrega 2 — Integración Continua y Despliegue Continuo (CI/CD)

## 1. Objetivo de la Entrega 2
En esta segunda entrega continuamos el desarrollo de CrowdStarter, una aplicación web que permite crear campañas de financiamiento colectivo y realizar aportes simulados. El objetivo principal fue incorporar un sistema de integración continua que nos ayudara a comprobar automáticamente los cambios realizados en el proyecto.

Durante la primera entrega, las pruebas se ejecutaban principalmente desde los entornos de desarrollo. Aunque permitían detectar errores, era necesario que cada integrante las ejecutara por su cuenta. Para mejorar este proceso incorporamos Jenkins, una herramienta que permite ejecutar las verificaciones del proyecto de manera centralizada y registrar sus resultados.
También continuamos desarrollando nuevas funcionalidades para la aplicación, manteniendo la metodología de trabajo utilizada anteriormente.
## 2. Funcionalidades de la Entrega 2
La segunda entrega se divide en dos partes: la incorporación del sistema CI/CD y las mejoras funcionales de CrowdStarter.

En la parte de integración continua se trabajó con Jenkins, GitHub, Ngrok y Slack. Estas herramientas permiten conectar el repositorio con un servidor de automatización, ejecutar las pruebas y comunicar sus resultados al equipo. Por otro lado, se definieron nuevas historias de usuario para ampliar las funcionalidades de la plataforma:
### 2.1 KAN-13 — Panel del creador
Esta historia tiene como objetivo incorporar un espacio donde los creadores puedan consultar y administrar la información relacionada con sus campañas.

El panel busca facilitar el acceso a las campañas creadas y a sus datos principales, evitando que el usuario tenga que revisar cada publicación por separado.

Estado:
### 2.2 KAN-14 — Historial de aportes
Esta funcionalidad permite consultar los aportes realizados dentro de CrowdStarter.

Su propósito es entregar al usuario un registro de sus contribuciones y facilitar la revisión de los movimientos efectuados en la plataforma.

Estado:
### 2.3 KAN-15 — Comentarios en campañas

Se desarrolló un sistema de comentarios que permite a los usuarios participar en las campañas publicadas.

Los visitantes pueden leer los comentarios, mientras que los usuarios autenticados pueden escribir en campañas activas.

Cada comentario muestra su autor, contenido y fecha de publicación. Además, los usuarios pueden eliminar sus propios comentarios, pero no los de otras personas.

Estado: Implementada y probada.
### 2.4 KAN-16 — Actualizaciones del creador
Esta historia permite que los creadores publiquen novedades relacionadas con sus campañas.

Las actualizaciones pueden utilizarse para informar avances, comunicar cambios o compartir noticias con las personas interesadas en el proyecto.

La funcionalidad contempla la creación, edición y eliminación de publicaciones por parte del creador, además de su visualización pública.

Estado: Implementada y probada.

## 3. Arquitectura e Infraestructura
### 3.1 Arquitectura de CrowdStarter
CrowdStarter es una aplicación web desarrollada con Python y Django.

Django se encarga de procesar las solicitudes, administrar los usuarios, aplicar las reglas de negocio y trabajar con la base de datos.

Para la interfaz se utilizan plantillas HTML, Bootstrap y estilos CSS propios.

Las pruebas automatizadas están desarrolladas con PyTest y pytest-django.

El código fuente se encuentra almacenado en GitHub, donde también se administran las ramas y los Pull Requests.
### 3.2 Entorno de ejecución de la aplicación
Durante el desarrollo, CrowdStarter se ha ejecutado en entornos locales. Para las verificaciones de integración se han utilizado bases de datos de prueba independientes.
### 3.3 Instalación y configuración de Jenkins
Jenkins se incorporó para automatizar las verificaciones del proyecto.

Su configuración utiliza un archivo llamado Jenkinsfile, ubicado en el repositorio. Este archivo define las tareas que deben ejecutarse durante el pipeline.

El proyecto dispone de ejecuciones registradas para develop, distintas ramas de desarrollo y Pull Requests.
### 3.4 Arquitectura de integración continua
La integración continua relaciona las siguientes herramientas:

GitHub → Jenkins → PyTest → Resultados → Slack

GitHub almacena el código y los cambios realizados por el equipo.

Jenkins obtiene el proyecto y ejecuta las tareas definidas en el pipeline. Entre ellas se encuentran la instalación de dependencias, la verificación de Django y la ejecución de las pruebas automatizadas.

Los resultados se registran en Jenkins y pueden consultarse posteriormente.

Slack se utiliza para comunicar al equipo el resultado de las ejecuciones.
### 3.5 Uso de Ngrok

Se utilizó una dirección pública de Ngrok para acceder a Jenkins.

Ngrok permite establecer una conexión entre un servicio que se encuentra en una red privada y otros servicios externos.

## 4. Pipeline CI/CD

### 4.1 Descripción del pipeline
El pipeline automatiza las verificaciones que deben realizarse sobre CrowdStarter.

Su finalidad es comprobar que el proyecto pueda preparar su entorno, cargar correctamente Django y ejecutar las pruebas sin errores.

Esto ayuda a detectar problemas antes de incorporar cambios a la rama de desarrollo.
### 4.2 Configuración del Jenkinsfile
La configuración del pipeline se encuentra en el archivo Jenkinsfile.

Según la revisión realizada durante el desarrollo, el pipeline contempla la instalación de dependencias desde requirements.txt, la verificación de Django y la ejecución de PyTest.

También genera resultados en formato JUnit y contiene instrucciones para enviar notificaciones a Slack.
### 4.3 Activación automática mediante webhook
La integración entre GitHub y Jenkins está pensada para ejecutar el pipeline cuando se realizan cambios en el repositorio.

El objetivo es que las verificaciones no dependan de que un integrante recuerde iniciarlas manualmente.

Se cuenta con ejecuciones de Jenkins asociadas a ramas y Pull Requests.
### 4.4 Etapas del pipeline

El pipeline realiza las siguientes tareas:

* Obtener el código: Jenkins recupera la versión del proyecto que debe verificar.
* Preparar el entorno: instala las dependencias necesarias para ejecutar CrowdStarter.
* Verificar Django: comprueba que la configuración de la aplicación no presente errores.
* Ejecutar pruebas: utiliza PyTest para comprobar el comportamiento del sistema.
* Publicar resultados: registra la ejecución y genera los resultados de las pruebas.
* Notificar al equipo: informa el resultado mediante Slack.
### 4.5 Resultados de las ejecuciones

## 5. Integraciones

### 5.1 GitHub y Jenkins


### 5.2 Jenkins y Slack


## 6. Procedimiento de Ejecución

### 6.1 Cómo iniciar Jenkins
### 6.2 Cómo ejecutar el pipeline manualmente
### 6.3 Cómo comprobar el funcionamiento del webhook

## 7. Pruebas Automatizadas

### 7.1 Estrategia de pruebas
Se continuó utilizando PyTest y pytest-django, herramientas incorporadas durante la primera entrega.

Las pruebas permiten verificar el funcionamiento de la aplicación sin depender exclusivamente de revisiones manuales.

Para las nuevas funcionalidades se consideraron distintos tipos de casos: operaciones correctas, entradas inválidas, valores límite, permisos y seguridad.

También se ejecutan pruebas de regresión para comprobar que los cambios no afecten funcionalidades desarrolladas anteriormente.
### 7.2 Pruebas de KAN-13 — Panel del creador
### 7.3 Pruebas de KAN-14 — Historial de aportes
### 7.4 Pruebas de KAN-15 — Comentarios en campañas
### 7.5 Pruebas de KAN-16 — Actualizaciones del creador
### 7.6 Verificaciones de KAN-17 — Mejoras de interfaz y experiencia de usuario
### 7.7 Ejecución de PyTest mediante Jenkins
### 7.8 Resultados de las pruebas
### 7.9 Ejecuciones exitosas y fallidas

## 8. Problemas Encontrados y Soluciones

### 8.1 Diferencias entre las ramas main y develop

Durante el desarrollo se detectó que main contenía cambios que todavía no estaban incorporados en develop. Para resolverlo se creó una rama de sincronización y se integraron los cambios mediante un merge normal.

### 8.2 Problema con la carga del CSS
Después de incorporar los cambios visuales, Django no encontraba correctamente el archivo css/app.css.

El problema se resolvió agregando la carpeta static a la configuración STATICFILES_DIRS.
### 8.3 Archivo de imagen agregado accidentalmente
Durante la revisión se encontró una imagen de ejemplo que había quedado incorporada al repositorio. Como no formaba parte de los recursos necesarios del proyecto, se eliminó.
## 9. Evidencias

### 9.1 Jenkins configurado
### 9.2 Webhook de GitHub
### 9.3 Jenkinsfile
### 9.4 Pipeline ejecutado correctamente
### 9.5 Resultados de PyTest
### 9.6 Notificaciones en Slack
### 9.7 Funcionalidades implementadas
### 9.8 Tablero Kanban de Jira

## 10. Conclusiones
Durante esta entrega avanzamos tanto en el desarrollo de CrowdStarter como en la automatización de sus pruebas.

La incorporación de Jenkins permite ejecutar verificaciones de manera más ordenada y mantener un registro de los resultados. La integración con Slack también facilita la comunicación, ya que el equipo puede recibir notificaciones sobre el estado de los trabajos.

Otro aspecto importante fue el trabajo con ramas y Pull Requests. Al desarrollar varias funcionalidades en paralelo, tuvimos que revisar diferencias entre ramas y comprobar que los cambios pudieran integrarse sin afectar el proyecto.

El proyecto ya cuenta con ejecuciones exitosas de Jenkins y evidencia de notificaciones enviadas a Slack.Esto representa un avance respecto de la primera entrega y deja una base para continuar incorporando funcionalidades con un proceso de integración más controlado.