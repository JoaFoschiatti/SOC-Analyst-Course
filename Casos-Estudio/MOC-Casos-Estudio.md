---
type: moc
tags:
  - moc
  - casos
  - incidentes
---

# Casos de Estudio

> [!info] Descripcion
> Analisis detallados de incidentes reales o simulados. Cada caso incluye la investigacion completa, timeline, IOCs, y lecciones aprendidas.

---

## Estadisticas

```dataview
TABLE WITHOUT ID
  incident_type as "Tipo",
  length(rows) as "Casos"
FROM "Casos-Estudio"
WHERE type = "incident"
GROUP BY incident_type
```

---

## Casos por Tipo

### Phishing

Casos de ataques de phishing investigados.

| Caso | Descripcion | Severidad | Estado |
|------|-------------|-----------|--------|
| [[Casos-Estudio/Phishing/Caso-001-Credential-Phishing\|Caso 001]] | Phishing de credenciales O365 | Alta | Completado |
| [[Casos-Estudio/Phishing/Caso-002-Spear-Phishing-CEO\|Caso 002]] | Spear phishing a CEO | Critica | Completado |
| [[Casos-Estudio/Phishing/Caso-003-Attachment-Malware\|Caso 003]] | Adjunto malicioso | Alta | Completado |

### Ransomware

Incidentes de ransomware analizados.

| Caso | Descripcion | Severidad | Estado |
|------|-------------|-----------|--------|
| [[Casos-Estudio/Ransomware/Caso-010-LockBit\|Caso 010]] | Ataque LockBit | Critica | Completado |
| [[Casos-Estudio/Ransomware/Caso-011-Ryuk\|Caso 011]] | Ryuk via Emotet | Critica | Completado |

### Brute Force

Ataques de fuerza bruta detectados.

| Caso | Descripcion | Severidad | Estado |
|------|-------------|-----------|--------|
| [[Casos-Estudio/BruteForce/Caso-020-SSH-Bruteforce\|Caso 020]] | SSH Brute Force | Media | Completado |
| [[Casos-Estudio/BruteForce/Caso-021-RDP-Bruteforce\|Caso 021]] | RDP Password Spray | Alta | Completado |

### Data Exfiltration

Casos de fuga de datos.

| Caso | Descripcion | Severidad | Estado |
|------|-------------|-----------|--------|
| [[Casos-Estudio/Data-Exfiltration/Caso-030-DNS-Tunneling\|Caso 030]] | DNS Tunneling | Alta | Completado |
| [[Casos-Estudio/Data-Exfiltration/Caso-031-Cloud-Exfil\|Caso 031]] | Exfiltracion via Cloud Storage | Alta | Completado |

---

## Estructura de un Caso

Cada caso de estudio sigue esta estructura:

1. **Resumen Ejecutivo** - Descripcion rapida
2. **Timeline** - Secuencia de eventos
3. **IOCs** - Indicadores de compromiso
4. **Analisis** - Investigacion detallada
5. **Acciones Tomadas** - Respuesta
6. **MITRE Mapping** - Tacticas y tecnicas
7. **Lecciones Aprendidas** - Mejoras

---

## Template para Nuevos Casos

Usa [[Templates/Template-Incidente|Template de Incidente]] para documentar nuevos casos.

---

## Casos Recientes

```dataview
TABLE WITHOUT ID
  file.link as "Caso",
  incident_type as "Tipo",
  severity as "Severidad",
  created as "Fecha"
FROM "Casos-Estudio"
WHERE type = "incident"
SORT created DESC
LIMIT 5
```

---

## Por Severidad

### Criticos

```dataview
LIST
FROM "Casos-Estudio"
WHERE type = "incident" AND severity = "critical"
```

### Altos

```dataview
LIST
FROM "Casos-Estudio"
WHERE type = "incident" AND severity = "high"
```

---

## Recursos Relacionados

- [[10-Incident-Response/MOC-Incident-Response|Incident Response Module]]
- [[Canvas/IR-Playbooks/|Playbooks en Canvas]]
- [[Recursos/Cheatsheets/IR-Checklist|IR Checklist]]
