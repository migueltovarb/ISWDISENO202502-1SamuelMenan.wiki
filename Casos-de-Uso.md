# CASOS DE USO  
**PLATAFORMA DE REGISTRO DE VOLUNTARIADO**  
**Versión:** 1.0  
**Fecha:** 17 de noviembre de 2025  
**Estado:** Aprobado  

Este documento describe los casos de uso para el desarrollo de la Plataforma de Registro de Voluntariado, detallando las interacciones entre los actores (Voluntario y Administrador) y el sistema.

## Casos de Uso Fundamentales

- **UC-001** Autenticar Usuario  
- **UC-002** Registrar Voluntario  
- **UC-003** Ver y Unirse a Actividad  
- **UC-004** Gestionar Actividades (Administrador)  
- **UC-005** Generar Certificado de Participación  


---

# CASO DE USO: Autenticar Usuario

| Campo | Descripción |
|-------|-------------|
| **ID** | UC-001 |
| **Nombre** | Autenticar Usuario |
| **Actores** | Voluntario, Administrador |
| **Descripción** | Permite el ingreso seguro al sistema mediante credenciales válidas. |
| **Precondiciones** | Usuario registrado; conexión a internet; sistema disponible. |
| **Postcondiciones** | Usuario autenticado con sesión activa; log de acceso registrado. |

### Flujo Principal:
1. El usuario accede a la página de login.  
2. El sistema muestra el formulario de autenticación.  
3. El usuario ingresa correo y contraseña.  
4. El sistema valida el formato de los datos.  
5. El sistema verifica credenciales en la base de datos.  
6. El sistema valida si la cuenta está activa.  
7. El sistema genera sesión y token de autenticación.  
8. El sistema redirige al panel correspondiente según rol.  
9. El usuario ingresa al dashboard.

### Flujos Alternativos:
**4a. Formato inválido:**  
4a.1 El sistema muestra mensaje de error.  
4a.2 El usuario corrige los datos.  
4a.3 Vuelve al paso 4.

**5a. Credenciales incorrectas:**  
5a.1 El sistema incrementa contador de intentos fallidos.  
5a.2 Muestra mensaje "Credenciales incorrectas".  
5a.3 Si intentos < 3, vuelve al paso 3.  
5a.4 Si intentos = 3, bloquea la cuenta por 15 minutos.

**6a. Cuenta inactiva:**  
6a.1 Muestra mensaje "Cuenta desactivada".  
6a.2 Ofrece contactar al administrador.


---

# CASO DE USO: Registrar Voluntario

| Campo | Descripción |
|-------|-------------|
| **ID** | UC-002 |
| **Nombre** | Registrar Voluntario |
| **Actores** | Voluntario |
| **Descripción** | Permite la creación de un perfil de voluntario con datos personales y habilidades. |
| **Precondiciones** | El usuario no debe estar registrado. |
| **Postcondiciones** | Cuenta creada; correo de confirmación enviado. |

### Flujo Principal:
1. El usuario accede a la página de registro.  
2. Ingresa datos personales obligatorios.  
3. El sistema valida formato y campos requeridos.  
4. El sistema verifica si el correo ya existe.  
5. El sistema crea la cuenta.  
6. Se envía correo de confirmación.  
7. El usuario queda registrado.

### Flujos Alternativos:
**3a. Datos incompletos o inválidos:**  
El sistema muestra mensaje y regresa al paso 2.

**4a. Correo existente:**  
El sistema muestra "Correo ya registrado".


---

# CASO DE USO: Ver y Unirse a Actividad

| Campo | Descripción |
|-------|-------------|
| **ID** | UC-003 |
| **Nombre** | Ver y Unirse a Actividad |
| **Actores** | Voluntario |
| **Descripción** | Permite consultar el catálogo de actividades y unirse si hay cupo disponible. |
| **Precondiciones** | Voluntario autenticado. |
| **Postcondiciones** | Inscripción registrada en la actividad seleccionada. |

### Flujo Principal:
1. El voluntario abre la sección de actividades.  
2. El sistema muestra listado con cupos disponibles.  
3. El voluntario selecciona una actividad.  
4. El sistema muestra detalles completos.  
5. El voluntario confirma la inscripción.  
6. El sistema valida cupos.  
7. Registra la inscripción.  
8. Envía correo de confirmación.

### Flujos Alternativos:
**6a. Actividad sin cupos:**  
El sistema muestra "Actividad llena".

**5a. Voluntario ya inscrito:**  
El sistema muestra "Ya estás inscrito".


---

# CASO DE USO: Gestionar Actividades (Administrador)

| Campo | Descripción |
|-------|-------------|
| **ID** | UC-004 |
| **Nombre** | Gestionar Actividades |
| **Actores** | Administrador |
| **Descripción** | Permite crear, editar, eliminar y gestionar actividades. |
| **Precondiciones** | Administrador autenticado. |
| **Postcondiciones** | Actividades actualizadas en el sistema. |

### Flujo Principal:
1. El administrador accede al panel de actividades.  
2. Selecciona "Crear nueva actividad".  
3. Ingresa datos: nombre, fecha, cupos, descripción.  
4. El sistema valida datos.  
5. El sistema registra la actividad.  
6. El administrador puede editar o eliminar actividades existentes.  

### Flujos Alternativos:
**4a. Datos incompletos:**  
El sistema muestra error y vuelve al paso 3.

**6a. Eliminación con voluntarios inscritos:**  
El sistema solicita confirmación adicional.


---

# CASO DE USO: Generar Certificado de Participación

| Campo | Descripción |
|-------|-------------|
| **ID** | UC-005 |
| **Nombre** | Generar Certificado |
| **Actores** | Voluntario, Administrador |
| **Descripción** | Genera un certificado oficial en PDF basado en el historial del voluntario. |
| **Precondiciones** | Actividad completada y registrada. |
| **Postcondiciones** | Certificado generado y descargable. |

### Flujo Principal:
1. El voluntario accede a su historial.  
2. Selecciona una actividad completada.  
3. El sistema valida que tenga registro de participación.  
4. El sistema genera el PDF con datos oficiales.  
5. El voluntario descarga el certificado.  

### Flujos Alternativos:
**3a. Actividad sin registro válido:**  
El sistema muestra "No hay participación registrada".
