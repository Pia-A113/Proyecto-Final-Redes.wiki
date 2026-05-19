## Análisis de Requisitos


Un LAN (Local Area Network) es un red que contiene areas pequeños como Wi-fi en casas, o en companias pequeños. Su proposito contiene recursos compartidos


***
## Procedimiento
La metodología de implementación se dividió en fases secuenciales para garantizar el correcto despliegue, prueba e integración de todos los servicios empresariales.

1. **Configuración del entorno de virtualización:** En esta fase, se configuró el portátil físico con Proxmox VE como plataforma de hipervisor principal. Se crearon puentes virtuales para simular zonas de red empresariales como WAN, LAN, red de servidores y DMZ. Este entorno de virtualización permitió implementar la infraestructura de forma eficiente mediante máquinas virtuales aisladas.

2. **Implementación del firewall:** Se instaló una máquina virtual con pfSense y se configuró con cuatro interfaces de red conectadas a los diferentes puentes de Proxmox. El firewall actúa como dispositivo central de enrutamiento y seguridad, responsable de gestionar el tráfico entre las zonas de red y controlar el acceso a internet.

3. **Direccionamiento IP y subredes:** El bloque de direcciones 172.16.0.0/16 se subdividió mediante técnicas VLSM para crear segmentos de red eficientes para empleados, servidores internos y la DMZ. El diseño de subredes tuvo en cuenta tanto los requisitos actuales como un crecimiento futuro proyectado del 30 % para garantizar la escalabilidad.

4. **Configuración de Active Directory y DNS:** Se instaló una máquina virtual con Windows Server y se configuró como controlador de dominio para el dominio surconnect.local. Se configuraron Active Directory, los servicios DNS, las unidades organizativas, los grupos de seguridad y los objetos de directiva de grupo para centralizar la autenticación y la administración de la seguridad en toda la infraestructura.

5. **Integración de la estación de trabajo cliente:** Se implementó una máquina virtual con Windows 10 Pro en la LAN de empleados y se unió al dominio de Active Directory. Esta estación de trabajo se utilizó para validar la autenticación del dominio, la resolución DNS, la aplicación de directivas de grupo y la comunicación con los servicios internos.

6. **Implementación del servidor Linux:** Se instalaron máquinas virtuales con Ubuntu Server para alojar servicios empresariales como el uso compartido de archivos SMB, repositorios FTP, administración remota SSH y el servidor web corporativo. A cada servidor se le asignó una dirección IP estática según el diseño de subredes.

7. **Configuración de servicios:** Se configuraron servicios empresariales, incluidos Samba SMB, FTP, OpenSSH y Nginx, en los servidores Linux. También se preparó la integración de DNS y la compatibilidad con HTTPS para proporcionar servicios internos seguros y accesibles en toda la infraestructura de red.

8. **Configuración de seguridad y control de acceso:** Se implementaron políticas de seguridad mediante reglas de firewall, autenticación de Active Directory y objetos de directiva de grupo (GPO). La comunicación entre zonas de red se controló mediante pfSense para restringir el acceso no autorizado y mejorar la seguridad de la infraestructura.

9. **Pruebas de conectividad y validación:** Se realizaron pruebas de conectividad para verificar la comunicación entre máquinas virtuales, dispositivos cliente, servidores y servicios de red. El proceso de validación confirmó el enrutamiento correcto, la funcionalidad DNS, la autenticación de dominio y la accesibilidad a los servicios en toda la infraestructura segmentada.