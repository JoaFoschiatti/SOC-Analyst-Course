---
created: 2025-01-28
type: incident
incident_type: bruteforce
severity: high
status: resolved
ttd: 30 minutes
ttr: 4 hours
tags:
  - incidente
  - caso-estudio
  - bruteforce
  - rdp
  - windows
  - password-spray
mitre_tactics:
  - Credential Access
  - Initial Access
  - Lateral Movement
mitre_techniques:
  - T1110.003
  - T1078
  - T1021.001
---

# Caso 021: RDP Password Spray Attack

## Resumen Ejecutivo

| Campo | Valor |
|-------|-------|
| Fecha Deteccion | 2025-01-28 08:30 UTC |
| Fuente de Alerta | SIEM - Multiple 4625 events |
| Tipo de Incidente | Password Spray - RDP |
| Sistemas Afectados | 15 Windows servers, AD |
| Impacto | 2 cuentas comprometidas, lateral movement |
| Estado Final | Resuelto - Cuentas recuperadas |

### Descripcion

Ataque de password spray sofisticado contra RDP expuesto en la DMZ. El atacante uso una lista de usuarios obtenida previamente (probablemente via OSINT o breach anterior) y probo un password comun por ronda para evitar lockouts. Dos cuentas fueron comprometidas, permitiendo lateral movement antes de la deteccion.

---

## Timeline del Incidente

| Timestamp (UTC) | Evento | Fuente | Observaciones |
|-----------------|--------|--------|---------------|
| 2025-01-28 02:00 | Inicio password spray | Event Logs | Ronda 1: "Winter2025!" |
| 2025-01-28 02:30 | Pausa de 30 min | N/A | Evasion de lockout |
| 2025-01-28 03:00 | Ronda 2 | Event Logs | "Company2025!" |
| 2025-01-28 03:30 | Pausa | N/A | |
| 2025-01-28 04:00-07:00 | Rondas 3-8 | Event Logs | Passwords variados |
| 2025-01-28 07:15 | Primer compromiso | Event Logs | jsmith - 4624 |
| 2025-01-28 07:20 | Segundo compromiso | Event Logs | mgarcia - 4624 |
| 2025-01-28 07:30 | Lateral movement | Event Logs | RDP a otros servers |
| 2025-01-28 08:00 | Mimikatz ejecutado | EDR | Credential dump |
| 2025-01-28 08:30 | Alerta SIEM | SIEM | Pattern detected |
| 2025-01-28 08:35 | SOC triage | Investigation | Confirma ataque |
| 2025-01-28 08:45 | Cuentas bloqueadas | AD | jsmith, mgarcia |
| 2025-01-28 09:00 | Sesiones terminadas | Servers | RDP sessions killed |
| 2025-01-28 10:00 | Forensics completo | IR | Scope determined |
| 2025-01-28 12:00 | Hardening aplicado | IT | NLA, MFA |
| 2025-01-28 12:30 | Incidente cerrado | SOC | |

---

## Indicadores de Compromiso (IOCs)

### IPs Maliciosas

```
# Origen del password spray
103.75.201.45     # VPS - Paises Bajos
185.220.101.33    # VPS - Alemania

# Usadas para lateral movement
N/A - Solo movimiento interno
```

### Cuentas Comprometidas

```
jsmith@company.local
mgarcia@company.local
```

### Passwords Usados en Spray

```
Ronda 1: Winter2025!
Ronda 2: Company2025!
Ronda 3: Password123!
Ronda 4: Welcome2025!
Ronda 5: January2025!
Ronda 6: Companyname1!
Ronda 7: Summer2024!
Ronda 8: Spring2025!    <- Exito para 2 cuentas
```

### Herramientas Detectadas

```
mimikatz.exe
SharpHound.exe (AD enumeration)
```

---

## Analisis

### Alerta Inicial

**Descripcion:** SIEM detecto patron de Event ID 4625 (failed logon) distribuido: multiples usuarios, mismo password, intervalos regulares - caracteristico de password spray.

**Fuente:** Windows Security Event Logs + SIEM correlation

**Severidad Inicial:** Medium → High (post compromiso confirmado)

### Investigacion

#### Patron del Password Spray

```
CARACTERISTICAS DETECTADAS:

1. Timing
   - Rondas cada 30 minutos
   - Diseñado para evitar lockout (threshold: 5 en 15 min)
   - Ejecucion durante la noche

2. Targeting
   - Lista de ~200 usuarios
   - Usuarios reales (no random)
   - Probablemente de LinkedIn o breach

3. Passwords
   - Patron estacional + año
   - Nombre de empresa + numeros
   - Cumplen politica de complejidad

4. Source
   - 2 IPs rotando
   - VPS anonimos
   - Sin conexion a campañas conocidas
```

#### Event Log Analysis

```
# Event ID 4625 - Failed Logon
<Event xmlns="...">
  <EventData>
    <Data Name="TargetUserName">jsmith</Data>
    <Data Name="TargetDomainName">COMPANY</Data>
    <Data Name="Status">0xC000006D</Data>
    <Data Name="SubStatus">0xC000006A</Data>  <!-- Wrong password -->
    <Data Name="LogonType">10</Data>           <!-- RDP -->
    <Data Name="IpAddress">103.75.201.45</Data>
  </EventData>
</Event>

# Patron temporal (extracto)
02:00:01 - user1 - Failed - Winter2025!
02:00:02 - user2 - Failed - Winter2025!
02:00:03 - user3 - Failed - Winter2025!
...
03:00:01 - user1 - Failed - Company2025!
...
```

#### Actividad Post-Compromiso

```powershell
# Acciones del atacante (reconstruidas de logs)

# 07:15 - Login jsmith via RDP
# 07:16 - Reconocimiento inicial
whoami /all
net user /domain
net group "Domain Admins" /domain

# 07:25 - Intento de privilege escalation
# Download de mimikatz (bloqueado por AV inicialmente)

# 07:30 - Lateral movement a otros servers
# RDP a SRV-FILE-01 (10.0.1.50)
# RDP a SRV-APP-02 (10.0.1.60)

# 08:00 - Mimikatz ejecutado (variante que bypasso AV)
mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" exit

# 08:10 - SharpHound para AD mapping
SharpHound.exe -c All
```

#### Sistemas Comprometidos

| Sistema | Acceso | Nivel | Acciones |
|---------|--------|-------|----------|
| SRV-DMZ-01 | jsmith RDP | User | Recon, pivot |
| SRV-DMZ-02 | mgarcia RDP | User | Recon |
| SRV-FILE-01 | jsmith lateral | User | Mimikatz |
| SRV-APP-02 | jsmith lateral | User | SharpHound |

### Root Cause Analysis

**Causa raiz:**
1. RDP expuesto a Internet sin MFA
2. Passwords predecibles (patron empresa+año)
3. Falta de NLA (Network Level Authentication)
4. Politica de lockout muy permisiva

**Vulnerabilidades:**
- CWE-307: Improper Restriction of Authentication Attempts
- CWE-521: Weak Password Requirements

---

## Acciones Tomadas

### Fase 1: Deteccion e Identificacion

- [x] Alerta de SIEM analizada
- [x] Patron de password spray confirmado
- [x] Logins exitosos identificados
- [x] Scope de lateral movement determinado

### Fase 2: Contencion

- [x] Cuentas comprometidas deshabilitadas
- [x] Sesiones RDP activas terminadas
- [x] IPs atacantes bloqueadas
- [x] RDP a DMZ deshabilitado temporalmente

### Fase 3: Erradicacion

- [x] Busqueda de persistence (scheduled tasks, services)
- [x] Verificacion de AD (nuevas cuentas, cambios)
- [x] Limpieza de herramientas de ataque
- [x] Password reset de cuentas comprometidas

### Fase 4: Recuperacion

- [x] Cuentas rehabilitadas con passwords fuertes
- [x] MFA implementado para RDP
- [x] NLA habilitado
- [x] VPN requerida para acceso remoto
- [x] Monitoreo intensivo 72 horas

---

## Evidencia Recolectada

| Tipo | Descripcion | Hash | Ubicacion |
|------|-------------|------|-----------|
| Logs | Security Event Logs | SHA256: a1b2... | /evidence/caso021/evtx/ |
| Malware | mimikatz.exe | SHA256: c3d4... | /evidence/caso021/malware/ |
| Malware | SharpHound.exe | SHA256: e5f6... | /evidence/caso021/malware/ |
| AD | BloodHound data generada | SHA256: g7h8... | /evidence/caso021/ad_enum.zip |
| Network | RDP session logs | SHA256: i9j0... | /evidence/caso021/rdp_logs/ |

---

## Mapeo MITRE ATT&CK

| Tactica | Tecnica | ID | Evidencia |
|---------|---------|-----|-----------|
| Credential Access | Brute Force: Password Spraying | T1110.003 | 8 rondas de spray |
| Initial Access | Valid Accounts | T1078.002 | 2 cuentas comprometidas |
| Lateral Movement | Remote Desktop Protocol | T1021.001 | RDP a 4 servers |
| Credential Access | OS Credential Dumping: LSASS | T1003.001 | Mimikatz |
| Discovery | Domain Trust Discovery | T1482 | SharpHound |
| Discovery | Account Discovery | T1087.002 | net commands |

---

## Lecciones Aprendidas

### Que funciono bien?

- SIEM detecto el patron de spray
- Respuesta fue rapida una vez alertados
- Lateral movement fue limitado
- Sin exfiltracion de datos confirmada

### Que se puede mejorar?

- RDP no deberia estar expuesto directamente
- MFA es critico para acceso remoto
- Passwords predecibles deben ser prohibidos
- Deteccion de password spray debe ser mas rapida

### Recomendaciones

- [x] VPN obligatoria para acceso RDP
- [x] MFA para todos los accesos remotos
- [x] NLA habilitado en todos los servers
- [x] Banned password list (empresa, estaciones, años)
- [ ] Implementar Azure AD Password Protection
- [ ] Reducir ventana de lockout
- [ ] Honey accounts para deteccion temprana
- [ ] EDR con proteccion de credentials

---

## Deteccion de Password Spray

### Sigma Rule

```yaml
title: Password Spray Detection
id: caso021-001
status: experimental
description: Detects password spray pattern
logsource:
    product: windows
    service: security
detection:
    selection:
        EventID: 4625
        LogonType: 10
    timeframe: 30m
    condition: selection | count(TargetUserName) by IpAddress > 20
level: high
```

### KQL Detection

```kql
SecurityEvent
| where EventID == 4625
| where LogonType == 10
| summarize
    FailedAttempts = count(),
    UniqueUsers = dcount(TargetUserName),
    Passwords = make_set(SubStatus)
    by SourceIP = IpAddress, bin(TimeGenerated, 30m)
| where UniqueUsers > 10 and FailedAttempts > 50
| project TimeGenerated, SourceIP, UniqueUsers, FailedAttempts
```

### Splunk SPL

```spl
index=windows EventCode=4625 Logon_Type=10
| bin _time span=30m
| stats dc(Account_Name) as unique_users, count as attempts by src_ip, _time
| where unique_users > 10 AND attempts > 50
| sort -attempts
```

---

## Hardening RDP

### Group Policy

```
Computer Configuration > Policies > Windows Settings > Security Settings

Account Lockout Policy:
- Account lockout threshold: 5 attempts
- Account lockout duration: 30 minutes
- Reset account lockout counter after: 15 minutes

Local Policies > Security Options:
- Network access: Do not allow anonymous enumeration
- Interactive logon: Do not display last user name
```

### Registry/NLA

```powershell
# Habilitar NLA
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "UserAuthentication" -Value 1

# Verificar
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "UserAuthentication"
```

### Firewall

```powershell
# Bloquear RDP desde Internet (permitir solo VPN)
New-NetFirewallRule -DisplayName "Block RDP from Internet" `
    -Direction Inbound -Protocol TCP -LocalPort 3389 `
    -RemoteAddress 0.0.0.0/0 -Action Block

New-NetFirewallRule -DisplayName "Allow RDP from VPN" `
    -Direction Inbound -Protocol TCP -LocalPort 3389 `
    -RemoteAddress 10.100.0.0/16 -Action Allow  # VPN subnet
```

---

## Estadisticas del Ataque

```
Duracion total: 5h 15m
Rondas de spray: 8
Usuarios targeted: ~200
Passwords probados: 8 (uno por ronda)
Intentos totales: ~1,600
Tasa de exito: 0.125% (2/1600)
Tiempo a compromiso: 5h
Tiempo de permanencia: 1h 15m
```

---

## Comparacion: Brute Force vs Password Spray

| Aspecto | Brute Force | Password Spray |
|---------|-------------|----------------|
| Target | 1 usuario, muchos passwords | Muchos usuarios, pocos passwords |
| Velocidad | Rapido | Lento (evita lockout) |
| Deteccion | Facil (muchos fallos) | Dificil (distribuido) |
| Lockout | Dispara lockout | Evita lockout |
| Efectividad | Baja | Alta contra passwords comunes |

---

## Referencias

- [[06-Logs-Analisis/02-Windows-Logs/Security-Log|Modulo: Security Log]]
- [[10-Incident-Response/02-Playbooks/Playbook-BruteForce|Playbook: Brute Force]]
- [[Recursos/Cheatsheets/PowerShell-Commands|Cheatsheet: PowerShell]]
- [Microsoft: Defending Against Password Spray](https://docs.microsoft.com/security/compass/password-spray)
- [MITRE: Password Spraying](https://attack.mitre.org/techniques/T1110/003/)
