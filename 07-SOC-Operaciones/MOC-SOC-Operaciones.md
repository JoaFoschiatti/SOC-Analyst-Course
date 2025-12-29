---
type: moc
module: 07-SOC-Operaciones
tags:
  - moc
  - soc
  - operaciones
  - fase-3
---

# SOC Operaciones

> [!info] Descripcion
> Este modulo te introduce al mundo real del SOC. Aprenderas como funciona un Security Operations Center, los diferentes roles, procesos diarios, metricas y como comunicarte efectivamente con tu equipo.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Explicar que es un SOC y sus funciones
- [ ] Diferenciar roles L1, L2 y L3
- [ ] Entender el flujo de trabajo de alertas
- [ ] Conocer metricas y KPIs importantes
- [ ] Documentar y escalar incidentes correctamente

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "07-SOC-Operaciones"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Fundamentos del SOC

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[07-SOC-Operaciones/01-Fundamentos-SOC/Que-es-SOC\|Que es un SOC]] | Definicion, tipos, funciones |
| 1.2 | [[07-SOC-Operaciones/01-Fundamentos-SOC/Roles-SOC\|Roles en el SOC]] | L1, L2, L3, especialistas |
| 1.3 | [[07-SOC-Operaciones/01-Fundamentos-SOC/Dia-Tipico\|Un Dia Tipico]] | Flujo de trabajo diario |
| 1.4 | [[07-SOC-Operaciones/01-Fundamentos-SOC/Herramientas-SOC\|Herramientas del SOC]] | SIEM, SOAR, EDR, etc. |

### 2. Procesos

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[07-SOC-Operaciones/02-Procesos/Triage-Alertas\|Triage de Alertas]] | Clasificar y priorizar |
| 2.2 | [[07-SOC-Operaciones/02-Procesos/Escalacion\|Escalacion]] | Cuando y como escalar |
| 2.3 | [[07-SOC-Operaciones/02-Procesos/Documentacion\|Documentacion]] | Tickets, notas, reportes |
| 2.4 | [[07-SOC-Operaciones/02-Procesos/Comunicacion\|Comunicacion]] | Con equipo y stakeholders |

### 3. Metricas

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[07-SOC-Operaciones/03-Metricas/KPIs-SOC\|KPIs del SOC]] | Metricas importantes |
| 3.2 | [[07-SOC-Operaciones/03-Metricas/MTTD-MTTR\|MTTD y MTTR]] | Tiempo de deteccion y respuesta |
| 3.3 | [[07-SOC-Operaciones/03-Metricas/SLA\|SLA]] | Acuerdos de nivel de servicio |

---

## Estructura del SOC

### Niveles de Analistas

```
┌─────────────────────────────────────────┐
│              SOC Manager                │
├─────────────────────────────────────────┤
│          Tier 3 (Especialistas)         │
│   - Threat Hunting                      │
│   - Malware Analysis                    │
│   - Forense                             │
├─────────────────────────────────────────┤
│          Tier 2 (Investigadores)        │
│   - Investigacion profunda              │
│   - Correlacion avanzada                │
│   - Respuesta a incidentes              │
├─────────────────────────────────────────┤
│          Tier 1 (Analistas)             │
│   - Monitoreo de alertas                │
│   - Triage inicial                      │
│   - Escalacion                          │
└─────────────────────────────────────────┘
```

### Flujo de Trabajo de Alertas

```
Alerta → Triage → Investigacion → Respuesta/Escalacion → Documentacion → Cierre
```

---

## Metricas Clave

| Metrica | Descripcion | Objetivo Tipico |
|---------|-------------|-----------------|
| MTTD | Mean Time to Detect | < 24 horas |
| MTTR | Mean Time to Respond | < 4 horas |
| MTTC | Mean Time to Contain | < 8 horas |
| Alert Volume | Alertas por dia | Variable |
| False Positive Rate | % de falsos positivos | < 20% |

---

## Herramientas Comunes

| Categoria | Herramientas |
|-----------|--------------|
| SIEM | Splunk, QRadar, ELK, Sentinel |
| EDR | CrowdStrike, Carbon Black, Defender |
| SOAR | Phantom, Demisto, Swimlane |
| Ticketing | ServiceNow, Jira, TheHive |
| Threat Intel | MISP, VirusTotal, AlienVault OTX |

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-2-Intermedio/Lab-023-Triage-Simulado\|Lab 023]] | Ejercicio de triage |
| [[Labs/Nivel-2-Intermedio/Lab-024-Documentar-Incidente\|Lab 024]] | Documentar un incidente |

---

## Recursos

- [[Recursos/Cheatsheets/Triage-Checklist\|Cheatsheet: Triage Checklist]]
- [[Recursos/Cheatsheets/Escalation-Matrix\|Cheatsheet: Matriz de Escalacion]]

---

## Siguiente Modulo

Continua con: [[08-SIEM/MOC-SIEM|SIEM]]
