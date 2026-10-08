# Estrategia de Pruebas — CrowdStarter

## 1. Plan global

La estrategia de pruebas de CrowdStarter tiene como objetivo verificar el funcionamiento correcto de las funcionalidades implementadas durante la Entrega 1.

Se busca comprobar que la aplicación cumpla los criterios de aceptación de las historias de usuario, gestione correctamente los datos y controle los accesos y las operaciones no permitidas.

Las pruebas se concentran en las siguientes funcionalidades:

- Registro, inicio y cierre de sesión.
- Listado, búsqueda y filtrado de campañas.
- Visualización del detalle de campañas.
- Creación, edición, publicación y eliminación de campañas.
- Registro de aportes simulados.
- Validaciones de formularios, permisos y estados de campañas.

## 2. Metodología adoptada

Se utiliza una estrategia de pruebas automatizadas, desarrolladas junto con las funcionalidades de cada historia de usuario.

El trabajo se organiza mediante historias de usuario registradas en Jira y ramas independientes en GitHub.

El procedimiento de validación contempla:

1. Identificar los criterios de aceptación de la historia de usuario.
2. Implementar la funcionalidad y sus pruebas.
3. Ejecutar las pruebas automatizadas.
4. Comprobar que las funcionalidades anteriores continúen funcionando.
5. Revisar los cambios mediante Pull Request.
6. Integrar los cambios a la rama `develop`.

Se aplican pruebas de regresión al ejecutar nuevamente la suite completa después de integrar funcionalidades.

## 3. Tipos de pruebas

### 3.1 Pruebas unitarias

Se comprueban comportamientos específicos de la aplicación, principalmente validaciones y reglas de negocio.

Ejemplos de aspectos evaluados:

- Validación de montos positivos.
- Validación de fechas límite.
- Restricciones de edición y eliminación.
- Reglas para realizar aportes.

### 3.2 Pruebas de integración

Se comprueba la interacción entre componentes de Django, incluyendo vistas, formularios, modelos y base de datos de pruebas.

Entre los flujos evaluados se encuentran:

- Registro y autenticación de usuarios.
- Creación y publicación de campañas.
- Edición y eliminación de campañas.
- Registro de aportes y actualización del monto recaudado.
- Cambio de estado al alcanzar la meta de financiación.

### 3.3 Pruebas de backend

Se verifican las reglas de negocio, la persistencia de datos, las restricciones de acceso y las respuestas HTTP.

Se consideran casos exitosos y casos de error, como usuarios sin permisos, formularios inválidos y campañas inexistentes.

### 3.4 Pruebas de frontend

Se realizó una revisión manual del funcionamiento de la interfaz durante el desarrollo, incluyendo formularios, navegación y visualización de campañas.

## 4. Herramientas utilizadas

| Herramienta | Función |
|---|---|
| Python | Lenguaje de desarrollo y ejecución de pruebas. |
| Django | Framework de la aplicación y utilidades para pruebas. |
| PyTest | Ejecución de pruebas automatizadas. |
| pytest-django | Integración de PyTest con Django. |
| SQLite | Base de datos utilizada en el entorno local y de pruebas. |
| GitHub | Control de versiones, revisión e integración mediante Pull Requests. |
| Jira | Organización y seguimiento de historias de usuario. |

## 5. Ejecución y resultados

Para ejecutar las pruebas automatizadas:

```bash
pytest -v
```

Para comprobar la configuración de Django:

```bash
python manage.py check
```

**Resultados obtenidos en la Entrega 1:**

- 97 pruebas automatizadas aprobadas.
- Ninguna prueba fallida en la ejecución reportada.
- Comprobación de Django sin problemas reportados.

Estos resultados corresponden a la ejecución realizada sobre la versión integrada del proyecto antes de cerrar la Entrega 1.

## 6. Cobertura

La suite automatizada contempla escenarios relacionados con las historias de usuario KAN-4 a KAN-12.

Se incluyen comprobaciones de funcionamiento correcto, validaciones de entradas y restricciones de acceso.

**No se dispone de un porcentaje de cobertura de código medido y verificado en esta entrega.**

## 7. Limitaciones y mejoras futuras

- No se realizan transacciones bancarias reales, ya que los aportes son simulados.
- No se dispone de una medición cuantitativa de cobertura de código.
- Se propone incorporar pruebas automatizadas de interfaz y medición de cobertura en futuras entregas.