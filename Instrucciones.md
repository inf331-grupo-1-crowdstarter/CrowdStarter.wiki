# Instrucciones — CrowdStarter

## 1. Requisitos

Para ejecutar CrowdStarter localmente se necesita:

- Python 3.13 o superior.
- Git.
- Un navegador web.
- Acceso a internet para cargar los recursos externos de Bootstrap.

## 2. Instalación

### Clonar el repositorio

```bash
git clone https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter.git
cd CrowdStarter
```

### Crear y activar el entorno virtual

En Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

En Windows:

```powershell
py -m venv .venv
.venv\Scripts\activate
```

### Instalar dependencias

```bash
python -m pip install -r requirements.txt
```

## 3. Configuración inicial

### Aplicar migraciones

```bash
python manage.py migrate
```

### Crear categorías iniciales

```bash
python manage.py shell -c "from campaigns.models import Category; [Category.objects.get_or_create(name=n) for n in ['Tecnología', 'Arte', 'Comunidad']]"
```

Las categorías permiten clasificar las campañas creadas por los usuarios.

## 4. Ejecutar la aplicación

```bash
python manage.py runserver
```

Abrir en el navegador:

http://127.0.0.1:8000/

## 5. Ejecutar las pruebas

Para ejecutar las pruebas automatizadas:

```bash
pytest -v
```

Para verificar la configuración de Django:

```bash
python manage.py check
```

En la Entrega 1 se obtuvo el siguiente resultado:

**97 pruebas aprobadas y ninguna prueba fallida.**

## 6. Consideraciones

- La aplicación utiliza SQLite para el almacenamiento local.
- La base de datos se crea mediante las migraciones.
- No se incluyen usuarios ni campañas de prueba en el repositorio.
- Para demostrar los aportes se necesitan dos cuentas: una creadora y otra aportante.
- No se procesan pagos reales.

## 7. Documentación adicional

- [[Repositorio de CrowdStarter](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter)](https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter)
- [Estrategia de Pruebas](Estrategia-de-Pruebas)
- [Evidencias](Evidencias)
- [Entrega 1](Entrega-1)