# Web Grupos Comunitarios

Este proyecto unifica el **frontend** y **backend** de la aplicación para la gestión de grupos comunitarios.  
Su objetivo es proveer una plataforma general para administrar información de hogares, miembros, raciones y estados de grupos, con posibilidad de expandirse a nuevas funcionalidades.

---

## Contenido del proyecto

- `grupos-web`: frontend general de la aplicación, actualmente enfocado en la actualización de **raciones** y **estados** de los grupos.  
- `grupos-comunitarios-back`: backend con APIs REST, actualmente expone endpoints para **consultar y actualizar estados y raciones**, pero está diseñado para ampliarse a otras funcionalidades.

---

## Estado actual

Por el momento, la aplicación permite:

- Actualización de **raciones diarias** de los grupos.  
- Gestión y visualización de **estados de los grupos**.  
- Backend con APIs REST de solo lectura y actualización de raciones/estados.

---

## Visión futura

El proyecto está pensado para ser ampliado e incluir:

- Gestión completa de **hogares y miembros**.  
- Estadísticas y reportes de asistencia, consumo y distribución de raciones.  
- Integración con módulos de **notificaciones y alertas**.  
- Nuevas APIs para soportar funcionalidades adicionales de la aplicación web.  
- Mejora de seguridad, autenticación y control de accesos.

---

## Estructura de carpetas

```text
web-grupos-comunitarios/
├─ grupos-web/                # Frontend del sistema
├─ grupos-comunitarios-back/  # Backend con APIs
└─ grupos-web.code-workspace  # Workspace de VS Code
