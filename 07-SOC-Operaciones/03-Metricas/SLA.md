---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 11
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - metricas
  - sla
---

# SLA en el SOC

## Resumen

> [!abstract] En una frase
> Los SLAs (Service Level Agreements) del SOC definen compromisos medibles de tiempo de respuesta, disponibilidad y calidad del servicio para diferentes tipos de alertas e incidentes.

---

## Que es un SLA

```
SLA = Service Level Agreement (Acuerdo de Nivel de Servicio)

Contrato que define:
- Que servicios se proveen
- Niveles de calidad esperados
- Tiempos de respuesta
- Disponibilidad
- Penalidades por incumplimiento

Para el SOC:
- Cuanto tiempo para responder a alertas
- Disponibilidad del servicio de monitoreo
- Tiempos de escalacion
- Comunicacion durante incidentes
```

---

## Tipos de SLA

### SLA Interno

```
Acuerdo entre SOC y otras areas de la empresa:
- IT Operations
- Business Units
- Management

Define:
- Expectativas de servicio
- Responsabilidades mutuas
- Proceso de escalacion
- Metricas de rendimiento
```

### SLA Externo (MSSP)

```
Acuerdo con proveedor de servicios de seguridad:
- Managed SOC
- MDR (Managed Detection & Response)
- IR retainer

Define:
- Cobertura (24/7?)
- Tiempos de respuesta garantizados
- Penalidades financieras
- Responsabilidades
```

---

## Componentes de SLA del SOC

### Tiempo de Respuesta

```
Tiempo maximo para responder segun severidad:

┌───────────┬─────────────────┬──────────────────┐
│ Severidad │ Tiempo Respuesta│ Tiempo Resolucion│
├───────────┼─────────────────┼──────────────────┤
│ P1/Critico│ 15 minutos      │ 4 horas          │
│ P2/Alto   │ 1 hora          │ 8 horas          │
│ P3/Medio  │ 4 horas         │ 24 horas         │
│ P4/Bajo   │ 8 horas         │ 72 horas         │
└───────────┴─────────────────┴──────────────────┘

Definiciones:
- Respuesta: Primera accion del analista
- Resolucion: Incidente cerrado/contenido
```

### Disponibilidad

```
Uptime garantizado del servicio:

Monitoreo:
- 99.9% uptime = 8.7 horas downtime/año
- 99.5% uptime = 43.8 horas downtime/año

Cobertura:
- 24/7/365
- Business hours only (8x5)
- Extended hours (12x5)

Staffing minimo:
- Al menos X analistas por turno
- On-call disponible
```

### Comunicacion

```
Compromisos de comunicacion:

Durante incidente:
- Update inicial: dentro de 30 min
- Updates regulares: cada 2 horas (critico)
- Notificacion de resolucion: inmediata

Post-incidente:
- Reporte preliminar: 24 horas
- Reporte final: 5 dias habiles
- Lessons learned: 2 semanas
```

### Cobertura

```
Que esta incluido:

Scope:
- Monitoreo de X log sources
- Y endpoints
- Z cloud environments

Actividades:
- Alert triage
- Incident response nivel 1-2
- Threat hunting (X horas/mes)
- Monthly reporting
```

---

## SLA por Severidad

### P1/Critical

```
Criterios:
- Compromiso activo de sistemas criticos
- Ransomware ejecutando
- Exfiltracion de datos confirmada
- Impacto a operaciones del negocio

SLA:
- Respuesta: 15 minutos
- Escalacion a management: 30 minutos
- Update a stakeholders: cada 30 min
- Contencion: 2 horas
- Resolucion: 4 horas

Recursos:
- Todos los recursos disponibles
- War room activado
- On-call movilizado
```

### P2/High

```
Criterios:
- Malware detectado
- Compromiso confirmado pero contenido
- Amenaza activa pero limitada
- Sistemas importantes (no criticos)

SLA:
- Respuesta: 1 hora
- Escalacion: 2 horas si no resuelto
- Updates: cada 2 horas
- Resolucion: 8 horas
```

### P3/Medium

```
Criterios:
- Actividad sospechosa
- Requiere investigacion
- Sin confirmacion de compromiso
- Sistemas no criticos

SLA:
- Respuesta: 4 horas
- Resolucion: 24 horas
- Updates: diarios
```

### P4/Low

```
Criterios:
- Policy violations menores
- Alertas informativas
- Sin impacto inmediato

SLA:
- Respuesta: 8 horas (business hours)
- Resolucion: 72 horas
- Updates: segun necesidad
```

---

## Medicion de SLA

### Metricas

```
SLA Compliance Rate:
% de incidentes que cumplieron el SLA

Formula:
Compliance = (Incidentes dentro de SLA / Total) x 100

Ejemplo:
- 100 incidentes P2 en enero
- 92 respondidos en <1 hora
- Compliance: 92%

Objetivo tipico: >95%
```

### Tracking

```
Por cada incidente:

1. Timestamp de alerta (inicio del SLA)
2. Timestamp de asignacion
3. Timestamp de primera respuesta
4. Timestamp de resolucion/escalacion

Calcular:
- Tiempo hasta respuesta
- Dentro o fuera de SLA
- Razon si fuera de SLA
```

### Dashboard

```
┌─────────────────────────────────────────┐
│        SLA COMPLIANCE - Enero 2025       │
├─────────────────────────────────────────┤
│                                         │
│  Overall: 94% ▓▓▓▓▓▓▓▓▓░                │
│                                         │
│  By Severity:                           │
│  P1: 100% ▓▓▓▓▓▓▓▓▓▓  (5/5)            │
│  P2:  96% ▓▓▓▓▓▓▓▓▓░  (48/50)          │
│  P3:  93% ▓▓▓▓▓▓▓▓▓░  (186/200)        │
│  P4:  91% ▓▓▓▓▓▓▓▓▓░  (455/500)        │
│                                         │
│  Breaches this month: 26                │
│  Main reason: Staffing (15)             │
│                                         │
└─────────────────────────────────────────┘
```

---

## SLA Breaches

### Definicion

```
Breach = Incumplimiento del SLA

Ocurre cuando:
- Respuesta excede tiempo limite
- Resolucion excede tiempo limite
- Comunicacion no enviada a tiempo
- Servicio no disponible
```

### Tracking de Breaches

```
Para cada breach documentar:
- Incidente ID
- Severidad
- SLA target
- Tiempo real
- Diferencia
- Razon del breach
- Acciones correctivas

Categorias de razon:
- Staffing insuficiente
- Herramientas down
- Volumen de alertas alto
- Error de proceso
- Dependencia externa
```

### Root Cause Analysis

```
Ejemplo de analisis:

Breach: INC-2025-0042
Severidad: P2
SLA: 1 hora
Actual: 2.5 horas

Timeline:
10:30 - Alerta generada
10:30-11:15 - En queue (45 min)
11:15 - Asignada a analista
11:15-13:00 - Investigacion
13:00 - Respuesta completada

Root Cause:
- Alta carga de trabajo
- Solo 1 analista en turno
- Multiples P2 simultaneos

Accion Correctiva:
- Agregar analista a turno mañana
- Implementar auto-priorizacion
```

---

## Penalidades

### SLA con MSSP

```
Tipicas penalidades contractuales:

Service Credits:
- <95% compliance: 5% credito
- <90% compliance: 10% credito
- <85% compliance: 20% credito

Terminacion:
- 3 meses consecutivos <90%: derecho a terminar

Reportes:
- Obligacion de reportar breaches
- Plan de mejora requerido
```

### SLA Interno

```
Generalmente no hay penalidades financieras.

Consecuencias:
- Escalacion a management
- Plan de mejora
- Recursos adicionales
- Cambios en prioridades
```

---

## Mejores Practicas

### Definir SLAs Realistas

```
✓ Basados en capacidad real
✓ Considerar volumen de alertas
✓ Incluir buffer razonable
✓ Revisar periodicamente

✗ Evitar:
- SLAs imposibles de cumplir
- Copiar de otros sin contexto
- No considerar excepciones
```

### Excepciones

```
Documentar cuando no aplica SLA normal:
- Incidentes masivos (todos afectados)
- Herramientas caidas
- Desastres naturales
- Mantenimiento programado

Proceso:
1. Declarar excepcion
2. Comunicar a stakeholders
3. SLA ajustado durante periodo
4. Post-mortem cuando resuelto
```

### Review Periodico

```
Cada trimestre:
1. Revisar compliance
2. Analizar breaches
3. Evaluar si SLAs son apropiados
4. Ajustar segun capacidad
5. Comunicar cambios
```

---

## Preguntas de Repaso

1. **Cuales son los componentes principales de un SLA del SOC?**
2. **Que es un SLA breach y como se documenta?**
3. **Que penalidades tipicas existen en SLAs con MSSPs?**

