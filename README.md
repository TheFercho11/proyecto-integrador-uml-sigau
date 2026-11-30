# SIGAU – Sistema Integral de Gestión de Atención Universitaria

## Descripción
Sistema que centraliza solicitudes de atención estudiantil, asigna responsables, administra citas, conserva historial, notifica cambios y genera reportes para la toma de decisiones.

## Objetivo y alcance
Diseñar y modelar una solución UML para gestionar solicitudes, citas, atención, usuarios, roles, notificaciones y reportes. Fuera de alcance: implementación completa del software, integración real con sistemas académicos y app móvil nativa.

## Integrantes y roles laborales
| Integrante | Rol |
|---|---|
| ALVARADO MEJÍA, WILLIAM ALBERTO | Analista de Sistemas y Requisitos |
| ALAS MINERO, LUIS FERNANDO | Arquitecto de Software y Modelador UML |
| LÓPEZ CRUZ, MARCELO DANIEL | Analista de Procesos e Interacciones |
| PORTILLO RAMOS, GERSON ELIAZAR | Diseñador de Datos y Persistencia |
| RODRÍGUEZ DELGADO, SAMUEL GILBERTO | Scrum Master y Coordinador |
| ALAS MINERO LUIS FERNANDO | Responsable de Calidad, Integración y Documentación |

## Herramientas
- StarUML 
- GitHub
- SQLServer 22 / modelo relacional
- Scrum

## Índice
- [Análisis](01-analisis/)
- [Modelo UML](02-modelo-uml/)
- [Persistencia](03-persistencia/)
- [Scrum](04-scrum/)
- [Validación](05-validacion/)
- [Video](06-video/)
- [Presentación](07-presentacion/)


## Modelo de datos
Modelo relacional coherente con el diagrama de clases: estudiante, solicitud, categoría, cita, historial, notificación, usuario, rol y permiso. Relaciones muchos a muchos resueltas con `usuario_rol` y `rol_permiso`.

## Scrum
Se documentan Product Backlog, Sprint Backlogs, incrementos, seguimiento y retrospectiva en `04-scrum/`.

## Video
Enlace/ruta: `06-video/solucion-2-minutos.mp4`

## Conclusiones
La solución mejora trazabilidad, control de citas, seguridad por roles y generación de reportes.
