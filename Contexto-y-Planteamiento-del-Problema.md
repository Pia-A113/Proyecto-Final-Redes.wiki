## Introduccion
SurConnect IT Solutions es una empresa que ofrece servicios de externalización de TI en toda Sudamérica, incluyendo desarrollo de software, operaciones de ciberseguridad, servicios en la nube e infraestructura de centros de datos. Debido al continuo crecimiento de la empresa y a las crecientes demandas operativas, la organización requiere una infraestructura de red segura, escalable y gestionada de forma eficiente, capaz de dar soporte a aproximadamente 9000 empleados, considerando un crecimiento proyectado del 30 % en los próximos cinco años.

Actualmente, la organización enfrenta varias limitaciones de infraestructura, como la falta de segmentación de red, la ausencia de autenticación centralizada, el acceso a Internet sin restricciones, métodos de administración remota inseguros y la ausencia de un portal web corporativo centralizado. Estos problemas exponen a la empresa a vulnerabilidades de seguridad, una gestión ineficiente de los recursos y riesgos operativos.


***
## Pregunta de Hipotesis
¿Cómo puede una arquitectura de red empresarial segmentada que utilice VLSM/FLSM mejorar la comunicación, la seguridad, la escalabilidad y la gestión de servicios entre máquinas virtuales y dispositivos físicos dentro de SurConnect IT Solutions?

***
## Hipotesis
Si se implementa una arquitectura de red empresarial segmentada que utilice subredes VLSM/FLSM y servicios distribuidos entre máquinas virtuales y dispositivos físicos, SurConnect IT Solutions logrará una mejor comunicación entre los servicios, una mayor seguridad de la red, una gestión eficiente de los recursos y una infraestructura escalable capaz de soportar el futuro crecimiento de la organización.


***
## Planteamiento del Problema
SurConnect IT Solutions opera actualmente con una infraestructura de red que no cumple con los estándares modernos de seguridad, escalabilidad y gestión empresarial. A medida que la organización crece y aumenta su complejidad operativa, el gerente de TI ha identificado varias deficiencias críticas.

1. **Falta de segmentación de red:** La infraestructura existente se basa en un diseño de red plano sin una separación adecuada de las zonas de seguridad. No existe distinción entre dispositivos de usuario, servidores internos o servicios accesibles externamente. Esta falta de segmentación aumenta el riesgo de acceso no autorizado, movimiento lateral durante ataques y exposición de sistemas internos críticos. En una arquitectura empresarial segura, las redes deben dividirse en zonas como LAN, red interna de servidores y DMZ, gestionadas mediante un sistema centralizado de control de acceso.

2. **Ausencia de control de acceso centralizado entre Zonas:** No existe un dispositivo de seguridad de red dedicado que aplique reglas de tráfico entre las diferentes partes de la infraestructura. Como resultado, la comunicación entre usuarios y servidores no se rige por políticas de seguridad estructuradas. Esto impide que la organización aplique el principio de mínimo privilegio y limita su capacidad para controlar o supervisar eficazmente el tráfico entre zonas.

3. **Prácticas de administración remota no controladas:** Actualmente, la administración de servidores no está estandarizada ni restringida a protocolos seguros. El uso de herramientas de acceso remoto no autorizadas introduce riesgos de seguridad significativos, incluyendo posibles filtraciones de datos y control no autorizado del sistema. Un entorno seguro debe implementar una administración controlada mediante protocolos seguros estándar de la industria, como SSH y RDP, con un filtrado estricto de todos los demás métodos de acceso remoto.

4. **Acceso a Internet sin filtrar ni restringir:** Los empleados tienen acceso ilimitado a Internet sin filtrado de contenido ni restricciones por categoría. Esto expone a la organización a malware, ataques de phishing y acceso a contenido inapropiado o ajeno al trabajo. La ausencia de un mecanismo de filtrado reduce la productividad y aumenta los riesgos de ciberseguridad.

5. **Falta de autenticación centralizada y gestión de roles:** La autenticación de usuarios se gestiona de forma independiente en diferentes sistemas, en lugar de mediante un servicio de identidad centralizado. Esto genera inconsistencias en la gestión de credenciales, una aplicación de seguridad deficiente y la falta de control de acceso basado en roles. Sin una autenticación centralizada, no es posible aplicar de forma consistente las políticas de la organización, como la complejidad de las contraseñas, las reglas de bloqueo de cuentas y las restricciones de privilegios de usuario.

6. **Proceso de distribución de software ineficiente:** No existe un repositorio centralizado para la distribución de software autorizado. Como resultado, la instalación de software no está controlada y el personal de soporte técnico no puede gestionar ni estandarizar de forma eficiente las aplicaciones aprobadas en toda la organización. Esto crea inconsistencias en las configuraciones del sistema y aumenta los riesgos de seguridad derivados de instalaciones de software no autorizadas.

7. **Ausencia de un portal web corporativo:** La organización carece de una plataforma web centralizada, tanto interna como externa, para la comunicación y el acceso a los servicios. Esto limita la capacidad de los empleados para acceder a la información corporativa de forma eficiente e impide que la organización presente una presencia digital unificada a los usuarios internos y externos.