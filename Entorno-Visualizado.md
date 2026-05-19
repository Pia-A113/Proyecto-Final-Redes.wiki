# 2. Entorno Virtualizado — Proxmox VE

## 2.1 Justificación del hipervisor

Se seleccionó **Proxmox VE 9.1.1** como hipervisor por las siguientes razones:

- **Gestión de redes virtuales avanzada:** permite crear Linux bridges (`vmbr`) completamente aislados sin puertos físicos, lo que facilita la segmentación en zonas de red independientes sin hardware adicional.
- **Interfaz web centralizada:** toda la infraestructura se administra desde un navegador en `https://192.168.0.11:8006`, permitiendo operar las VMs desde el PC de escritorio sin acceso físico al portátil.
- **Soporte para múltiples sistemas operativos:** corre simultáneamente Windows Server 2022, Windows 10 Pro y Ubuntu Server 26.04 sin conflictos.
- **Código abierto y gratuito:** no requiere licencia para uso en laboratorio, a diferencia de VMware Workstation Pro.
- **KVM como hipervisor de nivel 1:** ofrece mejor rendimiento que VirtualBox al virtualizar directamente sobre el kernel de Linux.

**Hardware anfitrión:**
- Portátil con procesador Intel Core Ultra 9 185H, 16 GB RAM
- Sistema operativo anfitrión: Proxmox VE 9.1.1 (basado en Debian)
- IP del hipervisor: `192.168.0.11`
- Interfaz de administración: `https://192.168.0.11:8006`

---

## 2.2 Configuración de bridges de red

Proxmox utiliza **Linux bridges** para conectar las interfaces virtuales de las VMs a redes lógicas. Se crearon 4 bridges:

| Bridge | Tipo | Puerto físico | Zona | Subred |
|--------|------|---------------|------|--------|
| `vmbr0` | Con puerto físico | `eth0` (ethernet del portátil) | WAN / Internet | `192.168.0.0/24` (router doméstico) |
| `vmbr1` | Virtual (sin puertos) | — | LAN empleados | `172.16.0.0/18` |
| `vmbr2` | Virtual (sin puertos) | — | Servidores internos | `172.16.64.0/26` |
| `vmbr3` | Virtual (sin puertos) | — | DMZ | `172.16.64.64/27` |

Los bridges `vmbr1`, `vmbr2` y `vmbr3` no tienen puertos físicos asignados, lo que garantiza que el tráfico entre zonas **solo puede fluir a través de pfSense**, que actúa como único punto de control entre las redes.

**Configuración en `/etc/network/interfaces` de Proxmox:**
```
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0

auto vmbr2
iface vmbr2 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0

auto vmbr3
iface vmbr3 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
```

---

## 2.3 Inventario de máquinas virtuales

| VM ID | Nombre | S.O. | RAM | Disco | vCPU | Bridge(s) | IP |
|-------|--------|------|-----|-------|------|-----------|-----|
| 100 | pfSense | pfSense 2.8.1 | 1 GB | 20 GB | 1 | vmbr0, vmbr1, vmbr2, vmbr3 | WAN: 192.168.0.12 |
| 101 | SRV-AD-DNS | Windows Server 2022 | 4 GB | 60 GB | 2 | vmbr2 | 172.16.64.10 |
| 102 | SRV-FTP-SMB | Ubuntu Server 26.04 | 1 GB | 20 GB | 1 | vmbr2 | 172.16.64.20 |
| 103 | SRV-WEB | Ubuntu Server 26.04 | 512 MB | 10 GB | 1 | vmbr3 | 172.16.64.70 |
| 104 | PC-Cliente | Windows 10 Pro 22H2 | 2 GB | 40 GB | 2 | vmbr1 | 172.16.1.50 |

**Total RAM utilizada:** 8.5 GB de 16 GB disponibles.

---

## 2.4 Decisión: VM como cliente en lugar del PC físico

El PC de escritorio físico (Windows 11) no se unió al dominio por una limitación de conectividad: tanto el portátil anfitrión como el PC de escritorio disponen de un único puerto Ethernet cada uno. El portátil usa su único puerto para conectarse al router doméstico (`vmbr0`), por lo que no es posible conectar el PC al switch virtual `vmbr1` (LAN) sin perder la conexión a Internet del portátil.

**Solución adoptada:** se creó la **VM 104** (Windows 10 Pro) en `vmbr1`, que cumple el rol de equipo cliente de empleado, se unió al dominio `surconnect.local` y permite validar la aplicación de GPOs en condiciones idénticas a las de un entorno real.

Esta decisión es técnicamente equivalente al escenario de producción: en una empresa real, los equipos cliente también serían VMs o físicos conectados al segmento LAN, administrados centralmente por el dominio.
