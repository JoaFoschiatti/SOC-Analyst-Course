---
type: moc
module: 10-Incident-Response
tags:
  - moc
  - incident-response
  - ir
  - fase-3
---

# Incident Response

> [!info] Descripcion
> Incident Response es el proceso de manejar incidentes de seguridad. Este modulo te enseña el ciclo completo de respuesta, desde la deteccion hasta las lecciones aprendidas.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Explicar el ciclo de vida de IR (NIST)
- [ ] Realizar triage efectivo de incidentes
- [ ] Contener amenazas activas
- [ ] Documentar incidentes apropiadamente
- [ ] Crear y seguir playbooks
- [ ] Conducir sesiones de lecciones aprendidas

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "10-Incident-Response"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Ciclo de IR

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[10-Incident-Response/01-Ciclo-IR/NIST-IR-Framework\|NIST IR Framework]] | Las 4 fases |
| 1.2 | [[10-Incident-Response/01-Ciclo-IR/Preparacion\|Fase 1: Preparacion]] | Estar listo |
| 1.3 | [[10-Incident-Response/01-Ciclo-IR/Deteccion-Analisis\|Fase 2: Deteccion y Analisis]] | Identificar incidentes |
| 1.4 | [[10-Incident-Response/01-Ciclo-IR/Contencion-Erradicacion\|Fase 3: Contencion, Erradicacion, Recuperacion]] | Responder |
| 1.5 | [[10-Incident-Response/01-Ciclo-IR/Post-Incidente\|Fase 4: Post-Incidente]] | Aprender |

### 2. Playbooks

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[10-Incident-Response/02-Playbooks/Que-es-Playbook\|Que es un Playbook]] | Definicion y estructura |
| 2.2 | [[10-Incident-Response/02-Playbooks/Playbook-Phishing\|Playbook: Phishing]] | Respuesta a phishing |
| 2.3 | [[10-Incident-Response/02-Playbooks/Playbook-Malware\|Playbook: Malware]] | Respuesta a malware |
| 2.4 | [[10-Incident-Response/02-Playbooks/Playbook-BruteForce\|Playbook: Brute Force]] | Respuesta a fuerza bruta |
| 2.5 | [[10-Incident-Response/02-Playbooks/Playbook-Data-Breach\|Playbook: Data Breach]] | Respuesta a fuga de datos |

### 3. Documentacion

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[10-Incident-Response/03-Documentacion/Documentar-Incidentes\|Documentar Incidentes]] | Mejores practicas |
| 3.2 | [[10-Incident-Response/03-Documentacion/Timeline-Incidentes\|Crear Timelines]] | Lineas de tiempo |
| 3.3 | [[10-Incident-Response/03-Documentacion/Reportes-IR\|Reportes de IR]] | Informes finales |

---

## Ciclo NIST IR

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│    ┌──────────────┐                    ┌───────────────┐    │
│    │              │                    │               │    │
│    │ Preparacion  │◄──────────────────►│ Post-Incident │    │
│    │              │                    │   Actividad   │    │
│    └──────┬───────┘                    └───────▲───────┘    │
│           │                                    │            │
│           ▼                                    │            │
│    ┌──────────────┐                    ┌───────┴───────┐    │
│    │              │                    │               │    │
│    │  Deteccion   │───────────────────►│  Contencion   │    │
│    │   Analisis   │                    │ Erradicacion  │    │
│    │              │                    │ Recuperacion  │    │
│    └──────────────┘                    └───────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Checklist de Triage Rapido

### Informacion Inicial

- [ ] Timestamp de la alerta
- [ ] Tipo de alerta
- [ ] Sistemas afectados
- [ ] Usuario(s) involucrado(s)
- [ ] Fuente de la alerta

### Validacion

- [ ] Es la alerta legitima?
- [ ] Es un falso positivo?
- [ ] Hay indicadores adicionales?

### Clasificacion

- [ ] Severidad: Critica / Alta / Media / Baja
- [ ] Tipo: Malware / Phishing / Intrusion / etc.
- [ ] Escalacion necesaria: Si / No

---

## Severidad de Incidentes

| Nivel | Descripcion | Ejemplo | Respuesta |
|-------|-------------|---------|-----------|
| Critico | Impacto severo inmediato | Ransomware activo | Inmediata, 24/7 |
| Alto | Impacto significativo | Compromiso de cuenta privilegiada | < 4 horas |
| Medio | Impacto moderado | Phishing exitoso | < 8 horas |
| Bajo | Impacto minimo | Scan detectado | < 24 horas |

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-2-Intermedio/Lab-030-Triage-Phishing\|Lab 030]] | Triage de phishing |
| [[Labs/Nivel-3-Avanzado/Lab-043-IR-Completo\|Lab 043]] | Incidente completo |
| [[Labs/Nivel-3-Avanzado/Lab-044-Ransomware-IR\|Lab 044]] | Respuesta a ransomware |

---

## Canvas Relacionados

- [[Canvas/IR-Playbooks/Phishing-Playbook.canvas|Canvas: Phishing Playbook]]
- [[Canvas/IR-Playbooks/Malware-Playbook.canvas|Canvas: Malware Playbook]]

---

## Recursos

- [[Recursos/Cheatsheets/IR-Checklist\|Cheatsheet: IR Checklist]]
- [[Recursos/Cheatsheets/Severity-Matrix\|Cheatsheet: Matriz de Severidad]]
- [NIST SP 800-61](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf)

---

## Siguiente Modulo

Continua con: [[11-Malware-Analysis/MOC-Malware-Analysis|Malware Analysis]]
