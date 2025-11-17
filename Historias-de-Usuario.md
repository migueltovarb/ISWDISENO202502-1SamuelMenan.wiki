# HISTORIAS DE USUARIO  
**Plataforma de Registro y Gestión de Voluntariado**  
**Versión:** 1.0  
**Fecha:** 1 de noviembre de 2025  

Este documento describe las historias de usuario necesarias para el desarrollo de la plataforma, organizadas por módulos, prioridades y esfuerzo estimado.

---

## 2.1 Gestión de Usuarios

### US-001 — Registro de voluntarios

**ID:** US-001  
**Como:** Nuevo voluntario  
**Quiero:** Registrarme en la plataforma  
**Para:** Acceder a las actividades y recibir notificaciones  

**Criterios de aceptación**
- Formulario con campos obligatorios validados  
- Validación de correo único  
- Confirmación por email antes de activar la cuenta  
- Mensaje de bienvenida después de activar la cuenta  
- Redirección automática al dashboard del voluntario  

**Story Points:** 8  
**Prioridad:** Alta  

---

### US-002 — Inicio de sesión

**ID:** US-002  
**Como:** Usuario registrado  
**Quiero:** Iniciar sesión con mis credenciales  
**Para:** Acceder a mis funciones según mi rol  

**Criterios de aceptación**
- Validación de email y contraseña  
- Mensaje de error si las credenciales no coinciden  
- Bloqueo temporal tras 3 intentos fallidos  
- Sesión activa por tiempo limitado  
- Redirección al panel correspondiente según rol  

**Story Points:** 5  
**Prioridad:** Alta  

---

### US-003 — Edición de perfil

**ID:** US-003  
**Como:** Voluntario  
**Quiero:** Editar mi información personal  
**Para:** Mantener mis datos actualizados y mejorar mis postulaciones  

**Criterios de aceptación**
- Edición de nombre, teléfono, dirección, habilidades  
- Subida de fotografía opcional  
- Validación de formato de teléfono  
- Confirmación al guardar cambios  

**Story Points:** 5  
**Prioridad:** Media  

---

## 2.2 Gestión de Actividades

### US-004 — Crear actividad

**ID:** US-004  
**Como:** Coordinador de voluntariado  
**Quiero:** Crear nuevas actividades  
**Para:** Convocar voluntarios y gestionar eventos  

**Criterios de aceptación**
- Formulario con nombre, fecha, lugar, cupos y descripción  
- Validación de fecha futura  
- Confirmación de actividad creada  
- Notificación automática a los voluntarios  

**Story Points:** 8  
**Prioridad:** Alta  

---

### US-005 — Inscribirme a actividades

**ID:** US-005  
**Como:** Voluntario  
**Quiero:** Inscribirme a una actividad disponible  
**Para:** Participar en eventos según mi disponibilidad  

**Criterios de aceptación**
- Validar cupos disponibles  
- Aviso si no quedan cupos  
- Confirmación de inscripción  
- Notificación por email  

**Story Points:** 8  
**Prioridad:** Alta  

---

### US-006 — Asignación manual

**ID:** US-006  
**Como:** Coordinador  
**Quiero:** Asignar voluntarios manualmente  
**Para:** Garantizar participación en eventos críticos  

**Criterios de aceptación**
- Listado de voluntarios disponibles  
- Validación de cupos  
- Notificación al voluntario asignado  

**Story Points:** 5  
**Prioridad:** Media  

---

## 2.3 Historial y Seguimiento

### US-007 — Registrar asistencia

**ID:** US-007  
**Como:** Coordinador  
**Quiero:** Marcar la asistencia de los voluntarios  
**Para:** Registrar correctamente su participación  

**Criterios de aceptación**
- Lista de inscritos por actividad  
- Botón para marcar presencia  
- Registro de fecha y horas  
- Actualización en el historial del usuario  

**Story Points:** 5  
**Prioridad:** Alta  

---

### US-008 — Ver mi historial

**ID:** US-008  
**Como:** Voluntario  
**Quiero:** Ver mi historial de actividades  
**Para:** Conocer mis horas acumuladas y contribución  

**Criterios de aceptación**
- Listado filtrable por fecha y actividad  
- Visualización de horas totales  
- Opción para exportar PDF  

**Story Points:** 8  
**Prioridad:** Media  

---

## 2.4 Notificaciones

### US-009 — Recibir notificaciones de nuevas actividades

**ID:** US-009  
**Como:** Voluntario  
**Quiero:** Recibir notificaciones cuando se cree una actividad  
**Para:** Enterarme oportunamente y poder inscribirme  

**Criterios de aceptación**
- Notificación por email  
- Mensaje con fecha, lugar y cupos  
- Envío automático al crear actividad  

**Story Points:** 3  
**Prioridad:** Alta  

---

## 2.5 Certificados

### US-010 — Generar certificado

**ID:** US-010  
**Como:** Voluntario  
**Quiero:** Generar un certificado de participación  
**Para:** Acreditar mis horas y actividades cumplidas  

**Criterios de aceptación**
- Certificado en PDF descargable  
- Incluye nombre, horas, fechas, actividades  
- Firma digital y sello de la ONG  

**Story Points:** 8  
**Prioridad:** Alta  

---
