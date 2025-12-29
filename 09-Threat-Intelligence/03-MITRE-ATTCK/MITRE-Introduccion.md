---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 7
status: not-started
difficulty: beginner
tags:
  - concepto
  - mitre
  - attck
  - framework
---

# MITRE ATT&CK Introduccion

## Resumen

> [!abstract] En una frase
> MITRE ATT&CK es una base de conocimiento global de tacticas y tecnicas adversarias basada en observaciones del mundo real, usada para mejorar deteccion, threat hunting y evaluacion de defensas.

---

## Que es ATT&CK

```
ATT&CK = Adversarial Tactics, Techniques & Common Knowledge

Base de conocimiento que documenta:
- COMO atacan los adversarios
- QUE tecnicas usan
- EJEMPLOS del mundo real
- COMO detectar y mitigar

Mantenido por MITRE Corporation
(organizacion sin fines de lucro)
```

---

## Estructura

```
┌─────────────────────────────────────────────────────────────┐
│                        ATT&CK MATRIX                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  TACTICAS (Por que?)                                        │
│  ─────────────────────────────────────────────────────────  │
│  Reconnaissance → Initial Access → Execution → ...          │
│                                                              │
│  TECNICAS (Que?)                                            │
│  ─────────────────────────────────────────────────────────  │
│  │ Phishing     │ PowerShell  │ Scheduled   │              │
│  │ Drive-by     │ Command     │ Task        │              │
│  │ Valid Creds  │ WMI         │ Registry    │              │
│  │ ...          │ ...         │ ...         │              │
│                                                              │
│  SUB-TECNICAS (Como?)                                       │
│  ─────────────────────────────────────────────────────────  │
│  │ Spearphishing Attachment                                 │
│  │ Spearphishing Link                                       │
│  │ Spearphishing via Service                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Matrices

### Enterprise

```
Plataformas: Windows, Linux, macOS, Cloud, Network, Containers

14 Tacticas:
1.  Reconnaissance
2.  Resource Development
3.  Initial Access
4.  Execution
5.  Persistence
6.  Privilege Escalation
7.  Defense Evasion
8.  Credential Access
9.  Discovery
10. Lateral Movement
11. Collection
12. Command and Control
13. Exfiltration
14. Impact
```

### Mobile

```
Plataformas: Android, iOS

Tacticas similares adaptadas a mobile
```

### ICS

```
Industrial Control Systems:
- SCADA
- PLCs
- OT networks

Tacticas especificas para OT
```

---

## Navegando ATT&CK

### Sitio Web

```
URL: attack.mitre.org

Secciones:
- Matrices (visualizacion)
- Tactics (por categoria)
- Techniques (listado)
- Groups (threat actors)
- Software (malware/tools)
- Mitigations
- Data Sources
```

### Identificadores

```
Tacticas: TAxxxx
- TA0001 Initial Access
- TA0002 Execution

Tecnicas: Txxxx
- T1566 Phishing
- T1059 Command and Scripting

Sub-tecnicas: Txxxx.xxx
- T1566.001 Spearphishing Attachment
- T1059.001 PowerShell
```

---

## Componentes de una Tecnica

### Ejemplo: T1059.001 PowerShell

```
Nombre: PowerShell
ID: T1059.001
Tactica: Execution

Descripcion:
Adversaries may abuse PowerShell commands and scripts
for execution...

Plataformas:
- Windows

Permisos requeridos:
- User

Deteccion:
- Monitor for loading of PowerShell
- ScriptBlock logging
- Module logging
- Process creation

Mitigacion:
- M1042: Disable or Remove Feature
- M1045: Code Signing
- M1026: Privileged Account Management

Ejemplos:
- APT29 uses PowerShell for...
- FIN7 executes PowerShell scripts...

Data Sources:
- Process: Process Creation
- Script: Script Execution
- Command: Command Execution
```

---

## Grupos (Threat Actors)

### Documentacion

```
Cada grupo incluye:
- Nombre y aliases
- Descripcion
- Sectores targetados
- Regiones
- Tecnicas usadas (mapeadas)
- Software usado
- Referencias

Ejemplo: APT29
- Aliases: Cozy Bear, The Dukes
- Origin: Russia
- Targets: Government, think tanks
- Techniques: T1566, T1059.001, T1003...
```

### Uso

```
Para threat modeling:
1. Identificar grupos que atacan tu sector
2. Ver tecnicas que usan
3. Verificar si tienes detecciones
4. Priorizar gaps
```

---

## Software (Malware/Tools)

### Categorias

```
Malware:
- Codigo malicioso custom
- RATs, ransomware, etc

Tools:
- Software legitimo abusado
- Herramientas dual-use

Ejemplos:
- Cobalt Strike (Tool)
- Mimikatz (Tool)
- Emotet (Malware)
- TrickBot (Malware)
```

---

## Casos de Uso

### Para SOC Analysts

```
Entender alertas:
1. Alerta: "PowerShell encoded command"
2. Buscar en ATT&CK: T1059.001
3. Ver contexto: Execution tactic
4. Ver que grupos lo usan
5. Investigar con mas contexto
```

### Para Detection Engineers

```
Crear detecciones:
1. Elegir tecnica a detectar
2. Ver Data Sources necesarios
3. Desarrollar regla/query
4. Validar con ejemplos conocidos
5. Documentar cobertura
```

### Para Threat Hunters

```
Hunting proactivo:
1. Identificar tecnicas no detectadas
2. Desarrollar hipotesis
3. Buscar evidencia en logs
4. Crear detecciones si encuentra
```

### Para Red Team

```
Simular adversarios:
1. Elegir grupo a emular
2. Usar sus tecnicas documentadas
3. Validar defensas
4. Reportar gaps encontrados
```

---

## Herramientas

### ATT&CK Navigator

```
Visualizacion interactiva:
- Marcar tecnicas cubiertas
- Comparar grupos
- Crear layers
- Exportar imagenes

URL: mitre-attack.github.io/attack-navigator/
```

### MITRE CAR

```
Cyber Analytics Repository:
- Detecciones pre-escritas
- Pseudocodigo
- Implementaciones SIEM

URL: car.mitre.org
```

### Atomic Red Team

```
Tests atomicos:
- Scripts para simular tecnicas
- Validar detecciones
- Open source

URL: github.com/redcanaryco/atomic-red-team
```

---

## Limitaciones

```
ATT&CK no es:
✗ Lista completa de todo
✗ Playbook de ataque
✗ Herramienta de deteccion
✗ Perfecto o exhaustivo

Es:
✓ Framework de referencia
✓ Lenguaje comun
✓ Base para mejorar
✓ Constantemente actualizado
```

---

## Preguntas de Repaso

1. **Que significa ATT&CK y quien lo mantiene?**
2. **Cual es la diferencia entre tactica, tecnica y sub-tecnica?**
3. **Como usarias ATT&CK como SOC Analyst?**

