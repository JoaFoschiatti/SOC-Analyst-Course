---
type: dashboard
tags:
  - dashboard
  - home
---

# SOC Analyst Learning Path

> [!quote] Mision
> Convertirte en un SOC Analyst profesional, dominando desde los fundamentos de IT hasta la respuesta a incidentes y el analisis de malware.

---

## Primeros Pasos

Si es tu primera vez aqui, sigue estos pasos:

1. **Instala el plugin Dataview** — Es necesario para que las tablas dinamicas de este vault funcionen
2. **Lee el [[00-Dashboard/Progress-Tracker|Progress Tracker]]** — Contiene el plan semanal detallado con casillas de seguimiento
3. **Comienza por la Fase 1** — Sigue el orden de los modulos, cada uno construye sobre el anterior
4. **Completa los labs** — La practica es tan importante como la teoria

> [!tip] Metodologia de Estudio
> Cada semana: lee la teoria → toma notas → haz los labs → revisa los cheatsheets → autoevaluate al final de cada fase.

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

> **Objetivo:** Construir una base solida en IT, redes y sistemas operativos — los cimientos de toda la ciberseguridad.

| # | Modulo | Que aprenderas | Lecciones |
|---|--------|----------------|-----------|
| 01 | [[01-Fundamentos-IT/MOC-Fundamentos-IT\|Fundamentos IT]] | Como funciona una computadora, binario/hexadecimal, virtualizacion | 6 |
| 02 | [[02-Redes/MOC-Redes\|Redes]] | Modelo OSI, TCP/IP, protocolos (DNS, HTTP, SSH), puertos, Wireshark | 16 |
| 03 | [[03-Sistemas-Operativos/MOC-Sistemas-Operativos\|Sistemas Operativos]] | Terminal Linux, permisos, Windows Registry, Event Viewer, PowerShell | 15 |

**Al completar esta fase:** Tendras la base tecnica necesaria para entender cualquier concepto de seguridad.

---

### Fase 2: Seguridad Core (Semanas 5-8)

> **Objetivo:** Entender los principios de seguridad, conocer los ataques mas comunes y aprender a leer e interpretar logs.

| # | Modulo | Que aprenderas | Lecciones |
|---|--------|----------------|-----------|
| 04 | [[04-Seguridad-Fundamentos/MOC-Seguridad-Fundamentos\|Seguridad Fundamentos]] | CIA Triad, AAA, criptografia, frameworks (NIST, ISO 27001) | 12 |
| 05 | [[05-Tipos-Ataques/MOC-Tipos-Ataques\|Tipos de Ataques]] | Phishing, malware, ataques web (SQLi, XSS), ataques de red (MITM) | 15 |
| 06 | [[06-Logs-Analisis/MOC-Logs-Analisis\|Logs y Analisis]] | Windows Event IDs, Linux logs, logs de red, correlacion de eventos | 15 |

**Al completar esta fase:** Tendras el vocabulario y marco conceptual que se usa diariamente en un SOC.

---

### Fase 3: Operaciones SOC (Semanas 9-14)

> **Objetivo:** Sumergirte en las operaciones reales del SOC. SIEM, threat intelligence e incident response — las habilidades centrales del puesto.

| # | Modulo | Que aprenderas | Lecciones |
|---|--------|----------------|-----------|
| 07 | [[07-SOC-Operaciones/MOC-SOC-Operaciones\|SOC Operaciones]] | Roles L1/L2/L3, triage, escalacion, metricas (MTTD, MTTR) | 11 |
| 08 | [[08-SIEM/MOC-SIEM\|SIEM]] | Splunk SPL, ELK/Kibana KQL, Wazuh, reglas Sigma, tuning | 14 |
| 09 | [[09-Threat-Intelligence/MOC-Threat-Intelligence\|Threat Intelligence]] | IOCs, MITRE ATT&CK, threat hunting, fuentes de inteligencia | 11 |
| 10 | [[10-Incident-Response/MOC-Incident-Response\|Incident Response]] | Ciclo NIST IR, playbooks, contencion, documentacion, reportes | 13 |

**Al completar esta fase:** Estaras preparado para trabajar como SOC Analyst L1 y estudiar para certificaciones como BTL1 o Security+.

---

### Fase 4: Especializacion (Semanas 15-18)

> **Objetivo:** Desarrollar habilidades avanzadas que te diferencien: analisis de malware, forense y herramientas especializadas.

| # | Modulo | Que aprenderas | Lecciones |
|---|--------|----------------|-----------|
| 11 | [[11-Malware-Analysis/MOC-Malware-Analysis\|Malware Analysis]] | Analisis estatico (strings, PE headers), dinamico (sandbox), IOCs | 11 |
| 12 | [[12-Herramientas/MOC-Herramientas\|Herramientas]] | Wireshark avanzado, Nmap, Sysinternals, YARA, Volatility, OSINT | 15 |

**Al completar esta fase:** Tendras habilidades de nivel L2 y estaras listo para roles mas especializados.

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

### Resumen de Labs por Nivel

| Nivel | Cantidad | Enfoque |
|-------|----------|---------|
| [[Labs/MOC-Labs\|Basico]] | 12 | Configurar ambiente, Linux/Windows basico, primeras herramientas |
| [[Labs/MOC-Labs\|Intermedio]] | 15 | SIEM, deteccion de ataques, triage, threat intel |
| [[Labs/MOC-Labs\|Avanzado]] | 10 | IR completo, threat hunting, malware, forense |

---

## Acceso Rapido

### Navegacion Principal

| Seccion | Enlace | Descripcion |
|---------|--------|-------------|
| Plan Semanal | [[00-Dashboard/Progress-Tracker\|Progress Tracker]] | Tu guia semana a semana con casillas de seguimiento |
| Todos los Labs | [[Labs/MOC-Labs\|Labs]] | 37 laboratorios practicos en 3 niveles |
| Casos de Estudio | [[Casos-Estudio/MOC-Casos-Estudio\|Casos de Estudio]] | 9 incidentes reales para practicar investigacion |
| Herramientas | [[12-Herramientas/MOC-Herramientas\|Herramientas]] | Wireshark, Nmap, Sysinternals, YARA, Volatility |
| Recursos | [[Recursos/MOC-Recursos\|Recursos]] | Plataformas, libros, canales, blogs |
| Cheatsheets | [[Recursos/Cheatsheets/Index-Cheatsheets\|Cheatsheets]] | 17 referencias rapidas de consulta |

### Herramientas Online Esenciales

| Herramienta | Para que la usaras |
|-------------|-------------------|
| [VirusTotal](https://virustotal.com) | Analizar hashes, URLs e IPs sospechosas |
| [CyberChef](https://gchq.github.io/CyberChef/) | Decodificar Base64, hex, analizar datos |
| [URLScan](https://urlscan.io) | Inspeccionar URLs de forma segura |
| [AbuseIPDB](https://abuseipdb.com) | Verificar reputacion de IPs |
| [Any.run](https://any.run) | Sandbox interactivo para analisis de malware |

### Plataformas de Practica

| Plataforma | Tipo de practica |
|------------|-----------------|
| [TryHackMe](https://tryhackme.com) | Labs guiados con paths de SOC L1 y L2 |
| [LetsDefend](https://letsdefend.io) | Alertas reales de SOC para resolver |
| [CyberDefenders](https://cyberdefenders.org) | CTF Blue Team con desafios forenses |
| [BTLO](https://blueteamlabs.online) | Labs de investigacion y forense |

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

| Prioridad | Certificacion | Enfoque | Cuando tomarla |
|-----------|---------------|---------|----------------|
| 1 | **CompTIA Security+** | Fundamentos de seguridad | Durante o al terminar Fase 2 |
| 2 | **BTL1** | Blue Team practico (examen hands-on) | Al completar todo el curso |
| 3 | **Splunk Core User** | SIEM Splunk | Despues de completar Modulo 08 |
| 4 | **CySA+** | Analisis de seguridad avanzado | Despues del curso + experiencia |

Ver detalles: [[Recursos/Certificaciones/Roadmap-Certificaciones|Roadmap Completo]]

---

> [!tip] Siguiente Paso
> Ve a tu [[00-Dashboard/Progress-Tracker|Progress Tracker]] para comenzar con la Semana 1 y seguir tu plan de estudio detallado.
