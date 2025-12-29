---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - network
  - protocolos
---

# Network Protocols Cheatsheet

## Modelo OSI

| Capa | Nombre | Protocolos | PDU |
|------|--------|------------|-----|
| 7 | Application | HTTP, FTP, DNS, SMTP | Data |
| 6 | Presentation | SSL/TLS, JPEG, ASCII | Data |
| 5 | Session | NetBIOS, RPC | Data |
| 4 | Transport | TCP, UDP | Segment |
| 3 | Network | IP, ICMP, ARP | Packet |
| 2 | Data Link | Ethernet, WiFi | Frame |
| 1 | Physical | Cables, Hubs | Bits |

## TCP vs UDP

| TCP | UDP |
|-----|-----|
| Orientado a conexion | Sin conexion |
| Reliable (ACKs) | No garantiza entrega |
| Ordenado | Sin orden |
| Flow control | Sin flow control |
| Mas lento | Mas rapido |
| HTTP, FTP, SSH | DNS, VoIP, Gaming |

## Three-Way Handshake

```
Cliente              Servidor
   |                    |
   |------- SYN ------->|  (SEQ=X)
   |<---- SYN+ACK ------|  (SEQ=Y, ACK=X+1)
   |------- ACK ------->|  (ACK=Y+1)
   |                    |
   [Conexion establecida]
```

## TCP Flags

| Flag | Nombre | Significado |
|------|--------|-------------|
| SYN | Synchronize | Iniciar conexion |
| ACK | Acknowledge | Confirmar recepcion |
| FIN | Finish | Terminar conexion |
| RST | Reset | Abortar conexion |
| PSH | Push | Enviar datos inmediato |
| URG | Urgent | Datos urgentes |

## DNS

```
Query Types:
A      - IPv4 address
AAAA   - IPv6 address
CNAME  - Canonical name (alias)
MX     - Mail exchange
NS     - Name server
TXT    - Text record
PTR    - Pointer (reverse)
SOA    - Start of authority

Response Codes:
NOERROR  - Success
NXDOMAIN - Domain not found
SERVFAIL - Server failure
REFUSED  - Query refused
```

## HTTP

```
Methods:
GET    - Obtener recurso
POST   - Enviar datos
PUT    - Actualizar recurso
DELETE - Eliminar recurso
HEAD   - Solo headers
OPTIONS - Metodos permitidos

Status Codes:
1xx - Informational
2xx - Success (200 OK)
3xx - Redirection (301, 302)
4xx - Client Error (400, 401, 403, 404)
5xx - Server Error (500, 502, 503)
```

## ICMP

```
Type 0  - Echo Reply (pong)
Type 3  - Destination Unreachable
Type 5  - Redirect
Type 8  - Echo Request (ping)
Type 11 - Time Exceeded (traceroute)
```

## ARP

```
Request:  Who has IP X? Tell IP Y
Reply:    IP X is at MAC AA:BB:CC:DD:EE:FF

ARP Cache:
Windows: arp -a
Linux:   ip neigh / arp -n
```

## DHCP

```
DORA Process:
D - Discover (broadcast)
O - Offer (server response)
R - Request (client accepts)
A - Acknowledge (server confirms)

Ports:
Server: UDP 67
Client: UDP 68
```

## TLS/SSL

```
TLS Handshake:
1. Client Hello (supported ciphers)
2. Server Hello (chosen cipher)
3. Certificate
4. Key Exchange
5. Change Cipher Spec
6. Encrypted data

Common Ports:
443  - HTTPS
465  - SMTPS
636  - LDAPS
993  - IMAPS
995  - POP3S
```

## SMB

```
Versions:
SMB1 - Obsoleto, vulnerable (EternalBlue)
SMB2 - Windows Vista+
SMB3 - Windows 8+, encryption

Shares administrativos:
C$     - Disco C
ADMIN$ - Windows directory
IPC$   - Inter-process comm

Port: 445 (tambien 139 legacy)
```

## Kerberos

```
Components:
KDC - Key Distribution Center
TGT - Ticket Granting Ticket
TGS - Ticket Granting Service

Flow:
1. Client → KDC: Request TGT
2. KDC → Client: TGT
3. Client → KDC: Request TGS (using TGT)
4. KDC → Client: Service Ticket
5. Client → Service: Access with ticket

Port: 88
```

## LDAP

```
Distinguished Name (DN):
CN=John Doe,OU=Users,DC=company,DC=com

Common Attributes:
CN   - Common Name
OU   - Organizational Unit
DC   - Domain Component
sAMAccountName - Logon name

Ports:
389  - LDAP
636  - LDAPS
3268 - Global Catalog
3269 - Global Catalog SSL
```

## SSH

```
Port: 22

Authentication:
- Password
- Public Key
- Certificate

Components:
- SSH Client
- SSH Server (sshd)
- SSH Keys (~/.ssh/)
```

## SNMP

```
Versions:
v1/v2c - Community strings (insecure)
v3     - Authentication + encryption

Ports:
161 - SNMP queries
162 - SNMP traps

MIB - Management Information Base
OID - Object Identifier
```

## Analisis de Trafico

### Indicadores Sospechosos

```
DNS:
- Queries muy largas
- Alto volumen TXT
- DGA patterns

HTTP:
- POST grandes
- User-agents inusuales
- Beaconing regular

TCP:
- Puertos no estandar
- SYN floods
- Conexiones a IPs directas
```
