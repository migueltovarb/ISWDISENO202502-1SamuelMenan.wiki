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

# 2. Requerimientos No Funcionales (RNF)

Los siguientes requerimientos no funcionales complementan las funcionalidades del sistema y definen condiciones de calidad, seguridad, rendimiento, usabilidad y restricciones técnicas que la Plataforma de Registro de Voluntariado debe cumplir.

---

## 2.1 Rendimiento y Escalabilidad

### RNF 1 — Tiempo de respuesta

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-REN-001 |
| **Título** | Tiempo de respuesta |
| **Descripción** | Las páginas principales del sistema deben cargar en un tiempo máximo de 3 segundos bajo carga normal. |
| **Prioridad** | Alta |
| **Categoría** | No Funcional — Rendimiento |
| **Fuente** | Equipo técnico |
| **Criterios de Aceptación** | - Respuesta ≤ 3 segundos en 90% de las solicitudes. <br> - Pruebas realizadas con 100 usuarios concurrentes. |

---

### RNF 2 — Escalabilidad

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-REN-002 |
| **Título** | Escalabilidad horizontal |
| **Descripción** | La arquitectura debe permitir escalar los servicios sin cambios significativos en el código. |
| **Prioridad** | Media |
| **Categoría** | No Funcional — Escalabilidad |
| **Fuente** | Equipo de arquitectura |
| **Criterios de Aceptación** | - Uso de servicios desacoplados. <br> - Configuración compatible con balanceadores de carga. |

---

## 2.2 Seguridad

### RNF 3 — Cifrado de contraseñas

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-SEG-001 |
| **Título** | Cifrado seguro de credenciales |
| **Descripción** | Todas las contraseñas deben almacenarse utilizando algoritmos de hashing robustos. |
| **Prioridad** | Alta |
| **Categoría** | No Funcional — Seguridad |
| **Fuente** | Política de seguridad ONG |
| **Criterios de Aceptación** | - Uso de BCrypt o equivalente. <br> - No almacenar contraseñas en texto plano. |

---

### RNF 4 — Control de acceso

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-SEG-002 |
| **Título** | Control basado en roles (RBAC) |
| **Descripción** | Accesos y acciones deben estar limitados según el rol del usuario. |
| **Prioridad** | Alta |
| **Categoría** | No Funcional — Seguridad |
| **Fuente** | Administrador ONG |
| **Criterios de Aceptación** | - Voluntarios no pueden editar actividades. <br> - Solo administradores pueden gestionar roles. <br> - Auditoría de acciones críticas. |

---

### RNF 5 — Protección de datos

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-SEG-003 |
| **Título** | Protección de datos sensibles |
| **Descripción** | Los datos personales deben ser manejados siguiendo estándares de protección de información. |
| **Prioridad** | Alta |
| **Categoría** | No Funcional — Seguridad |
| **Fuente** | Normativa de datos |
| **Criterios de Aceptación** | - Comunicación cifrada mediante HTTPS. <br> - Políticas de retención de datos configuradas. |

---

## 2.3 Usabilidad

### RNF 6 — Interfaz intuitiva

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-USA-001 |
| **Título** | Interfaz UI/UX accesible |
| **Descripción** | La plataforma debe ser intuitiva y fácil de usar incluso para personas sin conocimientos técnicos. |
| **Prioridad** | Media |
| **Categoría** | No Funcional — Usabilidad |
| **Fuente** | Voluntarios |
| **Criterios de Aceptación** | - Formularios con validaciones visibles. <br> - Navegación clara entre módulos. <br> - Etiquetas y mensajes comprensibles. |

---

### RNF 7 — Accesibilidad

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-USA-002 |
| **Título** | Cumplimiento básico de accesibilidad |
| **Descripción** | La UI debe cumplir criterios mínimos de accesibilidad para usuarios con dificultades visuales. |
| **Prioridad** | Media |
| **Categoría** | No Funcional — Accesibilidad |
| **Fuente** | Lineamientos ONG |
| **Criterios de Aceptación** | - Contraste adecuado. <br> - Navegación mediante teclado. <br> - Etiquetas ARIA en formularios. |

---

## 2.4 Confiabilidad y Disponibilidad

### RNF 8 — Disponibilidad mínima

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-CON-001 |
| **Título** | Disponibilidad del sistema |
| **Descripción** | El sistema debe estar disponible al menos el 95% del tiempo. |
| **Prioridad** | Alta |
| **Categoría** | No Funcional — Confiabilidad |
| **Fuente** | Dirección ONG |
| **Criterios de Aceptación** | - No más de 1.5 días de caída por mes. <br> - Registro de incidentes. |

---

### RNF 9 — Recuperación ante fallos

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-CON-002 |
| **Título** | Recuperación ante errores |
| **Descripción** | El sistema debe recuperarse en un máximo de 2 minutos después de fallos menores. |
| **Prioridad** | Media |
| **Categoría** | No Funcional — Confiabilidad |
| **Fuente** | Equipo técnico |
| **Criterios de Aceptación** | - Logs detallados disponibles. <br> - Reinicio automático del servicio. |

---

## 2.5 Compatibilidad

### RNF 10 — Navegadores soportados

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-COM-001 |
| **Título** | Compatibilidad con navegadores |
| **Descripción** | La plataforma debe funcionar correctamente en los navegadores modernos. |
| **Prioridad** | Media |
| **Categoría** | No Funcional — Compatibilidad |
| **Fuente** | Lineamientos del proyecto |
| **Criterios de Aceptación** | - Compatibilidad con Chrome, Edge y Firefox. <br> - Responsive en dispositivos móviles. |

---

## 2.6 Mantenibilidad

### RNF 11 — Código mantenible

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-MAN-001 |
| **Título** | Buenas prácticas de desarrollo |
| **Descripción** | El código debe estructurarse siguiendo principios de ingeniería de software. |
| **Prioridad** | Media |
| **Categoría** | No Funcional — Mantenibilidad |
| **Fuente** | Equipo de desarrollo |
| **Criterios de Aceptación** | - Uso de arquitectura por capas. <br> - Documentación de clases y métodos esenciales. <br> - Pruebas unitarias mínimas del 60%. |

---

## 2.7 Restricciones Técnicas

### RNF 12 — Restricción de tecnologías

| Campo | Detalle |
|--------|---------|
| **ID** | VOL-RNF-TEC-001 |
| **Título** | Tecnologías del proyecto |
| **Descripción** | El desarrollo debe realizarse exclusivamente con la pila tecnológica aprobada. |
| **Prioridad** | Alta |
| **Categoría** | No Funcional — Restricción |
| **Fuente** | Arquitectura ONG |
| **Criterios de Aceptación** | - Backend en Java + Spring Boot. <br> - Base de datos MySQL o PostgreSQL. <br> - Frontend con Thymeleaf. |


