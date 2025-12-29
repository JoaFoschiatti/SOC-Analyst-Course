---
created: 2025-01-01
type: lab
level: 3
lab-number: 33
estimated-time: 75min
status: not-started
tags:
  - lab
  - yara
  - malware
  - detection
---

# Lab 033: Creacion de Reglas YARA

## Objetivo

Aprender a crear reglas YARA para deteccion de malware y archivos maliciosos.

---

## Prerequisitos

- YARA instalado
- Samples de malware (sandbox/educacional)
- Editor de texto

---

## Parte 1: Estructura de Regla YARA

### Anatomia basica

```yara
rule NombreDeRegla {
    meta:
        author = "Tu nombre"
        description = "Que detecta esta regla"
        date = "2024-01-01"
        reference = "https://link"
        hash = "abc123..."

    strings:
        $string1 = "texto literal"
        $string2 = { 4D 5A 90 00 }  // hex bytes
        $string3 = /regex[0-9]+/    // regex

    condition:
        all of them
        // o: any of them
        // o: 2 of ($string*)
        // o: $string1 and $string2
}
```

---

## Parte 2: Tipos de Strings

### Ejercicio 2.1: Strings literales

```yara
rule StringsLiterales {
    strings:
        // Texto simple
        $a = "malware"

        // Case insensitive
        $b = "MALWARE" nocase

        // Wide strings (Unicode)
        $c = "malware" wide

        // ASCII y Wide
        $d = "malware" ascii wide

        // Full word
        $e = "malware" fullword

    condition:
        any of them
}
```

### Ejercicio 2.2: Hex strings

```yara
rule HexStrings {
    strings:
        // Bytes exactos
        $mz_header = { 4D 5A }  // MZ

        // Con wildcards
        $pattern = { 4D 5A ?? ?? 00 }  // ?? = any byte

        // Con jumps
        $jump = { 4D 5A [0-100] 50 45 }  // MZ...PE con 0-100 bytes entre

        // Alternativas
        $alt = { (4D 5A | 5A 4D) }  // MZ o ZM

    condition:
        any of them
}
```

### Ejercicio 2.3: Regex

```yara
rule RegexStrings {
    strings:
        // URL pattern
        $url = /https?:\/\/[a-zA-Z0-9\.\-]+\.[a-zA-Z]{2,}/

        // IP address
        $ip = /\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b/

        // Base64 encoded
        $b64 = /[A-Za-z0-9+\/]{20,}={0,2}/

    condition:
        any of them
}
```

### Tarea

1. Crea regla con strings literales
2. Agrega pattern de hex bytes
3. Incluye regex para URLs

---

## Parte 3: Condiciones

### Ejercicio 3.1: Condiciones basicas

```yara
rule CondicionesBasicas {
    strings:
        $a = "string1"
        $b = "string2"
        $c = "string3"

    condition:
        // Todas las strings
        all of them

        // Cualquiera
        // any of them

        // Cantidad especifica
        // 2 of them

        // Combinaciones
        // $a and $b
        // $a or ($b and $c)
        // not $a
}
```

### Ejercicio 3.2: File conditions

```yara
rule FileConditions {
    condition:
        // Tamano de archivo
        filesize < 1MB

        // Tamano exacto
        // filesize == 12345

        // Rango
        // filesize > 100KB and filesize < 500KB
}

rule PEFile {
    condition:
        // MZ header
        uint16(0) == 0x5A4D

        // PE signature
        // uint32(uint32(0x3C)) == 0x00004550
}
```

### Ejercicio 3.3: String counts and positions

```yara
rule StringPositions {
    strings:
        $mz = { 4D 5A }
        $pe = "PE"
        $text = ".text"

    condition:
        // String en posicion
        $mz at 0

        // Contar ocurrencias
        // #text > 1

        // En rango
        // $pe in (0..1024)

        // Offset de string
        // @text[1] < 0x1000  // Primera ocurrencia antes de 0x1000
}
```

### Tarea

1. Crea condicion para PE files
2. Usa filesize constraints
3. Detecta string en posicion especifica

---

## Parte 4: Modulos YARA

### Ejercicio 4.1: Modulo PE

```yara
import "pe"

rule SuspiciousPE {
    condition:
        // Es un PE
        pe.is_pe

        // Caracteristicas
        and pe.characteristics & pe.DLL

        // Secciones
        and pe.number_of_sections > 5

        // Imports
        and pe.imports("kernel32.dll", "VirtualAlloc")

        // Entry point en seccion ejecutable
        // and pe.entry_point >= pe.sections[0].raw_data_offset
}

rule PackedPE {
    condition:
        pe.is_pe and
        for any section in pe.sections : (
            section.name == "UPX0" or
            section.name == ".aspack"
        )
}
```

### Ejercicio 4.2: Modulo Math

```yara
import "math"

rule HighEntropy {
    condition:
        // Entropia alta indica packing/encryption
        math.entropy(0, filesize) > 7.0
}

rule SuspiciousSection {
    condition:
        pe.is_pe and
        for any section in pe.sections : (
            math.entropy(section.raw_data_offset, section.raw_data_size) > 7.5
        )
}
```

### Ejercicio 4.3: Modulo Hash

```yara
import "hash"

rule KnownMalware {
    condition:
        hash.md5(0, filesize) == "d41d8cd98f00b204e9800998ecf8427e" or
        hash.sha256(0, filesize) == "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
}
```

### Tarea

1. Crea regla usando modulo PE
2. Detecta archivos con alta entropia
3. Usa modulo hash

---

## Parte 5: Reglas Practicas

### Ejercicio 5.1: Detectar Webshell

```yara
rule PHP_Webshell {
    meta:
        description = "Detects PHP webshells"
        author = "SOC Analyst"

    strings:
        $php = "<?php" nocase

        // Funciones peligrosas
        $exec1 = "exec(" nocase
        $exec2 = "shell_exec(" nocase
        $exec3 = "system(" nocase
        $exec4 = "passthru(" nocase
        $exec5 = "eval(" nocase

        // Indicadores comunes
        $cmd = "$_GET" nocase
        $cmd2 = "$_POST" nocase
        $cmd3 = "$_REQUEST" nocase

    condition:
        $php and
        (1 of ($exec*)) and
        (1 of ($cmd*))
}
```

### Ejercicio 5.2: Detectar Documento Malicioso

```yara
rule Malicious_Office_Macro {
    meta:
        description = "Detects malicious Office macros"

    strings:
        // VBA indicators
        $vba1 = "AutoOpen" nocase
        $vba2 = "Document_Open" nocase
        $vba3 = "Workbook_Open" nocase

        // Suspicious functions
        $sus1 = "Shell" nocase fullword
        $sus2 = "WScript.Shell" nocase
        $sus3 = "Powershell" nocase
        $sus4 = "CreateObject" nocase
        $sus5 = "URLDownloadToFile" nocase

        // Obfuscation
        $obf1 = "Chr(" nocase
        $obf2 = "ChrW(" nocase

    condition:
        (1 of ($vba*)) and
        (2 of ($sus*)) and
        (1 of ($obf*))
}
```

### Ejercicio 5.3: Detectar Cobalt Strike Beacon

```yara
rule CobaltStrike_Beacon {
    meta:
        description = "Detects Cobalt Strike beacon"

    strings:
        $str1 = "%s as %s\\%s: %d" ascii wide
        $str2 = "Started service %s on %s" ascii wide
        $str3 = "beacon.dll" ascii wide
        $str4 = "beacon.x64.dll" ascii wide
        $str5 = "ReflectiveLoader" ascii wide

        $cfg1 = { 00 01 00 01 00 02 }
        $cfg2 = { 00 02 00 01 00 02 }

    condition:
        2 of ($str*) or
        any of ($cfg*)
}
```

### Tarea

1. Crea regla para PHP webshell
2. Detecta macros maliciosas
3. Identifica Cobalt Strike

---

## Parte 6: Testing y Debugging

### Ejercicio 6.1: Ejecutar YARA

```bash
# Escanear archivo
yara rules.yar sample.exe

# Escanear directorio
yara -r rules.yar /path/to/samples/

# Mostrar strings matched
yara -s rules.yar sample.exe

# Mostrar metadata
yara -m rules.yar sample.exe

# Timeout
yara -t 60 rules.yar sample.exe

# Multiples reglas
yara rules1.yar rules2.yar sample.exe
```

### Ejercicio 6.2: Debugging

```bash
# Verbose output
yara -v rules.yar sample.exe

# Print strings statistics
yara -p 4 rules.yar sample.exe

# Compile rules (check syntax)
yarac rules.yar compiled_rules

# Test con strings
echo "test content" | yara rules.yar -
```

### Ejercicio 6.3: Performance

```yara
// Evitar:
rule Slow {
    strings:
        $a = /.*malware.*/  // Regex muy amplio
    condition:
        $a
}

// Mejor:
rule Fast {
    strings:
        $a = "malware"
    condition:
        $a
}

// Usar atomos (strings cortas pero unicas)
rule Efficient {
    strings:
        $unique = "UniqueStringInMalware123"
    condition:
        $unique
}
```

---

## Parte 7: Integracion

### Ejercicio 7.1: YARA con Python

```python
import yara

# Compilar reglas
rules = yara.compile(filepath='rules.yar')

# Escanear archivo
matches = rules.match('sample.exe')

for match in matches:
    print(f"Rule: {match.rule}")
    print(f"Tags: {match.tags}")
    print(f"Meta: {match.meta}")
    for string in match.strings:
        print(f"  String: {string}")
```

### Ejercicio 7.2: YARA en EDR/SIEM

```
Integracion comun:
- VirusTotal (buscar por regla YARA)
- Splunk (TA-yara)
- Velociraptor (yara scan)
- TheHive (responders)
- MISP (export YARA)
```

---

## Ejercicio Final: Crear Suite de Reglas

### Requerimiento

Crear suite de reglas YARA para:

```
1. Ransomware indicators
   - Extension changes
   - Ransom note strings
   - Crypto libraries

2. RAT indicators
   - C2 communication
   - Keylogger strings
   - Screenshot capabilities

3. Webshell indicators
   - PHP/ASP/JSP shells
   - Command execution

4. Document exploits
   - Macro indicators
   - Embedded objects
   - Shellcode patterns
```

### Template

```yara
/*
   YARA Rule Suite: [Nombre]
   Author: [Tu nombre]
   Date: [Fecha]
*/

import "pe"
import "math"

rule Category_Name {
    meta:
        description = ""
        author = ""
        date = ""
        reference = ""
        severity = ""
        mitre = ""

    strings:
        $str1 = ""
        $hex1 = { }

    condition:
        condition_here
}
```

---

## Verificacion

Responde:
1. Diferencia entre strings ascii y wide?
2. Que hace el modificador nocase?
3. Como detectas PE packed?
4. Para que sirve el modulo math?

---

## Recursos

```
Repositorios YARA:
- github.com/Yara-Rules/rules
- github.com/Neo23x0/signature-base
- github.com/reversinglabs/reversinglabs-yara-rules

Documentacion:
- yara.readthedocs.io
- virustotal.github.io/yara/

Herramientas:
- yarGen (generate rules from samples)
- yarAnalyzer (analyze rules)
- YARA Editor (VS Code extension)
```
