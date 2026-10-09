# Evidencias — Entrega 1

## 1. Objetivo

Esta página reúne las evidencias del desarrollo y funcionamiento del MVP de CrowdStarter correspondiente a la Entrega 1.

Se incluyen evidencias de las funcionalidades implementadas, pruebas automatizadas y organización del trabajo mediante Jira y GitHub.

## 2. Evidencias funcionales

### Registro e inicio de sesión — KAN-4 y KAN-5

<img width="1341" height="764" alt="Captura desde 2026-10-08 21-51-33" src="https://github.com/user-attachments/assets/6894a0f7-072b-4852-9b1e-fb972092ff07" />
<img width="1341" height="764" alt="Captura desde 2026-10-08 21-51-28" src="https://github.com/user-attachments/assets/fe702042-3c23-47e5-bae3-b6e45ec2d8dd" />

### Creación y edición — KAN-9 y KAN-10

<img width="1341" height="764" alt="Captura desde 2026-10-08 21-51-51" src="https://github.com/user-attachments/assets/1d0464e9-094b-4df3-b21c-8fee52f1a868" />

### Listado y búsqueda de campañas — KAN-6 y KAN-7

<img width="1341" height="764" alt="Captura desde 2026-10-08 21-47-37" src="https://github.com/user-attachments/assets/6fd0c1d7-99eb-49b7-a10f-c9623c7d5af4" />

### Detalle de campaña — KAN-8

<img width="1341" height="764" alt="Captura desde 2026-10-08 21-48-36" src="https://github.com/user-attachments/assets/abef55e1-83e4-4e17-80cd-f91ec219848b" />

### Aportes simulados — KAN-12

<img width="1341" height="764" alt="Captura desde 2026-10-08 21-48-50" src="https://github.com/user-attachments/assets/f757e198-92fa-4e63-8e25-f28395ad4fbc" />




## 3. Evidencias de pruebas automatizadas

La suite de pruebas automatizadas se ejecutó mediante PyTest.

**Comando utilizado:**

```bash
pytest -v
```

**Resultado registrado:**

- 97 pruebas aprobadas.
- 0 pruebas fallidas.
<img width="852" height="35" alt="Captura desde 2026-10-08 20-37-18" src="https://github.com/user-attachments/assets/c5797c6f-e652-45b6-974c-44a95da09020" />

También se ejecutó la comprobación de Django:

```bash
python manage.py check
```

Sin problemas reportados.
.
<img width="384" height="24" alt="Captura desde 2026-10-08 20-38-13" src="https://github.com/user-attachments/assets/ff93eae2-cd56-4a38-a8c5-a04001c13d3e" />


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
