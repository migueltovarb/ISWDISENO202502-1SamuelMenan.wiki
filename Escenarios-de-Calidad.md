# Escenarios de Calidad

---

### **EC01 — Disponibilidad**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC01 |
| **Calidad**        | Disponibilidad |
| **Versión**        | 1.0 |
| **Fuente**         | Usuario o sistema externo |
| **Estímulo**       | Intento de acceso durante mantenimiento o caída |
| **Artefacto**      | Servidor de aplicación |
| **Ambiente**       | Operación normal o mantenimiento programado |
| **Respuesta**      | Mostrar mensaje de mantenimiento y restaurar servicio automáticamente |
| **Medida**         | 99.5% de disponibilidad mensual |

---

### **EC02 — Seguridad**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC02 |
| **Calidad**        | Seguridad |
| **Versión**        | 1.0 |
| **Fuente**         | Usuario o atacante |
| **Estímulo**       | Intento de autenticación o acceso a información sensible |
| **Artefacto**      | Módulo de autenticación |
| **Ambiente**       | Operación normal |
| **Respuesta**      | Encriptar credenciales, validar token JWT, bloquear intentos sospechosos |
| **Medida**         | 100% de autenticaciones bajo HTTPS y token válido |

---

### **EC03 — Rendimiento**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC03 |
| **Calidad**        | Rendimiento |
| **Versión**        | 1.0 |
| **Fuente**         | Voluntario o administrador |
| **Estímulo**       | Consulta de actividades o historial |
| **Artefacto**      | API de actividades e historial |
| **Ambiente**       | Operación normal con carga promedio |
| **Respuesta**      | Procesar la petición rápidamente |
| **Medida**         | Tiempo de respuesta < 2s en 95% de solicitudes |

---

### **EC04 — Usabilidad**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC04 |
| **Calidad**        | Usabilidad |
| **Versión**        | 1.0 |
| **Fuente**         | Usuario final |
| **Estímulo**       | Uso desde distintos dispositivos |
| **Artefacto**      | Interfaz web |
| **Ambiente**       | Operación normal |
| **Respuesta**      | Adaptar la interfaz mediante diseño responsive |
| **Medida**         | Puntuación ≥ 80 en pruebas de usabilidad |

---

### **EC05 — Escalabilidad**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC05 |
| **Calidad**        | Escalabilidad |
| **Versión**        | 1.0 |
| **Fuente**         | Administrador o aumento de tráfico |
| **Estímulo**       | Crecimiento de voluntarios registrados |
| **Artefacto**      | Servidor y base de datos |
| **Ambiente**       | Alta concurrencia |
| **Respuesta**      | Mantener rendimiento estable |
| **Medida**         | Soportar 10× usuarios sin degradación mayor al 10% |

---

### **EC06 — Confiabilidad**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC06 |
| **Calidad**        | Confiabilidad |
| **Versión**        | 1.0 |
| **Fuente**         | Fallo del sistema |
| **Estímulo**       | Interrupción eléctrica o reinicio |
| **Artefacto**      | Base de datos |
| **Ambiente**       | Falla o reinicio |
| **Respuesta**      | Recuperar datos y continuar operación |
| **Medida**         | 100% de información recuperada |

---

### **EC07 — Notificaciones**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC07 |
| **Calidad**        | Notificaciones |
| **Versión**        | 1.0 |
| **Fuente**         | Sistema |
| **Estímulo**       | Nueva actividad, cambio, cancelación o certificado |
| **Artefacto**      | Módulo de notificaciones |
| **Ambiente**       | Operación normal |
| **Respuesta**      | Enviar correo automático |
| **Medida**         | 100% enviados en menos de 1 minuto |

---

### **EC08 — Trazabilidad**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC08 |
| **Calidad**        | Trazabilidad |
| **Versión**        | 1.0 |
| **Fuente**         | Usuario o sistema |
| **Estímulo**       | Ejecución de operación crítica |
| **Artefacto**      | Módulo de logs |
| **Ambiente**       | Operación normal |
| **Respuesta**      | Registrar acción con timestamp y usuario |
| **Medida**         | 100% de acciones críticas registradas |

---

### **EC09 — Mantenibilidad**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC09 |
| **Calidad**        | Mantenibilidad |
| **Versión**        | 1.0 |
| **Fuente**         | Equipo técnico |
| **Estímulo**       | Solicitud de actualización o refactor |
| **Artefacto**      | Código fuente |
| **Ambiente**       | Mantenimiento |
| **Respuesta**      | Aplicar cambios sin afectar módulos independientes |
| **Medida**         | Cambios aplicados sin romper funcionalidades |

---

### **EC10 — Compatibilidad**

| Campo               | Descripción |
|--------------------|-------------|
| **ID**             | EC10 |
| **Calidad**        | Compatibilidad |
| **Versión**        | 1.0 |
| **Fuente**         | Sistema externo |
| **Estímulo**       | Integración con API (correo, firmas, servicios externos) |
| **Artefacto**      | API de integración |
| **Ambiente**       | Operación normal |
| **Respuesta**      | Permitir comunicación estable entre sistemas |
| **Medida**         | 100% de pruebas de integración superadas |
