---
created: 2025-01-01
modified: 2025-01-01
type: lesson
module: 01-Fundamentos-IT
lesson: 5
status: not-started
difficulty: beginner
tags:
  - concepto
  - fundamentos
  - software
related:
  - "[[Componentes-Hardware]]"
  - "[[Introduccion-Virtualizacion]]"
---

# Tipos de Software

## Resumen

> [!abstract] En una frase
> El software son los programas e instrucciones que le dicen al hardware que hacer, desde el sistema operativo hasta las aplicaciones que usamos diariamente.

## Objetivos de Aprendizaje

- [ ] Clasificar los diferentes tipos de software
- [ ] Entender la jerarquia de software en un sistema
- [ ] Conocer software relevante para seguridad
- [ ] Identificar software legitimo vs malicioso

---

## Contenido Principal

### Jerarquia del Software

```
┌─────────────────────────────────────────┐
│           APLICACIONES                   │  ← Chrome, Word, Juegos
├─────────────────────────────────────────┤
│         UTILIDADES/TOOLS                 │  ← Antivirus, Drivers
├─────────────────────────────────────────┤
│        SISTEMA OPERATIVO                 │  ← Windows, Linux, macOS
├─────────────────────────────────────────┤
│            FIRMWARE                      │  ← BIOS/UEFI
├─────────────────────────────────────────┤
│            HARDWARE                      │
└─────────────────────────────────────────┘
```

### 1. Firmware

Software embebido en el hardware.

| Caracteristica | Descripcion |
|----------------|-------------|
| BIOS/UEFI | Inicia el hardware |
| Controladores de dispositivos | Tarjetas de red, etc. |
| Persistente | Sobrevive reinicios |

> [!warning] Seguridad
> Los rootkits de firmware son muy dificiles de detectar y eliminar.

### 2. Sistema Operativo (OS)

Software que gestiona el hardware y proporciona servicios a las aplicaciones.

| OS | Uso Comun | Relevancia SOC |
|----|-----------|----------------|
| Windows | Empresas, usuarios | 90% de malware lo ataca |
| Linux | Servidores, seguridad | Logs, herramientas |
| macOS | Diseño, desarrollo | Menos ataques pero existen |

**Componentes del OS**:
- **Kernel**: Nucleo, gestiona recursos
- **Shell**: Interfaz con el usuario
- **File System**: Organiza archivos
- **Servicios**: Procesos del sistema

### 3. Drivers

Permiten que el OS comunique con el hardware.

```
Aplicacion → OS → Driver → Hardware
```

> [!warning] Seguridad
> Drivers maliciosos pueden tener acceso al kernel (alto privilegio).

### 4. Utilidades

Software que ayuda a mantener o mejorar el sistema.

| Tipo | Ejemplos |
|------|----------|
| Antivirus | Windows Defender, CrowdStrike |
| Backup | Veeam, Windows Backup |
| Compresion | 7-Zip, WinRAR |
| Monitoreo | Sysinternals, htop |

### 5. Aplicaciones

Software para usuarios finales.

| Categoria | Ejemplos |
|-----------|----------|
| Navegadores | Chrome, Firefox, Edge |
| Productividad | Office, LibreOffice |
| Comunicacion | Teams, Slack, Outlook |
| Desarrollo | VS Code, IDEs |

---

## Software desde Perspectiva de Seguridad

### Software Legitimo vs Malicioso

| Aspecto | Legitimo | Malicioso |
|---------|----------|-----------|
| Origen | Fuente oficial | Desconocido, pirateado |
| Firma | Firmado digitalmente | Sin firma o falsa |
| Comportamiento | Esperado | Sospechoso |
| Permisos | Apropiados | Excesivos |

### Indicadores de Software Malicioso

- Ejecutable sin firma digital
- Origen desconocido o sospechoso
- Nombre similar a software legitimo (typosquatting)
- Solicita permisos excesivos
- Se ejecuta desde ubicaciones inusuales (`%TEMP%`, `%APPDATA%`)
- Crea persistencia automaticamente

### Software de Seguridad (Blue Team)

| Categoria | Herramientas |
|-----------|--------------|
| SIEM | Splunk, ELK, QRadar |
| EDR | CrowdStrike, Carbon Black, Defender |
| Antivirus | Defender, ESET, Kaspersky |
| Firewall | pfSense, Windows Firewall |
| IDS/IPS | Snort, Suricata, Zeek |
| Vulnerability | Nessus, Qualys, OpenVAS |

### Software de Seguridad (Analisis)

| Categoria | Herramientas |
|-----------|--------------|
| Network | Wireshark, tcpdump |
| Forensics | Autopsy, Volatility |
| Malware | PEstudio, Any.run |
| OSINT | Maltego, theHarvester |

---

## Procesos Legitimos vs Sospechosos

### Procesos Normales de Windows

| Proceso | Ubicacion Normal | Funcion |
|---------|-----------------|---------|
| svchost.exe | C:\Windows\System32 | Servicios |
| csrss.exe | C:\Windows\System32 | Subsistema |
| lsass.exe | C:\Windows\System32 | Autenticacion |
| explorer.exe | C:\Windows | Shell grafico |

> [!warning] Malware comun
> El malware a menudo usa nombres similares:
> - `svch0st.exe` (cero en lugar de o)
> - `svchost.exe` en ubicacion incorrecta
> - `Isass.exe` (L mayuscula parece I)

---

## Comandos para Ver Software

### Windows

```powershell
# Programas instalados
wmic product get name,version

# Procesos en ejecucion
Get-Process
tasklist

# Servicios
Get-Service
sc query

# Software de inicio
wmic startup get caption,command
```

### Linux

```bash
# Paquetes instalados (Debian/Ubuntu)
dpkg -l

# Paquetes instalados (RedHat/CentOS)
rpm -qa

# Procesos
ps aux

# Servicios
systemctl list-units --type=service
```

---

## Ejemplos Practicos

> [!example] Verificar firma de ejecutable (Windows)
> 1. Click derecho en .exe
> 2. Propiedades → Digital Signatures
> 3. Verificar que el firmante sea legitimo

> [!example] Encontrar procesos sospechosos
> ```powershell
> # Procesos sin firma
> Get-Process | Where-Object {$_.Path} |
>   ForEach-Object {
>     if ((Get-AuthenticodeSignature $_.Path).Status -ne 'Valid') {
>       $_.Path
>     }
>   }
> ```

---

## Notas Importantes

> [!tip] Baseline
> Conoce que software es "normal" en tu ambiente para detectar anomalias.

> [!warning] LOLBins
> "Living Off the Land Binaries" son herramientas legitimas de Windows usadas para fines maliciosos (powershell.exe, certutil.exe, mshta.exe).

---

## Relacion con Otros Conceptos

| Tipo | Enlace |
|------|--------|
| Prerequisito | [[Componentes-Hardware]] |
| Siguiente | [[Introduccion-Virtualizacion]] |
| Relacionado | [[Procesos-Servicios]] |
| Relacionado | [[Tipos-Malware]] |

---

## Preguntas de Repaso

1. **Cual es la diferencia entre firmware y sistema operativo?**

2. **Por que es importante verificar la firma digital de un ejecutable?**

3. **Que es un LOLBin y por que es peligroso?**

4. **Nombra 3 ubicaciones sospechosas para ejecutables**

---

## Mis Notas Personales


