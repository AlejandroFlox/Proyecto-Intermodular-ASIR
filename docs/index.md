# RiberaTIC · Proyecto Intermodular (ASIR)

## Portada

| Dato | Información |
| :--- | :--- |
| **Título del proyecto** | **RiberaTIC**: Infraestructura TI y plataforma web de gestión de incidencias informáticas, inventario y préstamo de equipos para el IES Ribera del Tajo |
| **Alumno** | Alejandro Flox Díaz |
| **Ciclo formativo** | CFGS Administración de Sistemas Informáticos en Red (ASIR) |
| **Centro educativo** | IES Ribera del Tajo (Calle Templarios, 39 — Talavera de la Reina, Toledo) |
| **Módulo** | Proyecto Intermodular de ASIR (PIMAS) |
| **Tutora** | María Lidia Amor Pintado |
| **Fecha** | Diciembre de 2026 |
| **Repositorio** | [AlejandroFlox/Proyecto-Intermodular-ASIR](https://github.com/AlejandroFlox/Proyecto-Intermodular-ASIR) |

## Resumen y caracterización del reto

**RiberaTIC** es un proyecto de infraestructura de sistemas y aplicación web diseñado para solucionar un problema cotidiano y real del **IES Ribera del Tajo** (Talavera de la Reina, Toledo), centro público referente en Formación Profesional de Informática en Castilla-La Mancha.

En la actualidad, el instituto cuenta con numerosas aulas de informática, talleres técnicos, proyectores y carros de portátiles compartidos entre distintos grupos y turnos. Sin embargo, los avisos de averías se comunican de forma informal (pasillo, papel o correos sueltos), el inventario de equipos se mantiene en hojas de cálculo dispersas y el préstamo temporal de material carece de un registro centralizado. Esta situación provoca retrasos al inicio de las clases, falta de trazabilidad sobre el estado de las reparaciones y ausencia de una infraestructura propia con seguridad y copias de seguridad automatizadas.

El reto consiste en diseñar e implantar desde cero una **infraestructura completa de TI virtualizada mediante Docker y Docker Compose** sobre **GNU/Linux**, que aloje una **plataforma web sencilla y *responsive*** basada en **Apache, PHP y MySQL/MariaDB**. Desde ella, el profesorado podrá registrar incidencias por aula y equipo, consultar la disponibilidad de material prestable y seguir el estado de cada aviso, mientras el equipo técnico TIC gestionará el inventario, los préstamos y las reparaciones. Todo el sistema integrará las competencias de los cinco módulos de ASIR, incorporando aislamiento en redes Docker privadas, HTTPS/SSL, acceso SSH con claves y backups automáticos diarios.
