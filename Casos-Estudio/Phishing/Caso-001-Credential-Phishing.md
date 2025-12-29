---
created: 2025-01-15
type: incident
incident_type: phishing
severity: high
status: resolved
ttd: 45 minutes
ttr: 4 hours
tags:
  - incidente
  - caso-estudio
  - phishing
  - credentials
  - o365
mitre_tactics:
  - Initial Access
  - Credential Access
mitre_techniques:
  - T1566.001
  - T1078
---

# Caso 001: Credential Phishing - O365

## Resumen Ejecutivo

| Campo | Valor |
|-------|-------|
| Fecha Deteccion | 2025-01-15 09:45 UTC |
| Fuente de Alerta | Email Gateway - Proofpoint |
| Tipo de Incidente | Credential Phishing |
| Sistemas Afectados | 3 cuentas de usuario O365 |
| Impacto | Credenciales comprometidas, acceso no autorizado |
| Estado Final | Resuelto - Cuentas recuperadas |

### Descripcion

Un atacante envio correos de phishing haciendose pasar por el departamento de IT, solicitando a los usuarios que "verificaran" sus credenciales de Office 365 debido a una supuesta actualizacion de seguridad. Tres usuarios cayeron en el engano e ingresaron sus credenciales en un sitio falso.

---

## Timeline del Incidente

| Timestamp (UTC) | Evento | Fuente | Observaciones |
|-----------------|--------|--------|---------------|
| 2025-01-15 08:00 | Envio de emails phishing | Email logs | 47 emails enviados desde IP externa |
| 2025-01-15 08:15 | Primer usuario hace clic | URL filter logs | User: jsmith@company.com |
| 2025-01-15 08:18 | Segundo usuario hace clic | URL filter logs | User: mgarcia@company.com |
| 2025-01-15 08:32 | Tercer usuario hace clic | URL filter logs | User: ljones@company.com |
| 2025-01-15 09:15 | Primer login sospechoso desde IP externa | Azure AD logs | IP: 185.220.101.45 (Rumania) |
| 2025-01-15 09:45 | Alerta de viaje imposible | Azure AD Identity Protection | Distancia geografica anomala |
| 2025-01-15 09:47 | SOC notificado | SIEM alert | Severity: High |
| 2025-01-15 10:00 | Inicio de contencion | SOC action | Cuentas bloqueadas |
| 2025-01-15 10:30 | Revision de actividad | Investigation | Emails reenviados detectados |
| 2025-01-15 12:00 | Password reset completado | IT action | 3 usuarios |
| 2025-01-15 13:00 | MFA enforced | Security action | Todas las cuentas afectadas |
| 2025-01-15 13:45 | Incidente cerrado | SOC | Resuelto |

---

## Indicadores de Compromiso (IOCs)

### IPs Maliciosas

```
185.220.101.45    # Login desde Rumania
91.234.99.102     # Hosting del sitio phishing
```

### Dominios

```
office365-verify[.]com        # Dominio phishing principal
0ffice365-security[.]net      # Dominio alternativo detectado
```

### Hashes (MD5/SHA256)

```
N/A - No hubo archivos maliciosos descargados
```

### URLs

```
hxxps://office365-verify[.]com/login.php
hxxps://office365-verify[.]com/verify.php?token=abc123
hxxps://0ffice365-security[.]net/update
```

### Otros Indicadores

```
Subject Line: "Urgent: Verify your Office 365 account"
From (spoofed): it-security@company.com
Reply-To: support@office365-verify[.]com
X-Originating-IP: 91.234.99.102
```

---

## Analisis

### Alerta Inicial

**Descripcion:** Azure AD Identity Protection genero una alerta de "Impossible Travel" cuando una cuenta intento autenticarse desde dos ubicaciones geograficamente distantes en un periodo de tiempo imposible.

**Fuente:** Azure AD Identity Protection + SIEM correlation

**Severidad Inicial:** Medium (elevada a High despues del triage)

### Investigacion

#### Que se observo?

1. **Email Analysis:**
   - 47 correos enviados a empleados aleatorios
   - Spoofing del dominio interno en el header "From"
   - Link apuntando a dominio typosquatting
   - Sin adjuntos maliciosos

2. **Web Traffic:**
   - 3 usuarios visitaron el sitio phishing
   - Sitio era replica exacta del portal O365
   - Certificado SSL valido (Let's Encrypt)

3. **Account Activity:**
   - Logins desde IP rumana
   - Creacion de reglas de reenvio de email
   - Acceso a SharePoint y OneDrive

4. **Data Access:**
   - 15 emails reenviados a cuenta externa
   - 3 documentos de SharePoint descargados

#### Cual fue el vector de ataque?

**Vector:** Spear Phishing via Email (T1566.001)

El atacante:
1. Envio emails desde servidor SMTP anonimo
2. Uso dominio typosquatting con SSL valido
3. Creo pagina de login identica a O365
4. Capturo credenciales via formulario PHP
5. Uso credenciales para acceso inmediato

#### Que sistemas fueron comprometidos?

| Sistema | Usuario | Nivel de Acceso | Datos Expuestos |
|---------|---------|-----------------|-----------------|
| O365 - Email | jsmith | User | Inbox, Contacts |
| O365 - Email | mgarcia | User | Inbox, Calendar |
| O365 - Email | ljones | User | Inbox |
| SharePoint | jsmith | User | 3 documentos |
| OneDrive | mgarcia | User | Acceso (sin exfiltracion confirmada) |

### Root Cause Analysis

**Causa raiz:** Falta de MFA en cuentas de usuario y awareness insuficiente sobre phishing.

**Vulnerabilidad explotada:**
- Usuarios sin MFA habilitado
- Falta de training de security awareness reciente
- Email gateway no detecto el spoofing correctamente

---

## Acciones Tomadas

### Fase 1: Deteccion e Identificacion

- [x] Revisar alerta de Azure AD Identity Protection
- [x] Identificar usuarios afectados
- [x] Correlacionar con logs de email gateway
- [x] Determinar alcance del incidente

### Fase 2: Contencion

- [x] Bloquear cuentas comprometidas
- [x] Revocar sesiones activas (Revoke-AzureADUserAllRefreshToken)
- [x] Bloquear IPs maliciosas en firewall
- [x] Bloquear dominios phishing en proxy/DNS

### Fase 3: Erradicacion

- [x] Forzar cambio de password para usuarios afectados
- [x] Eliminar reglas de reenvio maliciosas
- [x] Revisar y revocar aplicaciones OAuth sospechosas
- [x] Verificar que no hay persistence adicional

### Fase 4: Recuperacion

- [x] Rehabilitar cuentas con nuevo password
- [x] Habilitar MFA para cuentas afectadas
- [x] Monitoreo intensivo por 72 horas
- [x] Verificar que usuarios pueden trabajar normalmente

---

## Evidencia Recolectada

| Tipo | Descripcion | Hash | Ubicacion |
|------|-------------|------|-----------|
| Email | Phishing email original | SHA256: a1b2c3... | /evidence/caso001/email.eml |
| Screenshot | Sitio phishing | N/A | /evidence/caso001/site.png |
| Logs | Azure AD sign-in logs | SHA256: d4e5f6... | /evidence/caso001/aad_logs.json |
| Logs | Email gateway logs | SHA256: g7h8i9... | /evidence/caso001/email_logs.csv |
| Rules | Reglas de reenvio eliminadas | N/A | /evidence/caso001/rules.txt |

---

## Mapeo MITRE ATT&CK

| Tactica | Tecnica | ID | Evidencia |
|---------|---------|-----|-----------|
| Initial Access | Phishing: Spearphishing Link | T1566.002 | Email con link a sitio falso |
| Credential Access | Input Capture: Web Portal Capture | T1056.003 | Sitio phishing capturo credenciales |
| Valid Accounts | Valid Accounts: Cloud Accounts | T1078.004 | Uso de credenciales robadas |
| Collection | Email Collection: Remote Email Collection | T1114.002 | Acceso al mailbox |
| Exfiltration | Exfiltration Over Web Service | T1567 | Reenvio de emails |

---

## Lecciones Aprendidas

### Que funciono bien?

- Azure AD Identity Protection detecto el impossible travel rapidamente
- Tiempo de respuesta del SOC fue adecuado (< 15 min)
- Contencion fue efectiva y rapida
- Comunicacion con IT fue fluida

### Que se puede mejorar?

- MFA deberia ser obligatorio para todos los usuarios
- Email gateway deberia detectar mejor el spoofing
- Necesitamos mas training de security awareness
- Falta deteccion de reglas de reenvio maliciosas en tiempo real

### Recomendaciones

- [x] Implementar MFA obligatorio para toda la organizacion
- [x] Configurar alertas para creacion de reglas de reenvio
- [ ] Programar training de phishing awareness trimestral
- [ ] Implementar DMARC/DKIM/SPF mas estricto
- [ ] Evaluar solucion de email security adicional
- [ ] Crear playbook especifico para phishing O365

---

## Comandos Utilizados

### Azure AD PowerShell

```powershell
# Revocar sesiones
Revoke-AzureADUserAllRefreshToken -ObjectId "user@company.com"

# Ver sign-in logs
Get-AzureADAuditSignInLogs -Filter "userPrincipalName eq 'jsmith@company.com'" |
    Where-Object {$_.CreatedDateTime -gt (Get-Date).AddDays(-1)}

# Ver reglas de reenvio
Get-InboxRule -Mailbox "jsmith@company.com" |
    Where-Object {$_.ForwardTo -or $_.RedirectTo}

# Eliminar regla maliciosa
Remove-InboxRule -Mailbox "jsmith@company.com" -Identity "Auto Forward"
```

### KQL Queries

```kql
// Logins sospechosos
SigninLogs
| where TimeGenerated > ago(24h)
| where UserPrincipalName in ("jsmith@company.com", "mgarcia@company.com", "ljones@company.com")
| where IPAddress !startswith "10."
| project TimeGenerated, UserPrincipalName, IPAddress, Location, ResultType

// Buscar emails similares
EmailEvents
| where TimeGenerated > ago(7d)
| where Subject contains "Verify" and Subject contains "Office 365"
| summarize count() by SenderFromAddress
```

---

## Referencias

- [[05-Tipos-Ataques/01-Social-Engineering/Phishing|Modulo: Phishing]]
- [[10-Incident-Response/02-Playbooks/Playbook-Phishing|Playbook: Phishing]]
- [[Recursos/Cheatsheets/Incident-Response-Steps|Cheatsheet: IR Steps]]
- [Microsoft: Responding to compromised accounts](https://docs.microsoft.com/security/compass/incident-response-playbook-compromised-malicious-app)
