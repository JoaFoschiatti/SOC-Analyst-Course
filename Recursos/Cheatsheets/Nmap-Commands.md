---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - nmap
  - scanning
  - network
---

# Nmap Commands Cheatsheet

## Sintaxis Basica

```bash
nmap [scan type] [options] [target]
```

## Target Specification

```bash
# IP unica
nmap 192.168.1.1

# Rango
nmap 192.168.1.1-254

# CIDR
nmap 192.168.1.0/24

# Lista de hosts
nmap 192.168.1.1,2,3

# Archivo con targets
nmap -iL targets.txt

# Excluir hosts
nmap 192.168.1.0/24 --exclude 192.168.1.1
```

## Scan Types

```bash
# TCP SYN (stealth, default con root)
nmap -sS target

# TCP Connect (sin root)
nmap -sT target

# UDP Scan
nmap -sU target

# TCP + UDP
nmap -sS -sU target

# Ping Scan (solo descubrimiento)
nmap -sn target

# Skip ping (asumir host up)
nmap -Pn target

# ACK Scan (firewall detection)
nmap -sA target

# FIN Scan
nmap -sF target
```

## Port Specification

```bash
# Puertos especificos
nmap -p 80,443,8080 target

# Rango de puertos
nmap -p 1-1000 target

# Todos los puertos
nmap -p- target

# Top puertos comunes
nmap --top-ports 100 target

# Puertos UDP especificos
nmap -sU -p 53,161 target
```

## Service/Version Detection

```bash
# Version de servicios
nmap -sV target

# Intensidad de deteccion
nmap -sV --version-intensity 5 target

# OS Detection
nmap -O target

# OS + Version + Scripts
nmap -A target
```

## Timing

```bash
# T0 - Paranoico (muy lento)
# T1 - Sneaky
# T2 - Polite
# T3 - Normal (default)
# T4 - Aggressive
# T5 - Insane (muy rapido)

nmap -T4 target

# Rate limiting
nmap --min-rate 1000 target
nmap --max-rate 100 target
```

## Output

```bash
# Normal output
nmap -oN output.txt target

# Grepable output
nmap -oG output.gnmap target

# XML output
nmap -oX output.xml target

# Todos los formatos
nmap -oA basename target

# Verbose
nmap -v target
nmap -vv target
```

## NSE Scripts

```bash
# Script por defecto
nmap -sC target

# Script especifico
nmap --script=http-title target

# Categoria de scripts
nmap --script=vuln target
nmap --script=safe target
nmap --script=default target

# Multiple scripts
nmap --script=http-title,http-headers target

# Wildcard
nmap --script "http-*" target

# Argumentos de script
nmap --script=http-brute --script-args userdb=users.txt,passdb=pass.txt target
```

## Scripts Utiles

```bash
# HTTP
nmap --script=http-title,http-headers target
nmap --script=http-enum target

# SMB
nmap --script=smb-os-discovery target
nmap --script=smb-enum-shares target
nmap --script=smb-vuln* target

# SSL
nmap --script=ssl-cert,ssl-enum-ciphers target

# DNS
nmap --script=dns-brute target

# Vulnerabilidades
nmap --script=vuln target
nmap --script=vulners target
```

## Scans Comunes SOC

```bash
# Descubrimiento rapido
nmap -sn 192.168.1.0/24

# Top ports + version
nmap -sV --top-ports 1000 target

# Full TCP scan
nmap -sS -sV -p- target

# Quick scan
nmap -T4 -F target

# Aggressive scan
nmap -A -T4 target

# Stealth scan
nmap -sS -T2 -f target
```

## Evasion

```bash
# Fragmentar paquetes
nmap -f target

# Decoys
nmap -D RND:10 target

# Source port
nmap --source-port 53 target

# Spoof MAC
nmap --spoof-mac 0 target

# Idle scan
nmap -sI zombie target
```

## Ejemplos Practicos

```bash
# Inventario de red
nmap -sn 10.0.0.0/24 -oG - | grep "Up"

# Servicios web
nmap -sV -p 80,443,8080,8443 --open target

# Vulnerabilidades SMB
nmap -p 445 --script=smb-vuln* target

# Puertos abiertos rapido
nmap -sS -T4 --open target

# Verificar puerto especifico
nmap -p 22 target

# Escanear red completa
nmap -sS -sV -O -T4 10.0.0.0/24 -oA network_scan
```

## Interpretacion de Resultados

```
PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   open     http
443/tcp  open     https
445/tcp  filtered microsoft-ds  # Firewall bloqueando
3389/tcp closed   ms-wbt-server # Puerto cerrado

States:
open     - Servicio escuchando
closed   - Puerto accesible pero sin servicio
filtered - Firewall/filtro bloquea
unfiltered - Accesible, estado desconocido
```

## Notas de Seguridad

```
- Usar solo en redes autorizadas
- Scans pueden disparar alertas IDS
- -T5 puede causar denegacion de servicio
- Algunos scripts son intrusivos
- Documentar scans realizados
```
