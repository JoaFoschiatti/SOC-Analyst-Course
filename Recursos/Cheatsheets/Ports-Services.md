---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - puertos
  - servicios
  - network
---

# Ports & Services Cheatsheet

## Puertos Bien Conocidos (0-1023)

| Puerto | Servicio | Protocolo | Notas |
|--------|----------|-----------|-------|
| 20 | FTP Data | TCP | Transferencia de datos |
| 21 | FTP Control | TCP | Control de sesion |
| 22 | SSH | TCP | Acceso remoto seguro |
| 23 | Telnet | TCP | Acceso remoto inseguro |
| 25 | SMTP | TCP | Envio de correo |
| 53 | DNS | TCP/UDP | Resolucion de nombres |
| 67 | DHCP Server | UDP | Asignacion de IPs |
| 68 | DHCP Client | UDP | Cliente DHCP |
| 69 | TFTP | UDP | Transferencia simple |
| 80 | HTTP | TCP | Web |
| 88 | Kerberos | TCP/UDP | Autenticacion AD |
| 110 | POP3 | TCP | Recepcion de correo |
| 111 | RPC | TCP/UDP | Remote Procedure Call |
| 123 | NTP | UDP | Sincronizacion de tiempo |
| 135 | MS RPC | TCP | Windows RPC |
| 137 | NetBIOS Name | UDP | Nombres NetBIOS |
| 138 | NetBIOS Datagram | UDP | Datagramas NetBIOS |
| 139 | NetBIOS Session | TCP | Sesiones NetBIOS |
| 143 | IMAP | TCP | Correo IMAP |
| 161 | SNMP | UDP | Monitoreo de red |
| 162 | SNMP Trap | UDP | Alertas SNMP |
| 389 | LDAP | TCP | Directorio LDAP |
| 443 | HTTPS | TCP | Web seguro |
| 445 | SMB | TCP | Compartir archivos Windows |
| 465 | SMTPS | TCP | SMTP seguro |
| 514 | Syslog | UDP | Logs remotos |
| 636 | LDAPS | TCP | LDAP seguro |
| 993 | IMAPS | TCP | IMAP seguro |
| 995 | POP3S | TCP | POP3 seguro |

## Puertos Registrados Comunes (1024-49151)

| Puerto | Servicio | Notas |
|--------|----------|-------|
| 1433 | MSSQL | SQL Server |
| 1434 | MSSQL Browser | SQL Server Browser |
| 1521 | Oracle | Base de datos Oracle |
| 2049 | NFS | Network File System |
| 3306 | MySQL | Base de datos MySQL |
| 3389 | RDP | Remote Desktop |
| 5060 | SIP | VoIP |
| 5432 | PostgreSQL | Base de datos |
| 5900 | VNC | Remote desktop |
| 5985 | WinRM HTTP | PowerShell remoto |
| 5986 | WinRM HTTPS | PowerShell remoto seguro |
| 6379 | Redis | Cache/DB Redis |
| 8080 | HTTP Alt | Web alternativo |
| 8443 | HTTPS Alt | HTTPS alternativo |
| 9200 | Elasticsearch | Busqueda |
| 27017 | MongoDB | Base de datos |

## Puertos por Categoria

### Bases de Datos
```
1433   - MSSQL
1521   - Oracle
3306   - MySQL
5432   - PostgreSQL
6379   - Redis
27017  - MongoDB
```

### Email
```
25     - SMTP
110    - POP3
143    - IMAP
465    - SMTPS
587    - SMTP Submission
993    - IMAPS
995    - POP3S
```

### File Transfer
```
20/21  - FTP
22     - SFTP/SCP
69     - TFTP
139    - NetBIOS
445    - SMB
2049   - NFS
```

### Remote Access
```
22     - SSH
23     - Telnet
3389   - RDP
5900   - VNC
5985   - WinRM
```

### Active Directory
```
53     - DNS
88     - Kerberos
135    - RPC
389    - LDAP
445    - SMB
464    - Kerberos Change
636    - LDAPS
3268   - Global Catalog
3269   - Global Catalog SSL
```

## Puertos Sospechosos

### C2 Comunes
```
4444   - Metasploit default
5555   - Android ADB
6666   - IRC (bots)
6667   - IRC
8888   - HTTP alt (malware)
9999   - Cobalt Strike
```

### Puertos a Monitorear
```
- Cualquier servicio en puerto no estandar
- HTTP/HTTPS en puertos altos
- RDP/SSH expuesto a internet
- Bases de datos expuestas
- Servicios de management (SNMP, RPC)
```

## Deteccion de Anomalias

### Inbound Sospechoso
```
Externo → Interno en:
- 22    (SSH brute force)
- 23    (Telnet)
- 445   (EternalBlue)
- 1433  (SQL injection)
- 3389  (RDP brute force)
```

### Outbound Sospechoso
```
Interno → Externo en:
- 4444  (Reverse shell)
- 6667  (IRC bot)
- Cualquier puerto alto con beaconing
- DNS (53) con alto volumen
```

### Lateral Movement
```
Interno → Interno en:
- 445   (SMB - PsExec)
- 135   (RPC)
- 3389  (RDP)
- 5985  (WinRM)
- 22    (SSH)
```

## Servicios por Puerto - Lookup

```bash
# Linux
cat /etc/services | grep 443

# Windows
type C:\Windows\System32\drivers\etc\services | findstr 443
```

## Escaneo de Puertos

```bash
# Nmap
nmap -sS -sV -p- target      # Full scan
nmap -sS -sV -p 1-1000 target # Top 1000
nmap -sU target               # UDP scan

# Netcat
nc -zv target 80
nc -zv target 1-1000
```
