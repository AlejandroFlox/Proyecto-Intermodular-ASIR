# 1. Introducción

## 1.1. Título del reto

**RiberaTIC: Infraestructura TI y plataforma web centralizada de gestión de incidencias informáticas, inventario y préstamo de equipos para el IES Ribera del Tajo (Talavera de la Reina).**

## 1.2. Contexto

El **IES Ribera del Tajo** es un centro educativo público situado en la **Calle Templarios, 39 de Talavera de la Reina (Toledo, Castilla-La Mancha)**. Además de ESO y Bachillerato, el centro es un referente comarcal y regional en Formación Profesional de la familia de **Informática y Comunicaciones**, impartiendo los ciclos de **SMR** (Sistemas Microinformáticos y Redes), **ASIR** (Administración de Sistemas Informáticos en Red), **DAM** (Desarrollo de Aplicaciones Multiplataforma) y **DAW** (Desarrollo de Aplicaciones Web).

Debido a su elevado perfil tecnológico, el instituto gestiona diariamente un parque amplio y heterogéneo de recursos: múltiples aulas de informática, puestos de alumnado, proyectores, pizarras digitales, equipamiento de red en talleres y carros de portátiles o periféricos destinados a préstamos temporales entre distintos grupos y turnos.

En el escenario de partida del proyecto, el departamento y la coordinación TIC del centro carecen de una plataforma centralizada propia para coordinar todo este ciclo de trabajo: los avisos de averías se transmiten por canales informales (comentarios en el pasillo, notas en papel o correos electrónicos dispersos), el inventario se mantiene en hojas de cálculo desactualizadas y no existe un control trazable sobre los equipos prestados ni una infraestructura propia administrada con copias de seguridad y seguridad unificada.

## 1.3. Problemática o necesidad

Antes de plantear cualquier solución técnica, se identifican las siguientes necesidades y problemas reales del entorno del centro:

- **Ausencia de trazabilidad en las incidencias:** Cuando un ordenador, proyector o punto de red falla en un aula, no existe un registro único donde consultar si el problema ya fue comunicado, quién está atendiéndolo o cuándo volverá a estar operativo.
- **Pérdida de tiempo lectivo en las aulas:** El profesorado y el alumnado descubren con frecuencia un equipo averiado al comenzar la clase, viéndose obligados a reorganizar puestos o improvisar alternativas.
- **Inventario fragmentado y desactualizado:** La información sobre qué equipos hay en cada aula, su estado (operativo, en reparación, baja) y su historial de averías se encuentra repartida en documentos sueltos sin actualización simultánea.
- **Falta de control en el préstamo de material:** El préstamo de portátiles, adaptadores, cables, switches de prácticas o periféricos se gestiona de forma manual, dificultando saber qué docente o aula tiene cada recurso y cuándo debe devolverse.
- **Imposibilidad de priorizar y analizar fallos recurrentes:** Sin un histórico organizado, resulta muy difícil detectar qué aulas acumulan más averías o qué equipos requieren sustitución prioritaria.
- **Falta de control de acceso y respaldo de la información:** Al depender de archivos locales o comunicaciones dispersas, no se garantiza la integridad, la privacidad ni la recuperación de la información ante un borrado accidental o un fallo del equipo donde se almacena.

## 1.4. Objetivos

### Objetivo general

Diseñar, implantar, asegurar y documentar desde cero una **infraestructura completa de TI virtualizada** y una **plataforma web centralizada (*RiberaTIC*)** que permita al **IES Ribera del Tajo** gestionar de forma ordenada las incidencias informáticas por aula, el inventario de equipos y el préstamo temporal de material, integrando las competencias de los cinco módulos del ciclo de ASIR.

### Objetivos específicos

1. **OE-01 (Infraestructura reproducible):** Desplegar desde cero una infraestructura Linux contenerizada mediante **Docker y Docker Compose**, reproducible en cualquier servidor del centro o aula de prácticas.
2. **OE-02 (Gestión centralizada de incidencias):** Implantar un sistema de tickets por aula y equipo que reduzca a un único punto el registro, asignación, seguimiento (Abierta / En proceso / Resuelta) e historial de averías.
3. **OE-03 (Inventario y préstamos trazables):** Crear un catálogo estructurado de aulas, equipos y material prestable con registro de préstamos, fechas de devolución y estado actualizado en tiempo real.
4. **OE-04 (Control de acceso por roles):** Diferenciar al menos tres perfiles de usuario —**Profesorado**, **Técnico TIC** y **Administrador**— garantizando que cada perfil acceda únicamente a las funciones que le corresponden.
5. **OE-05 (Servicios de red y seguridad por capas):** Configurar acceso remoto seguro mediante **SSH con claves**, resolución DNS, servidor web **Apache sobre HTTPS/SSL**, cortafuegos y aislamiento de la base de datos en una red Docker privada.
6. **OE-06 (Automatización y respaldo):** Desarrollar scripts automatizados en **Bash** que realicen copias de seguridad diarias de la base de datos con retención y procedimiento de restauración probado.

## 1.5. Interesados

| Interesado | Tipo | Relación con el proyecto | Interés | Influencia | Necesidad principal |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Equipo directivo del IES Ribera del Tajo** | Primario | Patrocinador institucional del centro | Alto | Alto | Mejorar el funcionamiento de las aulas técnicas, controlar los activos del centro y cumplir la normativa de protección de datos sin costes de licencias. |
| **Coordinación y equipo técnico TIC** | Primario | Usuarios gestores / Operadores del sistema | Alto | Alto | Centralizar todos los avisos, priorizar averías, mantener actualizado el inventario y llevar el control de préstamos y reparaciones. |
| **Profesorado del centro (especialmente familia Informática)** | Primario | Usuarios solicitantes | Alto | Medio | Reportar incidencias en menos de un minuto desde cualquier equipo o móvil y consultar el estado de sus avisos y material disponible. |
| **Alumno desarrollador (Alejandro Flox Díaz)** | Primario | Responsable técnico del proyecto | Alto | Alto | Diseñar, implantar, asegurar y documentar una solución real que demuestre las competencias de todos los módulos de ASIR. |
| **Tutora de PIMAS y profesorado de ASIR** | Primario | Supervisión y evaluación académica | Alto | Alto | Validar el planteamiento real del entorno cercano, el rigor técnico intermodular y la correcta publicación en GitHub Pages. |
| **Alumnado del instituto** | Secundario | Beneficiarios indirectos | Alto | Bajo | Disponer de ordenadores, proyectores y aulas operativas sin interrupciones durante las clases prácticas. |
| **Consejería de Educación de Castilla-La Mancha** | Secundario | Administración educativa titular | Medio | Alto | Garantizar el buen mantenimiento de las dotaciones informáticas públicas y el cumplimiento del RGPD/LOPDGDD. |

## 1.6. Mapa de interesados

| Nivel de influencia / interés | Interesados | Estrategia de gestión |
| :--- | :--- | :--- |
| **Alta influencia · Alto interés** | Equipo directivo, Coordinación TIC, Alumno desarrollador, Tutora y tribunal ASIR | **Gestionar de cerca:** seguimiento continuo, validación de requisitos, pruebas funcionales y documentación actualizada en cada hito. |
| **Alta influencia · Interés medio** | Consejería de Educación de CLM | **Mantener satisfechos:** garantizar cumplimiento normativo (RGPD/LOPDGDD) y uso de software libre sin coste adicional. |
| **Influencia media/baja · Alto interés** | Profesorado y alumnado del centro | **Mantener informados:** diseñar una interfaz clara, rápida y *responsive* que facilite el alta de incidencias sin fricción. |

## 1.7. Análisis del contexto

- **Contexto institucional y organizativo:** El IES Ribera del Tajo es un instituto público dependiente de la Consejería de Educación, Cultura y Deportes de Castilla-La Mancha. Alberga una comunidad educativa extensa y una oferta consolidada de Formación Profesional Informática (SMR, ASIR, DAM, DAW), lo que genera un uso intensivo diario de equipos, redes y talleres en horarios continuos.
- **Contexto tecnológico:** El centro cuenta con aulas equipadas con ordenadores de sobremesa, red local, dispositivos audiovisuales y portátiles compartidos, pero carece de un portal propio ligero y unificado de gestión de incidencias, inventario y préstamos administrado internamente con infraestructura virtualizada, aislamiento de red y respaldos programados.
- **Contexto del sector educativo:** Los centros de FP de informática están inmersos en procesos de digitalización interna y gestión eficiente de recursos. Muchas soluciones comerciales de *helpdesk* e inventario (ServiceNow, Jira Service Management, Freshservice) implican licencias de pago o una complejidad desproporcionada para un instituto, mientras que una solución propia con software libre resulta ágil, transparente y mantenible por el propio departamento de Informática.
- **Contexto social y geográfico (Talavera de la Reina):** Situado en **Talavera de la Reina** (Toledo, ciudad de referencia del oeste de Castilla-La Mancha con más de 80.000 habitantes), el IES Ribera del Tajo atrae alumnado tanto del núcleo urbano como de numerosos municipios de la comarca (Tierras de Talavera, Sierra de San Vicente y La Jara). Mejorar la disponibilidad de los recursos informáticos repercute directamente en la calidad de la formación técnica de los futuros profesionales TIC de la comarca.

## 1.8. Análisis DAFO

| | **Factores Positivos** | **Factores Negativos** |
| :--- | :--- | :--- |
| **Análisis Interno** | **FORTALEZAS (F)**<br>• **F1.** Conocimiento directo y real de las aulas y necesidades del IES Ribera del Tajo.<br>• **F2.** Departamento de Informática con perfil técnico capacitado para mantener la herramienta.<br>• **F3.** Diseño a medida, ligero y enfocado exactamente a incidencias, inventario y préstamos.<br>• **F4.** Coste cero en licencias gracias al uso exclusivo de software libre (*open source*). | **DEBILIDADES (D)**<br>• **D1.** Inexistencia previa de infraestructura propia dedicada para esta plataforma.<br>• **D2.** Tiempo limitado de la coordinación TIC y del curso académico para desarrollo e implantación.<br>• **D3.** Inventario inicial disperso que requiere una carga y normalización previa.<br>• **D4.** Resistencia inicial al cambio si el formulario no resulta rápido e intuitivo para el profesorado. |
| **Análisis Externo** | **OPORTUNIDADES (O)**<br>• **O1.** Ecosistema maduro de software libre (Linux, Docker, Apache, PHP, MySQL) con gran documentación.<br>• **O2.** Posibilidad de reutilizar hardware existente del centro o un servidor local Linux.<br>• **O3.** Potencial de evolución futura hacia otros departamentos o centros educativos de la comarca.<br>• **O4.** Impulso a la digitalización y sostenibilidad (prolongar la vida útil de equipos mediante mantenimiento preventivo). | **AMENAZAS (A)**<br>• **A1.** Riesgos de ciberseguridad (accesos no autorizados, inyección SQL, fuerza bruta, pérdida de datos).<br>• **A2.** Exigencias legales en protección de datos personales (RGPD / LOPDGDD).<br>• **A3.** Posibles caídas de red o cortes eléctricos en el centro si no existen copias de seguridad.<br>• **A4.** Desactualización futura del software si no se documenta bien el mantenimiento y despliegue. |

!!! tip "Conclusión estratégica del DAFO"
    **RiberaTIC** convierte la principal debilidad (**D1–D3**) en una oportunidad de aprendizaje e implantación real (**O1–O2**), utilizando contenedores Docker y software libre para eliminar costes de licencias (**F4**) e incorporando seguridad por diseño y backups automáticos desde el inicio para neutralizar las amenazas (**A1–A3**). Además, al ser un proyecto concebido para el propio **IES Ribera del Tajo**, su adopción puede validarse directamente con el profesorado y la coordinación TIC del centro.
