---
created: 2025-01-01
type: lab
level: 1
lab-number: 6
estimated-time: 45min
status: not-started
tags:
  - lab
  - networking
  - comandos
  - basico
---

# Lab 006: Comandos de Red Basicos

## Objetivo

Dominar comandos esenciales de red en Windows y Linux para diagnostico y troubleshooting.

---

## Prerequisitos

- VM Windows o Linux
- Conexion de red activa

---

## Parte 1: Comandos Windows

### Ejercicio 1.1: ipconfig

```cmd
# Ver configuracion basica
ipconfig

# Ver configuracion completa
ipconfig /all

# Liberar IP
ipconfig /release

# Renovar IP
ipconfig /renew

# Limpiar cache DNS
ipconfig /flushdns

# Ver cache DNS
ipconfig /displaydns
```

### Tarea

1. Ejecuta `ipconfig /all`
2. Identifica: IP, mascara, gateway, DNS
3. Anota la direccion MAC

---

### Ejercicio 1.2: ping

```cmd
# Ping basico
ping 8.8.8.8

# Ping continuo
ping -t 8.8.8.8

# Ping con cantidad especifica
ping -n 10 google.com

# Ping con tamano especifico
ping -l 1000 google.com
```

### Tarea

1. Haz ping a 8.8.8.8 y google.com
2. Compara tiempos de respuesta
3. Prueba ping a IP inexistente

---

### Ejercicio 1.3: tracert

```cmd
# Trace route
tracert google.com

# Con resolucion de nombres
tracert -d google.com
```

### Tarea

1. Traza ruta a google.com
2. Identifica cuantos saltos hay
3. Encuentra donde aumenta latencia

---

### Ejercicio 1.4: netstat

```cmd
# Conexiones activas
netstat

# Con PID
netstat -o

# Conexiones y puertos listening
netstat -an

# Estadisticas por protocolo
netstat -s

# Tabla de routing
netstat -r
```

### Tarea

1. Lista todas las conexiones establecidas
2. Encuentra que proceso escucha en puerto 135
3. Cuenta conexiones por estado

---

### Ejercicio 1.5: nslookup

```cmd
# Consulta DNS basica
nslookup google.com

# Consulta a servidor especifico
nslookup google.com 8.8.8.8

# Modo interactivo
nslookup
> set type=MX
> gmail.com
> set type=NS
> google.com
> exit
```

### Tarea

1. Resuelve google.com con DNS default
2. Resuelve con 8.8.8.8
3. Encuentra registros MX de gmail.com

---

## Parte 2: Comandos Linux

### Ejercicio 2.1: ip / ifconfig

```bash
# Ver interfaces (moderno)
ip addr
ip a

# Ver interfaces (legacy)
ifconfig

# Ver solo IPv4
ip -4 addr

# Ver tabla de routing
ip route
```

### Tarea

1. Lista todas las interfaces
2. Identifica IP de cada interfaz
3. Encuentra la ruta default

---

### Ejercicio 2.2: ping

```bash
# Ping basico
ping -c 4 8.8.8.8

# Ping con intervalo
ping -i 0.5 -c 10 google.com

# Ping flood (requiere root)
sudo ping -f localhost
```

### Tarea

1. Ping a 8.8.8.8 con 5 paquetes
2. Compara con ping a google.com
3. Observa estadisticas finales

---

### Ejercicio 2.3: traceroute

```bash
# Trace route
traceroute google.com

# Con TCP
traceroute -T google.com

# Con ICMP
traceroute -I google.com
```

### Tarea

1. Traza ruta a google.com
2. Compara resultados con tracert de Windows
3. Identifica saltos comunes

---

### Ejercicio 2.4: ss / netstat

```bash
# Conexiones TCP (moderno)
ss -t

# Conexiones con puertos listening
ss -tuln

# Con proceso asociado
ss -tulnp

# Legacy netstat
netstat -tulnp
```

### Tarea

1. Lista todos los puertos listening
2. Identifica servicios por puerto
3. Encuentra conexiones establecidas

---

### Ejercicio 2.5: dig / host

```bash
# Consulta DNS
dig google.com

# Solo respuesta
dig +short google.com

# Registros especificos
dig MX gmail.com
dig NS google.com
dig TXT google.com

# Consulta reversa
dig -x 8.8.8.8

# host (alternativa simple)
host google.com
host -t MX gmail.com
```

### Tarea

1. Consulta registros A de google.com
2. Encuentra servidores de correo de gmail.com
3. Haz lookup reverso de 8.8.8.8

---

## Parte 3: Comparacion Windows vs Linux

### Tabla de Equivalencias

| Funcion | Windows | Linux |
|---------|---------|-------|
| Config IP | ipconfig | ip addr |
| Ping | ping | ping |
| Trace route | tracert | traceroute |
| Conexiones | netstat | ss / netstat |
| DNS lookup | nslookup | dig / host |
| ARP table | arp -a | ip neigh |

---

## Ejercicio Final: Diagnostico Completo

### Scenario

Tu PC no puede acceder a internet. Sigue estos pasos:

```
1. Verificar IP configurada
2. Ping a gateway
3. Ping a DNS
4. Ping a IP externa (8.8.8.8)
5. Ping a dominio (google.com)
6. Trace route a destino
```

### Tarea

1. Ejecuta cada paso en orden
2. Documenta resultado de cada uno
3. Identifica en que paso fallaria si:
   - Cable desconectado
   - DNS mal configurado
   - Firewall bloqueando

---

## Verificacion

Responde:
1. Que comando muestra la MAC address?
2. Como ves conexiones con el proceso asociado?
3. Diferencia entre ping -t y ping -n 10?
4. Como consultas registros MX?

---

## Cheatsheet

```
WINDOWS:
ipconfig /all          # Config completa
ping -t host          # Ping continuo
tracert host          # Trace route
netstat -ano          # Conexiones + PID
nslookup host         # DNS lookup

LINUX:
ip addr               # Config IP
ping -c 4 host        # 4 pings
traceroute host       # Trace route
ss -tulnp             # Conexiones + proceso
dig host              # DNS lookup
```
