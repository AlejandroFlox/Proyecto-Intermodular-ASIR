# Entorno tecnológico

En esta página se documentan las decisiones tecnológicas iniciales del proyecto **RiberaTIC** (gestión de incidencias informáticas, inventario y préstamo de equipos del **IES Ribera del Tajo**, Talavera de la Reina), planteadas de forma realista y abordable para el ciclo de **ASIR**.

## Sistemas operativos previstos

- **Entorno de servidor y contenedores:** **Ubuntu Server / Debian GNU/Linux**, tanto en el host de virtualización como en las imágenes base de los contenedores Docker, por su estabilidad, bajo consumo y amplia documentación.
- **Entorno de desarrollo y documentación:** **macOS** (equipo personal) y **Ubuntu Desktop / Windows** en las aulas del instituto.
- **Clientes finales:** Cualquier navegador moderno en ordenadores de aula, tablets o teléfonos móviles del profesorado gracias al diseño *responsive*.

## Herramientas de desarrollo y administración

- **Git y GitHub:** Control de versiones de código, configuraciones y memoria técnica del proyecto sobre la rama principal `main`.
- **Markdown, MkDocs y Material for MkDocs:** Redacción de documentación técnica en texto plano transformada en sitio web navegable.
- **GitHub Actions y GitHub Pages:** Flujo de integración y despliegue continuo (`.github/workflows/deploy.yml`) que compila MkDocs y publica automáticamente la web en la rama `gh-pages` tras cada *commit* en `main`.
- **Trello:** Planificación y seguimiento visual de tareas e hitos del proyecto.
- **Docker y Docker Compose:** Contenerización y orquestación declarativa de todos los servicios de la infraestructura.
- **Visual Studio Code y OpenSSH:** Edición de código/configuración y administración remota segura del servidor.

## Tecnologías previstas

- **Frontend:** **HTML5** y **CSS3** (diseño limpio y *responsive* con JavaScript mínimo para filtros rápidos).
- **Backend:** **PHP 8.x**, conectado a la base de datos mediante **PDO** con sentencias preparadas.
- **Servidor web:** **Apache HTTP Server** con soporte **HTTPS/SSL** y redirección segura.
- **Base de datos:** **MySQL 8.0 / MariaDB** para almacenar aulas, equipos, incidencias, préstamos y usuarios.

## Servicios o componentes iniciales necesarios

1. **Contenedor Web (Apache + PHP):** Sirve el portal de incidencias, inventario y préstamos de RiberaTIC.
2. **Contenedor Base de Datos (MySQL / MariaDB):** Persiste toda la información del sistema en un volumen Docker dedicado.
3. **Resolución DNS local y acceso SSH:** Facilita el acceso por nombre interno (`riberatic.local`) y la administración remota cifrada con claves públicas.
4. **Redes aisladas Docker y cortafuegos:** Separan el tráfico web público (`frontend_net`) de la comunicación interna con la base de datos (`backend_net`).
5. **Scripts de backup automático:** Tareas programadas en Bash (`mysqldump` + `cron`) para garantizar la recuperación ante fallos.

## Decisiones técnicas iniciales

- **Sencillez y mantenibilidad:** Se prioriza una pila clásica **LAMP en Docker** que cualquier técnico o alumno de ASIR pueda entender, desplegar y mantener sin dependencias de licencias.
- **Seguridad desde el diseño:** Ninguna contraseña ni clave privada se almacena en el repositorio Git (se gestionan con `.env` listado en `.gitignore`).
- **Documentación viva:** Cada avance de las siguientes fases se reflejará automáticamente en la web de GitHub Pages a través de GitHub Actions.
