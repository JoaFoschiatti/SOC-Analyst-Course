---
created: 2025-01-25
type: incident
incident_type: bruteforce
severity: medium
status: resolved
ttd: 15 minutes
ttr: 2 hours
tags:
  - incidente
  - caso-estudio
  - bruteforce
  - ssh
  - linux
  - credential-attack
mitre_tactics:
  - Credential Access
  - Initial Access
mitre_techniques:
  - T1110.001
  - T1078
---

# Caso 020: SSH Brute Force Attack

## Resumen Ejecutivo

| Campo | Valor |
|-------|-------|
| Fecha Deteccion | 2025-01-25 14:30 UTC |
| Fuente de Alerta | SIEM - SSH authentication failures threshold |
| Tipo de Incidente | Brute Force - SSH |
| Sistemas Afectados | 3 Linux servers (DMZ) |
| Impacto | 1 cuenta comprometida (usuario debil) |
| Estado Final | Resuelto - Acceso bloqueado |

### Descripcion

Un atacante externo realizo un ataque de fuerza bruta contra servicios SSH expuestos en la DMZ. Despues de aproximadamente 5,000 intentos, logro comprometer una cuenta de servicio con password debil ("summer2024"). El acceso fue detectado rapidamente y contenido antes de que el atacante pudiera realizar acciones adicionales.

---

## Timeline del Incidente

| Timestamp (UTC) | Evento | Fuente | Observaciones |
|-----------------|--------|--------|---------------|
| 2025-01-25 12:00 | Inicio de brute force | SSH logs | IP: 45.227.255.99 |
| 2025-01-25 12:00-14:15 | ~5,000 intentos fallidos | SSH logs | Multiples usuarios |
| 2025-01-25 14:15 | Login exitoso | SSH logs | Usuario: svc_backup |
| 2025-01-25 14:30 | Alerta SIEM | SIEM | "SSH brute force detected" |
| 2025-01-25 14:32 | SOC triage | Investigation | Confirma ataque |
| 2025-01-25 14:35 | Identificacion de compromiso | Log analysis | Login exitoso encontrado |
| 2025-01-25 14:40 | Sesion terminada | SSH | kill session |
| 2025-01-25 14:45 | IP bloqueada | Firewall | 45.227.255.99 |
| 2025-01-25 14:50 | Cuenta deshabilitada | Linux | svc_backup |
| 2025-01-25 15:30 | Analisis de actividad | Forensics | Verificar acciones |
| 2025-01-25 16:00 | Hardening implementado | Sysadmin | fail2ban, key-only |
| 2025-01-25 16:30 | Incidente cerrado | SOC | Resuelto |

---

## Indicadores de Compromiso (IOCs)

### IPs Maliciosas

```
# Origen del ataque
45.227.255.99     # Brasil - VPS provider

# Otras IPs relacionadas (misma campaña)
185.220.100.252   # TOR exit node
23.129.64.210     # Hosting provider
```

### Usernames Intentados

```
root
admin
administrator
user
test
oracle
postgres
mysql
ftpuser
backup
svc_backup    <- EXITOSO
www-data
nginx
apache
deploy
```

### Passwords Intentados (sample)

```
123456
password
admin123
root123
summer2024    <- EXITOSO
winter2023
qwerty
letmein
changeme
P@ssw0rd
```

---

## Analisis

### Alerta Inicial

**Descripcion:** SIEM genero alerta cuando el umbral de 100 autenticaciones fallidas en 5 minutos fue superado desde una sola IP.

**Fuente:** Wazuh SIEM + fail2ban logs

**Severidad Inicial:** Medium (elevada a High despues de confirmar compromiso)

### Investigacion

#### Patron del Ataque

```
Tipo: Password Spraying + Brute Force hibrido

Fase 1 (12:00-13:00):
- Password spraying con passwords comunes
- ~1,500 intentos
- Usuarios: root, admin, user, test

Fase 2 (13:00-14:00):
- Diccionario contra usuarios especificos
- ~2,000 intentos
- Foco en cuentas de servicio

Fase 3 (14:00-14:15):
- Brute force intensivo contra svc_backup
- ~1,500 intentos
- Exito con "summer2024"
```

#### Logs de Ataque

```bash
# Ejemplos de intentos fallidos (/var/log/auth.log)
Jan 25 12:00:15 srv-dmz-01 sshd[12345]: Failed password for root from 45.227.255.99 port 54321 ssh2
Jan 25 12:00:16 srv-dmz-01 sshd[12346]: Failed password for admin from 45.227.255.99 port 54322 ssh2
Jan 25 12:00:17 srv-dmz-01 sshd[12347]: Failed password for invalid user oracle from 45.227.255.99 port 54323 ssh2
...

# Login exitoso
Jan 25 14:15:33 srv-dmz-01 sshd[15678]: Accepted password for svc_backup from 45.227.255.99 port 55555 ssh2
Jan 25 14:15:33 srv-dmz-01 sshd[15678]: pam_unix(sshd:session): session opened for user svc_backup
```

#### Actividad Post-Compromiso

```bash
# Comandos ejecutados por el atacante (bash_history)
14:15:45 $ whoami
14:15:47 $ id
14:15:50 $ uname -a
14:16:02 $ cat /etc/passwd
14:16:15 $ sudo -l
14:16:30 $ w
14:16:45 $ -- sesion terminada por SOC --
```

#### Sistemas Afectados

| Server | IP | Intentos | Compromiso |
|--------|-----|----------|------------|
| srv-dmz-01 | 10.10.1.10 | 2,500 | SI - svc_backup |
| srv-dmz-02 | 10.10.1.11 | 1,500 | NO |
| srv-dmz-03 | 10.10.1.12 | 1,000 | NO |

### Root Cause Analysis

**Causa raiz:**
1. Password debil en cuenta de servicio
2. SSH con autenticacion por password habilitada
3. Falta de fail2ban en servidor comprometido
4. Cuenta de servicio sin MFA

**Vulnerabilidad:**
- CWE-521: Weak Password Requirements
- CWE-307: Improper Restriction of Excessive Authentication Attempts

---

## Acciones Tomadas

### Fase 1: Deteccion e Identificacion

- [x] Alerta de SIEM revisada
- [x] Logs de SSH analizados
- [x] Login exitoso identificado
- [x] Sesion activa confirmada

### Fase 2: Contencion

- [x] Sesion SSH terminada (kill)
- [x] IP atacante bloqueada en firewall
- [x] Cuenta svc_backup deshabilitada
- [x] Password cambiado preventivamente

### Fase 3: Erradicacion

- [x] Verificar no hay backdoors (authorized_keys, cron)
- [x] Revisar archivos modificados
- [x] Verificar no hay procesos maliciosos
- [x] Limpiar bash_history para preservar evidencia

### Fase 4: Recuperacion

- [x] Cuenta rehabilitada con password fuerte
- [x] SSH key-only authentication configurado
- [x] fail2ban instalado y configurado
- [x] Monitoreo aumentado por 48 horas

---

## Evidencia Recolectada

| Tipo | Descripcion | Hash | Ubicacion |
|------|-------------|------|-----------|
| Logs | auth.log del servidor | SHA256: a1b2... | /evidence/caso020/auth.log |
| Logs | secure log | SHA256: c3d4... | /evidence/caso020/secure |
| History | bash_history del atacante | SHA256: e5f6... | /evidence/caso020/history |
| Config | sshd_config original | SHA256: g7h8... | /evidence/caso020/sshd_config |

---

## Mapeo MITRE ATT&CK

| Tactica | Tecnica | ID | Evidencia |
|---------|---------|-----|-----------|
| Credential Access | Brute Force: Password Guessing | T1110.001 | 5,000 intentos |
| Initial Access | Valid Accounts: Local Accounts | T1078.003 | svc_backup login |
| Discovery | System Information Discovery | T1082 | uname, /etc/passwd |
| Discovery | Account Discovery | T1087 | id, whoami |

---

## Lecciones Aprendidas

### Que funciono bien?

- SIEM detecto el ataque en tiempo razonable
- Contencion fue rapida (< 30 min desde deteccion)
- Atacante no tuvo tiempo de hacer dano
- Logs estaban disponibles para analisis

### Que se puede mejorar?

- Passwords de cuentas de servicio deben ser fuertes
- SSH deberia usar solo autenticacion por key
- fail2ban deberia estar en todos los servers
- Alertas deberian ser mas tempranas

### Recomendaciones

- [x] Implementar politica de passwords fuertes
- [x] SSH key-only para todos los servers
- [x] fail2ban en toda la infraestructura
- [x] Rate limiting en firewall
- [ ] Implementar MFA para SSH (Google Authenticator)
- [ ] VPN requerida para acceso SSH
- [ ] Reducir superficie de ataque (menos servers expuestos)

---

## Configuracion de Hardening

### fail2ban Configuration

```ini
# /etc/fail2ban/jail.local
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 5
bantime = 3600
findtime = 600
ignoreip = 10.0.0.0/8 192.168.0.0/16
```

### SSH Hardening

```bash
# /etc/ssh/sshd_config

# Deshabilitar password authentication
PasswordAuthentication no
ChallengeResponseAuthentication no

# Solo key-based
PubkeyAuthentication yes

# Deshabilitar root login
PermitRootLogin no

# Usuarios permitidos
AllowUsers admin deployer

# Rate limiting
MaxAuthTries 3
MaxSessions 3
LoginGraceTime 30

# Logging
LogLevel VERBOSE
```

### Firewall Rules

```bash
# Rate limiting SSH
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --set
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 60 --hitcount 4 -j DROP
```

---

## Queries de Deteccion

### Wazuh Rule

```xml
<rule id="100100" level="10">
    <if_sid>5710</if_sid>
    <match>Failed password</match>
    <same_source_ip />
    <options>alert_by_email</options>
    <description>SSH brute force attack detected</description>
    <group>authentication_failures,</group>
</rule>
```

### KQL (Elastic)

```kql
event.category: "authentication"
AND event.outcome: "failure"
AND process.name: "sshd"
| stats count() by source.ip
| where count_ > 50
```

### Splunk SPL

```spl
index=linux sourcetype=linux_secure "Failed password"
| stats count by src_ip
| where count > 50
| sort -count
```

---

## Estadisticas del Ataque

```
Total intentos: 5,000
Duracion: 2h 15m
Velocidad: ~37 intentos/minuto
Usuarios unicos probados: 15
Passwords unicos probados: ~333 por usuario
Tasa de exito: 0.02% (1/5000)
```

---

## Referencias

- [[06-Logs-Analisis/01-Linux-Logs/Auth-Log|Modulo: Auth Log]]
- [[10-Incident-Response/02-Playbooks/Playbook-BruteForce|Playbook: Brute Force]]
- [[Recursos/Cheatsheets/Linux-Commands|Cheatsheet: Linux Commands]]
- [NIST: Protecting Against Brute Force](https://pages.nist.gov/800-63-3/)
- [fail2ban Documentation](https://www.fail2ban.org/)
