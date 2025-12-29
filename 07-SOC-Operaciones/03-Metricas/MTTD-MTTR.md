---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 10
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - metricas
  - mttd
  - mttr
---

# MTTD y MTTR

## Resumen

> [!abstract] En una frase
> MTTD (Mean Time To Detect) y MTTR (Mean Time To Respond) son las metricas fundamentales para medir la velocidad y efectividad de las operaciones de seguridad.

---

## Linea de Tiempo de un Incidente

```
ATAQUE                                        RESOLUCION
   │                                              │
   ▼                                              ▼
───●────────────●────────────●────────────●───────●───►
   │            │            │            │       │
   │            │            │            │       │
   │◄── MTTD ──►│◄── MTTR ──►│◄── MTTC ──►│◄MTTR─►│
   │            │            │            │       │
Ocurre      Detectado    Respuesta    Contenido  Remediado
                          Inicial
```

---

## MTTD (Mean Time To Detect)

### Definicion

```
Tiempo promedio desde que un incidente ocurre
hasta que es detectado por el SOC.

MTTD = Tiempo de Deteccion - Tiempo de Ocurrencia

Mide:
- Efectividad de detecciones
- Visibilidad del ambiente
- Calidad de reglas/alertas
```

### Calculo

```
Formula:
MTTD = Σ(Tiempo de Deteccion de cada incidente) / N

Ejemplo:

Incidente A:
- Ocurrio: 2025-01-15 10:00
- Detectado: 2025-01-15 10:15
- MTTD: 15 minutos

Incidente B:
- Ocurrio: 2025-01-15 14:00
- Detectado: 2025-01-15 14:45
- MTTD: 45 minutos

Incidente C:
- Ocurrio: 2025-01-15 16:00
- Detectado: 2025-01-16 08:00
- MTTD: 16 horas (960 minutos)

MTTD Promedio = (15 + 45 + 960) / 3 = 340 minutos = 5.6 horas
```

### Desafio de Medicion

```
Problema: No siempre sabemos cuando ocurrio realmente.

Soluciones:
1. Usar timestamp del primer evento malicioso en logs
2. Analisis forense para determinar "Patient Zero"
3. Aceptar que es aproximado

Para alertas automaticas:
- MTTD puede ser segundos/minutos
- Mide velocidad de la deteccion automatica
```

### Benchmarks

```
Por industria (promedio):
┌─────────────────────────┬──────────────┐
│ Industria               │ MTTD Promedio│
├─────────────────────────┼──────────────┤
│ Financiero              │ 177 dias     │
│ Healthcare              │ 212 dias     │
│ Retail                  │ 197 dias     │
│ Industria promedio      │ 207 dias     │
│ SOC maduro              │ < 24 horas   │
│ SOC excelente           │ < 1 hora     │
└─────────────────────────┴──────────────┘

(Datos de IBM/Ponemon Cost of Data Breach Report)
```

### Como Mejorar MTTD

```
1. MEJOR VISIBILIDAD
   - Mas log sources
   - EDR en todos los endpoints
   - Network monitoring

2. MEJORES DETECCIONES
   - Reglas actualizadas
   - Threat intel integrado
   - Behavioral analytics

3. MENOS RUIDO
   - Reducir FPs
   - Priorizar alertas correctamente
   - Analistas enfocados en TPs

4. AUTOMATIZACION
   - Correlacion automatica
   - Enriquecimiento de alertas
   - Triaje automatizado
```

---

## MTTR (Mean Time To Respond)

### Definicion

```
Tiempo promedio desde la deteccion hasta la respuesta inicial.

MTTR = Tiempo de Respuesta - Tiempo de Deteccion

Mide:
- Velocidad del SOC
- Eficiencia de procesos
- Capacidad de respuesta
```

### Variaciones de MTTR

```
MTTR puede significar diferentes cosas:

MTTR (Respond):
- Tiempo hasta respuesta inicial
- Primera accion del analista

MTTR (Remediate):
- Tiempo hasta remediacion completa
- Incidente completamente resuelto

MTTC (Contain):
- Tiempo hasta contencion
- Amenaza detenida pero no eliminada

Es importante definir cual usas.
```

### Calculo

```
Formula:
MTTR = Σ(Tiempo de Respuesta de cada incidente) / N

Ejemplo:

Incidente A:
- Detectado: 10:15
- Respuesta: 10:25
- MTTR: 10 minutos

Incidente B:
- Detectado: 14:45
- Respuesta: 15:30
- MTTR: 45 minutos

Incidente C:
- Detectado: 08:00 (dia siguiente)
- Respuesta: 08:15
- MTTR: 15 minutos

MTTR Promedio = (10 + 45 + 15) / 3 = 23 minutos
```

### Benchmarks

```
Por severidad (objetivo):
┌───────────┬───────────────┬────────────────┐
│ Severidad │ MTTR Objetivo │ MTTR Excelente │
├───────────┼───────────────┼────────────────┤
│ Critical  │ < 15 min      │ < 5 min        │
│ High      │ < 1 hora      │ < 30 min       │
│ Medium    │ < 4 horas     │ < 2 horas      │
│ Low       │ < 24 horas    │ < 8 horas      │
└───────────┴───────────────┴────────────────┘
```

### Como Mejorar MTTR

```
1. PROCESOS CLAROS
   - Playbooks documentados
   - Escalacion definida
   - Roles claros

2. AUTOMATIZACION
   - SOAR para acciones repetitivas
   - Auto-containment
   - Enriquecimiento automatico

3. HERRAMIENTAS INTEGRADAS
   - Single pane of glass
   - API entre herramientas
   - Menos context switching

4. TRAINING
   - Analistas capacitados
   - Ejercicios regulares
   - Tabletop exercises
```

---

## Relacion MTTD + MTTR

### Dwell Time

```
Dwell Time = Tiempo total que atacante estuvo presente

Dwell Time = MTTD + MTTR

Ejemplo:
- MTTD: 5 horas (atacante activo sin deteccion)
- MTTR: 2 horas (respuesta y contencion)
- Dwell Time: 7 horas

Objetivo: Minimizar ambos para reducir dwell time
```

### Balance

```
Escenario 1: MTTD bajo, MTTR alto
- Detectas rapido pero tardas en responder
- Atacante sigue activo despues de deteccion
- Problema: Procesos de respuesta

Escenario 2: MTTD alto, MTTR bajo
- Tardas en detectar pero respondes rapido
- Atacante tiene mucho tiempo sin deteccion
- Problema: Visibilidad/detecciones

Ideal: Ambos bajos
- Detectas rapido Y respondes rapido
- Minimiza impacto
```

---

## Medicion Practica

### Datos Necesarios

```
Para cada incidente:
1. Timestamp de ocurrencia (forense)
2. Timestamp de primera alerta
3. Timestamp de asignacion a analista
4. Timestamp de primera accion
5. Timestamp de contencion
6. Timestamp de remediacion

Fuentes:
- SIEM (alertas)
- Ticketing system (asignacion, acciones)
- IR documentation (timeline)
```

### Automatizar Medicion

```python
# Pseudo-codigo para calcular metricas
def calcular_mttd(incidentes):
    tiempos = []
    for inc in incidentes:
        tiempo_ocurrencia = inc.first_malicious_event
        tiempo_deteccion = inc.first_alert
        mttd = tiempo_deteccion - tiempo_ocurrencia
        tiempos.append(mttd)
    return sum(tiempos) / len(tiempos)

def calcular_mttr(incidentes):
    tiempos = []
    for inc in incidentes:
        tiempo_deteccion = inc.first_alert
        tiempo_respuesta = inc.first_action
        mttr = tiempo_respuesta - tiempo_deteccion
        tiempos.append(mttr)
    return sum(tiempos) / len(tiempos)
```

---

## Reporting

### Dashboard

```
┌─────────────────────────────────────────┐
│     MTTD & MTTR - Enero 2025            │
├─────────────────────────────────────────┤
│                                         │
│   MTTD                    MTTR          │
│   ┌────────────┐         ┌────────────┐ │
│   │   28 min   │         │   45 min   │ │
│   │  ▼ 10%     │         │   ▼ 5%     │ │
│   └────────────┘         └────────────┘ │
│                                         │
│   Trend (6 meses):                      │
│   MTTD: 45→40→35→32→30→28              │
│   MTTR: 60→55→52→50→48→45              │
│                                         │
│   ▓▓▓▓▓▓▓░░░ Mejorando                 │
│                                         │
└─────────────────────────────────────────┘
```

### Por Categoria

```
MTTD por tipo de incidente:
┌───────────────┬────────┐
│ Tipo          │ MTTD   │
├───────────────┼────────┤
│ Malware       │ 15 min │ ← Buena deteccion EDR
│ Phishing      │ 2 hrs  │ ← Depende de reporte
│ Insider       │ 5 dias │ ← Dificil de detectar
│ Brute Force   │ 5 min  │ ← Reglas automaticas
└───────────────┴────────┘

Insight: Enfocarse en mejorar deteccion de insider threats
```

---

## Limitaciones

```
Considerar:

1. PROMEDIOS OCULTAN OUTLIERS
   - MTTD de 30 min promedio puede incluir 1 de 30 dias
   - Ver tambien mediana y percentiles

2. NO TODO ES IGUAL
   - MTTD de 1 hora para ransomware = malo
   - MTTD de 1 hora para policy violation = aceptable

3. DEPENDE DE HONESTIDAD
   - Timestamps pueden manipularse
   - Incidentes no reportados no cuentan

4. CONTEXTO IMPORTA
   - Horarios (noche vs dia)
   - Recursos disponibles
   - Tipo de incidente
```

---

## Preguntas de Repaso

1. **Que mide MTTD y por que es dificil medirlo con precision?**
2. **Como se relacionan MTTD y MTTR con Dwell Time?**
3. **Que acciones reducen el MTTR?**

