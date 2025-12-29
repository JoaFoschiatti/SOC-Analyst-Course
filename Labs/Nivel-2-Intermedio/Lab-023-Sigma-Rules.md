---
created: 2025-01-01
type: lab
level: 2
lab-number: 23
estimated-time: 60min
status: not-started
tags:
  - lab
  - sigma
  - detection
  - rules
---

# Lab 023: Creacion de Reglas Sigma

## Objetivo

Aprender a crear y convertir reglas Sigma para deteccion de amenazas.

---

## Prerequisitos

- Sigma instalado (pip install sigma-cli)
- Editor de texto
- Conocimiento de YAML
- Acceso a SIEM (opcional)

---

## Parte 1: Estructura de Regla Sigma

### Anatomia

```yaml
title: Nombre descriptivo de la regla
id: uuid-unico
status: experimental|test|stable|deprecated
description: Que detecta esta regla
references:
    - https://link-a-documentacion
author: Tu nombre
date: 2024/01/01
modified: 2024/01/15
tags:
    - attack.execution
    - attack.t1059.001
logsource:
    category: process_creation
    product: windows
detection:
    selection:
        Image|endswith: '\powershell.exe'
        CommandLine|contains: '-enc'
    condition: selection
falsepositives:
    - Legitimate admin scripts
level: medium
```

---

## Parte 2: Campos de Deteccion

### Ejercicio 2.1: Selectores basicos

```yaml
# Match exacto
detection:
    selection:
        CommandLine: 'whoami'
    condition: selection

# Contains
detection:
    selection:
        CommandLine|contains: 'mimikatz'
    condition: selection

# Endswith
detection:
    selection:
        Image|endswith: '\cmd.exe'
    condition: selection

# Startswith
detection:
    selection:
        CommandLine|startswith: 'powershell -'
    condition: selection
```

### Ejercicio 2.2: Multiples valores

```yaml
# OR implicito (lista)
detection:
    selection:
        Image|endswith:
            - '\cmd.exe'
            - '\powershell.exe'
            - '\wscript.exe'
    condition: selection

# AND (multiples campos)
detection:
    selection:
        Image|endswith: '\powershell.exe'
        CommandLine|contains: '-enc'
    condition: selection
```

### Ejercicio 2.3: Logica compleja

```yaml
# Multiples selections
detection:
    selection_process:
        Image|endswith: '\powershell.exe'
    selection_args:
        CommandLine|contains:
            - '-enc'
            - '-nop'
            - 'bypass'
    filter:
        User: 'SYSTEM'
    condition: selection_process and selection_args and not filter
```

---

## Parte 3: Crear Primera Regla

### Ejercicio 3.1: PowerShell Encoded

```yaml
title: Suspicious PowerShell Encoded Command
id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
status: experimental
description: Detects PowerShell execution with encoded command
references:
    - https://attack.mitre.org/techniques/T1059/001/
author: SOC Analyst
date: 2024/01/01
tags:
    - attack.execution
    - attack.t1059.001

logsource:
    category: process_creation
    product: windows

detection:
    selection:
        Image|endswith: '\powershell.exe'
        CommandLine|contains:
            - '-enc'
            - '-encodedcommand'
            - '-e '
    condition: selection

falsepositives:
    - Legitimate encoded scripts by administrators
    - Software installers

level: medium
```

### Tarea

1. Crea archivo `ps_encoded.yml`
2. Valida la sintaxis
3. Prueba con evento de ejemplo

---

## Parte 4: Logsources Comunes

### Windows Process Creation

```yaml
logsource:
    category: process_creation
    product: windows
# Sysmon Event ID 1, Security 4688
```

### Windows Security

```yaml
logsource:
    product: windows
    service: security
# Event IDs: 4624, 4625, 4688, etc.
```

### Windows Sysmon

```yaml
logsource:
    product: windows
    service: sysmon
```

### Network Connection

```yaml
logsource:
    category: network_connection
    product: windows
# Sysmon Event ID 3
```

### DNS

```yaml
logsource:
    category: dns
```

### Web Proxy

```yaml
logsource:
    category: proxy
```

---

## Parte 5: Reglas por Categoria

### Ejercicio 5.1: Credential Access

```yaml
title: Mimikatz Command Line Arguments
id: b2c3d4e5-f6a7-8901-bcde-f2345678901a
status: experimental
description: Detects Mimikatz command line arguments
author: SOC Analyst
date: 2024/01/01
tags:
    - attack.credential_access
    - attack.t1003.001

logsource:
    category: process_creation
    product: windows

detection:
    selection:
        CommandLine|contains:
            - 'sekurlsa::logonpasswords'
            - 'sekurlsa::wdigest'
            - 'lsadump::sam'
            - 'lsadump::dcsync'
    condition: selection

falsepositives:
    - Unlikely

level: critical
```

### Ejercicio 5.2: Lateral Movement

```yaml
title: PsExec Service Installation
id: c3d4e5f6-a7b8-9012-cdef-34567890123b
status: experimental
description: Detects PsExec service installation
author: SOC Analyst
date: 2024/01/01
tags:
    - attack.lateral_movement
    - attack.t1570
    - attack.s0029

logsource:
    product: windows
    service: system

detection:
    selection:
        EventID: 7045
        ServiceName|contains: 'PSEXE'
    condition: selection

falsepositives:
    - Legitimate IT administration

level: high
```

### Ejercicio 5.3: Persistence

```yaml
title: Registry Run Key Modification
id: d4e5f6a7-b8c9-0123-defa-4567890123cd
status: experimental
description: Detects modification of Run registry keys
author: SOC Analyst
date: 2024/01/01
tags:
    - attack.persistence
    - attack.t1547.001

logsource:
    category: registry_set
    product: windows

detection:
    selection:
        TargetObject|contains:
            - '\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
            - '\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
    filter:
        Image|endswith:
            - '\msiexec.exe'
            - '\setup.exe'
    condition: selection and not filter

falsepositives:
    - Legitimate software installation

level: medium
```

### Tarea

1. Crea regla para scheduled task creation
2. Crea regla para new service installation
3. Crea regla para LSASS access

---

## Parte 6: Convertir Reglas

### Ejercicio 6.1: Instalar sigma-cli

```bash
pip install sigma-cli

# Verificar
sigma --help
```

### Ejercicio 6.2: Convertir a Splunk

```bash
# Convertir una regla
sigma convert -t splunk -p splunk_windows ps_encoded.yml

# Resultado ejemplo:
# Image="*\\powershell.exe" (CommandLine="*-enc*" OR CommandLine="*-encodedcommand*")
```

### Ejercicio 6.3: Convertir a Elastic

```bash
# Para Elastic/Kibana
sigma convert -t lucene ps_encoded.yml

# Para EQL
sigma convert -t eql ps_encoded.yml
```

### Ejercicio 6.4: Listar backends

```bash
# Ver todos los backends disponibles
sigma plugin list

# Instalar backend adicional
sigma plugin install splunk
```

### Tarea

1. Convierte tus reglas a Splunk
2. Convierte a Elastic
3. Prueba en tu SIEM

---

## Parte 7: Validar Reglas

### Ejercicio 7.1: Validacion de sintaxis

```bash
# Validar archivo
sigma check ps_encoded.yml

# Validar directorio
sigma check rules/
```

### Ejercicio 7.2: Errores comunes

```yaml
# ERROR: Missing required field
# Solucion: Agregar title, logsource, detection

# ERROR: Invalid YAML
# Solucion: Verificar indentacion

# ERROR: Unknown modifier
# Solucion: Usar modifiers validos (contains, endswith, etc.)

# WARNING: No level specified
# Solucion: Agregar level: low|medium|high|critical
```

---

## Parte 8: Repositorio SigmaHQ

### Ejercicio 8.1: Explorar reglas existentes

```bash
# Clonar repositorio
git clone https://github.com/SigmaHQ/sigma.git
cd sigma

# Explorar estructura
ls rules/windows/
ls rules/linux/
```

### Ejercicio 8.2: Buscar reglas

```bash
# Buscar por tecnica
grep -r "t1059.001" rules/

# Buscar por keyword
grep -r "mimikatz" rules/

# Buscar por author
grep -r "author: Florian" rules/
```

### Tarea

1. Clona SigmaHQ
2. Encuentra 5 reglas de process_creation
3. Adapta una regla para tu entorno

---

## Ejercicio Final: Suite de Deteccion

### Requerimiento

Crear suite de 5 reglas para detectar:

```
1. PowerShell download cradle (downloadstring, webclient)
2. Rundll32 execution with suspicious args
3. LSASS memory access
4. Scheduled task created via schtasks
5. New local admin user created
```

### Template para cada regla

```yaml
title: [Titulo descriptivo]
id: [UUID unico]
status: experimental
description: [Descripcion]
references:
    - [Links]
author: [Tu nombre]
date: [Fecha]
tags:
    - attack.[tactica]
    - attack.[tecnica]

logsource:
    category: [categoria]
    product: [producto]

detection:
    selection:
        [campos]
    condition: selection

falsepositives:
    - [Lista]

level: [low|medium|high|critical]
```

### Entregables

1. 5 archivos .yml validos
2. Conversiones a Splunk
3. Documentacion de cada regla
4. Test con logs de ejemplo

---

## Verificacion

Responde:
1. Que es logsource en Sigma?
2. Diferencia entre contains y endswith?
3. Como combinas multiples condiciones?
4. Como conviertes regla a Splunk?

---

## Cheatsheet

```yaml
# Modifiers
|contains      # Substring match
|endswith      # Ends with
|startswith    # Starts with
|re            # Regex
|all           # All values must match
|base64        # Base64 encoded
|base64offset  # Base64 with offset

# Conditions
condition: selection                    # Simple
condition: selection1 or selection2     # OR
condition: selection1 and selection2    # AND
condition: selection and not filter     # Exclusion
condition: all of selection*            # All selections
condition: 1 of selection*              # Any selection

# Levels
level: informational
level: low
level: medium
level: high
level: critical
```

```bash
# Commands
sigma check rule.yml          # Validate
sigma convert -t splunk rule.yml   # Convert
sigma plugin list             # List backends
```
