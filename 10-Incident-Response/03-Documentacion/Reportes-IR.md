---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 13
status: not-started
difficulty: intermediate
tags:
  - concepto
  - reportes
  - comunicacion
  - incident-response
---

# Reportes de Incident Response

## Resumen

> [!abstract] En una frase
> Los reportes de IR comunican los hallazgos, acciones y recomendaciones a diferentes audiencias, desde ejecutivos hasta equipos tecnicos.

---

## Tipos de Reportes

```
┌─────────────────────────────────────────────────────────────┐
│                    TIPOS DE REPORTES                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  DURANTE INCIDENTE        POST-INCIDENTE                    │
│  ─────────────────        ──────────────                    │
│  - Status updates         - Executive summary               │
│  - Sitreps                - Technical report                │
│  - Escalation notes       - Lessons learned                 │
│                           - Forensic report                 │
│                           - Compliance report               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Audiencias y Enfoque

```
┌─────────────┬──────────────────────────────────────────────┐
│ AUDIENCIA   │ QUE LES IMPORTA                              │
├─────────────┼──────────────────────────────────────────────┤
│ Ejecutivos  │ Impacto al negocio, riesgo, costo, acciones  │
│ (C-Suite)   │ → Resumen ejecutivo, 1 pagina                │
├─────────────┼──────────────────────────────────────────────┤
│ Management  │ Recursos, timeline, decisiones necesarias    │
│             │ → Status reports, recomendaciones            │
├─────────────┼──────────────────────────────────────────────┤
│ Legal       │ Compliance, evidencia, notificaciones        │
│             │ → Timeline, datos afectados, chain of custody│
├─────────────┼──────────────────────────────────────────────┤
│ Tecnico     │ IOCs, TTPs, detalles tecnicos, como          │
│             │ → Reporte completo, comandos, logs           │
├─────────────┼──────────────────────────────────────────────┤
│ Externo     │ Cumplimiento, transparencia                  │
│(Regulador)  │ → Formato especifico requerido               │
└─────────────┴──────────────────────────────────────────────┘
```

---

## Status Updates (Durante Incidente)

### Formato SITREP

```markdown
# SITREP - Incidente INC-2024-0042
## Fecha/Hora: 2024-01-15 15:00 UTC
## Numero de Update: 3

### Estado Actual
[CONTENCION / EN INVESTIGACION / ERRADICACION / RECUPERACION]

### Resumen (2-3 oraciones)
Incidente de ransomware detectado en 3 endpoints del departamento
de Finanzas. Sistemas aislados. Investigacion en progreso.

### Desde Ultimo Update
- Identificados 2 endpoints adicionales afectados
- Confirmado vector de entrada: phishing email
- Malware identificado como LockBit 3.0

### Acciones en Progreso
- [ ] Forensics en endpoint inicial
- [ ] Busqueda de IOCs en red completa
- [ ] Verificacion de backups

### Decisiones Requeridas
- Aprobacion para reset masivo de passwords de Finanzas

### Proximo Update
16:00 UTC o antes si hay cambios significativos

### Contacto
IR Lead: John Smith (ext. 1234)
```

---

## Executive Summary

### Estructura

```markdown
# Executive Summary: Incidente de Seguridad

## Resumen
[Que paso en 2-3 oraciones, sin jerga tecnica]

## Impacto al Negocio
- Sistemas afectados: 5 estaciones de trabajo
- Datos potencialmente comprometidos: Ninguno confirmado
- Downtime: 4 horas para departamento Finanzas
- Costo estimado: [si calculado]

## Estado Actual
[CONTENIDO / RESUELTO]

## Acciones Tomadas
1. Sistemas afectados aislados inmediatamente
2. Malware removido de todos los equipos
3. Passwords reseteados para usuarios afectados
4. Detecciones mejoradas implementadas

## Riesgo Residual
[BAJO / MEDIO / ALTO] - Justificacion breve

## Proximos Pasos
- Monitoreo aumentado por 2 semanas
- Training adicional para departamento

## Recomendaciones
1. Implementar MFA en VPN
2. Actualizar politica de email
```

### Tips para Ejecutivos

```
DO:
✓ Una pagina maximo
✓ Lenguaje de negocio, no tecnico
✓ Impacto y riesgo claros
✓ Acciones y recomendaciones
✓ Visualizaciones simples

DON'T:
✗ Jerga tecnica (IOCs, TTPs, C2)
✗ Detalles de investigacion
✗ Multiples paginas
✗ Blame o excusas
✗ Incertidumbre sin plan
```

---

## Technical Report

### Estructura Completa

```markdown
# Technical Incident Report
## Incidente: INC-2024-0042
## Clasificacion: [CONFIDENCIAL]

---

## 1. Resumen Ejecutivo
[1 parrafo para contexto rapido]

## 2. Informacion del Incidente
- ID: INC-2024-0042
- Fecha deteccion: 2024-01-15 10:45 UTC
- Fecha resolucion: 2024-01-15 18:30 UTC
- Severidad: P2 - Alta
- Tipo: Malware - Ransomware
- Estado: Cerrado

## 3. Timeline
[Ver documento de Timeline separado o incluir aqui]

| Timestamp | Evento | Detalles |
|-----------|--------|----------|
| ... | ... | ... |

## 4. Sistemas Afectados
| Hostname | IP | Rol | Impacto |
|----------|-----|-----|---------|
| WS-JOHN-01 | 10.0.1.50 | Workstation | Ransomware ejecutado |
| WS-MARY-02 | 10.0.1.51 | Workstation | Lateral movement |

## 5. Analisis Tecnico

### 5.1 Vector de Entrada
Phishing email recibido el 2024-01-15 09:14 UTC
- Sender: invoice@evil-domain.com
- Subject: "Urgent Invoice #12345"
- Attachment: Invoice.xlsm (macro maliciosa)

### 5.2 Ejecucion
1. Usuario abrio documento Excel
2. Macro ejecuto PowerShell encoded
3. Descargo payload de http://evil.com/payload.exe
4. Payload establecio C2

### 5.3 Movimiento Lateral
- Credenciales obtenidas via Mimikatz
- Movimiento a WS-MARY-02 via PsExec

### 5.4 Impacto
- Archivos cifrados en ambas workstations
- No evidencia de exfiltracion

## 6. Indicadores de Compromiso (IOCs)

### Hashes
| Tipo | Hash | Descripcion |
|------|------|-------------|
| SHA256 | abc123... | Dropper inicial |
| SHA256 | def456... | Ransomware payload |

### Red
| Tipo | Valor | Descripcion |
|------|-------|-------------|
| Domain | evil-domain.com | Phishing sender |
| IP | 45.33.32.156 | C2 server |
| URL | http://evil.com/payload.exe | Payload download |

## 7. Tecnicas MITRE ATT&CK
| ID | Tecnica | Uso en Incidente |
|----|---------|------------------|
| T1566.001 | Spearphishing Attachment | Email con macro |
| T1059.001 | PowerShell | Ejecucion de payload |
| T1003.001 | LSASS Memory | Mimikatz |
| T1021.002 | SMB/Admin Shares | Lateral movement |
| T1486 | Data Encrypted for Impact | Ransomware |

## 8. Acciones de Respuesta
1. [10:50] Endpoint aislado via EDR
2. [11:00] Memory dump adquirido
3. [11:30] Segundo endpoint identificado y aislado
...

## 9. Remediacion
- Sistemas reimageados desde imagen limpia
- Passwords reseteados para usuarios afectados
- IOCs bloqueados en firewall y proxy
- Regla Sigma creada para deteccion

## 10. Evidencia
| ID | Tipo | Descripcion | Hash | Ubicacion |
|----|------|-------------|------|-----------|
| EV-001 | Memory | Dump WS-JOHN | sha:... | \\forensics\... |
| EV-002 | Disk | Image WS-JOHN | sha:... | \\forensics\... |

## 11. Recomendaciones
1. **[Alta]** Implementar MFA para acceso remoto
2. **[Alta]** Deshabilitar macros en Office por defecto
3. **[Media]** Aumentar training de phishing
4. **[Media]** Implementar EDR en servidores

## 12. Lecciones Aprendidas
- Deteccion funciono (14 min desde ejecucion)
- Gap: No habia alerta para PsExec interno
- Gap: Backups no verificados regularmente

## 13. Anexos
- A: Timeline completo
- B: Logs relevantes
- C: Screenshots
- D: Malware analysis report
```

---

## Lessons Learned Report

```markdown
# Lessons Learned: INC-2024-0042

## Fecha de Reunion: 2024-01-22
## Participantes: [Lista]

## Resumen del Incidente
[Breve descripcion]

## Metricas
- Time to Detect: 91 minutos
- Time to Contain: 20 minutos
- Time to Eradicate: 4 horas
- Total Duration: 8 horas

## Que Funciono Bien
1. Deteccion via EDR fue rapida
2. Aislamiento inmediato previno propagacion
3. Comunicacion con management fue efectiva
4. Playbook de ransomware fue util

## Que Necesita Mejorar
1. No detectamos phishing inicial
2. Lateral movement no genero alerta
3. Falta de logging en algunos servidores
4. Backups no habian sido probados

## Causa Raiz
Usuario ejecuto macro maliciosa de email de phishing.
Falta de restriccion de macros permitio ejecucion.

## Recomendaciones

| # | Recomendacion | Prioridad | Owner | Fecha Limite |
|---|---------------|-----------|-------|--------------|
| 1 | Deshabilitar macros | Alta | IT | 2024-02-01 |
| 2 | Alerta para PsExec | Alta | SOC | 2024-01-29 |
| 3 | Verificar backups | Media | IT | 2024-02-15 |
| 4 | Training phishing | Media | HR | 2024-02-28 |

## Seguimiento
Proxima revision de action items: 2024-02-01
```

---

## Tips Generales

```
Claridad:
- Una idea por oracion
- Evitar ambiguedad
- Definir acronimos la primera vez

Precision:
- Hechos verificables
- Timestamps exactos
- Referencias a evidencia

Accionable:
- Recomendaciones claras
- Owners asignados
- Fechas limite

Profesional:
- Sin blame personal
- Objetivo y factual
- Gramatica correcta
```

---

## Preguntas de Repaso

1. **Que diferencia hay entre reporte ejecutivo y tecnico?**
2. **Que debe incluir un SITREP durante un incidente?**
3. **Que elementos tiene un lessons learned efectivo?**
