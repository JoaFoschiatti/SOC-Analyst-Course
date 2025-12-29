---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 3
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - tcpdump
  - network
  - cli
---

# Tcpdump

## Resumen

> [!abstract] En una frase
> Tcpdump es la herramienta CLI para captura y analisis de paquetes, esencial para troubleshooting y analisis de red en servidores.

---

## Comandos Basicos

```bash
# Listar interfaces
tcpdump -D

# Capturar en interface
sudo tcpdump -i eth0

# Limitar paquetes
sudo tcpdump -i eth0 -c 100

# Sin resolver DNS
sudo tcpdump -i eth0 -n

# Sin resolver puertos
sudo tcpdump -i eth0 -nn

# Mostrar contenido ASCII
sudo tcpdump -i eth0 -A

# Mostrar contenido HEX
sudo tcpdump -i eth0 -X
```

---

## Guardar y Leer

```bash
# Guardar a archivo
sudo tcpdump -i eth0 -w capture.pcap

# Leer archivo
tcpdump -r capture.pcap

# Rotar archivos (10 de 100MB cada uno)
sudo tcpdump -i eth0 -w capture.pcap -C 100 -W 10
```

---

## Filtros

### Por Host

```bash
# Host especifico (src o dst)
sudo tcpdump host 192.168.1.100

# Solo origen
sudo tcpdump src host 192.168.1.100

# Solo destino
sudo tcpdump dst host 192.168.1.100

# Red completa
sudo tcpdump net 192.168.1.0/24
```

### Por Puerto

```bash
# Puerto especifico
sudo tcpdump port 80

# Puerto origen
sudo tcpdump src port 443

# Puerto destino
sudo tcpdump dst port 22

# Rango de puertos
sudo tcpdump portrange 1-1024
```

### Por Protocolo

```bash
# Solo TCP
sudo tcpdump tcp

# Solo UDP
sudo tcpdump udp

# Solo ICMP
sudo tcpdump icmp

# Solo ARP
sudo tcpdump arp
```

---

## Combinando Filtros

```bash
# AND
sudo tcpdump host 192.168.1.1 and port 80

# OR
sudo tcpdump port 80 or port 443

# NOT
sudo tcpdump not port 22

# Parentesis
sudo tcpdump 'host 192.168.1.1 and (port 80 or port 443)'
```

---

## Filtros Avanzados

### TCP Flags

```bash
# Solo SYN
sudo tcpdump 'tcp[tcpflags] & tcp-syn != 0'

# SYN-ACK
sudo tcpdump 'tcp[tcpflags] & (tcp-syn|tcp-ack) = (tcp-syn|tcp-ack)'

# Solo RST
sudo tcpdump 'tcp[tcpflags] & tcp-rst != 0'

# Solo FIN
sudo tcpdump 'tcp[tcpflags] & tcp-fin != 0'
```

### Por Tamano

```bash
# Paquetes mayores a 500 bytes
sudo tcpdump greater 500

# Paquetes menores a 100 bytes
sudo tcpdump less 100
```

---

## Ejemplos Practicos

### Capturar HTTP

```bash
sudo tcpdump -i eth0 -A port 80 | grep -E 'GET|POST|Host:'
```

### Capturar DNS

```bash
sudo tcpdump -i eth0 port 53 -vv
```

### Detectar SYN Flood

```bash
sudo tcpdump -i eth0 'tcp[tcpflags] = tcp-syn'
```

### Capturar ICMP

```bash
sudo tcpdump -i eth0 icmp
```

### Excluir SSH

```bash
sudo tcpdump -i eth0 not port 22
```

### Trafico de Host Especifico

```bash
sudo tcpdump -i eth0 -nn host 192.168.1.100 -w host100.pcap
```

---

## Output Verboso

```bash
# Verbosidad
-v    # Verbose
-vv   # Mas verbose
-vvv  # Maximo verbose

# Ejemplo
sudo tcpdump -i eth0 -vvv port 53
```

---

## Timestamps

```bash
# Timestamp legible
sudo tcpdump -i eth0 -tttt

# Timestamp delta
sudo tcpdump -i eth0 -ttt

# Sin timestamp
sudo tcpdump -i eth0 -t
```

---

## Integracion

### Con Wireshark

```bash
# Capturar y abrir en Wireshark
sudo tcpdump -i eth0 -w - | wireshark -k -i -

# Capturar, guardar, luego Wireshark
sudo tcpdump -i eth0 -w capture.pcap
wireshark capture.pcap
```

### Con grep

```bash
# Buscar patterns
sudo tcpdump -i eth0 -A | grep "password"

# Buscar User-Agent
sudo tcpdump -i eth0 -A port 80 | grep "User-Agent"
```

---

## Casos de Uso SOC

### Verificar C2 Traffic

```bash
sudo tcpdump -i eth0 host IP_sospechosa -nn -c 100
```

### Capturar Evidence

```bash
sudo tcpdump -i eth0 host IP_comprometida -w evidence.pcap
```

### Monitor DNS

```bash
sudo tcpdump -i eth0 port 53 -n | grep "query"
```

### Detectar Scanning

```bash
sudo tcpdump -i eth0 'tcp[tcpflags] = tcp-syn' -n
```

---

## Preguntas de Repaso

1. **Como capturas solo trafico HTTP?**
2. **Como guardas captura a archivo?**
3. **Como filtras solo paquetes SYN?**
