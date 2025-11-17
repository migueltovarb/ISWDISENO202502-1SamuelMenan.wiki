<html>
<body>
<!--StartFragment--><h1 data-start="178" data-end="220">Plataforma de Registro de Voluntariado</h1>
<p data-start="221" data-end="323"><strong data-start="221" data-end="242">Wiki del Proyecto</strong><br data-start="242" data-end="245">
<strong data-start="245" data-end="257">Versión:</strong> 1.0<br data-start="261" data-end="264">
<strong data-start="264" data-end="275">Estado:</strong> Borrador<br data-start="284" data-end="287">
<strong data-start="287" data-end="297">Fecha:</strong> 16 de noviembre de 2025</p>
<hr data-start="325" data-end="328">
<h2 data-start="330" data-end="363">1. Visión General del Proyecto</h2>
<p data-start="365" data-end="712">La Plataforma de Registro de Voluntariado es un sistema diseñado para digitalizar y optimizar la gestión de voluntarios dentro de una organización no gubernamental (ONG). Permite registrar voluntarios, gestionar actividades, dar seguimiento a participaciones y generar certificados oficiales mediante una interfaz web desarrollada con Spring Boot.</p>
<p data-start="714" data-end="896">El objetivo central es automatizar los procesos administrativos y mejorar la comunicación entre la ONG y los voluntarios, ofreciendo herramientas modernas, seguras y fáciles de usar.</p>
<hr data-start="898" data-end="901">
<h2 data-start="903" data-end="930">2. Objetivos Principales</h2>
<h3 data-start="932" data-end="960">2.1 Objetivos Operativos</h3>
<ul data-start="961" data-end="1303">
<li data-start="961" data-end="1024">
<p data-start="963" data-end="1024">Registrar voluntarios digitalmente con validación de datos.</p>
</li>
<li data-start="1025" data-end="1081">
<p data-start="1027" data-end="1081">Administrar actividades, cupos, fechas y requisitos.</p>
</li>
<li data-start="1082" data-end="1145">
<p data-start="1084" data-end="1145">Realizar seguimiento de participaciones y horas acumuladas.</p>
</li>
<li data-start="1146" data-end="1225">
<p data-start="1148" data-end="1225">Enviar notificaciones automáticas sobre nuevas actividades o recordatorios.</p>
</li>
<li data-start="1226" data-end="1303">
<p data-start="1228" data-end="1303">Generar certificados en formato PDF basados en la participación registrada.</p>
</li>
</ul>
<h3 data-start="1305" data-end="1338">2.2 Objetivos Administrativos</h3>
<ul data-start="1339" data-end="1622">
<li data-start="1339" data-end="1399">
<p data-start="1341" data-end="1399">Centralizar la información de voluntarios y actividades.</p>
</li>
<li data-start="1400" data-end="1468">
<p data-start="1402" data-end="1468">Facilitar los procesos de asignación y validación de asistencia.</p>
</li>
<li data-start="1469" data-end="1547">
<p data-start="1471" data-end="1547">Permitir la generación de reportes administrativos y estadísticas básicas.</p>
</li>
<li data-start="1548" data-end="1622">
<p data-start="1550" data-end="1622">Asegurar escalabilidad y mantenibilidad mediante arquitectura por capas.</p>
</li>
</ul>
<hr data-start="1624" data-end="1627">
<h2 data-start="1629" data-end="1674">3. Características y Funcionalidades Clave</h2>
<h3 data-start="1676" data-end="1700">3.1 Para Voluntarios</h3>
<ul data-start="1701" data-end="2013">
<li data-start="1701" data-end="1774">
<p data-start="1703" data-end="1774">Registro y perfil con datos personales, habilidades y disponibilidad.</p>
</li>
<li data-start="1775" data-end="1816">
<p data-start="1777" data-end="1816">Consulta del catálogo de actividades.</p>
</li>
<li data-start="1817" data-end="1860">
<p data-start="1819" data-end="1860">Inscripción en actividades disponibles.</p>
</li>
<li data-start="1861" data-end="1913">
<p data-start="1863" data-end="1913">Notificaciones por correo electrónico o sistema.</p>
</li>
<li data-start="1914" data-end="1954">
<p data-start="1916" data-end="1954">Historial completo de participación.</p>
</li>
<li data-start="1955" data-end="2013">
<p data-start="1957" data-end="2013">Descarga de certificados oficiales generados por la ONG.</p>
</li>
</ul>
<h3 data-start="2015" data-end="2043">3.2 Para Administradores</h3>
<ul data-start="2044" data-end="2324">
<li data-start="2044" data-end="2095">
<p data-start="2046" data-end="2095">Creación, edición y eliminación de actividades.</p>
</li>
<li data-start="2096" data-end="2147">
<p data-start="2098" data-end="2147">Gestión de cupos, fechas, lugares y requisitos.</p>
</li>
<li data-start="2148" data-end="2198">
<p data-start="2150" data-end="2198">Asignación manual o automática de voluntarios.</p>
</li>
<li data-start="2199" data-end="2239">
<p data-start="2201" data-end="2239">Registro y validación de asistencia.</p>
</li>
<li data-start="2240" data-end="2287">
<p data-start="2242" data-end="2287">Generación de reportes sobre participación.</p>
</li>
<li data-start="2288" data-end="2324">
<p data-start="2290" data-end="2324">Emisión de certificados oficiales.</p>
</li>
</ul>
<hr data-start="2326" data-end="2329">
<h2 data-start="2331" data-end="2361">4. Arquitectura del Sistema</h2>
<p data-start="2363" data-end="2524">El sistema utiliza una arquitectura basada en capas para garantizar modularidad, mantenibilidad y escalabilidad. Se implementará utilizando Java con Spring Boot.</p>
<h3 data-start="2526" data-end="2555">4.1 Capas Arquitectónicas</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Capa | Responsabilidad | Tecnologías
-- | -- | --
Presentación | Formularios, vistas, paneles administrativos, componentes UI. | Spring MVC, Thymeleaf, HTML5, CSS
Servicios | Lógica del negocio, validaciones, asignaciones, notificaciones. | Spring Boot, Spring Mail
Persistencia | Gestión de entidades, consultas, acceso a datos. | Spring Data JPA, Hibernate, MySQL/PostgreSQL
Infraestructura | Seguridad, despliegue, entorno, comunicación. | Spring Security, Docker, HTTPS

</div></div>
<hr data-start="3079" data-end="3082">
<h2 data-start="3084" data-end="3109">5. Módulos del Sistema</h2>
<h3 data-start="3111" data-end="3141">5.1 Gestión de Voluntarios</h3>
<ul data-start="3142" data-end="3231">
<li data-start="3142" data-end="3171">
<p data-start="3144" data-end="3171">Registro y autenticación.</p>
</li>
<li data-start="3172" data-end="3194">
<p data-start="3174" data-end="3194">Edición de perfil.</p>
</li>
<li data-start="3195" data-end="3231">
<p data-start="3197" data-end="3231">Roles: voluntario y administrador.</p>
</li>
</ul>
<h3 data-start="3233" data-end="3263">5.2 Gestión de Actividades</h3>
<ul data-start="3264" data-end="3381">
<li data-start="3264" data-end="3302">
<p data-start="3266" data-end="3302">Creación y edición de actividades.</p>
</li>
<li data-start="3303" data-end="3345">
<p data-start="3305" data-end="3345">Gestión de cupos, fechas y requisitos.</p>
</li>
<li data-start="3346" data-end="3381">
<p data-start="3348" data-end="3381">Control de estado de actividades.</p>
</li>
</ul>
<h3 data-start="3383" data-end="3415">5.3 Inscripción y Asignación</h3>
<ul data-start="3416" data-end="3510">
<li data-start="3416" data-end="3452">
<p data-start="3418" data-end="3452">Inscripción automática o manual.</p>
</li>
<li data-start="3453" data-end="3485">
<p data-start="3455" data-end="3485">Aprobación de participantes.</p>
</li>
<li data-start="3486" data-end="3510">
<p data-start="3488" data-end="3510">Control de asistencia.</p>
</li>
</ul>
<h3 data-start="3512" data-end="3546">5.4 Historial de Participación</h3>
<ul data-start="3547" data-end="3645">
<li data-start="3547" data-end="3587">
<p data-start="3549" data-end="3587">Registro de actividades completadas.</p>
</li>
<li data-start="3588" data-end="3620">
<p data-start="3590" data-end="3620">Cálculo de horas acumuladas.</p>
</li>
<li data-start="3621" data-end="3645">
<p data-start="3623" data-end="3645">Historial descargable.</p>
</li>
</ul>
<h3 data-start="3647" data-end="3669">5.5 Notificaciones</h3>
<ul data-start="3670" data-end="3776">
<li data-start="3670" data-end="3693">
<p data-start="3672" data-end="3693">Nuevas actividades.</p>
</li>
<li data-start="3694" data-end="3737">
<p data-start="3696" data-end="3737">Cambios, cancelaciones o recordatorios.</p>
</li>
<li data-start="3738" data-end="3776">
<p data-start="3740" data-end="3776">Notificación de certificados listos.</p>
</li>
</ul>
<h3 data-start="3778" data-end="3798">5.6 Certificados</h3>
<ul data-start="3799" data-end="3899">
<li data-start="3799" data-end="3821">
<p data-start="3801" data-end="3821">Generación en PDF.</p>
</li>
<li data-start="3822" data-end="3860">
<p data-start="3824" data-end="3860">Datos automáticos según historial.</p>
</li>
<li data-start="3861" data-end="3899">
<p data-start="3863" data-end="3899">Firma digital o sello institucional.</p>
</li>
</ul>
<hr data-start="3901" data-end="3904">
<h2 data-start="3906" data-end="3932">6. Alcance del Proyecto</h2>
<h3 data-start="3934" data-end="3949">6.1 Incluye</h3>
<ul data-start="3950" data-end="4092">
<li data-start="3950" data-end="3975">
<p data-start="3952" data-end="3975">Sistema web completo.</p>
</li>
<li data-start="3976" data-end="4004">
<p data-start="3978" data-end="4004">Registro de voluntarios.</p>
</li>
<li data-start="4005" data-end="4032">
<p data-start="4007" data-end="4032">Gestión de actividades.</p>
</li>
<li data-start="4033" data-end="4063">
<p data-start="4035" data-end="4063">Notificaciones por correo.</p>
</li>
<li data-start="4064" data-end="4092">
<p data-start="4066" data-end="4092">Historial y certificación.</p>
</li>
</ul>
<h3 data-start="4094" data-end="4130">6.2 No Incluye (en esta versión)</h3>
<ul data-start="4131" data-end="4247">
<li data-start="4131" data-end="4159">
<p data-start="4133" data-end="4159">Aplicación móvil nativa.</p>
</li>
<li data-start="4160" data-end="4187">
<p data-start="4162" data-end="4187">Notificaciones por SMS.</p>
</li>
<li data-start="4188" data-end="4210">
<p data-start="4190" data-end="4210">Pasarelas de pago.</p>
</li>
<li data-start="4211" data-end="4247">
<p data-start="4213" data-end="4247">Integración con sistemas externos.</p>
</li>
</ul>
<hr data-start="4249" data-end="4252">
<h2 data-start="4254" data-end="4282">7. Tecnologías a Utilizar</h2>
<ul data-start="4283" data-end="4414">
<li data-start="4283" data-end="4305">
<p data-start="4285" data-end="4305">Java 17 o superior</p>
</li>
<li data-start="4306" data-end="4321">
<p data-start="4308" data-end="4321">Spring Boot</p>
</li>
<li data-start="4322" data-end="4341">
<p data-start="4324" data-end="4341">Spring Data JPA</p>
</li>
<li data-start="4342" data-end="4361">
<p data-start="4344" data-end="4361">Spring Security</p>
</li>
<li data-start="4362" data-end="4377">
<p data-start="4364" data-end="4377">Spring Mail</p>
</li>
<li data-start="4378" data-end="4391">
<p data-start="4380" data-end="4391">Thymeleaf</p>
</li>
<li data-start="4392" data-end="4414">
<p data-start="4394" data-end="4414">MySQL o PostgreSQL</p></li></ul><!--EndFragment-->
</body>
</html>