---
type: moc
module: 02-Redes
tags:
  - moc
  - redes
  - networking
  - fase-1
---

# Redes

> [!info] Descripcion
> Modulo fundamental para cualquier analista SOC. Las redes son el medio por donde fluye todo el trafico que monitoreamos. Entender protocolos, puertos y como se comunican los dispositivos es esencial.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Explicar el modelo OSI y sus 7 capas
- [ ] Describir el modelo TCP/IP
- [ ] Calcular direcciones IP y subredes
- [ ] Identificar protocolos comunes y sus puertos
- [ ] Capturar y analizar trafico de red con Wireshark
- [ ] Reconocer trafico sospechoso

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "02-Redes"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Modelos de Red

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[02-Redes/01-Modelo-OSI/Modelo-OSI-Overview\|Modelo OSI Overview]] | Las 7 capas explicadas |
| 1.2 | [[02-Redes/01-Modelo-OSI/Capa-Fisica\|Capa 1: Fisica]] | Cables, señales, bits |
| 1.3 | [[02-Redes/01-Modelo-OSI/Capa-Enlace\|Capa 2: Enlace de Datos]] | MAC, switches, ARP |
| 1.4 | [[02-Redes/01-Modelo-OSI/Capa-Red\|Capa 3: Red]] | IP, routers, ICMP |
| 1.5 | [[02-Redes/01-Modelo-OSI/Capa-Transporte\|Capa 4: Transporte]] | TCP, UDP, puertos |
| 1.6 | [[02-Redes/01-Modelo-OSI/Capas-Superiores\|Capas 5-7: Superiores]] | Sesion, Presentacion, Aplicacion |

### 2. TCP/IP

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[02-Redes/02-TCP-IP/Modelo-TCP-IP\|Modelo TCP/IP]] | Las 4 capas |
| 2.2 | [[02-Redes/02-TCP-IP/TCP-vs-UDP\|TCP vs UDP]] | Diferencias y casos de uso |
| 2.3 | [[02-Redes/02-TCP-IP/Three-Way-Handshake\|Three-Way Handshake]] | Como TCP establece conexion |

### 3. Direccionamiento

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[02-Redes/03-Direccionamiento/IPv4-Fundamentos\|IPv4 Fundamentos]] | Estructura y clases |
| 3.2 | [[02-Redes/03-Direccionamiento/Subnetting\|Subnetting]] | Calculo de subredes |
| 3.3 | [[02-Redes/03-Direccionamiento/IPv6-Introduccion\|IPv6 Introduccion]] | Nuevo esquema de direcciones |
| 3.4 | [[02-Redes/03-Direccionamiento/NAT-PAT\|NAT y PAT]] | Traduccion de direcciones |

### 4. Protocolos

| # | Leccion | Descripcion |
|---|---------|-------------|
| 4.1 | [[02-Redes/04-Protocolos/DNS\|DNS]] | Resolucion de nombres |
| 4.2 | [[02-Redes/04-Protocolos/DHCP\|DHCP]] | Asignacion dinamica de IPs |
| 4.3 | [[02-Redes/04-Protocolos/HTTP-HTTPS\|HTTP/HTTPS]] | Protocolo web |
| 4.4 | [[02-Redes/04-Protocolos/Puertos-Comunes\|Puertos Comunes]] | Lista de puertos importantes |

### 5. Herramientas de Red

| # | Leccion | Descripcion |
|---|---------|-------------|
| 5.1 | [[02-Redes/05-Herramientas-Red/Wireshark-Introduccion\|Wireshark Introduccion]] | Captura de trafico |
| 5.2 | [[02-Redes/05-Herramientas-Red/Wireshark-Filtros\|Wireshark Filtros]] | Display y capture filters |

---

## Puertos Criticos para SOC

| Puerto | Protocolo | Servicio | Nota |
|--------|-----------|----------|------|
| 20,21 | TCP | FTP | Transferencia archivos |
| 22 | TCP | SSH | Acceso remoto seguro |
| 23 | TCP | Telnet | Acceso remoto inseguro |
| 25 | TCP | SMTP | Email saliente |
| 53 | TCP/UDP | DNS | Resolucion nombres |
| 80 | TCP | HTTP | Web no cifrada |
| 443 | TCP | HTTPS | Web cifrada |
| 3389 | TCP | RDP | Remote Desktop |
| 445 | TCP | SMB | Compartir archivos |

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-1-Basico/Lab-003-Captura-Wireshark\|Lab 003]] | Primera captura con Wireshark |
| [[Labs/Nivel-1-Basico/Lab-004-Analisis-HTTP\|Lab 004]] | Analizar trafico HTTP |
| [[Labs/Nivel-1-Basico/Lab-005-DNS-Queries\|Lab 005]] | Investigar queries DNS |

---

## Recursos

- [[Recursos/Cheatsheets/Puertos-Servicios\|Cheatsheet: Puertos y Servicios]]
- [[Recursos/Cheatsheets/Wireshark-Filters\|Cheatsheet: Wireshark Filters]]
- [[Recursos/Cheatsheets/Subnetting\|Cheatsheet: Subnetting]]

---

## Siguiente Modulo

Continua con: [[03-Sistemas-Operativos/MOC-Sistemas-Operativos|Sistemas Operativos]]
