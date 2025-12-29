---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 9
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - yara
  - detection
  - malware
---

# YARA

## Resumen

> [!abstract] En una frase
> YARA es un lenguaje para crear reglas que identifican y clasifican malware basado en patrones de texto y binarios.

---

## Que es YARA

```
"The pattern matching swiss knife for malware researchers"

Usado para:
- Identificar malware por patrones
- Clasificar familias de malware
- Hunting en endpoints
- Escanear archivos sospechosos
- Deteccion en EDR/AV

Formato: Reglas con condiciones
```

---

## Estructura de Regla

```yara
rule NombreRegla
{
    meta:
        author = "Tu nombre"
        description = "Descripcion de la regla"
        date = "2024-01-15"

    strings:
        $string1 = "texto a buscar"
        $string2 = { 4D 5A 90 00 }  // hex
        $string3 = /regex[0-9]+/    // regex

    condition:
        any of them
}
```

---

## Seccion Meta

```yara
meta:
    author = "Analyst Name"
    description = "Detects Emotet dropper"
    date = "2024-01-15"
    reference = "https://example.com/report"
    hash = "abc123..."
    tlp = "white"
    severity = "high"

Solo informativa, no afecta matching
```

---

## Seccion Strings

### Strings de Texto

```yara
strings:
    // Case sensitive (default)
    $s1 = "malware"

    // Case insensitive
    $s2 = "MaLwArE" nocase

    // Wide (Unicode)
    $s3 = "malware" wide

    // Ambos
    $s4 = "malware" wide ascii nocase

    // Fullword (no substring)
    $s5 = "mal" fullword
```

### Strings Hexadecimales

```yara
strings:
    // Bytes exactos
    $h1 = { 4D 5A 90 00 }

    // Wildcards
    $h2 = { 4D 5A ?? 00 }     // ?? = cualquier byte
    $h3 = { 4D 5A [2-4] 00 }  // 2-4 bytes cualquiera

    // Alternativas
    $h4 = { 4D 5A ( 90 | 91 | 92 ) 00 }
```

### Regex

```yara
strings:
    // Regex basico
    $r1 = /http:\/\/[a-z0-9]+\./

    // Case insensitive
    $r2 = /malware[0-9]+/ nocase

    // Regex complejo
    $r3 = /([A-Za-z0-9+\/]{4}){10,}={0,2}/  // Base64
```

---

## Seccion Condition

### Operadores Basicos

```yara
condition:
    // Cualquiera de las strings
    any of them

    // Todas las strings
    all of them

    // String especifica
    $s1

    // Cantidad
    2 of them
    2 of ($s*)

    // Booleanos
    $s1 and $s2
    $s1 or $s2
    not $s1
```

### Condiciones de Archivo

```yara
condition:
    // Tamano de archivo
    filesize < 100KB
    filesize > 1MB

    // Magic bytes (PE)
    uint16(0) == 0x5A4D

    // En offset especifico
    $s1 at 0
    $s1 in (0..1024)
```

### Condiciones Avanzadas

```yara
condition:
    // Cantidad de matches
    #s1 > 5  // $s1 aparece mas de 5 veces

    // Posicion del match
    @s1 < 100  // $s1 antes de byte 100

    // Loop
    for all of ($s*) : ($ at 0)
```

---

## Ejemplos Practicos

### Detectar PE

```yara
rule IsPE
{
    meta:
        description = "Detects PE files"

    condition:
        uint16(0) == 0x5A4D and
        uint32(uint32(0x3C)) == 0x00004550
}
```

### Detectar PowerShell Sospechoso

```yara
rule SuspiciousPowerShell
{
    meta:
        description = "Suspicious PowerShell patterns"

    strings:
        $enc = "-enc" nocase
        $nop = "-nop" nocase
        $hidden = "-w hidden" nocase
        $bypass = "bypass" nocase
        $iex = "IEX" nocase
        $invoke = "Invoke-Expression" nocase
        $webclient = "Net.WebClient" nocase
        $downloadstring = "DownloadString" nocase

    condition:
        3 of them
}
```

### Detectar Ransomware Note

```yara
rule RansomwareNote
{
    meta:
        description = "Generic ransomware note"

    strings:
        $pay = "pay" nocase
        $bitcoin = "bitcoin" nocase
        $btc = "BTC"
        $encrypted = "encrypted" nocase
        $decrypt = "decrypt" nocase
        $ransom = "ransom" nocase
        $files = "your files" nocase

    condition:
        3 of them
}
```

---

## Usar YARA

### Linea de Comandos

```bash
# Escanear archivo
yara rules.yar malware.exe

# Escanear directorio
yara -r rules.yar /path/to/scan

# Mostrar strings que matchearon
yara -s rules.yar malware.exe

# Solo mostrar matches
yara -c rules.yar malware.exe

# Tags especificos
yara -t malware rules.yar directory/
```

### Python

```python
import yara

# Compilar reglas
rules = yara.compile(filepath='rules.yar')

# Escanear archivo
matches = rules.match('malware.exe')

for match in matches:
    print(f"Rule: {match.rule}")
    for string in match.strings:
        print(f"  {string}")
```

---

## YARA en Herramientas

```
EDR:
- CrowdStrike
- Carbon Black
- Defender

SIEM/SOAR:
- Splunk
- MISP

Forense:
- Autopsy
- Volatility
- Loki
```

---

## Recursos de Reglas

```
YARA-Rules:
github.com/Yara-Rules/rules

Florian Roth (Neo23x0):
github.com/Neo23x0/signature-base

YARA Forge:
yarahq.github.io

Malpedia YARA:
malpedia.caad.fkie.fraunhofer.de
```

---

## Tips

```
Escribir reglas:
□ Empezar simple
□ Probar con samples conocidos
□ Evitar falsos positivos
□ Usar strings unicas del malware
□ Combinar con condiciones de archivo

Testing:
□ Probar contra samples buenos y malos
□ Verificar performance
□ Documentar bien (meta)
```

---

## Preguntas de Repaso

1. **Que secciones tiene una regla YARA?**
2. **Como buscas strings case-insensitive?**
3. **Como verificas si un archivo es PE?**
