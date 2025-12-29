---
type: moc
module: 08-SIEM
tags:
  - moc
  - siem
  - splunk
  - elk
  - fase-3
---

# SIEM

> [!info] Descripcion
> El SIEM (Security Information and Event Management) es la herramienta central del SOC. Aqui aprenderas a usar Splunk, ELK Stack, y crear reglas de deteccion.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Explicar que es un SIEM y como funciona
- [ ] Escribir queries en Splunk SPL
- [ ] Usar Kibana y KQL para busquedas
- [ ] Configurar Wazuh para deteccion
- [ ] Crear reglas Sigma
- [ ] Desarrollar detecciones personalizadas

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "08-SIEM"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Conceptos SIEM

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[08-SIEM/01-Conceptos/Que-es-SIEM\|Que es un SIEM]] | Definicion y funciones |
| 1.2 | [[08-SIEM/01-Conceptos/Arquitectura-SIEM\|Arquitectura SIEM]] | Componentes |
| 1.3 | [[08-SIEM/01-Conceptos/Log-Ingestion\|Log Ingestion]] | Como llegan los logs |
| 1.4 | [[08-SIEM/01-Conceptos/Normalizacion\|Normalizacion]] | Formatos estandar |

### 2. Splunk

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[08-SIEM/02-Splunk/Splunk-Introduccion\|Splunk Introduccion]] | Interface y conceptos |
| 2.2 | [[08-SIEM/02-Splunk/SPL-Basico\|SPL Basico]] | Search Processing Language |
| 2.3 | [[08-SIEM/02-Splunk/SPL-Intermedio\|SPL Intermedio]] | Stats, eval, transactions |
| 2.4 | [[08-SIEM/02-Splunk/SPL-Avanzado\|SPL Avanzado]] | Subsearches, lookups |
| 2.5 | [[08-SIEM/02-Splunk/Dashboards-Alertas\|Dashboards y Alertas]] | Visualizacion |

### 3. ELK Stack

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[08-SIEM/03-ELK-Stack/ELK-Introduccion\|ELK Introduccion]] | Elasticsearch, Logstash, Kibana |
| 3.2 | [[08-SIEM/03-ELK-Stack/Kibana-Basics\|Kibana Basics]] | Interface y navegacion |
| 3.3 | [[08-SIEM/03-ELK-Stack/KQL\|KQL]] | Kibana Query Language |
| 3.4 | [[08-SIEM/03-ELK-Stack/Lucene-Queries\|Lucene Queries]] | Sintaxis avanzada |

### 4. Wazuh

| # | Leccion | Descripcion |
|---|---------|-------------|
| 4.1 | [[08-SIEM/04-Wazuh/Wazuh-Introduccion\|Wazuh Introduccion]] | Arquitectura y setup |
| 4.2 | [[08-SIEM/04-Wazuh/Wazuh-Reglas\|Wazuh Reglas]] | Crear y modificar reglas |

### 5. Detection Rules

| # | Leccion | Descripcion |
|---|---------|-------------|
| 5.1 | [[08-SIEM/05-Detection-Rules/Sigma-Rules\|Sigma Rules]] | Formato universal |
| 5.2 | [[08-SIEM/05-Detection-Rules/Crear-Detecciones\|Crear Detecciones]] | Metodologia |
| 5.3 | [[08-SIEM/05-Detection-Rules/Tuning-Alertas\|Tuning de Alertas]] | Reducir falsos positivos |

---

## Splunk SPL Quick Reference

```spl
# Busqueda basica
index=main sourcetype=WinEventLog EventCode=4625

# Estadisticas
index=main | stats count by src_ip

# Filtrar
index=main | where count > 10

# Tabla
index=main | table _time, src_ip, user, action

# Ordenar
index=main | sort -count

# Timechart
index=main | timechart count by src_ip

# Eval (crear campos)
index=main | eval status=if(action="success","OK","FAIL")

# Rex (regex)
index=main | rex field=_raw "user=(?<username>\w+)"
```

---

## KQL Quick Reference

```kql
# Busqueda basica
event.code: 4625

# AND / OR
event.code: 4625 AND user.name: admin

# Wildcards
source.ip: 192.168.*

# Rango
@timestamp >= "2024-01-01"

# Exists
user.name: *
```

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-2-Intermedio/Lab-025-Splunk-Basico\|Lab 025]] | Primeras queries Splunk |
| [[Labs/Nivel-2-Intermedio/Lab-026-Detectar-Bruteforce-Splunk\|Lab 026]] | Detectar brute force |
| [[Labs/Nivel-2-Intermedio/Lab-027-ELK-Queries\|Lab 027]] | Queries en Kibana |
| [[Labs/Nivel-3-Avanzado/Lab-041-Sigma-Rule\|Lab 041]] | Crear regla Sigma |

---

## Recursos

- [[Recursos/Cheatsheets/SPL-Cheatsheet\|Cheatsheet: Splunk SPL]]
- [[Recursos/Cheatsheets/KQL-Cheatsheet\|Cheatsheet: KQL]]
- [Splunk Documentation](https://docs.splunk.com)
- [Sigma Rules Repository](https://github.com/SigmaHQ/sigma)

---

## Siguiente Modulo

Continua con: [[09-Threat-Intelligence/MOC-Threat-Intelligence|Threat Intelligence]]
