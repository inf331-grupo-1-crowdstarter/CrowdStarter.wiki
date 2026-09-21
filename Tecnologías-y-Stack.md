## Herramientas elegidas
**Python y Django (Backend y Lógica de Negocio)**
Seleccionamos Python por su sintaxis limpia y su inmensa versatilidad. Sobre él, implementamos Django, un *framework* de alto nivel que incluye de forma nativa herramientas esenciales como un ORM (Mapeador Objeto-Relacional) seguro, un panel de administración y un sistema de enrutamiento claro.

* **Justificación:** Django nos permite aplicar el principio de "no reinventar la rueda". Al delegar tareas comunes como la autenticación o la gestión de bases de datos al *framework*, el equipo puede concentrar sus esfuerzos en desarrollar la lógica central del *crowdfunding* (el MVP) de manera rápida, segura y estructurada.

**Bootstrap (Diseño e Interfaz de Usuario)**
Para la capa visual, adoptamos Bootstrap como nuestro *framework* de CSS.

* **Justificación:** Nos otorga una biblioteca de componentes pre-estilizados y un sistema de cuadrícula (*grid*) que garantiza que la plataforma sea responsiva y elegante desde el primer día. Esto reduce drásticamente el tiempo de maquetado en el *frontend*, permitiéndonos enfocar los recursos en la funcionalidad y estabilidad del sistema.

**SQLite y PostgreSQL (Persistencia de Datos)**
Nuestra estrategia de base de datos se divide en dos fases: utilizamos SQLite para el entorno de desarrollo local y apuntamos hacia PostgreSQL (a través de servicios como Neon o Supabase) para el despliegue en producción.

* **Justificación:** SQLite es una solución ágil y liviana que no requiere configuración, ideal para iterar rápidamente en la etapa inicial. Por su parte, PostgreSQL aportará la integridad referencial, concurrencia y escalabilidad que una plataforma financiera y comunitaria exigirá al estar en línea.

---

## Su relación con el proceso de pruebas

El corazón de este proyecto no es solo construir la aplicación, sino garantizar que funcione de manera impecable. Para ello, hemos estructurado nuestra metodología de pruebas alrededor de herramientas específicas que se comunican naturalmente con nuestro código base:

**PyTest y pytest-django (Testing Automatizado)**
PyTest es el motor principal de nuestra calidad de software. A diferencia de las herramientas de prueba tradicionales, ofrece una sintaxis mucho más legible, concisa y libre de código repetitivo (*boilerplate*), lo que facilita la escritura de pruebas tanto para desarrolladores novatos como experimentados.

Su relación con el proceso de calidad se manifiesta en tres pilares:

1. **Integración Nativa:** Gracias a la extensión `pytest-django`, la herramienta de pruebas comprende la estructura del *framework*. Nos permite simular interacciones con la base de datos sin alterar los datos reales y acceder al cliente de pruebas de Django para verificar las respuestas de las vistas web (HTTP 200, 404, etc.).
2. **Validación del CRUD:** PyTest nos permite automatizar la verificación de cada operación fundamental. Cada vez que se crea, edita o elimina una campaña, una batería de pruebas unitarias y de integración se encarga de confirmar que los datos se guarden correctamente y que las reglas de negocio (por ejemplo, que una meta de financiamiento no sea un número negativo) se respeten estrictamente.
3. **Cimientos para el Futuro:** Al establecer un conjunto de pruebas sólido y automatizable mediante PyTest en esta primera entrega, preparamos el terreno para la segunda fase del proyecto, donde estas mismas pruebas se ejecutarán de forma automática en la nube (mediante integración continua en GitHub Actions) cada vez que el equipo proponga un nuevo cambio en el código.