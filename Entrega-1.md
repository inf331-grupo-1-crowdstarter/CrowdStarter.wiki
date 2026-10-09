# Entrega 1 — MVP CrowdStarter

## 1. Objetivo de la entrega

El objetivo de la Entrega 1 fue desarrollar una primera versión funcional de CrowdStarter, una plataforma web de crowdfunding que permite a los usuarios publicar campañas y recibir aportes simulados.

Se buscó implementar el flujo principal de la aplicación, desde el registro de un usuario hasta la realización de un aporte a una campaña.

## 2. Trabajo realizado

Durante esta entrega se realizaron las siguientes actividades:

- Configuración inicial del proyecto Django.
- Creación del repositorio y organización del trabajo mediante GitHub y Jira.
- Definición e implementación de historias de usuario.
- Desarrollo de modelos, formularios, vistas y plantillas.
- Implementación de validaciones y restricciones de acceso.
- Desarrollo y ejecución de pruebas automatizadas.
- Integración de funcionalidades mediante ramas y Pull Requests.
- Elaboración de documentación técnica y de usuario.

## 3. Funcionalidades implementadas

| Historia | Funcionalidad |
|---|---|
| KAN-4 | Registro de usuarios. |
| KAN-5 | Inicio y cierre de sesión. |
| KAN-6 | Listado de campañas publicadas. |
| KAN-7 | Búsqueda y filtrado de campañas. |
| KAN-8 | Visualización del detalle de campañas. |
| KAN-9 | Creación y publicación de campañas. |
| KAN-10 | Edición de campañas propias. |
| KAN-11 | Eliminación de campañas sin aportes. |
| KAN-12 | Realización de aportes simulados. |

### Flujo principal implementado

1. Un usuario se registra e inicia sesión.
2. Un creador registra una campaña con su información y meta de financiación.
3. La campaña se publica y queda disponible para otros usuarios.
4. Los usuarios pueden encontrarla mediante el listado y los filtros.
5. Un usuario autenticado realiza un aporte simulado.
6. El sistema registra el aporte y actualiza el progreso de financiación.
7. Al alcanzar la meta, la campaña cambia al estado Financiada.

## 4. Tecnologías utilizadas

- **Python y Django:** desarrollo de la aplicación web y lógica de negocio.
- **Bootstrap:** diseño de la interfaz.
- **SQLite:** almacenamiento de datos en el entorno local.
- **PyTest y pytest-django:** pruebas automatizadas.
- **Git y GitHub:** control de versiones y revisión del código.
- **Jira:** organización y seguimiento del trabajo.

## 5. Resultados obtenidos

Se implementaron las nueve historias de usuario correspondientes al alcance definido para el MVP.

La aplicación permite completar el flujo principal de crowdfunding mediante aportes simulados, sin depender de servicios bancarios externos.

### Resultados de las pruebas

Se ejecutó la suite automatizada de PyTest con los siguientes resultados:

- **97 pruebas aprobadas.**
- **0 pruebas fallidas.**
- Comprobación de Django sin problemas reportados.

Estos resultados corresponden a la versión integrada del proyecto verificada antes del cierre de la entrega.

## 6. Problemas y soluciones

### Conflictos de integración entre ramas

Durante la preparación del Pull Request de release entre `develop` y `main`, se presentaron conflictos relacionados con archivos modificados y eliminados.

Se resolvieron conservando los archivos funcionales de `develop` y verificando el estado de Git antes de completar la integración.

### Organización del trabajo

La implementación se dividió en historias de usuario independientes, con ramas identificadas mediante el código de Jira.

Esto permitió organizar la integración progresiva de las funcionalidades y revisar los cambios antes de incorporarlos a la rama de desarrollo.

## 7. Limitaciones conocidas

- Los aportes son simulados; no existe procesamiento de pagos reales.
- La base de datos utilizada para el desarrollo local es SQLite.
- No se dispone de una medición verificada del porcentaje de cobertura del código.

## 8. Evidencias

Las evidencias de esta entrega se documentan en la página **Evidencias** de la Wiki.

Se consideran:

- Capturas de las principales pantallas.
- Resultados de las pruebas automatizadas.
- Historias de usuario registradas en Jira.

## 9. Versión entregable

La versión correspondiente a esta entrega se identificará mediante:

**Tag:** `v1.0-entrega1`

La versión se publicará desde un commit estable de `main`, acompañada de una GitHub Release con las funcionalidades, resultados de pruebas y limitaciones conocidas.

**Video demostrativo — Entrega 1:** [Ver en YouTube] (https://youtu.be/dKeZFzO4w8g)

## 10. Conclusión

La Entrega 1 permitió construir el MVP de CrowdStarter, implementando las funcionalidades esenciales para la publicación de campañas y la realización de aportes simulados.

La aplicación constituye una base funcional para continuar incorporando mejoras, ampliar las pruebas y desarrollar nuevas funcionalidades durante las siguientes entregas.