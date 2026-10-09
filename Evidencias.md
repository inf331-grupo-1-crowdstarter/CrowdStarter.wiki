# Evidencias — Entrega 1

## 1. Objetivo

Esta página reúne las evidencias del desarrollo y funcionamiento del MVP de CrowdStarter correspondiente a la Entrega 1.

Se incluyen evidencias de las funcionalidades implementadas, pruebas automatizadas y organización del trabajo mediante Jira y GitHub.

## 2. Evidencias funcionales


## 3. Evidencias de pruebas automatizadas

La suite de pruebas automatizadas se ejecutó mediante PyTest.

**Comando utilizado:**

```bash
pytest -v
```

**Resultado registrado:**

- 97 pruebas aprobadas.
- 0 pruebas fallidas.

También se ejecutó la comprobación de Django:

```bash
python manage.py check
```

Sin problemas reportados.

**Evidencias por incorporar:**
- Captura de terminal con `97 passed`.
- Captura de terminal con el resultado de `python manage.py check`.

## 4. Evidencias de gestión y trazabilidad

El desarrollo se organizó mediante historias de usuario registradas en Jira y ramas de GitHub.

<img width="1258" height="888" alt="Screenshot 2026-10-08 205500" src="https://github.com/user-attachments/assets/9a8bb659-8a94-4c5f-a3a0-a95257d8b684" />
<img width="972" height="919" alt="Screenshot 2026-10-08 204603" src="https://github.com/user-attachments/assets/6557601f-0c58-4875-9ca8-5c8bda567dd0" />


## 5. Evidencias de código

Los archivos del repositorio permiten verificar la implementación y las pruebas.

Entre los componentes relevantes se encuentran:

- `campaigns/models.py`: modelos de datos.
- `campaigns/forms.py`: formularios y validaciones.
- `campaigns/views.py`: lógica de las vistas.
- `campaigns/tests/`: pruebas automatizadas.
- `templates/`: plantillas de la interfaz.

Repositorio: https://github.com/inf331-grupo-1-crowdstarter/CrowdStarter

## 6. Video demostrativo

****
