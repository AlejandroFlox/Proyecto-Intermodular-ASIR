# 2. Marco Tecnológico

## 2.1. Alcance funcional

### Incluido en el proyecto (Fase actual)

- **Infraestructura TI desde cero:** Despliegue completo en contenedores **Docker** sobre **GNU/Linux**, con redes personalizadas aisladas, volúmenes persistentes, servicios de red y cortafuegos.
- **Gestión de incidencias (tickets):**
  - Alta de incidencias por parte del profesorado indicando aula, equipo afectado, categoría (hardware, software, red, audiovisual), prioridad y descripción.
  - Consulta y filtrado de incidencias por estado (*Abierta*, *En proceso*, *Resuelta*), aula, prioridad o fecha.
  - Panel técnico para asignar incidencias, añadir notas de resolución y cerrar tickets con registro de fecha/hora.
- **Gestión de inventario de equipos y aulas:**
  - CRUD completo de aulas y equipos informáticos (código de inventario, tipo, marca/modelo, ubicación y estado: *Operativo*, *En reparación*, *De baja*).
  - Consulta del historial de incidencias asociadas a cada equipo.
- **Gestión de préstamos de material:**
  - Registro de préstamos temporales (portátiles, proyectores, adaptadores, material de red) indicando prestatario, fecha de salida, fecha prevista de devolución y confirmación de entrega.
- **Control de acceso y seguridad:**
  - Autenticación de usuarios con contraseñas cifradas (hash seguro) y tres roles diferenciados: **Profesorado**, **Técnico TIC** y **Administrador**.
  - Acceso web únicamente por **HTTPS/SSL**, interfaz *responsive* (móvil y escritorio), copias de seguridad automáticas diarias y cumplimiento básico de RGPD/LOPDGDD.

### Excluido del proyecto (Fuera de alcance en esta fase)

- Integración directa con plataformas autonómicas externas (**EducamosCLM / Delphos**).
- Módulo de compras, facturación o gestión presupuestaria con proveedores externos.
- Monitorización en tiempo real mediante agentes SNMP instalados en cada PC de aula.
- Envío masivo de notificaciones por SMS o WhatsApp.
- Arquitecturas de alta disponibilidad multi-nodo o clústeres complejos de servidores.

## 2.2. Alcance técnico y plataforma de virtualización

### Tecnologías seleccionadas

| Capa | Tecnología | Función en RiberaTIC |
| :--- | :--- | :--- |
| **Virtualización** | **Docker + Docker Compose** | Aislamiento de servicios en contenedores, redes privadas y despliegue reproducible. |
| **Sistema Operativo** | **GNU/Linux (Ubuntu Server / Debian)** | Host de ejecución de contenedores e imágenes base oficiales de los servicios. |
| **Servidor Web** | **Apache HTTP Server 2.4** | Servicio web HTTP/HTTPS, VirtualHosts, redirección a TLS y módulo PHP. |
| **Aplicación Web** | **PHP 8.x + HTML5 + CSS3** | Lógica de negocio (incidencias, inventario, préstamos, roles) y acceso seguro a BD mediante PDO. |
| **Base de Datos** | **MySQL 8.0 / MariaDB** | Persistencia relacional de aulas, equipos, incidencias, préstamos y usuarios. |
| **Servicios de Red** | **OpenSSH, DNS local (BIND9/dnsmasq), Apache** | Acceso remoto seguro con claves públicas, resolución de nombres interna (`riberatic.local`) y servicio web. |
| **Seguridad y Backups** | **UFW / iptables, OpenSSL / TLS, Bash + cron** | Cortafuegos en el host, cifrado HTTPS, aislamiento de red Docker y backups automáticos con `mysqldump`. |
| **Documentación** | **Git, GitHub, MkDocs Material, GitHub Actions** | Control de versiones y publicación automática de la memoria técnica en GitHub Pages. |

### Elección y justificación de la plataforma de virtualización

Se han comparado las tres alternativas planteadas para el Proyecto Intermodular (**GNS3**, **AWS** y **Docker**):

| Criterio | GNS3 | AWS (Cloud) | **Docker (Elegida)** |
| :--- | :--- | :--- | :--- |
| **Consumo de recursos** | Alto (virtualiza sistemas completos y routers pesados). | Nulo en local (ejecución en la nube). | **Muy bajo** (comparte núcleo Linux y arranca en segundos). |
| **Coste y autonomía** | Gratuito, pero requiere imágenes pesadas difíciles de mover. | Depende de cuenta/créditos AWS Academy o Free Tier. | **100 % gratuito, local y sin dependencia de terceros.** |
| **Reproducibilidad** | Compleja de replicar exactamente entre el equipo de casa y clase. | Reproducible vía consola o IaC, mayor complejidad inicial. | **Excelente:** un único `docker-compose.yml` levanta toda la infraestructura. |
| **Aislamiento de red** | Excelente en simulación L2/L3 tradicional. | Excelente (VPC, subredes públicas/privadas, Security Groups). | **Muy bueno:** redes bridge personalizadas (`frontend_net` y `backend_net`) que aíslan MySQL del exterior. |
| **Idoneidad para un instituto** | Orientado a laboratorio de redes, no a despliegue real de servicio. | Requiere presupuesto recurrente en la nube para el centro. | **Ideal:** permite desplegar RiberaTIC en cualquier servidor Linux del IES Ribera del Tajo sin coste. |

!!! info "Justificación de Docker"
    Se elige **Docker junto con Docker Compose** porque combina ligereza, coste cero, portabilidad total entre el entorno de desarrollo y un servidor real del instituto, y una segmentación limpia por servicios y redes privadas.

### Esquema de la arquitectura prevista

```text
  [Profesorado / Equipo TIC]                 [Administrador TI]
              │                                       │
         HTTPS (443)                           SSH (clave pública)
              ▼                                       ▼
  ┌───────────────────────────────────────────────────────────────┐
  │       Host GNU/Linux + Firewall UFW (80, 443, SSH, 53 LAN)    │
  │  ┌─────────────────────────────────────────────────────────┐  │
  │  │                Entorno Docker Compose                   │  │
  │  │                                                         │  │
  │  │  ┌───────────────────── frontend_net ─────────────────┐ │  │
  │  │  │  [DNS local (BIND9)]   [Apache + PHP (RiberaTIC)]  │ │  │
  │  │  └──────────────────────────────────┬─────────────────┘ │  │
  │  │          (Apache conectado a ambas  │  redes)           │  │
  │  │  ┌───────────────────── backend_net (internal) ───────┐ │  │
  │  │  │  [MySQL / MariaDB]  (puerto 3306 NO expuesto)      │ │  │
  │  │  └──────────────────────────┬─────────────────────────┘ │  │
  │  │                             ▼                           │  │
  │  │            [Volúmenes persistentes + Backups cron]      │  │
  │  └─────────────────────────────────────────────────────────┘  │
  └───────────────────────────────────────────────────────────────┘
```

## 2.3. Alcance temporal

| Fase | Unidad de Trabajo | Actividades principales | Entregable / Hito |
| :--- | :--- | :--- | :--- |
| **Fase 1** | **UT01 — Planteamiento y análisis (RA1)** | Detección de necesidad real en el IES Ribera del Tajo, caracterización, contexto, DAFO, alcance, requisitos, configuración de MkDocs y GitHub Pages. | Repositorio GitHub, documentación publicada en GitHub Pages y matriz de trazabilidad. |
| **Fase 2** | **UT02 — Diseño de la solución (RA2)** | Modelo entidad-relación y relacional de BD, diseño de red Docker, arquitectura web y plan de seguridad. | Diagramas E-R, arquitectura definitiva y borrador de `docker-compose.yml`. |
| **Fase 3** | **UT03 — Planificación y despliegue base (RA3)** | Planificación en Trello, levantamiento de contenedores (Apache/PHP, MySQL, DNS), configuración de SSH y UFW. | Infraestructura Docker funcional y base de datos cargada con datos de prueba. |
| **Fase 4** | **UT04 — Desarrollo, seguridad y control (RA4)** | Programación de módulos PHP (incidencias, inventario, préstamos, login), activación de HTTPS/SSL, scripts de backup y pruebas. | Aplicación RiberaTIC operativa, pruebas de restauración y registro de incidencias. |
| **Fase 5** | **UT05 — Memoria final y defensa (RA1–RA4)** | Consolidación de resultados, conclusiones, bibliografía y presentación oral. | Memoria web final en GitHub Pages y defensa del proyecto. |

## 2.4. Alcance de recursos y presupuesto

- **Equipo y roles:** En esta fase de caracterización, el proyecto se plantea de forma **individual** por **Alejandro Flox Díaz** (asumiendo los roles de administración de sistemas, bases de datos, web, redes, seguridad y documentación), bajo la supervisión de **María Lidia Amor Pintado**, con una estructura modular preparada para escalar a trabajo colaborativo en grupo en el segundo trimestre.
- **Recursos materiales:** Ordenador personal y equipos del aula de ASIR del IES Ribera del Tajo, Visual Studio Code, Docker, Git, GitHub y navegador web.
- **Presupuesto estimado:**

| Concepto | Fase educativa (ASIR) | Despliegue real en el instituto (estimación anual) |
| :--- | :---: | :---: |
| Licencias de software (Linux, Docker, Apache, PHP, MySQL, Git, MkDocs) | 0 € | 0 € (Software libre / Open Source) |
| Servidor / Hosting (equipo local en clase / servidor local existente o mini-PC en el centro) | 0 € | 0 € (reutilizando servidor del departamento) o ~180 €/año (VPS) |
| Certificado SSL / DNS interno | 0 € | 0 € (Let's Encrypt / DNS local del centro) |
| **Total estimado** | **0 €** | **0 € – 180 €/año** |

## 2.5. Requisitos del sistema

### Requisitos Funcionales (RF)

| ID | Nombre | Descripción | Prioridad |
| :--- | :--- | :--- | :---: |
| **RF-001** | Gestión de incidencias (CRUD) | El sistema permitirá registrar nuevas incidencias indicando aula, equipo, categoría, prioridad y descripción, así como actualizar su estado (*Abierta*, *En proceso*, *Resuelta*) y añadir notas técnicas. | Alta |
| **RF-002** | Búsqueda y filtrado de incidencias | Los usuarios podrán buscar y filtrar incidencias por aula, estado, prioridad, equipo o fecha. | Alta |
| **RF-003** | Gestión de inventario de aulas y equipos | El equipo TIC y el administrador podrán dar de alta, modificar y consultar aulas y equipos con su código de inventario, tipo, ubicación y estado. | Alta |
| **RF-004** | Gestión de préstamos de material | El sistema permitirá registrar préstamos temporales de equipos (portátiles, proyectores, periféricos), controlar la fecha prevista de devolución y marcar la devolución. | Alta |
| **RF-005** | Autenticación y control de roles | El acceso requerirá inicio de sesión con usuario y contraseña, aplicando permisos distintos para **Profesorado**, **Técnico TIC** y **Administrador**. | Alta |
| **RF-006** | Panel resumen de estado | La aplicación mostrará un panel con el resumen de incidencias abiertas, equipos en reparación y préstamos activos mediante consultas PHP a la base de datos. | Media |
| **RF-007** | Servicios de red y administración remota | La infraestructura ofrecerá resolución DNS interna (`riberatic.local`), acceso remoto seguro por SSH con claves y servicio web Apache. | Alta |
| **RF-008** | Copias de seguridad automatizadas | El sistema ejecutará scripts programados para respaldar diariamente la base de datos y facilitar su restauración ante incidencias. | Alta |

### Requisitos No Funcionales (RNF)

| ID | Categoría | Descripción | Prioridad |
| :--- | :--- | :--- | :---: |
| **RNF-001** | Rendimiento | Las páginas principales de consulta e inventario deben cargar en menos de **2 segundos** en red local. | Alta |
| **RNF-002** | Usabilidad | Diseño web **responsive**, cómodo de usar tanto desde ordenadores de aula como desde teléfonos móviles del profesorado. | Alta |
| **RNF-003** | Disponibilidad y respaldo | Backup diario automático de la base de datos con retención mínima de 7 días y almacenamiento en volúmenes persistentes. | Alta |
| **RNF-004** | Seguridad en comunicaciones | Tráfico web cifrado obligatoriamente con **HTTPS/SSL** (redirección HTTP → HTTPS) y acceso SSH únicamente mediante claves públicas. | Alta |
| **RNF-005** | Aislamiento y cortafuegos | Cortafuegos (`ufw`/`iptables`) en el host y redes Docker personalizadas (`frontend_net` / `backend_net`) que impidan el acceso externo al puerto 3306 de MySQL. | Alta |
| **RNF-006** | Portabilidad y seguridad de credenciales | Despliegue completo reproducible con `docker-compose.yml`, contraseñas almacenadas con hash seguro (`password_hash`) y secretos en `.env` excluidos del repositorio Git. | Alta |

### Requisitos de Negocio / Centro (RN)

| ID | Nombre | Descripción |
| :--- | :--- | :--- |
| **RN-001** | Reducción del tiempo de resolución | Disminuir el tiempo en que un equipo de aula permanece averiado gracias a la centralización de avisos y prioridades. |
| **RN-002** | Cumplimiento RGPD / LOPDGDD | Almacenar únicamente los datos identificativos mínimos del personal autorizado, sin recoger datos innecesarios del alumnado, protegiendo accesos y copias de seguridad. |
| **RN-003** | Control patrimonial del centro | Mantener un inventario fiable y un historial de préstamos que evite extravíos de portátiles y material de talleres. |
| **RN-004** | Sostenibilidad económica | Garantizar un coste de licencias de **0 €** basado en software libre y documentación abierta mantenible por el centro. |

## 2.6. Especificación de requisitos por módulos

### ASGBD (Administración de Sistemas Gestores de Bases de Datos)
- Instalación y configuración de **MySQL / MariaDB** en contenedor Docker con volumen persistente y codificación `utf8mb4`.
- Diseño y creación de la estructura relacional de tablas principales: `aulas`, `equipos`, `incidencias`, `prestamos` y `usuarios`, con claves primarias, foráneas e integridad referencial.
- Configuración de seguridad y control de acceso mediante un usuario específico de aplicación con privilegios limitados únicamente a la base de datos `riberatic`.
- Script automático de copias de seguridad (`mysqldump`) con compresión y rotación básica.

### ASO (Administración de Sistemas Operativos)
- Instalación y configuración de sistema operativo **GNU/Linux (Ubuntu Server / Debian)** como host del entorno virtualizado **Docker y Docker Compose**.
- Gestión de usuarios administrativos no-root, grupos, permisos de ficheros y volúmenes persistentes (`chmod`, `chown`).
- Configuración y control de servicios del sistema (Docker, Apache, MySQL, registros de logs y políticas de reinicio automático).
- Scripting en **Bash** programado con `cron` para copias de seguridad y tareas básicas de mantenimiento y comprobación de estado.

### IAW (Implantación de Aplicaciones Web)
- Instalación y configuración del servidor web **Apache** con soporte **PHP 8.x** y VirtualHosts.
- Implantación de la aplicación web **RiberaTIC** en HTML5, CSS3 y PHP a medida (elegida frente a un CMS genérico por su ligereza, ausencia de plugins innecesarios y ajuste exacto al modelo de tickets, inventario y préstamos) con diseño *responsive*.
- Administración de usuarios, sesiones y control de acceso por roles (Profesorado, Técnico TIC y Administrador).
- Acceso seguro a la base de datos MySQL/MariaDB desde PHP mediante **PDO** con sentencias preparadas (*prepared statements*) para prevenir inyección SQL.
- Control de versiones del código y la documentación mediante **Git y GitHub**.

### Servicios de Red e Internet
- Configuración de **OpenSSH** para acceso remoto seguro al servidor anfitrión.
- Configuración de servicio **DNS básico** (resolución interna `riberatic.local` con BIND9/dnsmasq y resolución interna de nombres entre contenedores Docker).
- Configuración de **Apache** como servidor web en puertos estándar HTTP (80 con redirección permanente) y HTTPS (443).

### Seguridad y Alta Disponibilidad
- **Redes Docker personalizadas:** separación en `frontend_net` (servidor web) y `backend_net` (red interna aislada para MySQL, sin exposición del puerto 3306 al exterior).
- **Cortafuegos:** configuración de `ufw`/`iptables` en el servidor host con política restrictiva por defecto (solo puertos 80, 443 y SSH, más puerto 53 TCP/UDP restringido únicamente a la red local del centro para el DNS interno).
- **HTTPS/SSL y acceso seguro:** certificados TLS en Apache y autenticación SSH mediante clave pública/privada deshabilitando acceso directo de `root`.
- **Técnicas criptográficas:** hashing seguro de contraseñas en PHP (`bcrypt`/`Argon2`), cifrado de comunicaciones y gestión de credenciales en `.env` fuera de Git.
- **Análisis básico de amenazas:**

| Amenaza | Impacto | Medida de protección |
| :--- | :--- | :--- |
| Exposición directa de la base de datos | Robo o borrado del inventario y usuarios | Red Docker `backend_net` interna y puerto 3306 cerrado al exterior. |
| Inyección SQL en formularios web | Acceso no autorizado o corrupción de tablas | Consultas parametrizadas mediante PDO en PHP y validación de entradas. |
| Ataques de fuerza bruta sobre SSH o login | Compromiso del servidor o cuentas TIC | SSH solo con claves públicas (sin contraseña ni `root`) y contraseñas robustas con hash. |
| Intercepción de credenciales en la red del centro | Captura de sesiones de profesorado/técnicos | Cifrado obligatorio HTTPS/SSL con redirección automática desde HTTP. |
| Pérdida de datos por fallo de hardware o borrado | Pérdida del historial de incidencias e inventario | Volúmenes persistentes Docker + backup automático diario (`mysqldump`) verificado. |

## 2.7. Matriz de trazabilidad de requisitos

| ID Requisito | Descripción | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **RF-001** | Gestión de incidencias por aula y equipo (CRUD) | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-002** | Búsqueda y filtrado de incidencias | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-003** | Gestión de inventario de aulas y equipos | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-004** | Gestión de préstamos y devoluciones de material | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-005** | Autenticación y control de roles (Profesor/TIC/Admin) | Funcional | ✓ | - | ✓ | - | ✓ | Planificado |
| **RF-006** | Panel resumen de estado con consultas PHP a BD | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-007** | Servicios de red (DNS interno, SSH, Apache) | Funcional | - | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RF-008** | Copias de seguridad automatizadas mediante script | Funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| **RNF-001** | Tiempo de carga < 2 segundos | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-002** | Diseño web *responsive* (móvil y escritorio) | No funcional | - | - | ✓ | - | - | Planificado |
| **RNF-003** | Backup diario automático y volúmenes persistentes | No funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| **RNF-004** | Comunicaciones cifradas (HTTPS/SSL y SSH con claves) | No funcional | - | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RNF-005** | Cortafuegos UFW y aislamiento con redes Docker | No funcional | - | ✓ | - | ✓ | ✓ | Planificado |
| **RNF-006** | Portabilidad Docker Compose, hashes y `.env` seguro | No funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RN-001** | Reducción del tiempo de resolución de averías | Negocio | ✓ | - | ✓ | - | - | Planificado |
| **RN-002** | Cumplimiento RGPD / LOPDGDD | Negocio | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RN-003** | Control patrimonial de equipos y préstamos | Negocio | ✓ | - | ✓ | - | - | Planificado |
| **RN-004** | Sostenibilidad económica con software libre (0 €) | Negocio | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |

**Cobertura verificada:** los **18 requisitos** están cubiertos por al menos un módulo del ciclo (**ASGBD:** 14 · **ASO:** 9 · **IAW:** 15 · **Servicios de Red:** 5 · **Seguridad:** 9).
