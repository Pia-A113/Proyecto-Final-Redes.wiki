# 1. Arquitectura y Direccionamiento IP

## 1.1 Preguntas guía del diseño estructurado

**¿Cuántas subredes necesita la organización?**  
Se requieren 4 subredes: WAN (enlace al ISP simulado), DMZ (servidores expuestos), Servidores internos (no accesibles desde Internet) y LAN de empleados. Cada zona tiene distintos requisitos de hosts y nivel de seguridad.

**¿Cuántos hosts requiere cada zona considerando el crecimiento del 30 %?**  
La empresa cuenta con 9.000 empleados y proyecta un crecimiento del 30 %, lo que implica 11.700 hosts en la LAN. La DMZ aloja máximo 5 servidores proyectados (se reservan 30 hosts). La zona de servidores internos aloja hasta 10 servidores proyectados (se reservan 62 hosts). La WAN solo requiere 2 IPs (pfSense + gateway ISP).

**¿Qué bloque de partida se utiliza y por qué?**  
Se usa `172.16.0.0/16` (RFC 1918, Clase B privada). Este bloque ofrece 65.534 hosts utilizables, suficiente para los 11.700 hosts proyectados en la LAN más el crecimiento a largo plazo. Un bloque `/24` (254 hosts) sería completamente insuficiente para una empresa de esta escala.

**¿Qué prefijo es más eficiente para cada zona?**  
Se aplica VLSM (Variable Length Subnet Masking): se asigna el prefijo más pequeño que satisfaga la demanda real de cada zona. Las subredes se ordenan de mayor a menor cantidad de hosts para asignar bloques contiguos y minimizar el desperdicio de espacio de direccionamiento.

---

## 1.2 Proceso de subneteo VLSM

**Fórmula base:**
```
Hosts utilizables = 2^n − 2       (n = bits de host)
Prefijo de subred = 32 − n
```

**Orden de asignación (mayor a menor demanda):**

| Prioridad | Zona | Hosts requeridos | Bits host (n) | Prefijo |
|-----------|------|-----------------|---------------|---------|
| 1 | LAN empleados | 11.700 (con +30%) | 14 | /18 |
| 2 | Servidores internos | ~10 proyectados | 6 | /26 |
| 3 | DMZ | ~5 proyectados | 5 | /27 |
| 4 | WAN | 2 | 2 | /30 |

---

## 1.3 Tabla de subneteo VLSM

| Zona | Hosts req. | Hosts +30% | Bits host (n) | Prefijo | Hosts útiles | Dirección de red | Broadcast | Máscara |
|------|-----------|-----------|---------------|---------|-------------|-----------------|-----------|---------|
| LAN empleados | 9.000 | 11.700 | 14 | **/18** | 16.382 | `172.16.0.0` | `172.16.63.255` | `255.255.192.0` |
| Servidores internos | ~8 | ~10 | 6 | **/26** | 62 | `172.16.64.0` | `172.16.64.63` | `255.255.255.192` |
| DMZ | ~3 | ~5 | 5 | **/27** | 30 | `172.16.64.64` | `172.16.64.95` | `255.255.255.224` |
| WAN (simulada) | 2 | 2 | 2 | **/30** | 2 | `203.0.113.0` | `203.0.113.3` | `255.255.255.252` |

> **Nota:** La WAN usa el bloque `203.0.113.0/30` (RFC 5737 — reservado para documentación y simulación), que representa una dirección IP pública. Las demás zonas pertenecen al espacio privado `172.16.0.0/16` (RFC 1918). En la implementación real, la WAN de pfSense obtiene una IP del router doméstico (`192.168.0.12`) que actúa como ISP simulado.

---

## 1.4 Tabla de direccionamiento por dispositivo

### Zona LAN — `172.16.0.0/18` | Gateway: `172.16.0.1` | Broadcast: `172.16.63.255`

| Dispositivo | Rol | IP asignada | Máscara | Gateway | Notas |
|-------------|-----|-------------|---------|---------|-------|
| pfSense (int. LAN) | Gateway | `172.16.0.1` | /18 | — | Primer host utilizable |
| VM 104 — PC-Cliente | Cliente Windows | `172.16.1.50` | /18 | `172.16.0.1` | Unido al dominio surconnect.local |
| Pool DHCP (pfSense) | Rango dinámico | `172.16.1.0 – 172.16.63.254` | /18 | `172.16.0.1` | Asignación automática para empleados |

### Zona Servidores Internos — `172.16.64.0/26` | Gateway: `172.16.64.1` | Broadcast: `172.16.64.63`

| Dispositivo | S.O. | Servicios | IP fija | Máscara | Gateway |
|-------------|------|-----------|---------|---------|---------|
| pfSense (int. Serv.) | pfSense 2.8.1 | Gateway / Firewall | `172.16.64.1` | /26 | — |
| VM 101 — SRV-AD-DNS | Windows Server 2022 | AD DS · DNS · GPO | `172.16.64.10` | /26 | `172.16.64.1` |
| VM 102 — SRV-FTP-SMB | Ubuntu Server 26.04 | vsftpd · Samba | `172.16.64.20` | /26 | `172.16.64.1` |

### Zona DMZ — `172.16.64.64/27` | Gateway: `172.16.64.65` | Broadcast: `172.16.64.95`

| Dispositivo | S.O. | Servicios | IP fija | Máscara | Gateway |
|-------------|------|-----------|---------|---------|---------|
| pfSense (int. DMZ) | pfSense 2.8.1 | Gateway / Firewall | `172.16.64.65` | /27 | — |
| VM 103 — SRV-WEB | Ubuntu Server 26.04 | Nginx · HTTPS · spp.net | `172.16.64.70` | /27 | `172.16.64.65` |

### Enlace WAN — `203.0.113.0/30` (simulado)

| Dispositivo | IP | Máscara | Notas |
|-------------|-----|---------|-------|
| pfSense (WAN) | `192.168.0.12` (DHCP del router doméstico) | /24 | IP pública simulada — NAT habilitado |
| Gateway ISP (router doméstico) | `192.168.0.1` | /24 | Actúa como ISP en el entorno de laboratorio |

---

## 1.5 Verificación: ausencia de solapamiento entre subredes

| Zona | Primera IP | Última IP | Solapamiento |
|------|-----------|-----------|--------------|
| LAN | `172.16.0.0` | `172.16.63.255` | Ninguno |
| Servidores internos | `172.16.64.0` | `172.16.64.63` | Ninguno |
| DMZ | `172.16.64.64` | `172.16.64.95` | Ninguno |
| WAN (pública simulada) | `203.0.113.0` | `203.0.113.3` | Ninguno — espacio público diferente |

El espacio comprendido entre `172.16.64.96` y `172.16.255.255` permanece sin asignar (~49.000 hosts adicionales), garantizando escalabilidad a largo plazo.

---

## 1.6 Topología de red propuesta

```
                        INTERNET (ISP simulado)
                        192.168.0.1 (router doméstico)
                               │
                        ┌──────┴──────┐
                        │   pfSense   │  VM 100
                        │  Firewall   │  192.168.0.12 (WAN)
                        └──┬───┬───┬──┘
                           │   │   │
              ┌────────────┘   │   └────────────┐
              │                │                │
         vmbr1 (LAN)      vmbr2 (Serv.)    vmbr3 (DMZ)
         172.16.0.1       172.16.64.1      172.16.64.65
              │                │                │
        ┌─────┴─────┐   ┌──────┴──────┐   ┌────┴────┐
        │ PC-Cliente│   │ SRV-AD-DNS  │   │ SRV-WEB │
        │  VM 104   │   │   VM 101    │   │  VM 103 │
        │172.16.1.50│   │172.16.64.10 │   │172.16.64.70│
        └───────────┘   ├─────────────┤   └─────────┘
                        │ SRV-FTP-SMB │
                        │   VM 102    │
                        │172.16.64.20 │
                        └─────────────┘
```

---

## 1.7 Justificación del sistema operativo por servidor

| Servidor | S.O. elegido | Justificación |
|----------|-------------|---------------|
| SRV-AD-DNS (VM 101) | Windows Server 2022 Standard | Active Directory Domain Services es una tecnología nativa de Microsoft. La integración con GPOs, DNS de AD y administración de políticas es óptima en Windows Server. |
| SRV-FTP-SMB (VM 102) | Ubuntu Server 26.04 LTS | Linux es ideal para servicios de archivos por su estabilidad, bajo consumo de recursos y soporte nativo de vsftpd y Samba. Al tener solo 1 GB de RAM disponible, Windows Server no es viable. |
| SRV-WEB (VM 103) | Ubuntu Server 26.04 LTS | Nginx en Linux es el estándar de la industria para servidores web de alto rendimiento. Con solo 512 MB de RAM, Linux es la única opción viable. |
| PC-Cliente (VM 104) | Windows 10 Pro 22H2 | Los equipos cliente deben unirse al dominio de Active Directory, funcionalidad exclusiva de ediciones Pro o superiores de Windows. |
