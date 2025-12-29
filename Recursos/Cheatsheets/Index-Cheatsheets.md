---
type: index
tags:
  - cheatsheet
  - referencia
---

# Index de Cheatsheets

Referencias rapidas para uso diario en el SOC.

---

## Por Categoria

### Redes y Protocolos

| Cheatsheet | Descripcion |
|------------|-------------|
| [[Ports-Services]] | Puertos comunes y servicios asociados |
| [[Network-Protocols]] | Protocolos de red (TCP, DNS, HTTP, etc.) |
| [[Wireshark-Filters]] | Filtros de display y capture para Wireshark |
| [[Nmap-Commands]] | Comandos y opciones de Nmap |

### Sistemas Operativos

| Cheatsheet | Descripcion |
|------------|-------------|
| [[Linux-Commands]] | Comandos Linux esenciales para SOC |
| [[PowerShell-Commands]] | Cmdlets PowerShell para investigacion |

### Logs y Eventos

| Cheatsheet | Descripcion |
|------------|-------------|
| [[Windows-Event-IDs]] | Event IDs criticos de Windows |
| [[Log-Sources]] | Ubicaciones de logs (Windows, Linux, Network) |
| [[Regex-Patterns]] | Expresiones regulares para extraccion de IOCs |

### SIEM y Queries

| Cheatsheet | Descripcion |
|------------|-------------|
| [[Splunk-SPL]] | Splunk Processing Language referencia |
| [[Elastic-KQL]] | Kibana Query Language para Elastic |

### Threat Intelligence

| Cheatsheet | Descripcion |
|------------|-------------|
| [[MITRE-ATTCK-Quick]] | Referencia rapida de MITRE ATT&CK |
| [[Threat-Intel-Sources]] | Fuentes de inteligencia y IOCs |
| [[Malware-Indicators]] | Indicadores de malware por tipo |

### Incident Response

| Cheatsheet | Descripcion |
|------------|-------------|
| [[Incident-Response-Steps]] | Pasos del framework NIST IR |
| [[SOC-Daily-Tasks]] | Checklist de tareas diarias SOC |

### Forense

| Cheatsheet | Descripcion |
|------------|-------------|
| [[Volatility-Commands]] | Comandos de Volatility para memory forensics |

---

## Estadisticas

```dataview
TABLE WITHOUT ID
  length(rows) as "Total Cheatsheets"
FROM "Recursos/Cheatsheets"
WHERE type = "cheatsheet"
```

---

## Vista Completa

```dataview
TABLE WITHOUT ID
  file.link as "Cheatsheet",
  tags as "Tags"
FROM "Recursos/Cheatsheets"
WHERE file.name != "Index-Cheatsheets"
SORT file.name ASC
```

---

## Uso Recomendado

> [!tip] Tip
> Usa `Ctrl+O` en Obsidian para buscar rapidamente cualquier cheatsheet por nombre.

### Por Situacion

| Situacion | Cheatsheets Recomendados |
|-----------|--------------------------|
| Triage de alertas | [[SOC-Daily-Tasks]], [[Windows-Event-IDs]] |
| Analisis de red | [[Wireshark-Filters]], [[Network-Protocols]] |
| Investigacion de malware | [[Malware-Indicators]], [[Volatility-Commands]] |
| Hunting en SIEM | [[Splunk-SPL]], [[Elastic-KQL]], [[Regex-Patterns]] |
| Respuesta a incidentes | [[Incident-Response-Steps]], [[MITRE-ATTCK-Quick]] |

---

## Recursos Relacionados

- [[Labs/MOC-Labs|Laboratorios Practicos]]
- [[Casos-Estudio/MOC-Casos-Estudio|Casos de Estudio]]
- [[12-Herramientas/MOC-Herramientas|Modulo de Herramientas]]
