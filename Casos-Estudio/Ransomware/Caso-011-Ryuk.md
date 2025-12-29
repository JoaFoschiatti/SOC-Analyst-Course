---
created: 2025-02-15
type: incident
incident_type: ransomware
severity: critical
status: resolved
ttd: 3 hours
ttr: 96 hours
tags:
  - incidente
  - caso-estudio
  - ransomware
  - ryuk
  - trickbot
  - emotet
  - triple-threat
mitre_tactics:
  - Initial Access
  - Execution
  - Privilege Escalation
  - Lateral Movement
  - Impact
mitre_techniques:
  - T1566.001
  - T1059.001
  - T1486
  - T1082
---

# Caso 011: Ransomware Ryuk via Emotet/TrickBot

## Resumen Ejecutivo

| Campo | Valor |
|-------|-------|
| Fecha Deteccion | 2025-02-15 04:00 UTC |
| Fuente de Alerta | AV - Multiple ransomware detections |
| Tipo de Incidente | Ransomware - Ryuk (via TrickBot) |
| Sistemas Afectados | 35 servers, 200+ workstations |
| Impacto | Hospital - Operaciones criticas afectadas |
| Estado Final | Resuelto - Recuperado parcialmente |

### Descripcion

Ataque de ransomware Ryuk que afecto a un hospital regional. La cadena de infeccion comenzo con Emotet (phishing), seguido de TrickBot para reconocimiento y movimiento lateral, culminando en Ryuk para encriptacion. El sector salud fue objetivo debido a la presion de pagar para restaurar servicios criticos. Se logro recuperacion parcial sin pago de rescate.

---

## Timeline del Incidente

| Timestamp (UTC) | Evento | Fuente | Observaciones |
|-----------------|--------|--------|---------------|
| 2025-02-08 10:00 | Emotet phishing recibido | Email logs | Factura falsa |
| 2025-02-08 10:15 | Usuario abre documento | EDR | Macros habilitadas |
| 2025-02-08 10:16 | Emotet instalado | EDR | Initial payload |
| 2025-02-08-11 | Emotet beaconing | Network logs | Comunicacion C2 |
| 2025-02-11 08:00 | TrickBot descargado | EDR | Segunda etapa |
| 2025-02-11-14 | TrickBot recon | DC logs | AD enumeration |
| 2025-02-12 | Credenciales robadas | N/A | Kerberoasting |
| 2025-02-13 | Lateral movement | Network logs | SMB spreading |
| 2025-02-14 22:00 | Shadow copies eliminadas | Event logs | vssadmin delete |
| 2025-02-14 23:00 | AV deshabilitado | EDR logs | Service stopped |
| 2025-02-15 03:00 | Ryuk desplegado | AV alerts | Mass encryption |
| 2025-02-15 04:00 | Primera alerta masiva | SIEM | Critical incident |
| 2025-02-15 04:15 | Equipo de guardia notificado | On-call | Emergency response |
| 2025-02-15 05:00 | Contencion de red | Network team | Segmentation |
| 2025-02-15 06:00 | Crisis management activado | Executive | Hospital ops affected |
| 2025-02-15-18 | Recuperacion de sistemas criticos | IT/IR | Priority systems first |
| 2025-02-19 | Recuperacion completa | IT | 96 horas total |

---

## Indicadores de Compromiso (IOCs)

### IPs Maliciosas

```
# Emotet C2
185.148.168.220
103.75.201.4
195.154.146.35

# TrickBot C2
91.235.129.44
193.56.28.103
85.204.116.117

# Ryuk C2
45.147.231.113
185.99.133.112
```

### Dominios

```
# Emotet
delivery-notification[.]com
invoice-docs-view[.]net

# TrickBot
cloud-checkup[.]com
update-microsoft-security[.]net
```

### Hashes (MD5/SHA256)

```
# Emotet dropper
MD5: 8f9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c
SHA256: aa11bb22cc33dd44ee55ff66aa77bb88cc99dd00ee11ff22aa33bb44cc55dd66

# TrickBot
MD5: 1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a
SHA256: bb22cc33dd44ee55ff66aa77bb88cc99dd00ee11ff22aa33bb44cc55dd66ee77

# Ryuk ransomware
MD5: 2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a7b
SHA256: cc33dd44ee55ff66aa77bb88cc99dd00ee11ff22aa33bb44cc55dd66ee77ff88
```

### Otros Indicadores

```
# Ryuk ransom note
RyukReadMe.txt

# Encrypted extension
.RYK

# Email subject (Emotet)
"Invoice #INV-2025-0208 - Payment Due"

# TrickBot modules
- systeminfo
- networkdll
- importdll
- injectdll
- pwgrabc (credential stealer)
```

---

## Analisis

### Cadena de Infeccion: Triple Threat

```
EMOTET (Initial Access)
    │
    ▼
TRICKBOT (Reconnaissance + Lateral Movement)
    │
    ▼
RYUK (Final Payload - Encryption)
```

### Investigacion

#### Fase 1: Emotet

```
1. Email phishing recibido
   - Tema: Factura pendiente
   - Adjunto: Invoice_Feb2025.doc

2. Usuario habilita macros
   - Macro descarga Emotet DLL
   - Persistencia via Run key

3. Emotet activo
   - Beaconing a C2
   - Esperando instrucciones
   - Recolectando emails
```

#### Fase 2: TrickBot

```
1. Emotet descarga TrickBot
   - Modular banking trojan
   - Capacidades de reconocimiento

2. Reconocimiento
   - AD enumeration
   - Network mapping
   - Identificacion de assets valiosos

3. Credential theft
   - Kerberoasting
   - LSASS dumping
   - Browser credentials

4. Lateral movement
   - SMB spreading
   - PSExec
   - WMI
```

#### Fase 3: Ryuk Deployment

```
1. Preparacion
   - Shadow copies eliminadas
   - AV/EDR deshabilitado
   - Backups identificados

2. Despliegue
   - Ryuk copiado via SMB
   - Ejecucion remota via PSExec
   - Encriptacion masiva simultanea

3. Post-encryption
   - Ransom note en cada folder
   - Wallpaper cambiado
   - Print spooler imprime nota
```

#### Sistemas Afectados

| Sistema | Tipo | Criticidad | Impacto |
|---------|------|------------|---------|
| EMR Server | Electronic Medical Records | Critical | Encrypted - Patient care affected |
| PACS Server | Medical Imaging | Critical | Encrypted - Radiology down |
| Pharmacy System | Medication Management | Critical | Encrypted |
| Lab System | Laboratory Results | Critical | Encrypted |
| AD Domain Controllers | Infrastructure | Critical | Compromised |
| File Servers | Data Storage | High | Encrypted |
| Workstations | End-user | Medium | 200+ encrypted |

### Root Cause Analysis

**Causa raiz:**
1. Usuario habilito macros en documento malicioso
2. Falta de segmentacion de red
3. Cuentas privilegiadas sin proteccion adicional
4. Backups no suficientemente aislados

**Vulnerabilidades:**
- Macros de Office habilitadas
- Falta de MFA para admin accounts
- Shadow copies locales
- Monitoreo insuficiente de lateral movement

---

## Respuesta Especial: Sector Salud

### Consideraciones Criticas

```
PRIORIDAD 1: SEGURIDAD DEL PACIENTE
- Sistemas de soporte vital NO afectados (red separada)
- Diversion de emergencias a otros hospitales
- Procedimientos manuales activados

PRIORIDAD 2: SISTEMAS CRITICOS
- EMR: Registro manual temporalmente
- PACS: Imagenes via CD/USB
- Laboratorio: Resultados por telefono
- Farmacia: Verificacion manual

PRIORIDAD 3: COMUNICACION
- Staff informado de procedimientos alternativos
- Pacientes notificados de posibles retrasos
- Autoridades regulatorias notificadas (HIPAA)
```

### Impacto en Operaciones Medicas

| Aspecto | Impacto | Mitigacion |
|---------|---------|------------|
| Emergencias | Diversion parcial | Otros hospitales |
| Cirugia electiva | Pospuesta 48h | Reprogramacion |
| Consultas | Atrasadas | Registro manual |
| Recetas | Manual | Verificacion telefonica |
| Imagenes | Sin acceso digital | CD/fisico |

---

## Acciones Tomadas

### Fase 1: Deteccion e Identificacion

- [x] Alerta masiva de AV confirmada
- [x] Scope determinado (critico)
- [x] Equipo de crisis activado
- [x] Autoridades notificadas (FBI, HHS)

### Fase 2: Contencion

- [x] Red segmentada por criticidad
- [x] Sistemas no afectados aislados
- [x] Internet cortado
- [x] VPN deshabilitada
- [x] Procedimientos manuales activados

### Fase 3: Erradicacion

- [x] Todas las cuentas AD reseteadas
- [x] Malware removido de sistemas no encriptados
- [x] Domain Controllers rebuilt
- [x] Backdoors identificados y eliminados

### Fase 4: Recuperacion

- [x] Sistemas criticos priorizados (EMR, PACS)
- [x] Restauracion desde backups offline
- [x] Validacion de integridad de datos medicos
- [x] Restauracion gradual de servicios
- [x] Monitoreo continuo

---

## Evidencia Recolectada

| Tipo | Descripcion | Ubicacion |
|------|-------------|-----------|
| Malware | Emotet, TrickBot, Ryuk samples | /evidence/caso011/malware/ |
| Memory | Dumps de sistemas criticos | /evidence/caso011/memory/ |
| Logs | Event logs, network logs | /evidence/caso011/logs/ |
| Email | Phishing original | /evidence/caso011/phishing.eml |
| Ransom note | RyukReadMe.txt | /evidence/caso011/note.txt |
| Network | PCAPs de C2 | /evidence/caso011/network/ |

---

## Mapeo MITRE ATT&CK

| Tactica | Tecnica | ID | Actor |
|---------|---------|-----|-------|
| Initial Access | Phishing Attachment | T1566.001 | Emotet |
| Execution | Malicious Macro | T1059.005 | Emotet |
| Persistence | Registry Run Key | T1547.001 | Emotet/TrickBot |
| Privilege Escalation | Kerberoasting | T1558.003 | TrickBot |
| Defense Evasion | Disable AV | T1562.001 | Pre-Ryuk |
| Credential Access | LSASS Dump | T1003.001 | TrickBot |
| Discovery | AD Discovery | T1087.002 | TrickBot |
| Lateral Movement | SMB/Admin Shares | T1021.002 | TrickBot/Ryuk |
| Collection | Local Data | T1005 | TrickBot |
| Impact | Data Encrypted | T1486 | Ryuk |
| Impact | Inhibit Recovery | T1490 | Ryuk (vssadmin) |

---

## Lecciones Aprendidas

### Que funciono bien?

- Backups offline existian para sistemas criticos
- Procedimientos manuales estaban documentados
- Comunicacion con autoridades fue efectiva
- Equipo respondio bajo presion extrema

### Que se puede mejorar?

- Macros deben estar deshabilitadas
- Mejor segmentacion entre IT y OT/medical
- Deteccion de TrickBot debio ocurrir antes
- MFA para todas las cuentas privilegiadas

### Recomendaciones

- [x] Deshabilitar macros organizacionalmente
- [x] MFA para admin accounts
- [x] Segmentacion de red medica
- [x] EDR con deteccion de Cobalt Strike/TrickBot
- [ ] Air-gapped backups para sistemas criticos
- [ ] Ejercicios de IR especificos para healthcare
- [ ] Monitoring de Kerberoasting
- [ ] Zero Trust para sistemas criticos

---

## Compliance y Notificaciones

### HIPAA Breach

```
Notificacion requerida:
- HHS Office for Civil Rights: Si
- Pacientes afectados: Evaluacion en curso
- Breach Assessment:
  - PHI potencialmente expuesto
  - Encriptacion cuenta como "adquisicion"
  - Notificacion dentro de 60 dias
```

### Autoridades Notificadas

- FBI Cyber Division
- CISA
- HHS/OCR
- State Health Department
- Cyber insurance carrier

---

## Comunicacion de Crisis

### Template Interno

```
TO: All Staff
SUBJECT: IT Systems Outage - Procedures

Due to a cybersecurity incident, the following systems are unavailable:
- Electronic Medical Records
- PACS Imaging System
- Laboratory Results System

IMMEDIATE ACTIONS:
1. Use paper-based documentation
2. Contact pharmacy by phone for medication verification
3. Report any unusual computer behavior to IT immediately

DO NOT:
- Attempt to log into systems repeatedly
- Open any suspicious emails
- Connect personal devices to the network

Updates will be provided every 4 hours.
```

---

## Triple Threat Analysis

### Emotet -> TrickBot -> Ryuk Relationship

```
EMOTET (Loader/Botnet)
├── Function: Initial access, spam distribution
├── Capabilities:
│   ├── Email harvesting
│   ├── Credential theft
│   └── Loader for second-stage malware
└── Drops: TrickBot, QBot, etc.

TRICKBOT (Banking Trojan/Recon)
├── Function: Reconnaissance, privilege escalation
├── Modules:
│   ├── pwgrab - Password stealing
│   ├── networkDll - Network reconnaissance
│   ├── importDll - Browser data theft
│   └── injectDll - Banking fraud
└── Provides: Network map to Ryuk operators

RYUK (Ransomware)
├── Function: Encryption, extortion
├── Characteristics:
│   ├── Targeted deployment (not automated)
│   ├── High ransoms (enterprise focus)
│   ├── Manual operation by threat actor
│   └── Often deployed on weekends
└── Operated by: WIZARD SPIDER
```

---

## Referencias

- [[10-Incident-Response/02-Playbooks/Playbook-Ransomware|Playbook: Ransomware]]
- [[Casos-Estudio/Phishing/Caso-003-Attachment-Malware|Caso: Emotet Phishing]]
- [HHS: Healthcare Ransomware](https://www.hhs.gov/ransomware)
- [CISA: Ryuk Alert](https://www.cisa.gov/ryuk-ransomware)
- [FBI: TrickBot](https://www.fbi.gov/investigate/cyber/trickbot)
