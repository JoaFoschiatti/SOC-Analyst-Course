---
created: 2025-01-20
type: incident
incident_type: phishing
severity: critical
status: resolved
ttd: 30 minutes
ttr: 6 hours
tags:
  - incidente
  - caso-estudio
  - phishing
  - spear-phishing
  - bec
  - executive
mitre_tactics:
  - Initial Access
  - Execution
mitre_techniques:
  - T1566.001
  - T1204.002
---

# Caso 002: Spear Phishing - Ataque a CEO (BEC)

## Resumen Ejecutivo

| Campo | Valor |
|-------|-------|
| Fecha Deteccion | 2025-01-20 14:30 UTC |
| Fuente de Alerta | CFO reporto email sospechoso |
| Tipo de Incidente | Business Email Compromise (BEC) |
| Sistemas Afectados | Email CEO, potencial fraude financiero |
| Impacto | Intento de transferencia de $150,000 (bloqueada) |
| Estado Final | Resuelto - Fraude prevenido |

### Descripcion

Un atacante sofisticado comprometio la cuenta de email del CEO y la uso para enviar instrucciones de transferencia urgente al CFO. El ataque incluyo investigacion previa del target (OSINT) y timing preciso cuando el CEO estaba de viaje. El CFO detecto anomalias en el email y reporto antes de ejecutar la transferencia.

---

## Timeline del Incidente

| Timestamp (UTC) | Evento | Fuente | Observaciones |
|-----------------|--------|--------|---------------|
| 2025-01-15 | Reconocimiento OSINT | N/A | CEO anuncia viaje en LinkedIn |
| 2025-01-18 22:00 | Phishing email a CEO | Email logs | "Your flight itinerary" |
| 2025-01-18 22:15 | CEO hace clic en link | Proxy logs | Descarga "itinerary.pdf.exe" |
| 2025-01-18 22:16 | Malware ejecutado | EDR | Info stealer instalado |
| 2025-01-19 03:00 | Credenciales exfiltradas | N/A | Sesion de O365 robada |
| 2025-01-19 04:00 | Login desde VPN anonima | Azure AD | IP: 45.33.32.156 |
| 2025-01-19 04:30 | Atacante lee emails | O365 logs | Busca informacion financiera |
| 2025-01-20 10:00 | Atacante crea regla de reenvio | O365 logs | Oculta replies |
| 2025-01-20 14:00 | Email fraudulento a CFO | Email logs | Solicitud de transferencia |
| 2025-01-20 14:30 | CFO reporta email sospechoso | Helpdesk ticket | "El CEO nunca escribe asi" |
| 2025-01-20 14:35 | SOC inicia investigacion | SIEM | Prioridad: Critical |
| 2025-01-20 15:00 | Cuenta CEO bloqueada | IT action | Contencion inmediata |
| 2025-01-20 16:00 | Malware identificado en laptop | EDR | Info stealer: AgentTesla |
| 2025-01-20 18:00 | Laptop reimageada | IT action | Clean install |
| 2025-01-20 20:00 | Cuenta CEO restaurada con MFA | IT action | Nuevo password + MFA |
| 2025-01-20 20:30 | Incidente cerrado | SOC | Resuelto |

---

## Indicadores de Compromiso (IOCs)

### IPs Maliciosas

```
45.33.32.156      # VPN anonima usada por atacante
193.142.146.35    # C2 server del malware
91.92.128.50      # Hosting del phishing inicial
```

### Dominios

```
travelupdates-notifications[.]com    # Phishing inicial
secure-filestorage[.]net             # Hosting del malware
```

### Hashes (MD5/SHA256)

```
# itinerary.pdf.exe (AgentTesla variant)
MD5: 3f7b2c8d9e1a4b5c6d7e8f9a0b1c2d3e
SHA256: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f2
```

### URLs

```
hxxps://travelupdates-notifications[.]com/view/itinerary.php
hxxps://secure-filestorage[.]net/download/itinerary.pdf.exe
```

### Otros Indicadores

```
# Email fraudulento
Subject: "Urgent: Wire Transfer Needed Today"
From: ceo@company.com (cuenta legitima comprometida)
Caracteristicas:
- Urgencia extrema
- Solicitud de confidencialidad
- Monto redondo ($150,000)
- Cuenta bancaria en el extranjero
- Indicacion de no llamar

# Regla de reenvio maliciosa
Rule Name: "."
Condition: From contains "cfo" OR Subject contains "wire" OR Subject contains "transfer"
Action: Move to Deleted Items + Forward to external@protonmail.com
```

---

## Analisis

### Alerta Inicial

**Descripcion:** El CFO contacto al helpdesk porque recibio un email del CEO solicitando una transferencia urgente, pero noto que el tono y estilo de escritura eran diferentes a lo habitual.

**Fuente:** Reporte de usuario (Human detection)

**Severidad Inicial:** Critical (VIP + fraude financiero potencial)

### Investigacion

#### Que se observo?

1. **Reconocimiento Previo:**
   - CEO publico en LinkedIn sobre viaje de negocios
   - Atacante uso esta info para timing del ataque
   - Email inicial era sobre "itinerario de vuelo"

2. **Compromise del CEO:**
   - Phishing email personalizado con tema de viaje
   - Malware disfrazado como PDF
   - Info stealer capturo credenciales de O365
   - Atacante accedio durante horario nocturno

3. **Preparacion del Fraude:**
   - Atacante leyo emails para entender relaciones
   - Identifico proceso de aprobacion de pagos
   - Creo regla para ocultar respuestas
   - Espero momento oportuno

4. **Intento de Fraude:**
   - Email convincente imitando estilo del CEO
   - Solicitud de transferencia "urgente y confidencial"
   - Cuenta en banco de Hong Kong

#### Cual fue el vector de ataque?

**Vector Principal:** Spear Phishing con Malware (T1566.001 + T1204.002)

Kill Chain:
1. Reconnaissance - OSINT en LinkedIn
2. Weaponization - AgentTesla info stealer
3. Delivery - Email con tema de viaje
4. Exploitation - Usuario ejecuto malware
5. Installation - Info stealer persistente
6. C2 - Exfiltracion de credenciales
7. Actions - BEC fraud attempt

#### Que sistemas fueron comprometidos?

| Sistema | Afectacion | Datos Expuestos |
|---------|------------|-----------------|
| Laptop CEO | Malware instalado | Credenciales guardadas |
| O365 - CEO | Acceso no autorizado | Emails, contactos, calendario |
| N/A | Fraude prevenido | $150,000 (no transferido) |

### Root Cause Analysis

**Causa raiz:**
1. CEO no tenia MFA habilitado
2. Endpoint protection no detecto malware inicialmente
3. Falta de politica contra ejecutables en emails

**Vulnerabilidad explotada:**
- Human factor - CEO hizo clic en link malicioso
- Falta de MFA en cuenta ejecutiva
- Politica de email permisiva

---

## Acciones Tomadas

### Fase 1: Deteccion e Identificacion

- [x] Validar que email fraudulento vino de cuenta real del CEO
- [x] Revisar logs de Azure AD para actividad sospechosa
- [x] Identificar origen del compromiso (laptop CEO)
- [x] Correlacionar con actividad de red/EDR

### Fase 2: Contencion

- [x] Bloquear cuenta del CEO inmediatamente
- [x] Revocar todas las sesiones activas
- [x] Aislar laptop del CEO de la red
- [x] Notificar al departamento financiero (hold all wire transfers)
- [x] Bloquear IOCs en perimetro

### Fase 3: Erradicacion

- [x] Reimagear laptop del CEO
- [x] Eliminar reglas de reenvio maliciosas
- [x] Buscar malware en otros sistemas (lateral movement check)
- [x] Cambiar password y habilitar MFA
- [x] Revocar tokens OAuth

### Fase 4: Recuperacion

- [x] Restaurar laptop con imagen limpia
- [x] Rehabilitar cuenta CEO con MFA
- [x] Verificar integridad del mailbox
- [x] Comunicar a empleados sobre intento de BEC
- [x] Monitoreo intensivo 7 dias

---

## Evidencia Recolectada

| Tipo | Descripcion | Hash | Ubicacion |
|------|-------------|------|-----------|
| Malware | itinerary.pdf.exe | SHA256: a1b2c3... | /evidence/caso002/malware.zip |
| Memory | RAM dump de laptop | SHA256: d4e5f6... | /evidence/caso002/memdump.raw |
| Email | Phishing inicial | SHA256: g7h8i9... | /evidence/caso002/phish.eml |
| Email | Email fraudulento | SHA256: j1k2l3... | /evidence/caso002/bec.eml |
| Logs | Azure AD logs | SHA256: m4n5o6... | /evidence/caso002/aad.json |
| Screenshot | Regla de reenvio | N/A | /evidence/caso002/rule.png |

---

## Mapeo MITRE ATT&CK

| Tactica | Tecnica | ID | Evidencia |
|---------|---------|-----|-----------|
| Reconnaissance | Gather Victim Identity Info | T1589 | LinkedIn OSINT |
| Resource Development | Acquire Infrastructure | T1583 | Dominios phishing |
| Initial Access | Phishing: Spearphishing Attachment | T1566.001 | Email con malware |
| Execution | User Execution: Malicious File | T1204.002 | CEO ejecuto .exe |
| Credential Access | Input Capture: Credential API Hooking | T1056.004 | AgentTesla |
| Collection | Email Collection | T1114 | Lectura de mailbox |
| Exfiltration | Exfiltration Over C2 Channel | T1041 | Credenciales enviadas a C2 |
| Impact | Financial Theft | T1657 | Intento de wire fraud |

---

## Lecciones Aprendidas

### Que funciono bien?

- **Deteccion humana:** CFO noto que algo estaba mal
- **Respuesta rapida:** Contencion en menos de 30 minutos
- **Proceso financiero:** Requerimiento de confirmacion verbal previno perdida
- **Comunicacion:** Escalacion inmediata a management

### Que se puede mejorar?

- MFA debe ser obligatorio para TODOS, especialmente ejecutivos
- EDR deberia haber detectado AgentTesla
- Politica de email deberia bloquear .exe attachments
- Training especifico para VIPs sobre targeted attacks
- Alerta automatica para reglas de reenvio sospechosas

### Recomendaciones

- [x] MFA obligatorio para todos los ejecutivos (inmediato)
- [x] Bloquear ejecucion de archivos desde email
- [x] Configurar alertas para reglas de reenvio
- [ ] Training trimestral de BEC awareness para finanzas
- [ ] Implementar politica de confirmacion verbal para transferencias > $10,000
- [ ] Revisar y limitar informacion publica de ejecutivos
- [ ] Implementar proteccion adicional para VIPs (ATP)

---

## Analisis de Malware

### AgentTesla Overview

```
Tipo: Information Stealer / RAT
Familia: AgentTesla
Persistencia: Registry Run Key
Capacidades:
- Keylogging
- Screen capture
- Clipboard capture
- Browser credential theft
- Email client credential theft
- FTP client credential theft

C2 Communication:
- Protocol: SMTP
- Exfil: Credenciales enviadas via email a atacante
```

### Indicadores en Sistema

```
# Persistencia
Registry: HKCU\Software\Microsoft\Windows\CurrentVersion\Run
Value: "WindowsUpdate" = "C:\Users\CEO\AppData\Roaming\svchost.exe"

# Archivos
C:\Users\CEO\AppData\Roaming\svchost.exe
C:\Users\CEO\AppData\Local\Temp\log.tmp (keylog file)
```

---

## Queries de Deteccion

### KQL - Azure AD

```kql
// Logins desde ubicaciones nuevas para VIPs
let VIPs = dynamic(["ceo@company.com", "cfo@company.com", "coo@company.com"]);
SigninLogs
| where TimeGenerated > ago(7d)
| where UserPrincipalName in (VIPs)
| where ResultType == 0
| summarize Locations=make_set(Location) by UserPrincipalName
| where array_length(Locations) > 3

// Reglas de reenvio creadas
AuditLogs
| where TimeGenerated > ago(24h)
| where OperationName == "Set-Mailbox" or OperationName == "New-InboxRule"
| where TargetResources has "forward"
```

### Splunk SPL

```spl
# Buscar ejecucion de archivos desde Temp
index=edr sourcetype=process_creation
| where match(process_path, "(?i)\\\\temp\\\\.*\\.exe$")
| where match(parent_process, "(?i)outlook|thunderbird")
| stats count by host, user, process_name, parent_process
```

---

## Referencias

- [[05-Tipos-Ataques/01-Social-Engineering/Spear-Phishing|Modulo: Spear Phishing]]
- [[10-Incident-Response/02-Playbooks/Playbook-Phishing|Playbook: Phishing]]
- [[11-Malware-Analysis/01-Fundamentos/Tipos-Malware|Modulo: Tipos de Malware]]
- [FBI: Business Email Compromise](https://www.fbi.gov/scams-and-safety/common-scams-and-crimes/business-email-compromise)
- [MITRE: AgentTesla](https://attack.mitre.org/software/S0331/)
