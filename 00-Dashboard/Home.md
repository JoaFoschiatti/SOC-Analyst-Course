---
type: dashboard
tags:
  - dashboard
  - home
---

# SOC Analyst Learning Path

> [!quote] Mision
> Convertirte en un SOC Analyst profesional, dominando desde los fundamentos de IT hasta la respuesta a incidentes.

---

## Estado Actual

### En Progreso Ahora

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  module as "Modulo",
  difficulty as "Nivel"
FROM ""
WHERE type = "lesson" AND status = "in-progress"
LIMIT 3
```

### Estadisticas Generales

```dataview
TABLE WITHOUT ID
  length(filter(rows, (r) => r.status = "completed")) as "Completadas",
  length(filter(rows, (r) => r.status = "in-progress")) as "En Progreso",
  length(filter(rows, (r) => r.status = "not-started")) as "Pendientes",
  length(rows) as "Total"
FROM ""
WHERE type = "lesson"
GROUP BY true
```

---

## Fases del Curso

### Fase 1: Fundamentos (Semanas 1-4)

| # | Modulo | Descripcion |
|---|--------|-------------|
| 01 | [[01-Fundamentos-IT/MOC-Fundamentos-IT\|Fundamentos IT]] | Hardware, software, binario, virtualizacion |
| 02 | [[02-Redes/MOC-Redes\|Redes]] | OSI, TCP/IP, protocolos, direccionamiento |
| 03 | [[03-Sistemas-Operativos/MOC-Sistemas-Operativos\|Sistemas Operativos]] | Linux y Windows para seguridad |

### Fase 2: Seguridad Core (Semanas 5-8)

| # | Modulo | Descripcion |
|---|--------|-------------|
| 04 | [[04-Seguridad-Fundamentos/MOC-Seguridad-Fundamentos\|Seguridad Fundamentos]] | CIA, AAA, criptografia, frameworks |
| 05 | [[05-Tipos-Ataques/MOC-Tipos-Ataques\|Tipos de Ataques]] | Phishing, malware, web attacks, network attacks |
| 06 | [[06-Logs-Analisis/MOC-Logs-Analisis\|Logs y Analisis]] | Linux logs, Windows Event Logs, correlacion |

### Fase 3: Operaciones SOC (Semanas 9-14)

| # | Modulo | Descripcion |
|---|--------|-------------|
| 07 | [[07-SOC-Operaciones/MOC-SOC-Operaciones\|SOC Operaciones]] | Roles, procesos, metricas, turnos |
| 08 | [[08-SIEM/MOC-SIEM\|SIEM]] | Splunk, ELK, Wazuh, detection rules |
| 09 | [[09-Threat-Intelligence/MOC-Threat-Intelligence\|Threat Intelligence]] | IOCs, MITRE ATT&CK, threat hunting |
| 10 | [[10-Incident-Response/MOC-Incident-Response\|Incident Response]] | Ciclo IR, triage, playbooks |

### Fase 4: Especializacion (Semanas 15-18)

| # | Modulo | Descripcion |
|---|--------|-------------|
| 11 | [[11-Malware-Analysis/MOC-Malware-Analysis\|Malware Analysis]] | Analisis estatico y dinamico |
| 12 | [[12-Herramientas/MOC-Herramientas\|Herramientas]] | Wireshark, Nmap, Sysinternals, YARA |

---

## Labs y Practica

### Labs Pendientes

```dataview
TABLE WITHOUT ID
  file.link as "Lab",
  difficulty as "Nivel",
  time_estimate as "Tiempo Est."
FROM "Labs"
WHERE type = "lab" AND status = "not-started"
SORT difficulty ASC
LIMIT 5
```

### Labs Completados Recientemente

```dataview
TABLE WITHOUT ID
  file.link as "Lab",
  completed as "Fecha",
  actual_time as "Tiempo"
FROM "Labs"
WHERE type = "lab" AND status = "completed"
SORT completed DESC
LIMIT 5
```

---

## Acceso Rapido

### Navegacion

| Seccion | Enlace |
|---------|--------|
| Progreso Detallado | [[00-Dashboard/Progress-Tracker\|Progress Tracker]] |
| Todos los Labs | [[Labs/MOC-Labs\|Labs]] |
| Casos de Estudio | [[Casos-Estudio/MOC-Casos-Estudio\|Casos de Estudio]] |
| Herramientas | [[12-Herramientas/MOC-Herramientas\|Herramientas]] |
| Recursos | [[Recursos/MOC-Recursos\|Recursos]] |
| Cheatsheets | [[Recursos/Cheatsheets/Index-Cheatsheets\|Cheatsheets]] |

### Recursos Externos

| Plataforma | Uso |
|------------|-----|
| [TryHackMe](https://tryhackme.com) | Labs guiados |
| [LetsDefend](https://letsdefend.io) | Practica SOC real |
| [CyberDefenders](https://cyberdefenders.org) | CTF Blue Team |
| [VirusTotal](https://virustotal.com) | Analisis de archivos |
| [CyberChef](https://gchq.github.io/CyberChef/) | Decodificacion |

---

## Ultimas Notas Modificadas

```dataview
TABLE WITHOUT ID
  file.link as "Nota",
  type as "Tipo",
  file.mtime as "Modificado"
FROM ""
WHERE type
SORT file.mtime DESC
LIMIT 7
```

---

## Roadmap de Certificaciones

| Prioridad | Certificacion | Estado |
|-----------|---------------|--------|
| Alta | CompTIA Security+ | [ ] |
| Alta | BTL1 | [ ] |
| Media | CySA+ | [ ] |
| Media | Splunk Core User | [ ] |

Ver detalles: [[Recursos/Certificaciones/Roadmap-Certificaciones|Roadmap Completo]]

---

> [!tip] Siguiente Paso
> Revisa tu [[00-Dashboard/Progress-Tracker|Progress Tracker]] para ver que sigue en tu ruta de aprendizaje.
