---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 2
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - roles
  - carrera
---

# Roles en el SOC

## Resumen

> [!abstract] En una frase
> El SOC esta compuesto por diversos roles especializados, desde analistas de triaje hasta threat hunters, cada uno con responsabilidades especificas en la cadena de deteccion y respuesta.

---

## Estructura de Roles

```
                    ┌─────────────────┐
                    │  CISO / SOC     │
                    │    Director     │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
    ┌─────┴─────┐     ┌──────┴──────┐    ┌──────┴──────┐
    │ SOC Lead/ │     │   Threat    │    │  Incident   │
    │  Manager  │     │   Intel     │    │  Response   │
    └─────┬─────┘     └─────────────┘    └─────────────┘
          │
    ┌─────┴─────────────────┐
    │                       │
┌───┴───┐  ┌───────┐  ┌─────┴────┐
│Tier 3 │  │Tier 2 │  │  Tier 1  │
│Senior │  │ Mid   │  │  Junior  │
└───────┘  └───────┘  └──────────┘
```

---

## SOC Analyst Tier 1

### Titulo Comun

```
- Security Analyst L1
- SOC Analyst I
- Alert Analyst
- Security Monitor
```

### Responsabilidades

```
Primario:
✓ Monitorear consolas de seguridad
✓ Triaje inicial de alertas
✓ Determinar si es FP o incidente real
✓ Documentar en sistema de tickets
✓ Escalar a Tier 2 cuando corresponde

Secundario:
✓ Seguir procedimientos establecidos
✓ Ejecutar playbooks basicos
✓ Comunicar con usuarios afectados
✓ Actualizar dashboards
```

### Habilidades Requeridas

```
Tecnicas:
- Fundamentos de redes (TCP/IP, puertos)
- Conocimiento de logs (Windows, Linux, Firewall)
- Uso basico de SIEM (busquedas, filtros)
- Entender alertas comunes

Soft Skills:
- Atencion al detalle
- Trabajo bajo presion
- Comunicacion clara
- Documentacion precisa
```

### Herramientas

```
- SIEM (Splunk, QRadar, Elastic)
- Ticketing (ServiceNow, Jira)
- Email security
- Threat intel basico (VirusTotal)
```

### Salario Referencial (USA)

```
Entry Level: $50,000 - $70,000
Con 1-2 años: $60,000 - $80,000
```

---

## SOC Analyst Tier 2

### Titulo Comun

```
- Security Analyst L2
- SOC Analyst II
- Incident Handler
- Security Investigator
```

### Responsabilidades

```
Primario:
✓ Investigacion profunda de incidentes
✓ Analisis de malware basico
✓ Correlacion de eventos complejos
✓ Respuesta inicial a incidentes
✓ Mentoria de Tier 1

Secundario:
✓ Desarrollo de playbooks
✓ Tuning de reglas SIEM
✓ Coordinacion con otros equipos
✓ Reportes de incidentes
```

### Habilidades Requeridas

```
Tecnicas:
- Analisis forense basico
- Scripting (Python, PowerShell)
- Malware analysis intro
- Conocimiento profundo de ataques
- MITRE ATT&CK framework

Soft Skills:
- Pensamiento critico
- Resolucion de problemas
- Liderazgo informal
- Comunicacion tecnica
```

### Herramientas

```
- SIEM avanzado
- EDR (CrowdStrike, Carbon Black)
- SOAR basico
- Sandboxes (Any.Run, Hybrid Analysis)
- Wireshark, NetworkMiner
```

### Salario Referencial (USA)

```
Con 2-3 años: $70,000 - $95,000
Con 4-5 años: $85,000 - $110,000
```

---

## SOC Analyst Tier 3

### Titulo Comun

```
- Senior Security Analyst
- Threat Hunter
- Detection Engineer
- Security Specialist
```

### Responsabilidades

```
Primario:
✓ Threat hunting proactivo
✓ Desarrollo de detecciones (reglas Sigma, YARA)
✓ Investigacion de APTs
✓ Analisis forense avanzado
✓ Mejora de procesos SOC

Secundario:
✓ Investigacion de nuevas amenazas
✓ Red team/Purple team exercises
✓ Arquitectura de seguridad
✓ Training del equipo
```

### Habilidades Requeridas

```
Tecnicas:
- Malware analysis avanzado
- Reverse engineering basico
- Scripting avanzado
- Threat intelligence
- Forense (disco, memoria, red)

Soft Skills:
- Creatividad
- Investigacion autonoma
- Presentacion ejecutiva
- Mentoria
```

### Herramientas

```
- Volatility (memoria)
- IDA Pro, Ghidra
- Autopsy, FTK
- YARA, Sigma
- Custom tools
```

### Salario Referencial (USA)

```
Con 5+ años: $100,000 - $150,000+
Especialistas: $130,000 - $180,000
```

---

## Otros Roles del SOC

### SOC Manager

```
Responsabilidades:
- Gestion del equipo SOC
- Metricas y reporting
- Contratacion y desarrollo
- Presupuesto y herramientas
- Coordinacion con CISO

Requisitos:
- 5-10 años experiencia tecnica
- Habilidades de liderazgo
- Conocimiento de negocio
- Gestion de crisis
```

### Threat Intelligence Analyst

```
Responsabilidades:
- Monitorear threat landscape
- Analizar TTPs de atacantes
- Producir intelligence actionable
- Integrar feeds de TI
- Briefings de amenazas

Requisitos:
- Conocimiento de actores de amenaza
- OSINT skills
- Analisis de malware
- Frameworks (MITRE, Diamond Model)
```

### Incident Response Lead

```
Responsabilidades:
- Liderar respuesta a incidentes mayores
- Coordinar con legal, PR, ejecutivos
- Gestion de crisis
- Forense avanzado
- Mejora de procesos IR

Requisitos:
- Experiencia en IR
- Forense digital
- Manejo de crisis
- Comunicacion ejecutiva
```

### Detection Engineer

```
Responsabilidades:
- Crear reglas de deteccion
- Desarrollar use cases
- Tuning y optimizacion
- Reducir falsos positivos
- Testing de detecciones

Requisitos:
- Expertise en SIEM
- Conocimiento de ataques
- Scripting/automation
- Sigma/YARA rules
```

### Security Automation Engineer

```
Responsabilidades:
- Desarrollar automatizaciones (SOAR)
- Crear playbooks
- Integracion de herramientas
- APIs y scripting
- Mejorar eficiencia del SOC

Requisitos:
- Programacion (Python)
- APIs REST
- SOAR platforms
- DevOps skills
```

---

## Path de Carrera

```
Tipico progreso (5-10 años):

Año 0-2: SOC Analyst Tier 1
    │
    ▼
Año 2-4: SOC Analyst Tier 2
    │
    ├─────────────────────────────────┐
    ▼                                 ▼
Año 4-7: Tier 3 / Specialist     IR Lead / TI Analyst
    │                                 │
    ├─────────────────────────────────┤
    ▼                                 ▼
Año 7+: SOC Manager              Principal Engineer
    │
    ▼
Año 10+: CISO / Director
```

### Especializaciones

```
Desde Tier 2/3 puedes especializarte en:

Defensive:
- Threat Hunter
- Detection Engineer
- Incident Responder
- Forensic Analyst
- Threat Intel Analyst

Offensive:
- Penetration Tester
- Red Teamer

Management:
- SOC Manager
- IR Manager
- Security Director
```

---

## Certificaciones por Rol

### Tier 1 (Entry)

```
- CompTIA Security+
- CompTIA CySA+
- BTL1 (Blue Team Level 1)
- Splunk Core Certified User
```

### Tier 2 (Mid)

```
- CEH (Certified Ethical Hacker)
- GCIH (GIAC Incident Handler)
- ECIH (EC-Council Incident Handler)
- CrowdStrike Certified
```

### Tier 3 (Senior)

```
- GCFA (GIAC Forensic Analyst)
- GNFA (GIAC Network Forensic Analyst)
- GREM (GIAC Reverse Engineering Malware)
- OSCP (para path ofensivo)
```

### Management

```
- CISSP
- CISM
- GSLC (GIAC Security Leadership)
```

---

## Tips para Entry Level

```
1. Empieza como Tier 1
   - Es la puerta de entrada
   - Aprende fundamentos
   - Construye experiencia

2. Documenta todo
   - Tus investigaciones
   - Casos interesantes
   - Lecciones aprendidas

3. Busca mentoria
   - Tier 2/3 son recursos valiosos
   - Pregunta, observa, aprende

4. Automatiza tu trabajo
   - Scripts para tareas repetitivas
   - Muestra iniciativa

5. Mantente actualizado
   - Threat landscape cambia
   - Nuevas tecnicas de ataque
   - Nuevas herramientas
```

---

## Preguntas de Repaso

1. **Cuales son las principales diferencias entre Tier 1 y Tier 2?**
2. **Que hace un Detection Engineer?**
3. **Que certificaciones son apropiadas para empezar en SOC?**

