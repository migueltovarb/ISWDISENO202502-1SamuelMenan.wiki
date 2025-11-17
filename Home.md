# Plataforma de Registro de Voluntariado
**Wiki del Proyecto**  
**Versión:** 1.0  
**Estado:** Borrador  
**Fecha:** 16 de noviembre de 2025  

---

## 1. Visión General del Proyecto

La Plataforma de Registro de Voluntariado es un sistema diseñado para digitalizar y optimizar la gestión de voluntarios dentro de una organización no gubernamental (ONG). Permite registrar voluntarios, gestionar actividades, dar seguimiento a participaciones y generar certificados oficiales mediante una interfaz web basada en Spring Boot.

El objetivo central es automatizar los procesos administrativos y mejorar la comunicación entre la ONG y los voluntarios, ofreciendo herramientas modernas, seguras y fáciles de usar.

---

## 2. Objetivos Principales

### 2.1 Objetivos Operativos
- Registrar voluntarios digitalmente con validación de datos.  
- Administrar actividades, cupos, fechas y requisitos.  
- Realizar seguimiento de participaciones y horas acumuladas.  
- Enviar notificaciones automáticas sobre nuevas actividades o recordatorios.  
- Generar certificados PDF basados en la participación registrada.

### 2.2 Objetivos Administrativos
- Centralizar la información de voluntarios y actividades.  
- Facilitar procesos de asignación y validación de asistencia.  
- Permitir la generación de reportes administrativos.  
- Garantizar escalabilidad mediante arquitectura por capas.

---

## 3. Características y Funcionalidades

### 3.1 Para Voluntarios
- Registro y perfil con datos personales, habilidades y disponibilidad.  
- Consulta del catálogo de actividades.  
- Inscripción a actividades disponibles.  
- Notificaciones por correo electrónico.  
- Historial completo de participación.  
- Descarga de certificados oficiales.

### 3.2 Para Administradores
- Creación, edición y eliminación de actividades.  
- Gestión de cupos, fechas y requisitos.  
- Asignación manual o automática de voluntarios.  
- Registro y validación de asistencia.  
- Generación de reportes.  
- Emisión de certificados.

---

## 4. Arquitectura del Sistema

El sistema utiliza una arquitectura por capas para asegurar modularidad y mantenibilidad.

### 4.1 Capas Arquitectónicas

| Capa          | Responsabilidad                                                         | Tecnologías                                   |
|---------------|-------------------------------------------------------------------------|-----------------------------------------------|
| Presentación  | Formularios, vistas, paneles administrativos, componentes UI            | Spring MVC, Thymeleaf, HTML5, CSS             |
| Servicios     | Lógica del negocio, validaciones, asignaciones, notificaciones          | Spring Boot, Spring Mail                      |
| Persistencia  | Gestión de entidades, consultas, acceso a datos                         | Spring Data JPA, Hibernate, MySQL/PostgreSQL  |
| Infraestructura | Seguridad, despliegue, entorno, comunicación                          | Spring Security, Docker, HTTPS                |

---

## 5. Módulos del Sistema

### 5.1 Gestión de Voluntarios
- Registro y autenticación.  
- Edición de perfil.  
- Roles: voluntario y administrador.

### 5.2 Gestión de Actividades
- Creación y edición de actividades.  
- Definición de cupos, fechas y requisitos.  
- Control de estado.

### 5.3 Inscripción y Asignación
- Inscripción automática o manual.  
- Aprobación de participantes.  
- Control de asistencia.

### 5.4 Historial de Participación
- Registro de actividades completadas.  
- Cálculo de horas acumuladas.  
- Historial descargable.

### 5.5 Notificaciones
- Nuevas actividades.  
- Cambios, cancelaciones y recordatorios.  
- Certificados disponibles.

### 5.6 Certificados
- Generación en PDF.  
- Información basada en historial.  
- Sello o firma institucional.

---

## 6. Alcance del Proyecto

### 6.1 Incluye
- Aplicación web completa.  
- Registro de voluntarios.  
- Gestión de actividades.  
- Notificaciones por correo.  
- Historial y certificados.

### 6.2 No Incluye
- Aplicación móvil nativa.  
- Notificaciones por SMS.  
- Pasarelas de pago.  
- Integraciones externas.

---

## 7. Tecnologías a Utilizar
- Java 17+  
- Spring Boot  
- Spring Data JPA  
- Spring Security  
- Spring Mail  
- Thymeleaf  
- MySQL o PostgreSQL  

