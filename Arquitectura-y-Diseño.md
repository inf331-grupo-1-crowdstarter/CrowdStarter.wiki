## Diagrama simple
La aplicación sigue el patrón arquitectónico MTV (Modelo-Template-Vista), estándar en el framework Django. Este diseño garantiza una estricta separación de responsabilidades entre el almacenamiento de los datos, la lógica de negocio y la interfaz de usuario.

<p align="center">
  <img width="1000" height="452" alt="Imagen1" src="https://github.com/user-attachments/assets/ec01cdfb-55ee-4d62-bef1-ea9f67048331" />
</p>

* **Vistas (Views):** Procesan las peticiones del usuario, ejecutan la lógica de negocio (ej. validar si un aporte es posible) y deciden qué información enviar.

* **Modelos (Models):** Definen la estructura de la información (Campañas, Usuarios, Aportes) y se comunican con la base de datos a través del ORM de Django, evitando la escritura de SQL manual.

* **Templates:** Reciben los datos procesados por las vistas y los renderizan utilizando Bootstrap para entregar una interfaz responsive.

* **Testing (PyTest):** Actúa como un agente externo que inyecta datos de prueba directamente en los Modelos y simula peticiones HTTP hacia las Vistas para verificar el comportamiento del sistema.

---
## Estructura del repositorio 
El código fuente está organizado siguiendo las convenciones oficiales de Django, optimizado para facilitar la colaboración del equipo y la ejecución de pruebas.

```
crowdstarter/
├── .github/                # (Futuro) Workflows de GitHub Actions para CI/CD.
├── crowdstarter/           # Configuración global (Settings, enrutamiento principal).
├── campaigns/              # Aplicación principal (Core del MVP de Crowdfunding).
│   ├── models.py           # Definición de la entidad 'Campaña' y sus campos.
│   ├── views.py            # Controladores del CRUD (Crear, Listar, Editar, Eliminar).
│   ├── urls.py             # Rutas HTTP específicas de las campañas.
│   ├── forms.py            # Validaciones de entrada y enlaces con clases de Bootstrap.
│   └── tests/              # Módulo dedicado exclusivamente a las pruebas automatizadas.
├── templates/              # Archivos HTML base y componentes visuales compartidos.
├── static/                 # Recursos estáticos (CSS personalizado, JS, imágenes).
├── docs/                   # Documentación técnica, diagramas y evidencias del equipo.
├── .gitignore              # Exclusión de archivos temporales, entornos virtuales y credenciales.
├── manage.py               # Script de ejecución y administración del proyecto.
├── pytest.ini              # Archivo de configuración central de la herramienta de pruebas.
└── requirements.txt        # Manifiesto de dependencias exactas del proyecto.
```
---
## Decisiones técnicas relevantes
Para asegurar el éxito técnico de esta primera entrega y sentar las bases de las fases posteriores, el equipo ha tomado las siguientes decisiones estructurales:

* **Uso de Vistas Basadas en Clases (Class-Based Views):** En lugar de escribir funciones manuales para el CRUD, se utilizarán las vistas genéricas de Django (`CreateView`, `ListView`, `UpdateView`). Esto reduce drásticamente la duplicación de código, disminuye los vectores de error y hace que el sistema sea más fácil de someter a pruebas unitarias.
* **Aislamiento de la Base de Datos mediante ORM:** La interacción con los datos se realiza exclusivamente a través del ORM de Django. Esta decisión garantiza que la transición planificada desde SQLite (usado en la Entrega 1 para agilidad local) hacia PostgreSQL (usado para el despliegue final) sea transparente y no requiera reescribir consultas.
* **Estructura de Testing Escalable:** En lugar de utilizar un único archivo `tests.py`, se ha creado un directorio `tests/` dentro de la aplicación principal. Esta modularidad permitirá separar las pruebas en categorías (ej. `test_models.py`, `test_views.py`, `test_forms.py`), facilitando el mantenimiento a medida que el proyecto crezca y se integren pruebas *End-to-End* en futuras entregas.
* **Gestión de Dependencias Estricta:** Todas las librerías necesarias (`django`, `pytest`, `pytest-django`, `django-environ`) están fijadas en el archivo `requirements.txt`. Esto erradica el clásico problema de *"funciona en mi máquina"*, asegurando que todos los desarrolladores y los futuros servidores de Integración Continua (CI) operen bajo el entorno exacto.