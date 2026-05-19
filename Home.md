
# Proyecto Final — Redes y Comunicación de Datos 2026-1
## SurConnect IT Solutions — Diseño e Implementación de Red Empresarial

**Equipo SPP** | Sebastián Quintero · Pía Aaror · Pablo Tamayo  
**Repositorio:** https://github.com/Pia-A113/Proyecto-Final-Redes  
**Entrega:** 19 de mayo de 2026 | **Sustentación:** 20 de mayo de 2026

---

## Descripción del proyecto

SurConnect IT Solutions es una empresa colombiana de outsourcing de TI con aproximadamente 9.000 empleados y operaciones en toda Sudamérica. El Gerente de TI identificó múltiples problemas de seguridad e infraestructura en la red corporativa: ausencia de segmentación, falta de autenticación centralizada, acceso irrestricto a Internet y administración remota sin control.

El equipo SPP diseñó e implementó una infraestructura de red empresarial virtualizada que resuelve estos problemas mediante zonas de seguridad diferenciadas, un firewall perimetral, servicios de directorio centralizados y servidores internos y de DMZ.

---

## Índice de la Wiki

| Página | Contenido |
|--------|-----------|
| [1. Arquitectura y Direccionamiento IP](./1.-Arquitectura-y-Direccionamiento-IP) | Topología, VLSM, subneteo, decisiones de diseño |
| [2. Entorno Virtualizado — Proxmox](./2.-Entorno-Virtualizado-Proxmox) | Hipervisor, bridges de red, configuración de VMs |
| [3. Firewall pfSense](./3.-Firewall-pfSense) | Instalación, interfaces, reglas de acceso, NAT |
| [4. Servidor AD DS y DNS](./4.-Servidor-AD-DS-y-DNS) | Active Directory, OUs, usuarios, GPOs, validación |
| [5. Servidor FTP y SMB](./5.-Servidor-FTP-y-SMB) | vsftpd, Samba, troubleshooting idmap (35 intentos) |
| [6. Servidor Web — DMZ](./6.-Servidor-Web-DMZ) | Nginx, HTTPS, certificado autofirmado, DNS spp.net |
| [7. Filtrado Web — Squid](./7.-Filtrado-Web-Squid) | Squid + SquidGuard en pfSense, bloqueo por categorías |
| [8. Resultados y Análisis](./8.-Resultados-y-Analisis) | Validación de requerimientos, escenarios de falla, mejoras |
| [9. Retos y Soluciones](./9.-Retos-y-Soluciones) | Problemas encontrados y cómo se resolvieron |
| [10. Uso de Inteligencia Artificial](./10.-Uso-de-Inteligencia-Artificial) | Herramientas IA utilizadas, validación, aplicación |
| [11. Roles y Contribuciones](./11.-Roles-y-Contribuciones) | Actividades específicas de cada integrante |
| [12. Conclusiones y Referencias](./12.-Conclusiones-y-Referencias) | Conclusiones, recomendaciones, referencias IEEE |

---

## Estado de requerimientos

| Req | Descripción | Estado |
|-----|-------------|--------|
| R1 | Segmentación en zonas de seguridad (LAN, Servidores, DMZ) | ✅ Implementado |
| R2 | Control de acceso remoto — solo SSH (22) y RDP (3389) | ✅ Implementado |
| R3 | Filtrado web por categorías — Squid + SquidGuard | ✅ Implementado |
| R4 | Equipos cliente Windows unidos al dominio | ✅ Implementado |
| R5 | Autenticación centralizada AD DS + GPOs por rol | ✅ Implementado |
| R6 | Repositorio SMB/FTP para soporte técnico | ✅ Implementado (con limitación documentada) |
| R7 | Servidor web Nginx + HTTPS en DMZ — spp.net | ✅ Implementado |