---
created: 2025-01-01
type: lab
level: 2
lab-number: 21
estimated-time: 60min
status: not-started
tags:
  - lab
  - mitre
  - attack
  - mapping
---

# Lab 021: Mapeo de Tecnicas MITRE ATT&CK

## Objetivo

Practicar el mapeo de actividad maliciosa a tacticas y tecnicas de MITRE ATT&CK.

---

## Prerequisitos

- Acceso a attack.mitre.org
- Conocimiento basico del framework
- Escenarios de ejemplo para analizar

---

## Parte 1: Repaso del Framework

### Estructura

```
MITRE ATT&CK:

Tactics (14 en Enterprise):
├── Reconnaissance (TA0043)
├── Resource Development (TA0042)
├── Initial Access (TA0001)
├── Execution (TA0002)
├── Persistence (TA0003)
├── Privilege Escalation (TA0004)
├── Defense Evasion (TA0005)
├── Credential Access (TA0006)
├── Discovery (TA0007)
├── Lateral Movement (TA0008)
├── Collection (TA0009)
├── Command and Control (TA0011)
├── Exfiltration (TA0010)
└── Impact (TA0040)

Cada Tactica tiene multiples Tecnicas (T####)
Cada Tecnica puede tener Sub-tecnicas (T####.###)
```

### Ejercicio 1.1: Explorar ATT&CK Navigator

```
1. Ir a: mitre-attack.github.io/attack-navigator/
2. Create New Layer
3. Explorar tacticas/tecnicas
4. Usar colores para marcar
```

---

## Parte 2: Escenario 1 - Phishing con Macro

### Descripcion

```
Incidente observado:
1. Usuario recibe email con documento Word
2. Documento contiene macro VBA
3. Macro ejecuta PowerShell encoded
4. PowerShell descarga ejecutable
5. Ejecutable establece conexion C2
6. Atacante enumera sistema
```

### Ejercicio 2.1: Identificar tecnicas

```
Paso 1: Email con Word adjunto
- Tactica: Initial Access
- Tecnica: T1566.001 - Phishing: Spearphishing Attachment

Paso 2: Macro VBA
- Tactica: Execution
- Tecnica: T1204.002 - User Execution: Malicious File

Paso 3: PowerShell encoded
- Tactica: Execution
- Tecnica: T1059.001 - Command and Scripting Interpreter: PowerShell
- Tactica: Defense Evasion
- Tecnica: T1027 - Obfuscated Files or Information

Paso 4: Descargar ejecutable
- Tactica: Command and Control
- Tecnica: T1105 - Ingress Tool Transfer

Paso 5: Conexion C2
- Tactica: Command and Control
- Tecnica: T1071.001 - Application Layer Protocol: Web Protocols

Paso 6: Enumerar sistema
- Tactica: Discovery
- Tecnicas: T1082 (System Info), T1083 (File Discovery)
```

### Tarea

1. Abre ATT&CK Navigator
2. Marca las tecnicas identificadas
3. Exporta el layer

---

## Parte 3: Escenario 2 - Ransomware

### Descripcion

```
Incidente de ransomware:
1. Acceso inicial via RDP expuesto
2. Brute force de credenciales
3. Creacion de cuenta de admin
4. Deshabilitacion de antivirus
5. Movimiento lateral con PsExec
6. Exfiltracion de datos
7. Encryption de archivos
8. Nota de rescate
```

### Ejercicio 3.1: Mapear ataque

```
Paso 1: RDP expuesto
- Initial Access: T1133 - External Remote Services

Paso 2: Brute force
- Credential Access: T1110.001 - Brute Force: Password Guessing

Paso 3: Crear admin
- Persistence: T1136.001 - Create Account: Local Account
- Privilege Escalation: T1078 - Valid Accounts

Paso 4: Deshabilitar AV
- Defense Evasion: T1562.001 - Impair Defenses: Disable or Modify Tools

Paso 5: PsExec lateral
- Lateral Movement: T1570 - Lateral Tool Transfer
- Execution: T1569.002 - System Services: Service Execution

Paso 6: Exfiltracion
- Exfiltration: T1041 - Exfiltration Over C2 Channel

Paso 7: Encryption
- Impact: T1486 - Data Encrypted for Impact

Paso 8: Nota de rescate
- Impact: T1491.001 - Defacement: Internal Defacement
```

### Tarea

1. Crea nuevo layer para este ataque
2. Usa diferente color por fase
3. Compara con Escenario 1

---

## Parte 4: Escenario 3 - APT Persistence

### Descripcion

```
Actividad APT detectada:
1. Exploit de vulnerabilidad web
2. Web shell instalado
3. Scheduled task para persistencia
4. Registry run key agregada
5. DLL hijacking para elevacion
6. Credenciales dumped con Mimikatz
7. Pass-the-hash para lateral movement
8. Data staged para exfiltracion
9. DNS tunneling para C2
```

### Ejercicio 4.1: Mapear tecnicas APT

```
Completa el mapeo:

1. Exploit web → T1190 - Exploit Public-Facing Application
2. Web shell → T1505.003 - Server Software Component: Web Shell
3. Scheduled task → T1053.005 - Scheduled Task/Job: Scheduled Task
4. Registry run key → T1547.001 - Boot or Logon Autostart: Registry Run Keys
5. DLL hijacking → T1574.001 - Hijack Execution Flow: DLL Search Order Hijacking
6. Mimikatz → T1003.001 - OS Credential Dumping: LSASS Memory
7. Pass-the-hash → T1550.002 - Use Alternate Authentication Material: Pass the Hash
8. Data staging → T1074.001 - Data Staged: Local Data Staging
9. DNS tunneling → T1071.004 - Application Layer Protocol: DNS
```

### Tarea

1. Crea layer para APT
2. Identifica tecnicas adicionales implicitas
3. Compara sofisticacion vs ransomware

---

## Parte 5: Crear Detecciones desde ATT&CK

### Ejercicio 5.1: Seleccionar tecnica

```
Tecnica: T1059.001 - PowerShell

En ATT&CK buscar:
- Detection section
- Data Sources needed
- Procedimientos conocidos
```

### Ejercicio 5.2: Disenar deteccion

```markdown
# Detection: Suspicious PowerShell Execution

## MITRE Reference
- Technique: T1059.001
- Tactic: Execution

## Data Sources
- Process (Process Creation)
- Command (Command Execution)
- Module (Module Load)

## Detection Logic
```spl
index=sysmon EventCode=1
Image="*powershell.exe"
| regex CommandLine="(?i)(-enc|-nop|-w\s*hidden|bypass|downloadstring)"
```

## Threshold
Any match

## False Positives
- IT automation scripts
- Software installers

## Response
1. Investigate parent process
2. Analyze encoded command
3. Check network connections
```

### Tarea

1. Selecciona 3 tecnicas del Escenario 2
2. Crea deteccion para cada una
3. Identifica data sources necesarios

---

## Parte 6: Grupos de Amenazas

### Ejercicio 6.1: Investigar grupo

```
1. Ir a attack.mitre.org/groups/
2. Seleccionar grupo (ej: APT29)
3. Ver tecnicas asociadas
4. Crear layer del grupo
```

### Ejercicio 6.2: Comparar con tu layer

```
En Navigator:
1. Cargar tu layer del incidente
2. Cargar layer de grupo conocido
3. Usar "Compare" para ver overlap
```

### Tarea

1. Investiga tecnicas de APT28
2. Crea layer del grupo
3. Compara con Escenario 3

---

## Parte 7: Documentacion de Incidente con ATT&CK

### Template

```markdown
# Incident Report with ATT&CK Mapping

## Executive Summary
[Descripcion breve]

## Attack Timeline with TTPs

| Time | Action | Tactic | Technique | ID |
|------|--------|--------|-----------|-----|
| 10:00 | Phishing email | Initial Access | Spearphishing Attachment | T1566.001 |
| 10:05 | Macro executed | Execution | User Execution | T1204.002 |
| 10:06 | PowerShell download | C2 | Ingress Tool Transfer | T1105 |

## ATT&CK Matrix View
[Screenshot de Navigator layer]

## Detection Gaps
| Technique | Detected? | Detection Method | Gap |
|-----------|-----------|------------------|-----|
| T1566.001 | Yes | Email gateway | None |
| T1059.001 | No | N/A | Need PS logging |

## Recommendations
Based on TTPs observed:
1. Implement [control] for T1059.001
2. Enable [logging] for T1003
3. Deploy [tool] for T1550.002

## Threat Actor Attribution
Based on TTP overlap:
- 70% match with APT29
- 60% match with APT28
- Attribution: [assessment]
```

---

## Ejercicio Final: Mapeo Completo

### Scenario

```
Incidente reportado:
- Email con link a documento en SharePoint falso
- Usuario ingresa credenciales
- Atacante usa credenciales para acceder OWA
- Crea regla de inbox para ocultar emails
- Accede a otros mailboxes
- Descarga emails con datos sensibles
- Emails exfiltrados via BCC a cuenta externa
```

### Entregables

1. Mapear todas las tecnicas
2. Crear layer en Navigator
3. Disenar 3 detecciones
4. Documentar gaps de visibilidad
5. Recomendar controles

---

## Verificacion

Responde:
1. Que tactica incluye "Brute Force"?
2. Cual es el ID de "Scheduled Task"?
3. Que data source necesitas para T1003?
4. Como comparas layers en Navigator?

---

## Recursos

```
MITRE ATT&CK:
- attack.mitre.org

Navigator:
- mitre-attack.github.io/attack-navigator/

Mappings:
- Sigma rules → ATT&CK
- CVEs → ATT&CK
- Logs → ATT&CK

Community:
- CAR (Cyber Analytics Repository)
- Atomic Red Team
- MITRE D3FEND (defensive)
```
