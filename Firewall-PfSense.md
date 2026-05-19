# 3. Firewall pfSense

## 3.1 Justificación de pfSense

**pfSense 2.8.1-RELEASE** fue seleccionado como dispositivo de control de acceso perimetral por las siguientes razones:

- Cumple simultáneamente las funciones de **firewall, router y NAT** en un único dispositivo, como sugiere el enunciado.
- Soporta múltiples interfaces de red, permitiendo gestionar el tráfico entre las 4 zonas (WAN, LAN, Servidores internos, DMZ) desde un único punto de control.
- Incluye soporte nativo para **Squid** y **SquidGuard** como paquetes instalables para filtrado de contenido web (R3).
- Interfaz web intuitiva para la gestión de reglas de firewall por interfaz.
- Ampliamente documentado y usado en entornos empresariales reales.

---

## 3.2 Configuración de interfaces

pfSense se instaló en la **VM 100** con 4 interfaces de red (NICs), una por cada zona:

| Interfaz pfSense | Bridge Proxmox | Zona | IP asignada | Tipo |
|-----------------|---------------|------|-------------|------|
| WAN (`em0`) | vmbr0 | Internet | `192.168.0.12` | DHCP del router doméstico |
| LAN (`em1`) | vmbr1 | LAN empleados | `172.16.0.1/18` | Estática |
| SERVERS (`em2`) | vmbr2 | Servidores internos | `172.16.64.1/26` | Estática |
| DMZ (`em3`) | vmbr3 | DMZ | `172.16.64.65/27` | Estática |

**Acceso a la interfaz web:** `https://192.168.0.12`

---

## 3.3 Configuración de NAT

Se configuró **NAT de salida (Outbound NAT)** en modo automático para permitir que las VMs en redes internas puedan acceder a Internet a través de la WAN de pfSense. Esto es necesario para que los servidores Ubuntu puedan ejecutar `apt install`.

Las reglas NAT automáticas traducen las IPs privadas de cada zona a la IP pública de la WAN (`192.168.0.12`) al salir hacia Internet.

---

## 3.4 Reglas de firewall por interfaz (R2)

pfSense aplica las reglas de firewall **en la interfaz de origen del tráfico** (dirección de entrada). Se configuraron las siguientes reglas para cumplir el principio de mínimo privilegio:

### Interfaz LAN (`em1`) — Tráfico originado en 172.16.0.0/18

| Acción | Protocolo | Origen | Destino | Puerto destino | Descripción |
|--------|-----------|--------|---------|----------------|-------------|
| Permitir | TCP | LAN net | 172.16.64.10 | 3389 | RDP hacia SRV-AD-DNS |
| Permitir | TCP | LAN net | 172.16.64.20 | 22 | SSH hacia SRV-FTP-SMB |
| Permitir | TCP | LAN net | 172.16.64.20 | 21, 20 | FTP hacia SRV-FTP-SMB |
| Permitir | TCP/UDP | LAN net | 172.16.64.20 | 445, 139 | SMB hacia SRV-FTP-SMB |
| Permitir | TCP | LAN net | 172.16.64.70 | 443 | HTTPS hacia SRV-WEB |
| Permitir | TCP/UDP | LAN net | 172.16.64.10 | 53 | DNS hacia SRV-AD-DNS |
| Permitir | TCP/UDP | LAN net | cualquiera | 80, 443 | Acceso web a Internet (vía proxy) |
| Bloquear | cualquiera | LAN net | cualquiera | cualquiera | Bloquear todo lo demás |

### Interfaz SERVERS (`em2`) — Tráfico originado en 172.16.64.0/26

| Acción | Protocolo | Origen | Destino | Puerto destino | Descripción |
|--------|-----------|--------|---------|----------------|-------------|
| Permitir | TCP | SERVERS net | cualquiera | 80, 443 | Acceso a Internet para actualizaciones (apt) |
| Permitir | TCP/UDP | SERVERS net | cualquiera | 53 | Resolución DNS externa |
| Bloquear | cualquiera | SERVERS net | LAN net | cualquiera | Servidores no inician tráfico hacia LAN |
| Bloquear | cualquiera | SERVERS net | DMZ net | cualquiera | Aislamiento entre zonas internas |

### Interfaz DMZ (`em3`) — Tráfico originado en 172.16.64.64/27

| Acción | Protocolo | Origen | Destino | Puerto destino | Descripción |
|--------|-----------|--------|---------|----------------|-------------|
| Permitir | TCP | DMZ net | cualquiera | 80, 443 | Actualizaciones apt del servidor web |
| Permitir | TCP/UDP | DMZ net | 172.16.64.10 | 53 | Resolución DNS interna |
| Bloquear | cualquiera | DMZ net | LAN net | cualquiera | DMZ no puede acceder a LAN |
| Bloquear | cualquiera | DMZ net | SERVERS net | cualquiera | DMZ no puede acceder a servidores internos |

### Interfaz WAN (`em0`) — Tráfico entrante desde Internet

| Acción | Protocolo | Origen | Destino | Puerto destino | Descripción |
|--------|-----------|--------|---------|----------------|-------------|
| Permitir | TCP | cualquiera | 172.16.64.70 | 443 | HTTPS hacia SRV-WEB desde Internet |
| Bloquear | cualquiera | cualquiera | cualquiera | cualquiera | Bloquear todo lo demás (regla por defecto) |

> **Nota sobre R2:** Las reglas anteriores implementan explícitamente el requerimiento R2: solo se permite SSH (puerto 22) para servidores Linux y RDP (puerto 3389) para Windows Server. No existe ninguna regla que permita el tráfico en puertos asociados a TeamViewer (5938), AnyDesk (7070) u otras herramientas de acceso remoto no autorizadas.

---

## 3.5 Filtrado de contenido web — Squid + SquidGuard (R3)

Ver página [7. Filtrado Web — Squid](./7.-Filtrado-Web-Squid) para la configuración detallada.

El proxy transparente Squid se instaló en pfSense como paquete adicional y se configuró en la interfaz LAN para interceptar el tráfico HTTP/HTTPS de los empleados. SquidGuard aplica el filtrado por categorías de contenido, bloqueando sitios de contenido adulto, redes sociales no autorizadas y otros sitios prohibidos por política corporativa.
