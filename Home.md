<html>
<body>
<!--StartFragment--><h1 data-start="200" data-end="242">Plataforma de Registro de Voluntariado</h1>
<p data-start="243" data-end="345"><strong data-start="243" data-end="264">Wiki del Proyecto</strong><br data-start="264" data-end="267">
<strong data-start="267" data-end="279">Versión:</strong> 1.0<br data-start="283" data-end="286">
<strong data-start="286" data-end="297">Estado:</strong> Borrador<br data-start="306" data-end="309">
<strong data-start="309" data-end="319">Fecha:</strong> 16 de noviembre de 2025</p>
<hr data-start="347" data-end="350">
<h2 data-start="352" data-end="387">1. Visión General del Proyecto</h2>
<p data-start="389" data-end="742">La Plataforma de Registro de Voluntariado es un sistema diseñado para digitalizar y optimizar la gestión de voluntarios dentro de una organización no gubernamental (ONG). Permite registrar voluntarios, gestionar actividades, dar seguimiento a participaciones y generar certificados oficiales, todo mediante una interfaz web desarrollada con Spring Boot.</p>
<p data-start="744" data-end="926">El objetivo central es automatizar los procesos administrativos y mejorar la comunicación entre la ONG y los voluntarios, ofreciendo herramientas modernas, seguras y fáciles de usar.</p>
<hr data-start="928" data-end="931">
<h2 data-start="933" data-end="962">2. Objetivos Principales</h2>
<h3 data-start="964" data-end="994">2.1 Objetivos Operativos</h3>
<ul data-start="995" data-end="1339">
<li data-start="995" data-end="1058">
<p data-start="997" data-end="1058">Registrar voluntarios digitalmente con validación de datos.</p>
</li>
<li data-start="1059" data-end="1115">
<p data-start="1061" data-end="1115">Administrar actividades, cupos, fechas y requisitos.</p>
</li>
<li data-start="1116" data-end="1179">
<p data-start="1118" data-end="1179">Realizar seguimiento de participaciones y horas acumuladas.</p>
</li>
<li data-start="1180" data-end="1259">
<p data-start="1182" data-end="1259">Enviar notificaciones automáticas sobre nuevas actividades o recordatorios.</p>
</li>
<li data-start="1260" data-end="1339">
<p data-start="1262" data-end="1339">Generar certificados en formato PDF basados en la participación registrada.</p>
</li>
</ul>
<h3 data-start="1341" data-end="1376">2.2 Objetivos Administrativos</h3>
<ul data-start="1377" data-end="1660">
<li data-start="1377" data-end="1437">
<p data-start="1379" data-end="1437">Centralizar la información de voluntarios y actividades.</p>
</li>
<li data-start="1438" data-end="1506">
<p data-start="1440" data-end="1506">Facilitar los procesos de asignación y validación de asistencia.</p>
</li>
<li data-start="1507" data-end="1585">
<p data-start="1509" data-end="1585">Permitir la generación de reportes administrativos y estadísticas básicas.</p>
</li>
<li data-start="1586" data-end="1660">
<p data-start="1588" data-end="1660">Asegurar escalabilidad y mantenibilidad mediante arquitectura por capas.</p>
</li>
</ul>
<hr data-start="1662" data-end="1665">
<h2 data-start="1667" data-end="1714">3. Características y Funcionalidades Clave</h2>
<h3 data-start="1716" data-end="1742">3.1 Para Voluntarios</h3>
<ul data-start="1743" data-end="2053">
<li data-start="1743" data-end="1816">
<p data-start="1745" data-end="1816">Registro y perfil con datos personales, habilidades y disponibilidad.</p>
</li>
<li data-start="1817" data-end="1858">
<p data-start="1819" data-end="1858">Consulta del catálogo de actividades.</p>
</li>
<li data-start="1859" data-end="1902">
<p data-start="1861" data-end="1902">Inscripción en actividades disponibles.</p>
</li>
<li data-start="1903" data-end="1955">
<p data-start="1905" data-end="1955">Notificaciones por correo electrónico o sistema.</p>
</li>
<li data-start="1956" data-end="1996">
<p data-start="1958" data-end="1996">Historial completo de participación.</p>
</li>
<li data-start="1997" data-end="2053">
<p data-start="1999" data-end="2053">Descargar certificados oficiales generados por la ONG.</p>
</li>
</ul>
<h3 data-start="2055" data-end="2085">3.2 Para Administradores</h3>
<ul data-start="2086" data-end="2356">
<li data-start="2086" data-end="2137">
<p data-start="2088" data-end="2137">Creación, edición y eliminación de actividades.</p>
</li>
<li data-start="2138" data-end="2189">
<p data-start="2140" data-end="2189">Gestión de cupos, fechas, lugares y requisitos.</p>
</li>
<li data-start="2190" data-end="2240">
<p data-start="2192" data-end="2240">Asignación manual o automática de voluntarios.</p>
</li>
<li data-start="2241" data-end="2281">
<p data-start="2243" data-end="2281">Registro y validación de asistencia.</p>
</li>
<li data-start="2282" data-end="2329">
<p data-start="2284" data-end="2329">Generación de reportes sobre participación.</p>
</li>
<li data-start="2330" data-end="2356">
<p data-start="2332" data-end="2356">Emisión de certificados.</p>
</li>
</ul>
<hr data-start="2358" data-end="2361">
<h2 data-start="2363" data-end="2395">4. Arquitectura del Sistema</h2>
<p data-start="2397" data-end="2558">El sistema utiliza una arquitectura basada en capas para garantizar modularidad, mantenibilidad y escalabilidad. Se implementará utilizando Java con Spring Boot.</p>
<h3 data-start="2560" data-end="2591">4.1 Capas Arquitectónicas</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Capa | Responsabilidad | Tecnologías
-- | -- | --
Presentación | Formularios, vistas, paneles administrativos, componentes UI. | Spring MVC, Thymeleaf, HTML5, CSS
Servicios | Lógica del negocio, validaciones, asignaciones, notificaciones. | Spring Boot, Spring Mail
Persistencia | Gestión de entidades, consultas, acceso a datos. | Spring Data JPA, Hibernate, MySQL/PostgreSQL
Infraestructura | Seguridad, despliegue, entorno, comunicación. | Spring Security, Docker, HTTPS

</div></div>
<hr data-start="3115" data-end="3118">
<h2 data-start="3120" data-end="3147">5. Módulos del Sistema</h2>
<h3 data-start="3149" data-end="3181">5.1 Gestión de Voluntarios</h3>
<ul data-start="3182" data-end="3271">
<li data-start="3182" data-end="3211">
<p data-start="3184" data-end="3211">Registro y autenticación.</p>
</li>
<li data-start="3212" data-end="3234">
<p data-start="3214" data-end="3234">Edición de perfil.</p>
</li>
<li data-start="3235" data-end="3271">
<p data-start="3237" data-end="3271">Roles: voluntario y administrador.</p>
</li>
</ul>
<h3 data-start="3273" data-end="3305">5.2 Gestión de Actividades</h3>
<ul data-start="3306" data-end="3423">
<li data-start="3306" data-end="3344">
<p data-start="3308" data-end="3344">Creación y edición de actividades.</p>
</li>
<li data-start="3345" data-end="3387">
<p data-start="3347" data-end="3387">Gestión de cupos, fechas y requisitos.</p>
</li>
<li data-start="3388" data-end="3423">
<p data-start="3390" data-end="3423">Control de estado de actividades.</p>
</li>
</ul>
<h3 data-start="3425" data-end="3459">5.3 Inscripción y Asignación</h3>
<ul data-start="3460" data-end="3554">
<li data-start="3460" data-end="3496">
<p data-start="3462" data-end="3496">Inscripción automática o manual.</p>
</li>
<li data-start="3497" data-end="3529">
<p data-start="3499" data-end="3529">Aprobación de participantes.</p>
</li>
<li data-start="3530" data-end="3554">
<p data-start="3532" data-end="3554">Control de asistencia.</p>
</li>
</ul>
<h3 data-start="3556" data-end="3592">5.4 Historial de Participación</h3>
<ul data-start="3593" data-end="3691">
<li data-start="3593" data-end="3633">
<p data-start="3595" data-end="3633">Registro de actividades completadas.</p>
</li>
<li data-start="3634" data-end="3666">
<p data-start="3636" data-end="3666">Cálculo de horas acumuladas.</p>
</li>
<li data-start="3667" data-end="3691">
<p data-start="3669" data-end="3691">Historial descargable.</p>
</li>
</ul>
<h3 data-start="3693" data-end="3717">5.5 Notificaciones</h3>
<ul data-start="3718" data-end="3824">
<li data-start="3718" data-end="3741">
<p data-start="3720" data-end="3741">Nuevas actividades.</p>
</li>
<li data-start="3742" data-end="3785">
<p data-start="3744" data-end="3785">Cambios, cancelaciones o recordatorios.</p>
</li>
<li data-start="3786" data-end="3824">
<p data-start="3788" data-end="3824">Notificación de certificados listos.</p>
</li>
</ul>
<h3 data-start="3826" data-end="3848">5.6 Certificados</h3>
<ul data-start="3849" data-end="3949">
<li data-start="3849" data-end="3871">
<p data-start="3851" data-end="3871">Generación en PDF.</p>
</li>
<li data-start="3872" data-end="3910">
<p data-start="3874" data-end="3910">Datos automáticos según historial.</p>
</li>
<li data-start="3911" data-end="3949">
<p data-start="3913" data-end="3949">Firma digital o sello institucional.</p>
</li>
</ul>
<hr data-start="3951" data-end="3954">
<h2 data-start="3956" data-end="3984">6. Alcance del Proyecto</h2>
<h3 data-start="3986" data-end="4003">6.1 Incluye</h3>
<ul data-start="4004" data-end="4146">
<li data-start="4004" data-end="4029">
<p data-start="4006" data-end="4029">Sistema web completo.</p>
</li>
<li data-start="4030" data-end="4058">
<p data-start="4032" data-end="4058">Registro de voluntarios.</p>
</li>
<li data-start="4059" data-end="4086">
<p data-start="4061" data-end="4086">Gestión de actividades.</p>
</li>
<li data-start="4087" data-end="4117">
<p data-start="4089" data-end="4117">Notificaciones por correo.</p>
</li>
<li data-start="4118" data-end="4146">
<p data-start="4120" data-end="4146">Historial y certificación.</p>
</li>
</ul>
<h3 data-start="4148" data-end="4186">6.2 No Incluye (en esta versión)</h3>
<ul data-start="4187" data-end="4303">
<li data-start="4187" data-end="4215">
<p data-start="4189" data-end="4215">Aplicación móvil nativa.</p>
</li>
<li data-start="4216" data-end="4243">
<p data-start="4218" data-end="4243">Notificaciones por SMS.</p>
</li>
<li data-start="4244" data-end="4266">
<p data-start="4246" data-end="4266">Pasarelas de pago.</p>
</li>
<li data-start="4267" data-end="4303">
<p data-start="4269" data-end="4303">Integración con sistemas externos.</p>
</li>
</ul>
<hr data-start="4305" data-end="4308">
<h2 data-start="4310" data-end="4340">7. Tecnologías a Utilizar</h2>
<ul data-start="4342" data-end="4511">
<li data-start="4342" data-end="4364">
<p data-start="4344" data-end="4364">Java 17 o superior</p>
</li>
<li data-start="4365" data-end="4380">
<p data-start="4367" data-end="4380">Spring Boot</p>
</li>
<li data-start="4381" data-end="4400">
<p data-start="4383" data-end="4400">Spring Data JPA</p>
</li>
<li data-start="4401" data-end="4420">
<p data-start="4403" data-end="4420">Spring Security</p>
</li>
<li data-start="4421" data-end="4436">
<p data-start="4423" data-end="4436">Spring Mail</p>
</li>
<li data-start="4437" data-end="4450">
<p data-start="4439" data-end="4450">Thymeleaf</p>
</li>
<li data-start="4451" data-end="4473">
<p data-start="4453" data-end="4473">MySQL o PostgreSQL</p>
</li>
<li data-start="4474" data-end="4511">
</li>
</ul>
<hr data-start="4513" data-end="4516">

</html>