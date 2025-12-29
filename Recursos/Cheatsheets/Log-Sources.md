---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - logs
  - fuentes
  - siem
---

# Log Sources Cheatsheet

## Windows Logs

### Event Log Locations

```
Security:    %SystemRoot%\System32\Winevt\Logs\Security.evtx
System:      %SystemRoot%\System32\Winevt\Logs\System.evtx
Application: %SystemRoot%\System32\Winevt\Logs\Application.evtx
PowerShell:  %SystemRoot%\System32\Winevt\Logs\Microsoft-Windows-PowerShell%4Operational.evtx
Sysmon:      %SystemRoot%\System32\Winevt\Logs\Microsoft-Windows-Sysmon%4Operational.evtx
```

### Event IDs Criticos

| ID | Log | Descripcion |
|----|-----|-------------|
| 4624 | Security | Logon exitoso |
| 4625 | Security | Logon fallido |
| 4648 | Security | Logon explicito |
| 4672 | Security | Privilegios especiales |
| 4688 | Security | Proceso creado |
| 4698 | Security | Scheduled task creada |
| 4720 | Security | Usuario creado |
| 4732 | Security | Usuario a grupo |
| 7034 | System | Servicio crasheo |
| 7045 | System | Servicio instalado |
| 1102 | Security | Log limpiado |

### Sysmon Events

| ID | Descripcion |
|----|-------------|
| 1 | Process Create |
| 2 | File creation time changed |
| 3 | Network Connection |
| 5 | Process Terminated |
| 7 | Image Loaded (DLL) |
| 8 | CreateRemoteThread |
| 10 | Process Access |
| 11 | File Create |
| 12 | Registry Object Created |
| 13 | Registry Value Set |
| 22 | DNS Query |

## Linux Logs

### Ubicaciones

```
/var/log/syslog         # Sistema general (Debian/Ubuntu)
/var/log/messages       # Sistema general (RHEL/CentOS)
/var/log/auth.log       # Autenticacion (Debian/Ubuntu)
/var/log/secure         # Autenticacion (RHEL/CentOS)
/var/log/kern.log       # Kernel
/var/log/cron           # Cron jobs
/var/log/maillog        # Mail
/var/log/httpd/         # Apache (RHEL)
/var/log/apache2/       # Apache (Debian)
/var/log/nginx/         # Nginx
/var/log/audit/         # Auditd
```

### Que buscar

| Log | Buscar |
|-----|--------|
| auth.log | Failed password, Accepted, sudo |
| syslog | error, warning, critical |
| kern.log | segfault, oom-killer |
| audit.log | execve, syscalls |

### Comandos

```bash
# Ver logs
journalctl -u sshd
journalctl --since "1 hour ago"
tail -f /var/log/auth.log
grep "Failed" /var/log/auth.log
```

## Network Logs

### Firewall

```
Campos comunes:
- Timestamp
- Source IP/Port
- Destination IP/Port
- Protocol
- Action (allow/deny)
- Bytes
- Application
- Rule name
```

### Proxy/Web Filter

```
Campos comunes:
- Timestamp
- Source IP
- User
- URL/Domain
- Category
- Action (allow/block)
- Bytes
- User-Agent
```

### DNS

```
Campos comunes:
- Timestamp
- Source IP
- Query name
- Query type (A, AAAA, TXT, MX)
- Response
- Response code
```

### IDS/IPS

```
Campos comunes:
- Timestamp
- Source/Dest IP
- Signature ID
- Signature name
- Severity
- Action
- Packet data
```

## Application Logs

### Web Server (Apache/Nginx)

```
Access Log:
IP - - [timestamp] "METHOD /path HTTP/1.1" status bytes "referer" "user-agent"

Error Log:
[timestamp] [level] [pid] [client IP] message
```

### Database

```
MySQL: /var/log/mysql/
MSSQL: SQL Server logs
Oracle: Alert log, Audit trail
```

### Email

```
Exchange: Message Tracking Logs
O365: Unified Audit Log
Postfix: /var/log/mail.log
```

## Cloud Logs

### AWS

```
CloudTrail     - API calls
VPC Flow Logs  - Network traffic
GuardDuty      - Threat detection
CloudWatch     - Metrics and logs
S3 Access Logs - Object access
```

### Azure

```
Activity Log        - Control plane
Sign-in Logs       - Authentication
Audit Logs         - Changes
NSG Flow Logs      - Network
Azure AD Logs      - Identity
```

### GCP

```
Cloud Audit Logs   - API calls
VPC Flow Logs      - Network
Cloud Logging      - All logs
```

## Log Normalization

### Campos Comunes

```
timestamp     → _time
source_ip     → src_ip, client_ip
dest_ip       → dst_ip, server_ip
source_port   → src_port
dest_port     → dst_port
user          → username, account
action        → event_type, operation
status        → result_code
```

### Formatos

```
Syslog    - RFC 3164/5424
CEF       - Common Event Format
LEEF      - Log Event Extended Format
JSON      - Key-value pairs
CSV       - Comma separated
```

## SIEM Ingest

### Splunk

```
# Universal Forwarder config
[monitor:///var/log/auth.log]
sourcetype = linux_secure

# Windows Event Log
[WinEventLog://Security]
disabled = 0
```

### Elastic

```yaml
# Filebeat config
filebeat.inputs:
- type: log
  paths:
    - /var/log/auth.log

# Winlogbeat
winlogbeat.event_logs:
  - name: Security
```

## Retention Guidelines

```
Tipo            | Retencion Minima
----------------|------------------
Security        | 1 año
Firewall        | 90 dias
Proxy           | 90 dias
DNS             | 30 dias
Application     | 30-90 dias
Network Flow    | 30 dias
```
