# ESPECIFICACIÓN DE REQUERIMIENTOS  
**Plataforma de Registro de Voluntariado**  
**Versión:** 1.0  
**Fecha:** 1 de noviembre de 2025  

---

## Resumen  
Este documento describe los requerimientos funcionales y no funcionales para el desarrollo de la Plataforma de Registro de Voluntariado para una ONG. La especificación sigue el estándar IEEE 830 para la definición de requisitos de software y cubre el alcance funcional, restricciones técnicas, criterios de aceptación y métricas de calidad necesarias para el diseño e implementación del sistema.

---

# 1.1 Gestión de Usuarios y Roles

## RF 1 — Registro de voluntarios

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-USU-001 |
| **Título** | Registro de voluntarios |
| **Descripción** | El sistema debe permitir a nuevos voluntarios registrarse proporcionando datos personales y validando duplicidad. |
| **Prioridad** | Alta |
| **Categoría** | Funcional |
| **Fuente** | Coordinadores ONG |
| **Criterios de Aceptación** | - Validación de formato de correo. <br> - Contraseña mínima 8 caracteres con mayúscula y número. <br> - Campos obligatorios: nombre, apellido, email, teléfono, contraseña. <br> - Mensaje si el email ya existe. <br> - Envío de correo de confirmación. |

---

## RF 2 — Autenticación de usuarios

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-USU-002 |
| **Título** | Autenticación de usuarios |
| **Descripción** | Permite iniciar sesión a voluntarios, coordinadores y administradores con credenciales válidas. |
| **Prioridad** | Alta |
| **Categoría** | Funcional |
| **Fuente** | Administrador ONG |
| **Criterios de Aceptación** | - Validar email y contraseña. <br> - Mensaje “Credenciales inválidas” si falla. <br> - Bloqueo temporal tras 3 intentos. <br> - Sesión activa durante 30 minutos de inactividad. |

---

## RF 3 — Gestión de roles

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-USU-003 |
| **Título** | Gestión de roles |
| **Descripción** | Permite asignar roles a los usuarios registrados. |
| **Prioridad** | Media |
| **Categoría** | Funcional |
| **Fuente** | Administrador ONG |
| **Criterios de Aceptación** | - Solo administradores pueden modificar roles. <br> - Todo usuario debe tener un rol asignado. <br> - Mensaje de confirmación al actualizar. |

---

# 1.2 Gestión de Actividades

## RF 4 — Creación de actividades

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-ACT-001 |
| **Título** | Creación de actividades |
| **Descripción** | Permite crear nuevas actividades de voluntariado. |
| **Prioridad** | Alta |
| **Categoría** | Funcional |
| **Fuente** | Coordinadores ONG |
| **Criterios de Aceptación** | - Campos obligatorios: nombre, descripción, fecha, ubicación, cupos. <br> - Validación de fecha futura. <br> - Confirmación en pantalla. <br> - Notificar a los voluntarios. |

---

## RF 5 — Inscripción de voluntarios

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-ACT-002 |
| **Título** | Inscripción a actividades |
| **Descripción** | Permite que los voluntarios se inscriban a actividades disponibles. |
| **Prioridad** | Alta |
| **Categoría** | Funcional |
| **Fuente** | Voluntarios |
| **Criterios de Aceptación** | - Validar cupos. <br> - Confirmación de inscripción. <br> - Mensaje si no hay cupos. <br> - Notificación por email. |

---

## RF 6 — Asignación manual de voluntarios

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-ACT-003 |
| **Título** | Asignación manual |
| **Descripción** | Coordinadores pueden asignar voluntarios manualmente a una actividad. |
| **Prioridad** | Media |
| **Categoría** | Funcional |
| **Fuente** | Coordinadores ONG |
| **Criterios de Aceptación** | - Solo coordinadores y administradores pueden asignar. <br> - Validar cupos. <br> - Notificar al voluntario. |

---

# 1.3 Seguimiento e Historial

## RF 7 — Registro de participación

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-HIS-001 |
| **Título** | Registro de asistencia |
| **Descripción** | Registro automático de asistencia cuando el coordinador marca presencia. |
| **Prioridad** | Alta |
| **Categoría** | Funcional |
| **Fuente** | ONG |
| **Criterios de Aceptación** | - Marcar presencia desde lista. <br> - Guardar fecha, actividad y horas. <br> - Visible para el voluntario. |

---

## RF 8 — Consulta del historial

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-HIS-002 |
| **Título** | Historial de voluntariado |
| **Descripción** | Permite consultar el historial completo de actividades realizadas. |
| **Prioridad** | Media |
| **Categoría** | Funcional |
| **Fuente** | Voluntarios |
| **Criterios de Aceptación** | - Filtros por año, tipo o estado. <br> - Mostrar horas totales. <br> - Exportar en PDF. |

---

# 1.4 Notificaciones

## RF 9 — Notificación de nuevas actividades

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-NOT-001 |
| **Título** | Aviso de nueva actividad |
| **Descripción** | Envía notificaciones automáticas cuando se crea una actividad. |
| **Prioridad** | Alta |
| **Categoría** | Funcional |
| **Fuente** | ONG |
| **Criterios de Aceptación** | - Notificación por email. <br> - Incluir nombre, fecha y enlace. <br> - Envío inmediato. |

---

## RF 10 — Recordatorios

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-NOT-002 |
| **Título** | Recordatorio de actividad |
| **Descripción** | Envía recordatorios automáticos antes de un evento. |
| **Prioridad** | Media |
| **Categoría** | Funcional |
| **Fuente** | ONG |
| **Criterios de Aceptación** | - Enviar 24 horas antes. <br> - Permitir desactivar. <br> - Registrar envío. |

---

# 1.5 Certificados

## RF 11 — Generación de certificados

| Campo | Detalle |
|-------|---------|
| **ID** | VOL-RF-CER-001 |
| **Título** | Certificados de participación |
| **Descripción** | Generación de certificados en PDF basados en historial. |
| **Prioridad** | Alta |
| **Categoría** | Funcional |
| **Fuente** | Voluntarios / ONG |
| **Criterios de Aceptación** | - Incluir nombre, horas y actividades. <br> - Firma digital. <br> - Descargar PDF. <br> - Fecha automática. |

