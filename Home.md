<html>
<body>
<!--StartFragment--><h1 data-start="219" data-end="261">Plataforma de Registro de Voluntariado</h1>
<p data-start="262" data-end="364"><strong data-start="262" data-end="283">Wiki del Proyecto</strong><br data-start="283" data-end="286">
<strong data-start="286" data-end="298">Versión:</strong> 1.0<br data-start="302" data-end="305">
<strong data-start="305" data-end="316">Estado:</strong> Borrador<br data-start="325" data-end="328">
<strong data-start="328" data-end="338">Fecha:</strong> 16 de noviembre de 2025</p>
<hr data-start="366" data-end="369">
<h2 data-start="371" data-end="404">1. Visión General del Proyecto</h2>
<p data-start="406" data-end="746">La Plataforma de Registro de Voluntariado es un sistema diseñado para digitalizar y optimizar la gestión de voluntarios dentro de una organización no gubernamental (ONG). Permite registrar voluntarios, gestionar actividades, dar seguimiento a participaciones y generar certificados oficiales mediante una interfaz web basada en Spring Boot.</p>
<p data-start="748" data-end="930">El objetivo central es automatizar los procesos administrativos y mejorar la comunicación entre la ONG y los voluntarios, ofreciendo herramientas modernas, seguras y fáciles de usar.</p>
<hr data-start="932" data-end="935">
<h2 data-start="937" data-end="964">2. Objetivos Principales</h2>
<h3 data-start="966" data-end="994">2.1 Objetivos Operativos</h3>
<ul data-start="995" data-end="1326">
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
<li data-start="1260" data-end="1326">
<p data-start="1262" data-end="1326">Generar certificados PDF basados en la participación registrada.</p>
</li>
</ul>
<h3 data-start="1328" data-end="1361">2.2 Objetivos Administrativos</h3>
<ul data-start="1362" data-end="1603">
<li data-start="1362" data-end="1422">
<p data-start="1364" data-end="1422">Centralizar la información de voluntarios y actividades.</p>
</li>
<li data-start="1423" data-end="1487">
<p data-start="1425" data-end="1487">Facilitar procesos de asignación y validación de asistencia.</p>
</li>
<li data-start="1488" data-end="1543">
<p data-start="1490" data-end="1543">Permitir la generación de reportes administrativos.</p>
</li>
<li data-start="1544" data-end="1603">
<p data-start="1546" data-end="1603">Garantizar escalabilidad mediante arquitectura por capas.</p>
</li>
</ul>
<hr data-start="1605" data-end="1608">
<h2 data-start="1610" data-end="1649">3. Características y Funcionalidades</h2>
<h3 data-start="1651" data-end="1675">3.1 Para Voluntarios</h3>
<ul data-start="1676" data-end="1956">
<li data-start="1676" data-end="1749">
<p data-start="1678" data-end="1749">Registro y perfil con datos personales, habilidades y disponibilidad.</p>
</li>
<li data-start="1750" data-end="1791">
<p data-start="1752" data-end="1791">Consulta del catálogo de actividades.</p>
</li>
<li data-start="1792" data-end="1834">
<p data-start="1794" data-end="1834">Inscripción a actividades disponibles.</p>
</li>
<li data-start="1835" data-end="1877">
<p data-start="1837" data-end="1877">Notificaciones por correo electrónico.</p>
</li>
<li data-start="1878" data-end="1918">
<p data-start="1880" data-end="1918">Historial completo de participación.</p>
</li>
<li data-start="1919" data-end="1956">
<p data-start="1921" data-end="1956">Descarga de certificados oficiales.</p>
</li>
</ul>
<h3 data-start="1958" data-end="1986">3.2 Para Administradores</h3>
<ul data-start="1987" data-end="2228">
<li data-start="1987" data-end="2038">
<p data-start="1989" data-end="2038">Creación, edición y eliminación de actividades.</p>
</li>
<li data-start="2039" data-end="2081">
<p data-start="2041" data-end="2081">Gestión de cupos, fechas y requisitos.</p>
</li>
<li data-start="2082" data-end="2132">
<p data-start="2084" data-end="2132">Asignación manual o automática de voluntarios.</p>
</li>
<li data-start="2133" data-end="2173">
<p data-start="2135" data-end="2173">Registro y validación de asistencia.</p>
</li>
<li data-start="2174" data-end="2201">
<p data-start="2176" data-end="2201">Generación de reportes.</p>
</li>
<li data-start="2202" data-end="2228">
<p data-start="2204" data-end="2228">Emisión de certificados.</p>
</li>
</ul>
<hr data-start="2230" data-end="2233">
<h2 data-start="2235" data-end="2265">4. Arquitectura del Sistema</h2>
<p data-start="2267" data-end="2356">El sistema utiliza una arquitectura por capas para asegurar modularidad y mantenibilidad.</p>
<h3 data-start="2358" data-end="2387">4.1 Capas Arquitectónicas</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Capa | Responsabilidad | Tecnologías
-- | -- | --
Presentación | Formularios, vistas, paneles administrativos, componentes UI | Spring MVC, Thymeleaf, HTML5, CSS
Servicios | Lógica del negocio, validaciones, asignaciones, notificaciones | Spring Boot, Spring Mail
Persistencia | Gestión de entidades, consultas, acceso a datos | Spring Data JPA, Hibernate, MySQL/PostgreSQL
Infraestructura | Seguridad, despliegue, entorno, comunicación | Spring Security, Docker, HTTPS

</div></div>
<hr data-start="2907" data-end="2910">
<h2 data-start="2912" data-end="2937">5. Módulos del Sistema</h2>
<h3 data-start="2939" data-end="2969">5.1 Gestión de Voluntarios</h3>
<ul data-start="2970" data-end="3059">
<li data-start="2970" data-end="2999">
<p data-start="2972" data-end="2999">Registro y autenticación.</p>
</li>
<li data-start="3000" data-end="3022">
<p data-start="3002" data-end="3022">Edición de perfil.</p>
</li>
<li data-start="3023" data-end="3059">
<p data-start="3025" data-end="3059">Roles: voluntario y administrador.</p>
</li>
</ul>
<h3 data-start="3061" data-end="3091">5.2 Gestión de Actividades</h3>
<ul data-start="3092" data-end="3197">
<li data-start="3092" data-end="3130">
<p data-start="3094" data-end="3130">Creación y edición de actividades.</p>
</li>
<li data-start="3131" data-end="3176">
<p data-start="3133" data-end="3176">Definición de cupos, fechas y requisitos.</p>
</li>
<li data-start="3177" data-end="3197">
<p data-start="3179" data-end="3197">Control de estado.</p>
</li>
</ul>
<h3 data-start="3199" data-end="3231">5.3 Inscripción y Asignación</h3>
<ul data-start="3232" data-end="3326">
<li data-start="3232" data-end="3268">
<p data-start="3234" data-end="3268">Inscripción automática o manual.</p>
</li>
<li data-start="3269" data-end="3301">
<p data-start="3271" data-end="3301">Aprobación de participantes.</p>
</li>
<li data-start="3302" data-end="3326">
<p data-start="3304" data-end="3326">Control de asistencia.</p>
</li>
</ul>
<h3 data-start="3328" data-end="3362">5.4 Historial de Participación</h3>
<ul data-start="3363" data-end="3461">
<li data-start="3363" data-end="3403">
<p data-start="3365" data-end="3403">Registro de actividades completadas.</p>
</li>
<li data-start="3404" data-end="3436">
<p data-start="3406" data-end="3436">Cálculo de horas acumuladas.</p>
</li>
<li data-start="3437" data-end="3461">
<p data-start="3439" data-end="3461">Historial descargable.</p>
</li>
</ul>
<h3 data-start="3463" data-end="3485">5.5 Notificaciones</h3>
<ul data-start="3486" data-end="3581">
<li data-start="3486" data-end="3509">
<p data-start="3488" data-end="3509">Nuevas actividades.</p>
</li>
<li data-start="3510" data-end="3553">
<p data-start="3512" data-end="3553">Cambios, cancelaciones y recordatorios.</p>
</li>
<li data-start="3554" data-end="3581">
<p data-start="3556" data-end="3581">Certificados disponibles.</p>
</li>
</ul>
<h3 data-start="3583" data-end="3603">5.6 Certificados</h3>
<ul data-start="3604" data-end="3694">
<li data-start="3604" data-end="3626">
<p data-start="3606" data-end="3626">Generación en PDF.</p>
</li>
<li data-start="3627" data-end="3663">
<p data-start="3629" data-end="3663">Información basada en historial.</p>
</li>
<li data-start="3664" data-end="3694">
<p data-start="3666" data-end="3694">Sello o firma institucional.</p>
</li>
</ul>
<hr data-start="3696" data-end="3699">
<h2 data-start="3701" data-end="3727">6. Alcance del Proyecto</h2>
<h3 data-start="3729" data-end="3744">6.1 Incluye</h3>
<ul data-start="3745" data-end="3889">
<li data-start="3745" data-end="3773">
<p data-start="3747" data-end="3773">Aplicación web completa.</p>
</li>
<li data-start="3774" data-end="3802">
<p data-start="3776" data-end="3802">Registro de voluntarios.</p>
</li>
<li data-start="3803" data-end="3830">
<p data-start="3805" data-end="3830">Gestión de actividades.</p>
</li>
<li data-start="3831" data-end="3861">
<p data-start="3833" data-end="3861">Notificaciones por correo.</p>
</li>
<li data-start="3862" data-end="3889">
<p data-start="3864" data-end="3889">Historial y certificados.</p>
</li>
</ul>
<h3 data-start="3891" data-end="3909">6.2 No Incluye</h3>
<ul data-start="3910" data-end="4015">
<li data-start="3910" data-end="3938">
<p data-start="3912" data-end="3938">Aplicación móvil nativa.</p>
</li>
<li data-start="3939" data-end="3966">
<p data-start="3941" data-end="3966">Notificaciones por SMS.</p>
</li>
<li data-start="3967" data-end="3989">
<p data-start="3969" data-end="3989">Pasarelas de pago.</p>
</li>
<li data-start="3990" data-end="4015">
<p data-start="3992" data-end="4015">Integraciones externas.</p>
</li>
</ul>
<hr data-start="4017" data-end="4020">
<h2 data-start="4022" data-end="4050">7. Tecnologías a Utilizar</h2>
<ul data-start="4051" data-end="4172">
<li data-start="4051" data-end="4063">
<p data-start="4053" data-end="4063">Java 17+</p>
</li>
<li data-start="4064" data-end="4079">
<p data-start="4066" data-end="4079">Spring Boot</p>
</li>
<li data-start="4080" data-end="4099">
<p data-start="4082" data-end="4099">Spring Data JPA</p>
</li>
<li data-start="4100" data-end="4119">
<p data-start="4102" data-end="4119">Spring Security</p>
</li>
<li data-start="4120" data-end="4135">
<p data-start="4122" data-end="4135">Spring Mail</p>
</li>
<li data-start="4136" data-end="4149">
<p data-start="4138" data-end="4149">Thymeleaf</p>
</li>
<li data-start="4150" data-end="4172">
<p data-start="4152" data-end="4172">MySQL o PostgreSQL</p></li></ul><!--EndFragment-->
</body>
</html>