---
type: moc
module: 12-Herramientas
tags:
  - moc
  - herramientas
  - tools
  - fase-4
---

# Herramientas

> [!info] Descripcion
> Dominio de las herramientas esenciales para un SOC Analyst. Desde analisis de red hasta OSINT, estas son las herramientas que usaras diariamente.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Usar Wireshark a nivel avanzado
- [ ] Realizar escaneos con Nmap
- [ ] Utilizar la suite Sysinternals
- [ ] Escribir reglas YARA basicas
- [ ] Usar herramientas de OSINT
- [ ] Automatizar tareas con scripting

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "12-Herramientas"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### Network Analysis

| # | Herramienta | Descripcion |
|---|-------------|-------------|
| 1 | [[12-Herramientas/Network-Analysis/Wireshark-Avanzado\|Wireshark Avanzado]] | Analisis profundo de trafico |
| 2 | [[12-Herramientas/Network-Analysis/Nmap\|Nmap]] | Escaneo de red |
| 3 | [[12-Herramientas/Network-Analysis/Tcpdump\|Tcpdump]] | Captura en CLI |
| 4 | [[12-Herramientas/Network-Analysis/NetworkMiner\|NetworkMiner]] | Extraccion de archivos |
| 5 | [[12-Herramientas/Network-Analysis/Zeek\|Zeek]] | Network security monitor |

### Forensics

| # | Herramienta | Descripcion |
|---|-------------|-------------|
| 1 | [[12-Herramientas/Forensics/Sysinternals\|Sysinternals Suite]] | Herramientas Windows |
| 2 | [[12-Herramientas/Forensics/Volatility\|Volatility]] | Memory forensics |
| 3 | [[12-Herramientas/Forensics/Autopsy\|Autopsy]] | Disk forensics |
| 4 | [[12-Herramientas/Forensics/YARA\|YARA]] | Pattern matching |
| 5 | [[12-Herramientas/Forensics/CyberChef\|CyberChef]] | Swiss army knife |

### OSINT

| # | Herramienta | Descripcion |
|---|-------------|-------------|
| 1 | [[12-Herramientas/OSINT/VirusTotal\|VirusTotal]] | Analisis de archivos/URLs |
| 2 | [[12-Herramientas/OSINT/Shodan\|Shodan]] | Search engine for devices |
| 3 | [[12-Herramientas/OSINT/URLScan\|URLScan.io]] | Escaneo de URLs |
| 4 | [[12-Herramientas/OSINT/TheHarvester\|TheHarvester]] | Recon de dominios |
| 5 | [[12-Herramientas/OSINT/Maltego\|Maltego]] | Link analysis |

---

## Sysinternals Suite - Esenciales

| Herramienta | Uso en SOC |
|-------------|------------|
| Process Explorer | Ver procesos detallados |
| Process Monitor | Monitorear actividad |
| Autoruns | Ver puntos de persistencia |
| TCPView | Conexiones de red activas |
| Strings | Extraer texto de binarios |
| AccessChk | Verificar permisos |
| Handle | Ver handles abiertos |
| Listdlls | DLLs cargadas |
| Sigcheck | Verificar firmas |

---

## Wireshark Filters Avanzados

```
# HTTP con datos
http contains "password"

# DNS queries sospechosas
dns.qry.name contains "evil"

# Trafico a IP especifica
ip.addr == 192.168.1.100

# Seguir TCP stream
tcp.stream eq 0

# Excluir trafico normal
!(arp or dns or dhcp)

# SSL/TLS handshakes
ssl.handshake.type == 1

# Archivos transferidos
http.request.uri contains ".exe"
```

---

## Nmap Comandos Utiles

```bash
# Scan basico
nmap -sV 192.168.1.0/24

# Scan sigiloso
nmap -sS -T2 192.168.1.100

# Scan de vulnerabilidades
nmap --script vuln 192.168.1.100

# Detectar OS
nmap -O 192.168.1.100

# Scan completo
nmap -sC -sV -O -p- 192.168.1.100

# Output a archivo
nmap -oN scan.txt 192.168.1.100
```

---

## YARA Rule Estructura

```yara
rule MalwareExample {
    meta:
        author = "SOC Analyst"
        description = "Detecta malware ejemplo"
        date = "2024-01-01"

    strings:
        $s1 = "malicious_string" ascii
        $s2 = { 4D 5A 90 00 }  // MZ header
        $s3 = /https?:\/\/[a-z0-9]+\.evil\.com/

    condition:
        $s1 and ($s2 or $s3)
}
```

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-2-Intermedio/Lab-033-Wireshark-Avanzado\|Lab 033]] | PCAP analysis |
| [[Labs/Nivel-2-Intermedio/Lab-034-Nmap-Scan\|Lab 034]] | Network scanning |
| [[Labs/Nivel-3-Avanzado/Lab-046-YARA-Rules\|Lab 046]] | Crear reglas YARA |
| [[Labs/Nivel-3-Avanzado/Lab-047-Memory-Forensics\|Lab 047]] | Volatility |

---

## Recursos

- [[Recursos/Cheatsheets/Wireshark-Filters\|Cheatsheet: Wireshark Filters]]
- [[Recursos/Cheatsheets/Nmap-Cheatsheet\|Cheatsheet: Nmap]]
- [[Recursos/Cheatsheets/YARA-Syntax\|Cheatsheet: YARA Syntax]]
- [Sysinternals Live](https://live.sysinternals.com)

---

## Siguiente Paso

Has completado los modulos teoricos. Ahora practica con:
- [[Labs/MOC-Labs|Todos los Labs]]
- [[Casos-Estudio/MOC-Casos-Estudio|Casos de Estudio]]
