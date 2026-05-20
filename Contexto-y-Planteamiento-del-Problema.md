## Introduccion
SurConnect IT Solutions es una empresa que presta servicios de externalización de TI en toda Sudamérica, entre los que se incluyen el desarrollo de software, las operaciones de ciberseguridad, los servicios en la nube y la infraestructura de centros de datos. En vista del crecimiento de la empresa y del aumento de las demandas operativas, la organización necesita una infraestructura de red segura, escalable y gestionada de forma eficiente, capaz de dar soporte a unos 9.000 empleados, además de tener en cuenta un crecimiento previsto del 30 % para los próximos cinco años.

En la actualidad, la organización se enfrenta a varias limitaciones de infraestructura, tales como la falta de segmentación de la red, la ausencia de autenticación centralizada, el acceso sin restricciones a Internet, métodos de gestión remota inseguros y la falta de un acceso centralizado. Por lo tanto, estos problemas pueden suponer un riesgo de exponer a la empresa a vulnerabilidades de seguridad, una gestión ineficiente de los recursos y riesgos operativos.

***
## Pregunta de Hipotesis
¿Cómo puede una arquitectura de red empresarial segmentada que utilice VLSM/FLSM mejorar la comunicación, la seguridad, la escalabilidad y la gestión de servicios entre máquinas virtuales y dispositivos físicos dentro de SurConnect IT Solutions?

***
## Hipotesis
Si se implementa una arquitectura de red empresarial segmentada que utilice subredes VLSM/FLSM y servicios distribuidos entre máquinas virtuales y dispositivos físicos, SurConnect IT Solutions logrará una mejor comunicación entre los servicios, una mayor seguridad de la red, una gestión eficiente de los recursos y una infraestructura escalable capaz de soportar el futuro crecimiento de la organización.


***
## Planteamiento del Problema
En la actualidad, SurConnect IT Solutions opera con una infraestructura de red que no cumple con los estándares modernos de seguridad, escalabilidad y gestión empresarial. Por un lado, el responsable de TI ha identificado varias deficiencias críticas. Por otro lado, cuanto más crece la empresa, mayor es la complejidad operativa, lo que plantea nuevos retos, tales como:


1. **Deficiencia en la segmentación de la red:** La segmentación de la red de SurConnect IT Solutions se dividió en múltiples zonas de seguridad en lugar de colocar todos sus dispositivos en la misma red con el fin de mejorar la seguridad, la gestión del tráfico y la organización de los servicios. La zona LAN, donde pueden operar los empleados y los ordenadores de los clientes, para evitar los riesgos de phishing, malware, etc. La zona de servidores internos, donde no deben tener acceso directo a Internet. La zona desmilitarizada (DMZ), para que los servidores tengan acceso a Internet o a la LAN. Y el dispositivo de control de acceso, donde el tráfico entre todas las zonas se gestiona mediante un dispositivo de seguridad centralizado.

2. **Falta de acceso centralizado:** Las necesidades de su infraestructura exigen que las actividades de administración de cada servidor se realicen exclusivamente mediante protocolos de acceso remoto seguros. Por lo tanto, los servidores Linux se gestionan mediante SSH (Secure Shell), mientras que los servidores Windows se administran mediante RDP (Remote Desktop Protocol), y esta política prohíbe el uso de otras herramientas de acceso remoto como TeamViewer, AnyDesk, etc.

3. **Riesgos relacionados con la falta de seguridad y gestión:** En la actualidad, la organización se enfrenta a diversos riesgos de seguridad y gestión debido a la falta de un control centralizado y de mecanismos de filtrado en todos sus servicios de red. Sin unas políticas de seguridad adecuadas, los empleados pueden acceder a recursos no autorizados o utilizar servicios inseguros que aumentan la exposición a las ciberamenazas.

4. **Riesgos relacionados con el acceso a Internet:** Los empleados disponen de acceso ilimitado a Internet sin filtrado de contenidos ni restricciones por categorías. Debido a ello, la falta de un mecanismo de filtrado web aumenta significativamente los riesgos de ciberseguridad, las infecciones por malware, los ataques de phishing, las descargas maliciosas, etc.

5. **Deficiencia en la autenticación centralizada:** No existe un sistema de autenticación centralizado, ya que cada servidor gestiona las credenciales de forma independiente. Esto puede dar lugar a políticas de seguridad inconsistentes, un control de acceso basado en roles débil y dificultades para aplicar restricciones de contraseñas, bloqueo de cuentas y privilegios de usuario en toda la red.

6. **Distribución ineficaz de software:** No existe un repositorio de software centralizado, lo que provoca instalaciones de software descontroladas, configuraciones de sistema inconsistentes y mayores riesgos de seguridad por aplicaciones no autorizadas.

7. **Ausencia de un portal web corporativo:** La organización carece también de un portal web corporativo centralizado para la comunicación y el acceso a los servicios, lo que limita el acceso de los empleados a la información de la empresa e impide una presencia digital uniforme para los usuarios internos y externos.
