---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - operaciones
  - fundamentos
---

# Que es un SOC

## Resumen

> [!abstract] En una frase
> Un Security Operations Center (SOC) es el centro neuralgico de ciberseguridad de una organizacion, responsable de detectar, analizar y responder a incidentes de seguridad 24/7.

---

## Definicion

```
SOC = Security Operations Center

Es un equipo centralizado que:
- Monitorea la seguridad de la organizacion
- Detecta amenazas y anomalias
- Investiga alertas e incidentes
- Responde a incidentes de seguridad
- Mejora continuamente la postura de seguridad
```

---

## Funciones Principales

### Monitoreo Continuo

```
24/7/365 supervision de:
- Logs de sistemas y aplicaciones
- Trafico de red
- Alertas de herramientas de seguridad
- Endpoints (EDR)
- Cloud environments
- Threat intelligence feeds
```

### Deteccion de Amenazas

```
Identificar actividad maliciosa:
- Ataques externos (hackers, malware)
- Amenazas internas (insider threats)
- Anomalias de comportamiento
- Violaciones de politicas
- Indicadores de compromiso (IOCs)
```

### Respuesta a Incidentes

```
Cuando se confirma una amenaza:
- Contener el incidente
- Erradicar la amenaza
- Recuperar sistemas
- Documentar lecciones aprendidas
- Prevenir recurrencia
```

### Threat Hunting

```
Busqueda proactiva de amenazas:
- No esperar alertas
- Hipotesis basadas en inteligencia
- Buscar atacantes ya presentes
- Mejorar capacidades de deteccion
```

---

## Estructura del SOC

### Niveles (Tiers)

```
Tier 1 - Analista Junior
├── Primer punto de contacto
├── Triaje inicial de alertas
├── Escalar incidentes complejos
└── Documentacion basica

Tier 2 - Analista Senior
├── Investigacion profunda
├── Analisis de malware basico
├── Respuesta a incidentes
└── Mentoria de Tier 1

Tier 3 - Especialista/Hunter
├── Threat hunting proactivo
├── Analisis forense avanzado
├── Desarrollo de detecciones
└── Investigacion de amenazas APT

Tier 4 - SOC Manager/CISO
├── Direccion estrategica
├── Reporting ejecutivo
├── Gestion de recursos
└── Relacion con negocio
```

### Diagrama de Escalacion

```
        [ALERTA]
            │
            ▼
    ┌───────────────┐
    │    TIER 1     │──► Falso positivo → Cerrar
    │  (Triaje)     │
    └───────┬───────┘
            │ Escalar
            ▼
    ┌───────────────┐
    │    TIER 2     │──► Incidente → Responder
    │ (Investigar)  │
    └───────┬───────┘
            │ Escalar
            ▼
    ┌───────────────┐
    │    TIER 3     │──► APT/Complejo → Hunting
    │ (Especialista)│
    └───────────────┘
```

---

## Modelos de SOC

### SOC Interno (In-house)

```
Pros:
+ Control total
+ Conocimiento del negocio
+ Respuesta rapida
+ Datos sensibles internos

Contras:
- Alto costo (personal, herramientas)
- Dificil mantener 24/7
- Escasez de talento
- Tiempo de madurez
```

### SOC Externo (MSSP)

```
Managed Security Service Provider

Pros:
+ Menor costo inicial
+ 24/7 garantizado
+ Experiencia inmediata
+ Escalabilidad

Contras:
- Menor control
- Desconocimiento del negocio
- Dependencia del proveedor
- Tiempos de respuesta variables
```

### SOC Hibrido

```
Combinacion de ambos:
- Tier 1/2 externo (MSSP)
- Tier 3 interno (threat hunting)
- Escalacion cuando es critico
- Balance costo/control
```

---

## Tecnologias del SOC

### Core (Esenciales)

```
SIEM - Security Information and Event Management
├── Splunk, QRadar, Elastic, Wazuh
├── Agregacion de logs
├── Correlacion de eventos
└── Dashboards y alertas

EDR - Endpoint Detection and Response
├── CrowdStrike, Carbon Black, SentinelOne
├── Visibilidad de endpoints
├── Deteccion de malware
└── Respuesta remota

SOAR - Security Orchestration, Automation, Response
├── Phantom, XSOAR, TheHive
├── Automatizacion de respuesta
├── Playbooks
└── Integracion de herramientas
```

### Complementarias

```
Firewall/IPS - Perimetro
Proxy/WAF - Web security
NDR - Network Detection
DLP - Data Loss Prevention
IAM - Identity Management
Threat Intel - Feeds externos
Vulnerability Scanner - Nessus, Qualys
```

---

## Flujo de Trabajo Tipico

```
1. COLECCION
   Logs y eventos de todas las fuentes
           │
           ▼
2. AGREGACION
   SIEM centraliza y normaliza
           │
           ▼
3. CORRELACION
   Reglas detectan patrones
           │
           ▼
4. ALERTA
   Notificacion a analistas
           │
           ▼
5. TRIAJE
   Tier 1 clasifica (FP/TP/Escalar)
           │
           ▼
6. INVESTIGACION
   Analisis profundo si es necesario
           │
           ▼
7. RESPUESTA
   Contencion, erradicacion, recuperacion
           │
           ▼
8. DOCUMENTACION
   Lecciones aprendidas, mejoras
```

---

## Metricas Clave

```
MTTD - Mean Time To Detect
└── Tiempo desde que ocurre hasta que se detecta

MTTR - Mean Time To Respond
└── Tiempo desde deteccion hasta contencion

Alert Volume
└── Cantidad de alertas diarias

False Positive Rate
└── % de alertas que son FP

Escalation Rate
└── % de alertas que escalan

Incident Count
└── Incidentes reales por periodo
```

---

## SOC Maturity Model

### Nivel 1 - Inicial

```
- Herramientas basicas
- Procesos ad-hoc
- Reactivo
- Sin metricas
```

### Nivel 2 - Definido

```
- SIEM implementado
- Procesos documentados
- Alertas configuradas
- Metricas basicas
```

### Nivel 3 - Gestionado

```
- Threat hunting activo
- Automation (SOAR)
- Threat intelligence
- Metricas avanzadas
```

### Nivel 4 - Optimizado

```
- ML/AI para deteccion
- Mejora continua
- Proactivo vs reactivo
- Integracion total
```

---

## Desafios Comunes

```
1. Alert Fatigue
   - Demasiadas alertas
   - Muchos falsos positivos
   - Analistas abrumados

2. Skill Gap
   - Escasez de talento
   - Alta rotacion
   - Costo de capacitacion

3. Visibilidad
   - Puntos ciegos
   - Logs faltantes
   - Shadow IT

4. Herramientas
   - Tool sprawl (muchas herramientas)
   - Falta de integracion
   - Licencias costosas

5. Burnout
   - Turnos nocturnos
   - Estres constante
   - Casos no resueltos
```

---

## Relevancia para Analista

```
Como SOC Analyst L1 tu rol es:
✓ Primer respondedor a alertas
✓ Clasificar rapido: FP vs incidente
✓ Documentar todo
✓ Escalar correctamente
✓ Aprender continuamente

Tu exito se mide por:
- Rapidez en triaje
- Precision en clasificacion
- Calidad de documentacion
- Escalaciones apropiadas
```

---

## Preguntas de Repaso

1. **Cuales son las funciones principales de un SOC?**
2. **Que diferencia hay entre Tier 1, 2 y 3?**
3. **Que es MTTD y por que es importante?**

