---
created: 2025-01-01
type: lab
level: 1
lab-number: 11
estimated-time: 30min
status: not-started
tags:
  - lab
  - hash
  - integridad
  - verificacion
---

# Lab 011: Hashes y Verificacion de Integridad

## Objetivo

Aprender a calcular y usar hashes para verificar integridad de archivos y buscar malware.

---

## Prerequisitos

- VM Windows o Linux
- Acceso a internet para VirusTotal

---

## Parte 1: Que es un Hash

### Concepto

```
Hash = huella digital unica de un archivo

Propiedades:
- Mismo archivo → mismo hash (siempre)
- Archivo modificado → hash diferente
- Imposible revertir (one-way)
- Colisiones extremadamente raras

Algoritmos comunes:
- MD5: 32 caracteres (128 bits) - debil
- SHA1: 40 caracteres (160 bits) - debil
- SHA256: 64 caracteres (256 bits) - recomendado
```

---

## Parte 2: Calcular Hashes - Windows

### Ejercicio 2.1: CertUtil

```cmd
# Crear archivo de prueba
echo "Este es un archivo de prueba" > test.txt

# Calcular MD5
certutil -hashfile test.txt MD5

# Calcular SHA1
certutil -hashfile test.txt SHA1

# Calcular SHA256
certutil -hashfile test.txt SHA256
```

### Ejercicio 2.2: PowerShell

```powershell
# SHA256 (default)
Get-FileHash test.txt

# MD5
Get-FileHash test.txt -Algorithm MD5

# SHA1
Get-FileHash test.txt -Algorithm SHA1

# Multiple archivos
Get-ChildItem *.txt | Get-FileHash
```

### Tarea

1. Crea un archivo de texto
2. Calcula MD5, SHA1 y SHA256
3. Modifica el archivo y recalcula
4. Compara los hashes

---

## Parte 3: Calcular Hashes - Linux

### Ejercicio 3.1: Comandos

```bash
# Crear archivo
echo "Este es un archivo de prueba" > test.txt

# MD5
md5sum test.txt

# SHA1
sha1sum test.txt

# SHA256
sha256sum test.txt

# SHA512
sha512sum test.txt
```

### Ejercicio 3.2: Multiples archivos

```bash
# Hashear todos los archivos
sha256sum * > checksums.txt

# Verificar hashes
sha256sum -c checksums.txt

# Buscar diferencias
sha256sum -c checksums.txt 2>&1 | grep -v OK
```

### Tarea

1. Crea 3 archivos de texto
2. Genera archivo de checksums
3. Modifica un archivo
4. Verifica integridad

---

## Parte 4: Buscar Hash en VirusTotal

### Ejercicio 4.1: Busqueda basica

```
1. Ir a virustotal.com
2. Pestaña "Search"
3. Pegar hash (MD5, SHA1 o SHA256)
4. Ver resultados

Si encontrado:
- Numero de detecciones
- Nombres de malware
- Primera vez visto
- Informacion adicional
```

### Ejercicio 4.2: Ejemplo practico

```
Buscar este hash conocido (EICAR test):
44d88612fea8a8f36de82e1278abb02f

Resultado esperado:
- Multiples detecciones
- Identificado como EICAR test file
- No es malware real, es para pruebas
```

### Tarea

1. Calcula hash de un ejecutable de Windows
2. Buscalo en VirusTotal
3. Es conocido? Tiene detecciones?

---

## Parte 5: Verificar Descargas

### Ejercicio 5.1: Verificar ISO/software

```
Muchos sitios proveen checksums:

Ejemplo (ficticio):
ubuntu-22.04.iso
SHA256: 5fde...abc123

Verificar:
1. Descargar archivo
2. Calcular hash
3. Comparar con hash publicado
4. Si coincide = archivo integro
```

### Ejercicio 5.2: Script de verificacion

```powershell
# Windows PowerShell
$expected = "5fde...abc123"  # Hash esperado
$actual = (Get-FileHash .\ubuntu.iso).Hash

if ($actual -eq $expected) {
    Write-Host "OK: Hash coincide" -ForegroundColor Green
} else {
    Write-Host "ERROR: Hash no coincide!" -ForegroundColor Red
    Write-Host "Esperado: $expected"
    Write-Host "Actual:   $actual"
}
```

```bash
# Linux
expected="5fde...abc123"
actual=$(sha256sum ubuntu.iso | cut -d' ' -f1)

if [ "$actual" = "$expected" ]; then
    echo "OK: Hash coincide"
else
    echo "ERROR: Hash no coincide!"
fi
```

### Tarea

1. Descarga un archivo con checksum conocido
2. Verifica la integridad
3. Que pasaria si no coinciden?

---

## Parte 6: Hashes en Investigacion

### Ejercicio 6.1: Crear baseline de sistema

```powershell
# Windows: hashear ejecutables criticos
$files = @(
    "C:\Windows\System32\cmd.exe",
    "C:\Windows\System32\svchost.exe",
    "C:\Windows\System32\lsass.exe"
)

foreach ($f in $files) {
    $hash = (Get-FileHash $f).Hash
    Write-Output "$hash  $f"
} | Out-File baseline.txt
```

```bash
# Linux: hashear binarios criticos
sha256sum /bin/ls /bin/bash /bin/ps /usr/bin/sudo > baseline.txt
```

### Ejercicio 6.2: Detectar cambios

```powershell
# Comparar con baseline anterior
$baseline = Get-Content baseline.txt
foreach ($line in $baseline) {
    $parts = $line -split "  "
    $expectedHash = $parts[0]
    $filePath = $parts[1]

    $currentHash = (Get-FileHash $filePath).Hash
    if ($currentHash -ne $expectedHash) {
        Write-Host "CHANGED: $filePath" -ForegroundColor Red
    }
}
```

### Tarea

1. Crea baseline de 5 archivos
2. Modifica uno de ellos
3. Detecta el cambio con el script

---

## Parte 7: IOCs basados en Hash

### Ejercicio 7.1: Lista de IOCs

```
En incidentes de seguridad, los hashes son IOCs comunes:

Ejemplo de reporte:
"Malware XYZ - IOCs"
MD5: d41d8cd98f00b204e9800998ecf8427e
SHA256: e3b0c44298fc1c149afbf4c8996fb924...

Uso:
1. Buscar archivos con ese hash
2. Bloquear en endpoint protection
3. Alertar si aparece
```

### Ejercicio 7.2: Buscar hash en sistema

```powershell
# Windows: buscar archivo por hash
$targetHash = "d41d8cd98f00b204e9800998ecf8427e"
Get-ChildItem -Path C:\Users -Recurse -File | ForEach-Object {
    $hash = (Get-FileHash $_.FullName -Algorithm MD5).Hash
    if ($hash -eq $targetHash) {
        Write-Output "FOUND: $($_.FullName)"
    }
}
```

```bash
# Linux: buscar por hash
target="d41d8cd98f00b204e9800998ecf8427e"
find /home -type f -exec md5sum {} \; 2>/dev/null | grep "^$target"
```

### Tarea

1. Crea un archivo con contenido especifico
2. Calcula su hash
3. Buscalo en todo el sistema

---

## Ejercicio Final: Investigacion de Archivo

### Scenario

Encontraste archivo sospechoso: `update.exe`

```
Pasos:
1. Calcular MD5, SHA1, SHA256
2. Buscar en VirusTotal
3. Documentar resultados
```

### Reporte

```markdown
# File Hash Analysis Report

## File Information
- Filename: update.exe
- Size: [size]
- Location: [path]

## Hashes
- MD5: [hash]
- SHA1: [hash]
- SHA256: [hash]

## VirusTotal Results
- Detection Ratio: X/70
- Family Name: [if detected]
- First Seen: [date]

## Assessment
- [Clean/Suspicious/Malicious]
- Confidence: [High/Medium/Low]

## Recommended Actions
- [acciones]
```

---

## Verificacion

Responde:
1. Por que SHA256 es mejor que MD5?
2. Como verificas integridad de una descarga?
3. Que significa si VT muestra 0 detecciones?
4. Como usarias hashes en respuesta a incidentes?

---

## Cheatsheet

```
WINDOWS:
certutil -hashfile file MD5
certutil -hashfile file SHA256
Get-FileHash file -Algorithm MD5

LINUX:
md5sum file
sha256sum file
sha256sum -c checksums.txt

VIRUSTOTAL:
1. virustotal.com
2. Search → paste hash
3. Review detections

USOS:
- Verificar integridad
- Identificar malware
- Crear IOCs
- Detectar cambios
```
