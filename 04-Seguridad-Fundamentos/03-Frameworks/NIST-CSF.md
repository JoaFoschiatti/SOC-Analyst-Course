---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 10
status: not-started
difficulty: beginner
tags:
  - concepto
  - frameworks
  - nist
  - compliance
---

# NIST Cybersecurity Framework

## Resumen

> [!abstract] En una frase
> NIST CSF es un framework voluntario de EE.UU. que organiza la ciberseguridad en 5 funciones: Identify, Protect, Detect, Respond y Recover.

---

## Que es NIST CSF?

- **Desarrollado por**: National Institute of Standards and Technology (EE.UU.)
- **Primera version**: 2014 (v1.0), actualizado 2018 (v1.1), 2024 (v2.0)
- **Proposito**: Guia para gestionar riesgo de ciberseguridad
- **Obligatorio**: No, pero muy adoptado

---

## Las 5 Funciones Core

```
┌─────────────────────────────────────────────────────────────────┐
│                        NIST CSF CORE                             │
├───────────┬───────────┬───────────┬───────────┬─────────────────┤
│  IDENTIFY │  PROTECT  │  DETECT   │  RESPOND  │    RECOVER      │
│    (ID)   │   (PR)    │    (DE)   │    (RS)   │      (RC)       │
├───────────┼───────────┼───────────┼───────────┼─────────────────┤
│  ¿Que     │ ¿Como     │ ¿Como     │ ¿Que      │ ¿Como           │
│  tenemos  │ proteger? │ detectar  │ hacemos   │ restaurar?      │
│  que      │           │ problemas?│ cuando    │                 │
│  proteger?│           │           │ ocurre?   │                 │
└───────────┴───────────┴───────────┴───────────┴─────────────────┘
```

---

## Identify (ID)

**Objetivo**: Entender el contexto de la organizacion para gestionar riesgo.

### Categorias

| Categoria | Descripcion | Ejemplos |
|-----------|-------------|----------|
| **Asset Management** | Inventario de activos | Servidores, endpoints, datos |
| **Business Environment** | Entender el negocio | Procesos criticos, dependencias |
| **Governance** | Politicas y procedimientos | Politicas de seguridad |
| **Risk Assessment** | Evaluar riesgos | Analisis de vulnerabilidades |
| **Risk Management Strategy** | Estrategia de riesgo | Apetito de riesgo, tolerancia |

### En la Practica (SOC)

```
✓ Mantener inventario de activos actualizado
✓ Clasificar datos por sensibilidad
✓ Documentar flujos de datos criticos
✓ Conocer crown jewels de la organizacion
```

---

## Protect (PR)

**Objetivo**: Implementar salvaguardas para servicios criticos.

### Categorias

| Categoria | Descripcion | Ejemplos |
|-----------|-------------|----------|
| **Access Control** | Quien puede acceder | IAM, MFA, least privilege |
| **Awareness & Training** | Capacitacion | Security awareness |
| **Data Security** | Proteger datos | Cifrado, DLP |
| **Info Protection** | Procesos de proteccion | Politicas, procedimientos |
| **Maintenance** | Mantenimiento | Patching, updates |
| **Protective Technology** | Tecnologia | Firewalls, AV, IPS |

### En la Practica (SOC)

```
✓ Verificar que controles esten funcionando
✓ Monitorear efectividad de protecciones
✓ Detectar gaps en controles
✓ Recomendar mejoras
```

---

## Detect (DE)

**Objetivo**: Identificar la ocurrencia de eventos de ciberseguridad.

### Categorias

| Categoria | Descripcion | Ejemplos |
|-----------|-------------|----------|
| **Anomalies & Events** | Detectar anomalias | Baseline, deteccion |
| **Continuous Monitoring** | Monitoreo continuo | SIEM, EDR, NDR |
| **Detection Processes** | Procesos de deteccion | Roles, alertas |

### En la Practica (SOC)

```
✓ Monitorear alertas 24/7
✓ Correlacionar eventos
✓ Detectar anomalias de comportamiento
✓ Mantener y mejorar reglas de deteccion
✓ Reducir falsos positivos
```

> [!tip] Core del SOC
> La funcion Detect es el corazon del trabajo SOC.

---

## Respond (RS)

**Objetivo**: Tomar accion ante incidentes detectados.

### Categorias

| Categoria | Descripcion | Ejemplos |
|-----------|-------------|----------|
| **Response Planning** | Plan de respuesta | IR playbooks |
| **Communications** | Comunicacion | Notificaciones, escalacion |
| **Analysis** | Analisis | Investigacion, forense |
| **Mitigation** | Mitigacion | Contencion, erradicacion |
| **Improvements** | Mejoras | Lessons learned |

### En la Practica (SOC)

```
✓ Ejecutar playbooks de respuesta
✓ Contener amenazas rapidamente
✓ Documentar incidentes
✓ Escalar cuando corresponda
✓ Coordinar con otros equipos
```

---

## Recover (RC)

**Objetivo**: Restaurar capacidades afectadas por incidente.

### Categorias

| Categoria | Descripcion | Ejemplos |
|-----------|-------------|----------|
| **Recovery Planning** | Plan de recuperacion | DRP, BCP |
| **Improvements** | Mejoras | Lessons learned, updates |
| **Communications** | Comunicacion | Stakeholders, publico |

### En la Practica (SOC)

```
✓ Validar restauracion de sistemas
✓ Verificar erradicacion completa
✓ Monitorear signos de reinfeccion
✓ Documentar timeline completo
```

---

## Implementation Tiers

Nivel de madurez de implementacion:

| Tier | Nombre | Descripcion |
|------|--------|-------------|
| 1 | Partial | Informal, reactivo |
| 2 | Risk Informed | Algo de proceso, no org-wide |
| 3 | Repeatable | Procesos formales, consistentes |
| 4 | Adaptive | Mejora continua, adapta a cambios |

---

## Profiles

Alineacion del framework con objetivos del negocio:

```
Current Profile → Target Profile → Gap Analysis → Action Plan
(Donde estamos)   (Donde queremos)  (Diferencia)   (Como llegar)
```

---

## NIST CSF 2.0 (2024)

Cambios principales:

```
Nuevo Core Function: GOVERN (GV)
- Contexto organizacional
- Estrategia de riesgo
- Roles y responsabilidades
- Politicas y procedimientos
- Oversight

Ahora son 6 funciones: Govern, Identify, Protect, Detect, Respond, Recover
```

---

## Relevancia SOC

### Mapear Actividades SOC a NIST

| Actividad SOC | Funcion NIST |
|---------------|--------------|
| Asset inventory | Identify |
| Monitor firewalls | Protect + Detect |
| SIEM alerts | Detect |
| Incident triage | Detect + Respond |
| Incident response | Respond |
| Post-incident review | Recover |

### Usar en Reportes

```
Reporte de incidente estructurado por NIST:

IDENTIFY: Activo afectado, criticidad
DETECT: Como se detecto, timeline
RESPOND: Acciones tomadas, contencion
RECOVER: Estado de restauracion
IMPROVE: Recomendaciones
```

### Benchmark

```
Usar NIST para:
- Evaluar madurez del SOC
- Identificar gaps
- Priorizar inversiones
- Comparar con industria
```

---

## Preguntas de Repaso

1. **Cuales son las 5 funciones core de NIST CSF?**
2. **Que funcion es el core del trabajo SOC?**
3. **Que agrega NIST CSF 2.0?**

