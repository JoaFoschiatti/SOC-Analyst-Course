---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - regex
  - patterns
---

# Regex Patterns Cheatsheet

## Metacaracteres Basicos

```regex
.       Cualquier caracter
^       Inicio de linea
$       Fin de linea
*       0 o mas repeticiones
+       1 o mas repeticiones
?       0 o 1 repeticion
\       Escape de caracter especial
|       OR
()      Grupo de captura
[]      Clase de caracteres
{}      Cuantificador especifico
```

## Clases de Caracteres

```regex
[abc]       a, b, o c
[^abc]      NO a, b, ni c
[a-z]       Minusculas
[A-Z]       Mayusculas
[0-9]       Digitos
[a-zA-Z]    Letras
[a-zA-Z0-9] Alfanumerico

\d          Digito [0-9]
\D          No digito
\w          Word char [a-zA-Z0-9_]
\W          No word char
\s          Whitespace
\S          No whitespace
```

## Cuantificadores

```regex
*       0 o mas
+       1 o mas
?       0 o 1
{3}     Exactamente 3
{3,}    3 o mas
{3,5}   Entre 3 y 5
*?      Non-greedy
+?      Non-greedy
```

## Patrones para SOC

### IP Addresses

```regex
# IPv4 simple
\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}

# IPv4 validada
\b(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\b

# IPv4 con CIDR
\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\/\d{1,2}

# Private IPs
^(10\.|172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.)
```

### URLs y Dominios

```regex
# URL
https?:\/\/[^\s<>"{}|\\^`\[\]]+

# Domain simple
[a-zA-Z0-9\-]+\.[a-zA-Z]{2,}

# Domain con subdominios
(?:[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?\.)+[a-zA-Z]{2,}

# Email
[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}
```

### Hashes

```regex
# MD5 (32 hex)
\b[a-fA-F0-9]{32}\b

# SHA1 (40 hex)
\b[a-fA-F0-9]{40}\b

# SHA256 (64 hex)
\b[a-fA-F0-9]{64}\b
```

### Windows Paths

```regex
# Windows path
[A-Za-z]:\\[^\s<>"|?*]+

# UNC path
\\\\[a-zA-Z0-9\.\-]+\\[^\s<>"|?*]+

# Temp folder
(?i)\\(temp|tmp)\\

# AppData
(?i)\\appdata\\(local|roaming)\\
```

### PowerShell Sospechoso

```regex
# Encoded command
(?i)-e(nc(odedcommand)?)?

# No profile
(?i)-nop(rofile)?

# Hidden window
(?i)-w(indowstyle)?\s*(h(idden)?|1)

# Bypass execution policy
(?i)-e(xecutionpolicy)?\s*bypass

# Download patterns
(?i)(downloadstring|downloadfile|invoke-webrequest|wget|curl)

# IEX
(?i)(iex|invoke-expression)
```

### Command Line Sospechoso

```regex
# Base64 larga
[A-Za-z0-9+/]{50,}={0,2}

# Net user add
(?i)net\s+user\s+\S+\s+\S+\s*\/add

# Net localgroup add
(?i)net\s+localgroup\s+\S+\s+\S+\s*\/add

# Scheduled task create
(?i)schtasks.*\/create

# Service create
(?i)sc\s+(create|config)
```

### Registry Keys

```regex
# Run keys
(?i)\\(Software|SOFTWARE)\\Microsoft\\Windows\\CurrentVersion\\Run

# Services
(?i)HKLM\\SYSTEM\\CurrentControlSet\\Services

# Any HKLM
HKLM\\[^\s]+

# Any HKCU
HKCU\\[^\s]+
```

### Network Indicators

```regex
# Port number
:(6553[0-5]|655[0-2][0-9]|65[0-4][0-9]{2}|6[0-4][0-9]{3}|[1-5][0-9]{4}|[0-9]{1,4})

# MAC address
([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})

# User agent
(?i)user-agent:\s*(.+)
```

### Log Patterns

```regex
# Timestamp ISO
\d{4}-\d{2}-\d{2}[T\s]\d{2}:\d{2}:\d{2}

# Syslog timestamp
[A-Za-z]{3}\s+\d{1,2}\s+\d{2}:\d{2}:\d{2}

# Apache log
\d+\.\d+\.\d+\.\d+\s+-\s+-\s+\[.+\]\s+"[^"]+"\s+\d+
```

## Flags Comunes

```regex
(?i)    # Case insensitive
(?m)    # Multiline
(?s)    # Dot matches newline
(?x)    # Extended (ignore whitespace)
```

## Ejemplos de Uso

### Splunk

```spl
| regex field="(?i)powershell.*-enc"
| regex CommandLine="(?i)(mimikatz|sekurlsa)"
```

### grep

```bash
grep -E "pattern" file
grep -iE "pattern" file    # Case insensitive
egrep "pattern" file       # Extended regex
```

### Python

```python
import re
pattern = r"\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}"
matches = re.findall(pattern, text)
```

## Tips

```
1. Usar raw strings en Python: r"pattern"
2. Escapar caracteres especiales: \. \$ \^
3. Probar en regex101.com
4. Non-greedy para evitar over-matching
5. Usar grupos nombrados: (?P<name>pattern)
```
