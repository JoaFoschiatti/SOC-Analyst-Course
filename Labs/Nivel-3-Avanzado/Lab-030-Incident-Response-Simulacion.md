---
created: 2025-01-01
type: lab
level: 3
lab-number: 30
estimated-time: 120min
status: not-started
tags:
  - lab
  - incident-response
  - simulacion
  - avanzado
---

# Lab 030: Simulacion de Incident Response

## Objetivo

Practicar un escenario completo de respuesta a incidentes desde la alerta inicial hasta el cierre.

---

## Escenario

```
ALERTA RECIBIDA: 10:15 AM

SIEM Alert: "Possible C2 Communication Detected"

Host: WS-FINANCE-01 (10.0.1.50)
User: john.smith
Event: Multiple DNS queries to suspicious domain
Domain: api-update.evil-domain.xyz
Query Count: 47 in last 10 minutes
```

---

## Fase 1: Triage (15 min)

### Paso 1.1: Validar alerta

```
Preguntas:
□ Es falso positivo conocido?
□ El dominio esta en threat intel?
□ El usuario/host es critico?
```

### Verificar dominio

```
1. Buscar en VirusTotal
2. Verificar en urlscan.io
3. Consultar threat intel feeds

Resultado esperado:
- Dominio registrado hace 3 dias
- Sin historial previo
- Similar a dominios de malware conocido
```

### Paso 1.2: Contexto del host

```
Buscar en SIEM:
- Actividad reciente de WS-FINANCE-01
- Actividad de john.smith
- Eventos alrededor de las 10:15
```

### Query

```spl
index=* host="WS-FINANCE-01" earliest=-2h
| table _time, sourcetype, EventCode, Message
| sort _time
```

### Tarea

1. Valida que la alerta es sospechosa
2. Documenta contexto inicial
3. Determina severidad preliminar
4. Decide si escalar

---

## Fase 2: Contencion (20 min)

### Paso 2.1: Decision de aislamiento

```
Consideraciones:
- Host de Finanzas = critico
- Actividad C2 = contencion urgente
- Preservar evidencia primero
```

### Paso 2.2: Preservar evidencia

```
Antes de aislar, capturar:
□ Memory dump (si posible remotamente)
□ Lista de procesos
□ Conexiones de red activas
□ Screenshot de estado actual
```

### Comandos remotos (si tienes acceso)

```powershell
# Via PsExec o EDR
Get-Process | Export-Csv processes.csv
Get-NetTCPConnection | Export-Csv connections.csv
Get-ScheduledTask | Export-Csv tasks.csv
```

### Paso 2.3: Aislar host

```
Opciones:
1. EDR: Network Isolation
2. Firewall: Bloquear IP del host
3. Switch: Mover a VLAN de cuarentena
4. Fisico: Desconectar cable (ultimo recurso)
```

### Tarea

1. Documenta evidencia preservada
2. Ejecuta aislamiento
3. Verifica que host esta aislado
4. Notifica a usuario/manager

---

## Fase 3: Investigacion (40 min)

### Paso 3.1: Analisis de red

```spl
# Todas las conexiones del host
index=firewall src_ip=10.0.1.50 earliest=-24h
| stats count by dest_ip, dest_port
| sort -count
```

### Hallazgos esperados

```
Conexiones a:
- api-update.evil-domain.xyz (C2)
- Puertos 443, 8443
- Cada 5 minutos (beaconing)
```

### Paso 3.2: Analisis de endpoint

```spl
# Procesos en el host
index=sysmon host="WS-FINANCE-01" EventCode=1 earliest=-24h
| table _time, Image, ParentImage, CommandLine
| sort _time
```

### Hallazgos esperados

```
Timeline:
09:45 - Outlook.exe abre documento
09:46 - Excel.exe spawns PowerShell
09:46 - PowerShell ejecuta encoded command
09:47 - svchost.exe inusual aparece
09:50 - Conexiones C2 comienzan
```

### Paso 3.3: Determinar vector de entrada

```spl
# Email recibido
index=email recipient="john.smith" earliest=-24h
| table _time, sender, subject, attachments
```

### Hallazgo

```
Email:
From: invoice@supplier-co.net (spoofed)
Subject: "Urgent Invoice #4521"
Attachment: Invoice_4521.xlsm
Time: 09:44 AM
```

### Paso 3.4: Buscar lateral movement

```spl
# Logins desde el host comprometido
index=security EventCode=4624 Source_Network_Address=10.0.1.50
| table _time, Account_Name, host
```

### Tarea

1. Construye timeline completo
2. Identifica todos los IOCs
3. Determina si hay lateral movement
4. Documenta impacto

---

## Fase 4: Erradicacion (25 min)

### Paso 4.1: Plan de erradicacion

```
Para WS-FINANCE-01:
□ Reimagear sistema (recomendado)
□ O remover manualmente:
  - Terminar proceso malicioso
  - Eliminar persistence
  - Remover archivos de malware
```

### Paso 4.2: IOCs a bloquear

```
Red:
□ api-update.evil-domain.xyz → DNS block
□ IP del C2 → Firewall block

Email:
□ Bloquear sender domain
□ Quarantine emails similares
□ Alertar a otros destinatarios
```

### Paso 4.3: Credenciales

```
□ Reset password de john.smith
□ Revocar sesiones activas
□ Verificar no hay cuentas nuevas creadas
```

### Tarea

1. Documenta plan de erradicacion
2. Ejecuta bloqueos de IOCs
3. Coordina reimagen del host
4. Reset credenciales afectadas

---

## Fase 5: Recuperacion (15 min)

### Paso 5.1: Restaurar host

```
□ Reimagear desde imagen limpia
□ Aplicar patches actuales
□ Restaurar datos de backup
□ Verificar funcionalidad
```

### Paso 5.2: Verificar

```
□ EDR instalado y reportando
□ Logs fluyendo a SIEM
□ No hay IOCs presentes
□ Usuario puede trabajar
```

### Paso 5.3: Monitoreo

```
□ Crear alerta especifica para host
□ Vigilar 48h adicionales
□ Verificar IOCs no reaparecen
```

---

## Fase 6: Post-Incidente (15 min)

### Documentacion

```markdown
# Incident Report: INC-2024-001

## Summary
Phishing email led to malware infection on WS-FINANCE-01.
C2 communication detected and contained.
No evidence of lateral movement or data exfiltration.

## Timeline
09:44 - Phishing email received
09:45 - User opened attachment
09:46 - Malware executed
09:50 - C2 communication begins
10:15 - SIEM alert triggered
10:20 - Investigation started
10:35 - Host isolated
11:30 - Investigation complete
12:00 - Eradication complete

## IOCs
- Domain: api-update.evil-domain.xyz
- Sender: invoice@supplier-co.net
- Hash: [hash del malware]

## Root Cause
User opened malicious Excel macro from phishing email.

## Recommendations
1. Block macros from external documents
2. Additional phishing training for Finance
3. Create detection for this malware family
```

### Lessons Learned

```
□ Que funciono bien?
□ Que puede mejorar?
□ Nuevas detecciones a crear
□ Training necesario
```

---

## Verificacion

Responde:
1. Por que preservar evidencia antes de aislar?
2. Como determinas si hubo lateral movement?
3. Que IOCs extraiste de este incidente?
4. Que recomiendas para prevenir recurrencia?

---

## Metricas

```
Tu respuesta:
- Time to Detect: [X min]
- Time to Contain: [X min]
- Time to Eradicate: [X min]
- Time to Recover: [X min]
- Total Duration: [X min]
```
