---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 14
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - siem
  - sigma
  - detection
  - rules
---

# Sigma Rules

## Resumen

> [!abstract] En una frase
> Sigma es un formato estandar y open source para escribir reglas de deteccion que pueden convertirse a multiples plataformas SIEM como Splunk, Elastic, y QRadar.

---

## Que es Sigma

```
Sigma = "Snort for logs"

Objetivo:
- Formato universal de deteccion
- Escribir una vez, usar en cualquier SIEM
- Compartir detecciones entre comunidad
- Portable y versionable

Analogia:
- YARA → Malware
- Snort → Network
- Sigma → Logs
```

---

## Estructura de Regla

```yaml
title: Nombre descriptivo de la regla
id: uuid-unico-de-la-regla
status: experimental|test|stable
description: Descripcion detallada
author: Nombre del autor
date: 2025/01/15
modified: 2025/01/16

references:
  - https://attack.mitre.org/techniques/T1059/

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
  - Software deployment tools

level: high

tags:
  - attack.execution
  - attack.t1059.001
```

---

## Campos Principales

### Metadata

```yaml
title: Titulo claro y descriptivo
id: 12345678-1234-1234-1234-123456789012  # UUID
status: experimental  # experimental, test, stable, deprecated
description: |
  Descripcion detallada de que detecta
  y por que es relevante
author: John Doe
date: 2025/01/15
modified: 2025/01/20
```

### Log Source

```yaml
# Define de donde vienen los logs

logsource:
  product: windows              # Sistema operativo/producto
  service: security             # Servicio especifico
  category: process_creation    # Categoria de log

# Ejemplos comunes:
logsource:
  product: windows
  service: security         # Windows Security Log

logsource:
  product: windows
  service: sysmon           # Sysmon logs

logsource:
  category: proxy           # Proxy logs (generico)

logsource:
  category: firewall        # Firewall logs (generico)
```

---

## Detection Logic

### Selection

```yaml
detection:
  # Seleccion simple
  selection:
    EventID: 4625
    TargetUserName: admin

  # Multiples valores (OR)
  selection:
    EventID:
      - 4624
      - 4625
      - 4648

  # Usando modificadores
  selection:
    Image|endswith: '\cmd.exe'
    CommandLine|contains:
      - 'whoami'
      - 'net user'
```

### Modifiers

```yaml
# Comparacion de strings
|contains:     # Contiene substring
|endswith:     # Termina con
|startswith:   # Empieza con
|re:           # Regex
|cidr:         # IP range

# Ejemplos:
Image|endswith: '\powershell.exe'
CommandLine|contains|all:
  - 'Invoke-'
  - 'WebRequest'
SourceIP|cidr: '10.0.0.0/8'
```

### Condition

```yaml
detection:
  selection1:
    EventID: 4625
  selection2:
    TargetUserName: admin
  filter:
    SourceIP: '127.0.0.1'

  # Condiciones logicas
  condition: selection1 and selection2
  condition: selection1 or selection2
  condition: selection1 and not filter
  condition: (selection1 or selection2) and not filter
  condition: 1 of selection*  # Cualquier selection
  condition: all of selection*  # Todas las selections
```

---

## Ejemplos de Reglas

### Brute Force

```yaml
title: Windows Logon Brute Force
id: a1b2c3d4-1234-5678-9abc-def012345678
status: stable
description: Detects multiple failed login attempts

logsource:
  product: windows
  service: security

detection:
  selection:
    EventID: 4625
  timeframe: 5m
  condition: selection | count(TargetUserName) > 10

level: medium

tags:
  - attack.credential_access
  - attack.t1110
```

### Encoded PowerShell

```yaml
title: Encoded PowerShell Command Line
id: e2b3c4d5-2345-6789-abcd-ef0123456789
status: stable
description: Detects PowerShell with encoded commands

logsource:
  product: windows
  category: process_creation

detection:
  selection:
    Image|endswith: '\powershell.exe'
    CommandLine|contains:
      - ' -enc '
      - ' -EncodedCommand '
      - ' -ec '
  condition: selection

falsepositives:
  - Legitimate admin scripts
  - SCCM deployments

level: high

tags:
  - attack.execution
  - attack.t1059.001
  - attack.defense_evasion
  - attack.t1027
```

### Mimikatz Detection

```yaml
title: Mimikatz Command Line
id: a3c4d5e6-3456-7890-bcde-f01234567890
status: stable
description: Detects Mimikatz command line patterns

logsource:
  product: windows
  category: process_creation

detection:
  selection:
    CommandLine|contains:
      - 'sekurlsa::'
      - 'kerberos::'
      - 'lsadump::'
      - 'privilege::debug'
      - 'token::elevate'
  condition: selection

level: critical

tags:
  - attack.credential_access
  - attack.t1003.001
```

### Suspicious Network Connection

```yaml
title: Outbound Connection to Known Bad Port
id: b4d5e6f7-4567-8901-cdef-012345678901
status: experimental
description: Detects connections to commonly used C2 ports

logsource:
  product: windows
  category: network_connection

detection:
  selection:
    Initiated: 'true'
    DestinationPort:
      - 4444
      - 5555
      - 1337
      - 8080
      - 9999
  filter:
    DestinationIp|cidr:
      - '10.0.0.0/8'
      - '172.16.0.0/12'
      - '192.168.0.0/16'
  condition: selection and not filter

level: high

tags:
  - attack.command_and_control
  - attack.t1571
```

---

## Conversion a SIEM

### Usando sigmac (legacy)

```bash
# Convertir a Splunk
sigmac -t splunk rule.yml

# Convertir a Elastic
sigmac -t es-qs rule.yml

# Convertir a QRadar
sigmac -t qradar rule.yml

# Output:
# Splunk: (EventID=4625) | stats count by TargetUserName | where count > 10
```

### Usando pySigma (nuevo)

```python
from sigma.collection import SigmaCollection
from sigma.backends.splunk import SplunkBackend

rules = SigmaCollection.from_yaml("""
title: Test Rule
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4625
  condition: selection
""")

backend = SplunkBackend()
print(backend.convert(rules))
```

### Sigma CLI

```bash
# Instalar
pip install sigma-cli

# Convertir
sigma convert -t splunk -p windows rule.yml
sigma convert -t elasticsearch -p ecs-windows rule.yml
```

---

## Repositorio de Reglas

### SigmaHQ

```
GitHub: github.com/SigmaHQ/sigma

Estructura:
sigma/
├── rules/
│   ├── windows/
│   │   ├── process_creation/
│   │   ├── registry/
│   │   ├── network_connection/
│   │   └── ...
│   ├── linux/
│   ├── proxy/
│   ├── web/
│   └── ...
└── tests/

Miles de reglas listas para usar
```

### Usar Reglas Existentes

```bash
# Clonar repo
git clone https://github.com/SigmaHQ/sigma.git

# Convertir regla especifica
sigma convert -t splunk rules/windows/process_creation/proc_creation_win_powershell_encoded_cmd.yml

# Convertir todas las reglas de una categoria
sigma convert -t splunk rules/windows/process_creation/*.yml
```

---

## Best Practices

### Escribir Reglas

```yaml
# ✓ Hacer:
- IDs unicos (UUID)
- Descripciones claras
- Documentar falsos positivos
- Incluir referencias
- Mapear a MITRE ATT&CK
- Probar antes de produccion

# ✗ Evitar:
- Reglas muy amplias (muchos FPs)
- Sin documentacion
- Sin nivel de severidad
- Regex innecesario (performance)
```

### Testing

```bash
# Validar sintaxis
sigma check rule.yml

# Probar conversion
sigma convert -t splunk rule.yml

# Ejecutar en SIEM y verificar
# - Detecta lo esperado?
# - Cuantos falsos positivos?
# - Performance aceptable?
```

---

## Recursos

```
SigmaHQ:
- github.com/SigmaHQ/sigma
- sigmahq.io

Documentacion:
- github.com/SigmaHQ/sigma/wiki

Herramientas:
- pySigma (conversion)
- Sigma CLI
- uncoder.io (web converter)

Comunidades:
- Threat Detection Discord
- #sigma en Slack de OSSEC
```

---

## Preguntas de Repaso

1. **Cual es la ventaja principal de Sigma sobre reglas nativas de SIEM?**
2. **Que campos son obligatorios en una regla Sigma?**
3. **Como se convierten reglas Sigma a formato Splunk?**

