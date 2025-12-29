---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 2
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - nmap
  - network
  - scanning
---

# Nmap

## Resumen

> [!abstract] En una frase
> Nmap es el escaner de red mas usado para discovery, port scanning, version detection, y scripts de seguridad.

---

## Tipos de Scan

### TCP Connect Scan (-sT)

```bash
nmap -sT 192.168.1.1

Full TCP handshake:
SYN → SYN-ACK → ACK

- Mas lento
- Detectable en logs
- No requiere root
```

### SYN Scan (-sS)

```bash
sudo nmap -sS 192.168.1.1

Half-open:
SYN → SYN-ACK (port open)
     → RST (port closed)

- Mas rapido
- Menos detectable
- Requiere root
- Default con root
```

### UDP Scan (-sU)

```bash
sudo nmap -sU 192.168.1.1

- Lento (espera timeout)
- Importante para DNS, DHCP
- Combinar con TCP: -sS -sU
```

### Ping Scan (-sn)

```bash
nmap -sn 192.168.1.0/24

- Solo discovery
- No port scan
- Rapido para inventario
```

---

## Target Specification

```bash
# IP unica
nmap 192.168.1.1

# Rango
nmap 192.168.1.1-100

# Subnet
nmap 192.168.1.0/24

# Multiples
nmap 192.168.1.1 192.168.1.2 10.0.0.1

# Desde archivo
nmap -iL targets.txt

# Excluir
nmap 192.168.1.0/24 --exclude 192.168.1.1
```

---

## Port Specification

```bash
# Puertos especificos
nmap -p 22,80,443 192.168.1.1

# Rango
nmap -p 1-1000 192.168.1.1

# Todos los puertos
nmap -p- 192.168.1.1

# Top puertos
nmap --top-ports 100 192.168.1.1

# Puertos comunes por servicio
nmap -p http,https,ssh 192.168.1.1
```

---

## Service/Version Detection

```bash
# Version de servicio
nmap -sV 192.168.1.1

# Mas agresivo
nmap -sV --version-intensity 5 192.168.1.1

# OS detection
sudo nmap -O 192.168.1.1

# Combinado
sudo nmap -sV -O 192.168.1.1

# Agresivo (version + OS + scripts + traceroute)
nmap -A 192.168.1.1
```

---

## NSE Scripts

### Categorias

```bash
# Ver scripts disponibles
ls /usr/share/nmap/scripts/

# Categorias:
- auth: Autenticacion
- default: Scripts seguros
- discovery: Discovery
- exploit: Exploits
- vuln: Vulnerabilidades
- safe: No intrusivos
```

### Usar Scripts

```bash
# Default scripts
nmap -sC 192.168.1.1

# Script especifico
nmap --script=http-title 192.168.1.1

# Categoria
nmap --script=vuln 192.168.1.1

# Multiples
nmap --script=http-title,http-headers 192.168.1.1

# Con argumentos
nmap --script=http-brute --script-args userdb=users.txt 192.168.1.1
```

### Scripts Utiles

```bash
# HTTP info
nmap --script=http-title,http-server-header 192.168.1.1

# SSL info
nmap --script=ssl-cert,ssl-enum-ciphers -p 443 192.168.1.1

# SMB
nmap --script=smb-os-discovery,smb-security-mode -p 445 192.168.1.1

# Vulnerabilidades
nmap --script=vuln 192.168.1.1
```

---

## Output Formats

```bash
# Normal (default)
nmap 192.168.1.1 -oN output.txt

# Grepable
nmap 192.168.1.1 -oG output.grep

# XML
nmap 192.168.1.1 -oX output.xml

# Todos
nmap 192.168.1.1 -oA output

# JSON (via xml2json)
nmap 192.168.1.1 -oX - | xml2json
```

---

## Evasion

```bash
# Fragmentar paquetes
nmap -f 192.168.1.1

# Decoys (spoofed sources)
nmap -D RND:10 192.168.1.1

# Timing (0=paranoid, 5=insane)
nmap -T2 192.168.1.1

# Source port
nmap --source-port 53 192.168.1.1

# Randomize hosts
nmap --randomize-hosts 192.168.1.0/24
```

---

## Comandos Comunes

### Discovery Rapido

```bash
# Que hosts estan up
nmap -sn 192.168.1.0/24
```

### Scan Basico

```bash
# Puertos comunes
nmap 192.168.1.1
```

### Scan Completo

```bash
# Todos los puertos, version, scripts
sudo nmap -sS -sV -sC -p- 192.168.1.1
```

### Scan Rapido

```bash
# Top 100 puertos
nmap -F 192.168.1.1
```

### Scan Stealth

```bash
# Lento y fragmentado
sudo nmap -sS -T2 -f 192.168.1.1
```

---

## Uso en SOC

### Verificar Puertos Abiertos

```bash
# Despues de alerta, verificar que esta expuesto
nmap -sV -p- IP_sospechosa
```

### Inventory

```bash
# Que hay en la red
nmap -sn 10.0.0.0/24 -oG hosts.txt
```

### Validar Vulnerabilidad

```bash
# Verificar si vuln existe
nmap --script=vuln -p 445 192.168.1.1
```

---

## Interpretar Output

```
PORT     STATE SERVICE    VERSION
22/tcp   open  ssh        OpenSSH 7.4
80/tcp   open  http       Apache 2.4.6
443/tcp  open  ssl/https  Apache 2.4.6
3306/tcp closed mysql

States:
- open: Puerto aceptando conexiones
- closed: Puerto accesible pero sin servicio
- filtered: Firewall bloqueando
- unfiltered: Accesible, estado desconocido
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre -sS y -sT?**
2. **Como escaneas todos los puertos?**
3. **Que hace -sV?**
