---
created: 2025-02-08
type: incident
incident_type: data-exfiltration
severity: high
status: resolved
ttd: 6 hours
ttr: 24 hours
tags:
  - incidente
  - caso-estudio
  - exfiltration
  - cloud
  - onedrive
  - personal-storage
mitre_tactics:
  - Collection
  - Exfiltration
mitre_techniques:
  - T1567.002
  - T1074
  - T1005
---

# Caso 031: Data Exfiltration via Cloud Storage Personal

## Resumen Ejecutivo

| Campo | Valor |
|-------|-------|
| Fecha Deteccion | 2025-02-08 16:00 UTC |
| Fuente de Alerta | CASB - Unusual upload to personal cloud |
| Tipo de Incidente | Data Exfiltration - Cloud Storage |
| Sistemas Afectados | Corporate data → Personal OneDrive/Google Drive |
| Impacto | 2GB de datos de R&D exfiltrados |
| Estado Final | Resuelto - Empleado en proceso legal |

### Descripcion

Un empleado del departamento de R&D subio sistematicamente documentos confidenciales a sus cuentas personales de OneDrive y Google Drive durante varias semanas. El Cloud Access Security Broker (CASB) detecto la anomalia cuando el volumen de uploads a cloud personal supero los umbrales normales. La investigacion revelo que el empleado habia aceptado una oferta de un competidor y estaba robando propiedad intelectual.

---

## Timeline del Incidente

| Timestamp (UTC) | Evento | Fuente | Observaciones |
|-----------------|--------|--------|---------------|
| 2025-01-15 | Empleado recibe oferta de competidor | HR (posterior) | Inicio de motivacion |
| 2025-01-20 | Primeros uploads a OneDrive personal | CASB logs | Archivos pequeños inicialmente |
| 2025-01-25 | Incremento en actividad | CASB logs | Patron regular establecido |
| 2025-02-01 | Uso de Google Drive adicional | CASB logs | Diversificacion |
| 2025-02-05 | Acceso a repositorios adicionales | File server logs | Archivos fuera de su scope |
| 2025-02-08 14:00 | Upload masivo | CASB logs | 500MB en 2 horas |
| 2025-02-08 16:00 | Alerta CASB | SIEM | Threshold exceeded |
| 2025-02-08 16:30 | SOC investiga | Investigation | Confirma exfiltracion |
| 2025-02-08 17:00 | Accesos cloud bloqueados | CASB policy | Personal cloud blocked |
| 2025-02-08 17:30 | Usuario confrontado | HR/Security | No en oficina (trabajo remoto) |
| 2025-02-08 18:00 | Acceso VPN revocado | IT | Acceso remoto cortado |
| 2025-02-08 19:00 | Laptop remoto locked | MDM | Remote wipe initiated |
| 2025-02-09 10:00 | Reunion con empleado | HR/Legal | Admision parcial |
| 2025-02-09 12:00 | Terminacion inmediata | HR | Por violacion de politicas |
| 2025-02-09 14:00 | Incidente escalado a legal | Legal | Preparacion de demanda |

---

## Indicadores de Compromiso (IOCs)

### Cloud Destinations

```
# Personal cloud services usados
onedrive.live.com (personal account: jdeveloper@hotmail.com)
drive.google.com (personal account: john.dev.personal@gmail.com)
dropbox.com (cuenta detectada pero no usada)
```

### Archivos Exfiltrados

```
Categoria: R&D / Propiedad Intelectual

Documentos:
├── /R&D/Projects/
│   ├── Project-Phoenix-Specs.docx (confidential)
│   ├── Architecture-v3.pdf
│   └── Technical-Requirements.xlsx
├── /R&D/Source-Code/
│   ├── algorithm-core.py
│   ├── ml-model-trained.pkl
│   └── config-secrets.yaml
├── /R&D/Patents/
│   ├── Patent-Draft-2025-001.docx
│   └── IP-Filing-Strategy.pptx
└── /R&D/Research/
    ├── Market-Analysis-2025.pdf
    ├── Competitor-Comparison.xlsx
    └── Customer-Feedback-Raw.csv

Volumen total: ~2GB
Archivos: 150+
Clasificacion: Confidential/Trade Secret
```

### Patrones de Comportamiento

```
INDICADORES DE INSIDER THREAT:

1. Acceso fuera de horario
   - 22:00-02:00 actividad regular

2. Acceso a datos fuera de rol
   - Archivos de otros proyectos
   - Documentos de patentes (no su area)

3. Volumen anomalo
   - 10x download normal
   - Upload a personal cloud

4. Uso de multiples servicios
   - Distribucion de riesgo
   - Evasion de controles

5. Timing
   - Incremento previo a renuncia
   - Ultima semana muy activa
```

---

## Analisis

### Alerta Inicial

**Descripcion:** CASB (Microsoft Defender for Cloud Apps) genero alerta de "Mass upload to personal cloud storage" cuando el usuario subio 500MB a OneDrive personal en 2 horas, superando el threshold de 100MB.

**Fuente:** Microsoft CASB + DLP integration

**Severidad Inicial:** Medium → High (post contexto de insider threat)

### Investigacion

#### Timeline de Exfiltracion

```
SEMANA 1 (Ene 20-26):
- Uploads pequeños "de prueba"
- 50MB total
- Solo documentos de su proyecto

SEMANA 2 (Ene 27 - Feb 2):
- Patron establecido
- 300MB exfiltrado
- Empieza a acceder a otros proyectos

SEMANA 3 (Feb 3-7):
- Acceso agresivo a repositorios
- Google Drive agregado
- 700MB exfiltrado

DIA FINAL (Feb 8):
- Upload masivo final
- 500MB en 2 horas
- Detectado y contenido
```

#### Analisis de Acceso

```
ACCESOS NORMALES (baseline anterior):
- File server: 50 accesos/dia a su proyecto
- Cloud personal: 0 uploads de archivos corporativos
- Horario: 09:00-18:00

ACCESOS ANOMALOS (ultimas semanas):
- File server: 200+ accesos/dia, multiples proyectos
- Cloud personal: 2GB uploads
- Horario: Actividad nocturna frecuente
- VPN: Conexiones de fines de semana

ACCESOS FUERA DE ROL:
- /R&D/Patents/ - No autorizado
- /R&D/Projects/Phoenix/ - Otro equipo
- /Finance/Budgets/ - Acceso denegado (intentos)
```

#### Evidencia de Motivacion

```
OSINT (LinkedIn):
- Actualizo perfil 2 semanas atras
- Acepto conexion de recruiter de competidor

CORRELACION HR:
- Performance review reciente: No promocionado
- Solicito aumento: Rechazado
- Entrevistas externas: Confirmadas por recruiter

TIMELINE:
1. Ene 10: Review negativo
2. Ene 12: Solicitud de aumento rechazada
3. Ene 15: Primera entrevista con competidor
4. Ene 18: Oferta recibida
5. Ene 20: Inicio de exfiltracion
6. Feb 10: Fecha planeada de renuncia
```

### Root Cause Analysis

**Causa raiz:**
1. Acceso cloud personal no bloqueado
2. DLP no aplicado a cloud personal
3. Falta de UEBA (User Behavior Analytics)
4. Controles de acceso muy permisivos

**Motivacion:**
- Empleado descontento
- Oferta de trabajo aceptada
- Intencion de llevar IP a competidor

---

## Acciones Tomadas

### Fase 1: Deteccion e Identificacion

- [x] Alerta CASB investigada
- [x] Historico de uploads analizado
- [x] Archivos exfiltrados identificados
- [x] Motivacion investigada (HR)

### Fase 2: Contencion

- [x] Cloud personal bloqueado para usuario
- [x] VPN access revocado
- [x] Badge de acceso desactivado
- [x] Laptop corporativa locked remotamente

### Fase 3: Erradicacion

- [x] Solicitud legal a OneDrive/Google para retencion
- [x] Cuentas corporativas deshabilitadas
- [x] Acceso a todos los sistemas revocado

### Fase 4: Recuperacion

- [x] CASB policies reforzadas
- [x] DLP para cloud personal implementado
- [x] Review de accesos de otros empleados
- [x] Awareness training programado

---

## Evidencia Recolectada

| Tipo | Descripcion | Hash | Ubicacion |
|------|-------------|------|-----------|
| Logs | CASB activity logs | SHA256: a1b2... | /evidence/caso031/casb/ |
| Logs | File server access logs | SHA256: c3d4... | /evidence/caso031/fileserver/ |
| Logs | VPN connection logs | SHA256: e5f6... | /evidence/caso031/vpn/ |
| Files | Lista de archivos exfiltrados | SHA256: g7h8... | /evidence/caso031/file_manifest.csv |
| Screenshot | Cloud upload evidence | N/A | /evidence/caso031/screenshots/ |
| HR | Employee records | Confidential | HR custody |

---

## Mapeo MITRE ATT&CK

| Tactica | Tecnica | ID | Evidencia |
|---------|---------|-----|-----------|
| Collection | Data from Network Shared Drive | T1039 | File server access |
| Collection | Data from Local System | T1005 | Local copies |
| Collection | Data Staged | T1074 | Archivos preparados |
| Exfiltration | Exfiltration to Cloud Storage | T1567.002 | OneDrive/Google Drive |
| Defense Evasion | Use of Legitimate Services | T1583.006 | Personal cloud |

---

## Lecciones Aprendidas

### Que funciono bien?

- CASB detecto la anomalia
- Respuesta coordinada IT/HR/Legal
- Contencion remota efectiva (MDM)
- Evidencia preservada correctamente

### Que se puede mejorar?

- Deberia haber alertas mas tempranas
- DLP deberia bloquear, no solo alertar
- UEBA podria detectar cambios de comportamiento
- Acceso a datos deberia seguir least privilege

### Recomendaciones

- [x] Bloquear upload a cloud personal (policy)
- [x] DLP con clasificacion automatica
- [x] Alertas de acceso fuera de horario
- [x] Review de permisos (least privilege)
- [ ] Implementar UEBA solution
- [ ] Exit interview process con IT review
- [ ] Insider threat program formal
- [ ] Data classification training

---

## Deteccion de Cloud Exfiltration

### Indicadores Clave

```
1. DESTINO
   - Personal cloud services
   - Servicios de comparticion no aprobados
   - Dominios de email personal

2. VOLUMEN
   - Upload size > baseline
   - Frecuencia aumentada
   - Archivos grandes

3. CONTENIDO
   - Documentos clasificados
   - Source code
   - Datos de clientes

4. TIMING
   - Fuera de horario laboral
   - Fines de semana
   - Previo a salida/terminacion

5. PATRON
   - Multiples servicios cloud
   - Cambio de comportamiento
   - Acceso a datos nuevos
```

### CASB Policies Recomendadas

```yaml
# Bloquear uploads a cloud personal
Policy: Block Personal Cloud Upload
Conditions:
  - User in: All Employees
  - App category: Personal Cloud Storage
  - Activity: Upload
  - File size: > 0 bytes
Action: Block + Alert

# Alerta de volumen alto
Policy: High Volume Cloud Upload Alert
Conditions:
  - User in: All Employees
  - App category: Any Cloud Storage
  - Activity: Upload
  - Daily volume: > 100MB
Action: Alert + Require Justification
```

### KQL Detection

```kql
// Uploads anomalos a cloud personal
CloudAppEvents
| where ActionType == "FileUploaded"
| where Application in ("OneDrive Personal", "Google Drive", "Dropbox")
| summarize
    UploadCount = count(),
    TotalSize = sum(FileSize),
    Files = make_set(FileName)
    by AccountId, bin(Timestamp, 1d)
| where TotalSize > 50000000  // 50MB
| join kind=inner (
    IdentityInfo
    | project AccountId, Department
) on AccountId
```

### Splunk SPL

```spl
index=casb action=upload
| where app_category="personal_cloud"
| stats sum(bytes) as total_bytes, dc(file_name) as file_count by user
| where total_bytes > 52428800
| sort -total_bytes
```

---

## DLP Integration

### Clasificacion de Datos

```
CONFIDENTIAL:
- Marcados con "Confidential" en metadata
- Archivos en /R&D/, /Finance/, /HR/
- Source code (.py, .java, .cpp)
- Patentes y documentos legales

INTERNAL:
- Documentos de trabajo general
- Presentaciones
- Reportes internos

PUBLIC:
- Marketing materials
- Website content
- Press releases
```

### DLP Rules

```xml
<!-- Microsoft DLP Policy -->
<Rule name="Block Confidential to Personal Cloud">
  <Condition>
    <ContentContainsSensitiveInfo>
      <SensitiveType id="Confidential_Marker"/>
    </ContentContainsSensitiveInfo>
    <Destination type="PersonalCloud"/>
  </Condition>
  <Action>
    <Block/>
    <NotifyUser/>
    <IncidentReport severity="High"/>
  </Action>
</Rule>
```

---

## Consideraciones Legales

### Documentacion para Legal

```
EVIDENCIA RECOPILADA:
1. Logs de CASB mostrando uploads
2. Lista completa de archivos exfiltrados
3. Clasificacion de cada archivo
4. Timeline de actividad
5. Correlacion con oferta de competidor

VIOLACIONES:
- Politica de uso aceptable
- NDA firmado al inicio
- Clausula de IP en contrato
- Confidentiality agreement

ACCIONES LEGALES POSIBLES:
- Terminacion con causa
- Demanda civil por robo de secretos comerciales
- Notificacion a competidor
- Referencia a autoridades (si aplica)
```

### Preservation Request

```
Solicitud a Microsoft/Google:
- Preservar contenido de cuentas:
  - jdeveloper@hotmail.com (OneDrive)
  - john.dev.personal@gmail.com (Drive)
- Periodo: Enero 2025 - presente
- Proposito: Litigio civil
- Urgencia: Alta
```

---

## Prevencion

### Controles Tecnicos

```
1. CASB
   - Bloquear personal cloud upload
   - Visibility de shadow IT
   - Session controls

2. DLP
   - Clasificacion automatica
   - Bloqueo de exfiltration
   - Alertas en tiempo real

3. UEBA
   - Baseline de comportamiento
   - Deteccion de anomalias
   - Risk scoring

4. IAM
   - Least privilege access
   - Regular access reviews
   - Just-in-time access

5. ENDPOINT
   - USB disabled
   - Print logging
   - Screen capture detection
```

### Controles Procedurales

```
1. HR INTEGRATION
   - Alerta cuando empleado da aviso
   - Monitoreo aumentado pre-salida
   - Exit interview con IT review

2. TRAINING
   - Awareness de insider threat
   - Clasificacion de datos
   - Consecuencias de violaciones

3. POLICIES
   - Clear desk policy
   - Acceptable use policy
   - Data handling procedures
```

---

## Referencias

- [[09-Threat-Intelligence/04-Threat-Hunting/Insider-Threat|Modulo: Insider Threat]]
- [[08-SIEM/05-CASB/Cloud-Security|Modulo: Cloud Security]]
- [[Recursos/Cheatsheets/Threat-Intel-Sources|Cheatsheet: Threat Intel Sources]]
- [CERT Insider Threat Center](https://insights.sei.cmu.edu/insider-threat/)
- [NIST SP 800-53: Insider Threat](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
