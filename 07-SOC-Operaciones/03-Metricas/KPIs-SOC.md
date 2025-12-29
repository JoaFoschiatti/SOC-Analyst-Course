---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 9
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - metricas
  - kpi
---

# KPIs del SOC

## Resumen

> [!abstract] En una frase
> Los KPIs (Key Performance Indicators) del SOC son metricas cuantificables que miden la efectividad, eficiencia y madurez de las operaciones de seguridad.

---

## Por Que Medir

```
Sin metricas:
✗ No sabes si mejoras o empeoras
✗ Dificil justificar presupuesto
✗ No hay baselines
✗ Decisiones basadas en opinion

Con metricas:
✓ Mejora continua medible
✓ Justificacion de inversiones
✓ Identificacion de problemas
✓ Comparacion con industria
✓ Responsabilidad clara
```

---

## Categorias de KPIs

```
┌─────────────────────────────────────────────────┐
│                 KPIs del SOC                     │
├────────────────┬────────────────┬───────────────┤
│   EFICIENCIA   │  EFECTIVIDAD   │   COBERTURA   │
│                │                │               │
│ - Tiempo resp  │ - Detecciones  │ - Assets mon  │
│ - Backlog      │ - FP rate      │ - Log sources │
│ - Throughput   │ - Incidentes   │ - Visibility  │
└────────────────┴────────────────┴───────────────┘
```

---

## KPIs de Tiempo

### MTTD (Mean Time To Detect)

```
Tiempo promedio desde que ocurre un incidente
hasta que es detectado.

Formula:
MTTD = Suma(Tiempo de Deteccion) / Numero de Incidentes

Ejemplo:
Incidente 1: Ocurrio 10:00, Detectado 10:30 = 30 min
Incidente 2: Ocurrio 14:00, Detectado 14:15 = 15 min
Incidente 3: Ocurrio 16:00, Detectado 17:00 = 60 min

MTTD = (30 + 15 + 60) / 3 = 35 minutos

Benchmark:
- <1 hora = Excelente
- 1-4 horas = Bueno
- >24 horas = Necesita mejora
```

### MTTR (Mean Time To Respond)

```
Tiempo promedio desde deteccion hasta respuesta inicial.

Formula:
MTTR = Suma(Tiempo de Respuesta) / Numero de Incidentes

Benchmark:
- Critical: <15 min
- High: <1 hora
- Medium: <4 horas
- Low: <24 horas
```

### MTTC (Mean Time To Contain)

```
Tiempo hasta que la amenaza es contenida.

Incluye:
- Aislar sistemas
- Bloquear IOCs
- Detener propagacion
```

### MTTR (Mean Time To Remediate/Recover)

```
Tiempo hasta resolucion completa.

Incluye:
- Erradicacion
- Recuperacion
- Vuelta a operacion normal
```

---

## KPIs de Volumen

### Alert Volume

```
Total de alertas recibidas por periodo.

Desglose util:
- Por severidad
- Por fuente
- Por tipo
- Por turno

Ejemplo:
Enero 2025:
- Total: 15,000 alertas
- Critical: 50 (0.3%)
- High: 500 (3.3%)
- Medium: 4,500 (30%)
- Low: 9,950 (66.4%)
```

### Alerts Per Analyst

```
Carga de trabajo por analista.

Formula:
Alerts/Analyst = Total Alerts / Number of Analysts

Benchmark:
- <50/dia = Manejable
- 50-100/dia = Alto pero factible
- >100/dia = Probablemente sobrecargado
```

### Backlog

```
Alertas pendientes de procesar.

Objetivo:
- Mantener backlog bajo
- FIFO (primero en entrar, primero en salir)
- No mas de 1 turno de backlog

Formula:
Backlog Ratio = Pending Alerts / Daily Processed
```

---

## KPIs de Calidad

### False Positive Rate

```
Porcentaje de alertas que son falsos positivos.

Formula:
FP Rate = (False Positives / Total Alerts) x 100

Benchmark:
- <30% = Excelente
- 30-50% = Normal
- >70% = Problematico (tuning necesario)

Accion:
Si FP Rate alto → Revisar reglas de deteccion
```

### True Positive Rate

```
Porcentaje de alertas que son incidentes reales.

Formula:
TP Rate = (True Positives / Total Alerts) x 100

Mayor TP Rate = Mejores detecciones
```

### Detection Rate

```
Porcentaje de amenazas que fueron detectadas.

Dificil de medir porque:
- No sabes lo que no detectaste
- Requiere red team/purple team para validar

Proxies:
- Incidentes descubiertos post-facto
- Hallazgos de threat hunting
- Resultados de pen tests
```

### Escalation Rate

```
Porcentaje de alertas que se escalan.

Formula:
Escalation Rate = (Escalated / Total Processed) x 100

Muy alto = Tier 1 no esta resolviendo
Muy bajo = Posible sub-escalacion
```

---

## KPIs de Cobertura

### Asset Coverage

```
Porcentaje de assets monitoreados.

Formula:
Coverage = (Monitored Assets / Total Assets) x 100

Objetivo: 100% de assets criticos

Desglose:
- Endpoints: 95%
- Servers: 100%
- Network devices: 90%
- Cloud: 85%
```

### Log Source Coverage

```
Fuentes de logs integradas.

Checklist:
□ Endpoints (EDR, AV)
□ Firewalls
□ Proxies
□ Email gateway
□ AD/Auth
□ DNS
□ Cloud (AWS, Azure, GCP)
□ Aplicaciones criticas
```

### MITRE ATT&CK Coverage

```
Tecnicas de ATT&CK que puedes detectar.

Formula:
ATT&CK Coverage = (Detectable Techniques / Total Techniques) x 100

Evaluar:
- Por tactica
- Por tecnica
- Gaps criticos

Herramienta: ATT&CK Navigator
```

---

## KPIs de Incidentes

### Incident Count

```
Numero de incidentes confirmados.

Desglose:
- Por severidad
- Por tipo (malware, phishing, etc)
- Por vector (email, web, etc)
- Por departamento afectado

Tendencia:
- Aumentando = Mas ataques o mejor deteccion
- Disminuyendo = Menos ataques o gaps de visibilidad
```

### Incident by Type

```
Distribucion de tipos de incidentes.

Ejemplo Enero 2025:
- Phishing: 45%
- Malware: 25%
- Unauthorized Access: 15%
- Policy Violation: 10%
- Other: 5%

Uso:
- Enfocar controles preventivos
- Ajustar training
- Priorizar playbooks
```

### Recurrence Rate

```
Porcentaje de incidentes que recurren.

Formula:
Recurrence = (Recurring Incidents / Total) x 100

Alto = Mala remediacion o controles debiles
Objetivo: <10%
```

---

## Dashboard de KPIs

### Ejemplo de Dashboard

```
┌──────────────────────────────────────────────────┐
│              SOC DASHBOARD - Enero 2025           │
├──────────────────────────────────────────────────┤
│                                                   │
│  MTTD: 28 min (↓ 10%)    MTTR: 45 min (↓ 5%)    │
│  ▓▓▓▓▓▓▓▓░░ Target: <30   ▓▓▓▓▓▓▓▓▓░ Target: <60│
│                                                   │
├──────────────────────────────────────────────────┤
│                                                   │
│  Alerts: 15,234            FP Rate: 42%          │
│  ├─ Critical: 52           ▓▓▓▓░░░░░░            │
│  ├─ High: 487              Target: <40%          │
│  ├─ Medium: 4,521                                │
│  └─ Low: 10,174            Escalation: 8%        │
│                                                   │
├──────────────────────────────────────────────────┤
│                                                   │
│  Incidents: 23              Backlog: 15          │
│  ├─ Malware: 8              (3 Critical)         │
│  ├─ Phishing: 10                                 │
│  └─ Other: 5               Coverage: 94%         │
│                                                   │
└──────────────────────────────────────────────────┘
```

---

## Mejora Continua

### Usando KPIs

```
1. ESTABLECER baseline
   - Medir estado actual
   - Documentar punto de partida

2. DEFINIR objetivos
   - Realistas pero ambiciosos
   - Alineados con negocio

3. MEDIR regularmente
   - Automatizar donde posible
   - Reportar mensualmente

4. ANALIZAR tendencias
   - Por que mejoro/empeoro?
   - Que cambio?

5. ACTUAR en resultados
   - Ajustar procesos
   - Invertir en gaps
   - Celebrar mejoras
```

### Ejemplo de Mejora

```
Problema: MTTD muy alto (2 horas)

Analisis:
- Muchas alertas low-priority primero
- Analistas no priorizan bien
- Falta de automatizacion

Acciones:
1. Implementar auto-priorizacion
2. Training en triaje
3. Automatizar triaje de bajo riesgo

Resultado:
- MTTD bajo a 30 minutos en 3 meses
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre MTTD y MTTR?**
2. **Que indica un False Positive Rate muy alto?**
3. **Por que es importante medir la cobertura de assets?**

