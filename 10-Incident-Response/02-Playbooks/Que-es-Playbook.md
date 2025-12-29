---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 6
status: not-started
difficulty: beginner
tags:
  - concepto
  - playbook
  - procedimiento
  - incident-response
---

# Que es un Playbook

## Resumen

> [!abstract] En una frase
> Un playbook es un documento que define los pasos especificos y estandarizados para responder a un tipo particular de incidente de seguridad.

---

## Definicion

```
PLAYBOOK = Procedimiento operativo estandar (SOP)
           para respuesta a incidentes

Contiene:
- Pasos especificos a seguir
- En orden definido
- Para un tipo de incidente
- Con criterios de decision

Objetivo: Respuesta consistente y efectiva
          sin importar quien responda
```

---

## Por Que Playbooks

```
Sin playbooks:
- Cada analista responde diferente
- Pasos olvidados o saltados
- Inconsistencia en calidad
- Dependencia en experiencia individual
- Stress aumenta errores

Con playbooks:
- Respuesta estandarizada
- Todos los pasos cubiertos
- Calidad consistente
- Analistas junior pueden ejecutar
- Menos errores bajo presion
```

---

## Estructura de un Playbook

```
┌─────────────────────────────────────────────────────────────┐
│                    PLAYBOOK TEMPLATE                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. METADATA                                                 │
│     - Nombre del playbook                                   │
│     - Tipo de incidente                                     │
│     - Version, fecha actualizacion                          │
│     - Owner/autor                                           │
│                                                              │
│  2. OBJETIVO                                                 │
│     - Que incidente cubre                                   │
│     - Cuando usarlo                                         │
│                                                              │
│  3. SCOPE                                                    │
│     - Que esta incluido                                     │
│     - Que NO esta incluido                                  │
│                                                              │
│  4. PREREQUISITOS                                            │
│     - Accesos necesarios                                    │
│     - Herramientas requeridas                               │
│                                                              │
│  5. PROCEDIMIENTO                                            │
│     - Pasos detallados                                      │
│     - Decision points                                       │
│     - Criterios de escalacion                               │
│                                                              │
│  6. REFERENCIAS                                              │
│     - Documentos relacionados                               │
│     - Contactos                                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Tipos de Playbooks

```
Por Tipo de Incidente:
- Phishing
- Malware
- Ransomware
- Brute Force
- Data Breach
- Insider Threat
- DDoS
- Compromised Account

Por Fase:
- Detection playbooks
- Triage playbooks
- Investigation playbooks
- Containment playbooks
- Recovery playbooks
```

---

## Elementos de un Buen Playbook

### Pasos Claros

```
MALO:
"Investigar el email sospechoso"

BUENO:
"1. Obtener email original (.eml)
 2. Extraer headers completos
 3. Identificar sender IP
 4. Verificar sender domain en VirusTotal
 5. Analizar URLs en URLScan
 6. Verificar attachments en sandbox"
```

### Decision Points

```
Usar diagramas de flujo:

┌─────────────────┐
│ Usuario clickeo │
│     link?       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
   SI        NO
    │         │
    ▼         ▼
┌───────┐ ┌───────┐
│Contener│ │Cerrar │
│sistema │ │ticket │
└───────┘ └───────┘
```

### Criterios de Escalacion

```
Escalar a Tier 2 si:
□ Malware confirmado en ejecucion
□ Multiples sistemas afectados
□ Credenciales comprometidas
□ Indicadores de APT

Escalar a IR Manager si:
□ Ransomware
□ Data exfiltration
□ Ejecutivo afectado
□ Regulatorio involucrado
```

---

## Playbook vs Runbook

```
PLAYBOOK:
- Alto nivel
- Decision points
- Flexibilidad
- Para humanos

Ejemplo: "Si usuario clickeo link, verificar
si hubo download y analizar"

RUNBOOK:
- Bajo nivel
- Pasos exactos
- Automatizable
- Para scripts/SOAR

Ejemplo: "Ejecutar: Get-Process | Where
{$_.Path -like '*Downloads*'}"
```

---

## Crear un Playbook

### Proceso

```
1. IDENTIFICAR tipo de incidente
2. DOCUMENTAR pasos actuales (como se hace hoy)
3. OPTIMIZAR flujo (eliminar redundancias)
4. VALIDAR con equipo
5. PROBAR con incidente simulado
6. ITERAR basado en feedback
7. PUBLICAR y entrenar
8. REVISAR periodicamente
```

### Mejores Practicas

```
□ Mantener simple y conciso
□ Usar checkboxes para pasos
□ Incluir screenshots cuando util
□ Definir timeframes esperados
□ Incluir comandos/queries exactos
□ Versionar y fechar
□ Revisar post-incidente
```

---

## Ejemplo Estructura

```markdown
# Playbook: Phishing Email

## Metadata
- Version: 2.1
- Updated: 2024-01-15
- Owner: SOC Team

## Objetivo
Responder a reportes de emails de phishing

## Scope
- Emails reportados por usuarios
- Emails detectados por gateway
- NO cubre: Spear phishing ejecutivos (ver Playbook-VIP)

## Prerequisitos
- Acceso a email gateway
- Acceso a SIEM
- Cuenta en VirusTotal/URLScan

## Procedimiento
### 1. Recepcion
□ Documentar quien reporto
□ Obtener email original

### 2. Analisis
□ Extraer IOCs (sender, URLs, hashes)
□ Verificar en threat intel
...

## Escalacion
Escalar si: [criterios]

## Referencias
- [[Playbook-Malware]] si hay attachment malicioso
- Contacto Email Team: email@company.com
```

---

## Herramientas para Playbooks

```
Documentacion:
- Confluence
- SharePoint
- Notion
- Obsidian
- Git (markdown)

Automatizacion:
- SOAR platforms (Splunk SOAR, Cortex XSOAR)
- TheHive
- Shuffle

Visualizacion:
- Lucidchart
- Draw.io
- Miro
```

---

## Preguntas de Repaso

1. **Cual es el proposito principal de un playbook?**
2. **Que diferencia hay entre playbook y runbook?**
3. **Que elementos debe tener un buen playbook?**
