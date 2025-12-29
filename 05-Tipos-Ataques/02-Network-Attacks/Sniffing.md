---
created: 2025-01-01
type: lesson
module: 05-Tipos-Ataques
lesson: 5
status: not-started
difficulty: beginner
tags:
  - concepto
  - ataques
  - sniffing
  - network
---

# Network Sniffing

## Resumen

> [!abstract] En una frase
> Sniffing es la captura y analisis de trafico de red, que puede ser usado legitimamente para troubleshooting o maliciosamente para robar datos.

---

## Concepto

```
Red con Hub (broadcast):
┌─────────────────────────────────────────┐
│  Todos los paquetes van a todos        │
│  [PC1] ←→ [Hub] ←→ [PC2]               │
│              ↑                          │
│         [Sniffer] Ve todo              │
└─────────────────────────────────────────┘

Red con Switch (unicast):
┌─────────────────────────────────────────┐
│  Paquetes van solo al destino          │
│  [PC1] ←→ [Switch] ←→ [PC2]            │
│              ↑                          │
│         [Sniffer] Solo ve              │
│         broadcast/su trafico            │
└─────────────────────────────────────────┘
```

---

## Tipos de Sniffing

### Passive Sniffing

```
- Solo escucha trafico existente
- Funciona en hubs o redes WiFi abiertas
- No genera trafico adicional
- Dificil de detectar
```

### Active Sniffing

```
- Manipula la red para recibir trafico
- Necesario en redes con switches
- Tecnicas: ARP spoofing, MAC flooding
- Genera trafico anomalo = detectable
```

---

## Modos de Tarjeta de Red

### Normal Mode

```
Solo recibe trafico destinado a su MAC
```

### Promiscuous Mode

```
Recibe TODO el trafico que llega a la interfaz
Necesario para sniffing

# Linux - activar
ip link set eth0 promisc on

# Verificar
ip link show eth0
# Flags: PROMISC
```

### Monitor Mode (WiFi)

```
Captura todo el trafico WiFi
Incluyendo de otras redes

# Activar
airmon-ng start wlan0
```

---

## Herramientas de Sniffing

### Wireshark

```
Interfaz grafica, muy completa
- Captura en tiempo real
- Filtros de display y captura
- Decodificacion de protocolos
- Follow TCP stream
```

### tcpdump

```bash
# Capturar todo
tcpdump -i eth0

# Solo puerto 80
tcpdump -i eth0 port 80

# Solo una IP
tcpdump -i eth0 host 192.168.1.100

# Guardar a archivo
tcpdump -i eth0 -w captura.pcap

# Leer archivo
tcpdump -r captura.pcap

# Ver contenido ASCII
tcpdump -i eth0 -A
```

### tshark (CLI de Wireshark)

```bash
# Captura basica
tshark -i eth0

# Con filtro
tshark -i eth0 -f "port 443"

# Extraer campos
tshark -r file.pcap -T fields -e ip.src -e ip.dst
```

---

## Que Puede Capturar un Sniffer

### Trafico No Cifrado

```
✓ HTTP - URLs, datos de formularios
✓ FTP - Usuario y password en texto plano
✓ Telnet - Comandos y passwords
✓ DNS - Consultas y respuestas
✓ SMTP - Emails en algunos casos
```

### Ejemplo HTTP

```
POST /login HTTP/1.1
Host: vulnerable-site.com

username=admin&password=secreto123
                        ↑
                 Visible en sniff
```

### Trafico Cifrado

```
HTTPS/TLS:
- Ve: IPs, puertos, SNI (dominio)
- No ve: Contenido de paginas

Metadatos visibles:
- Tamaño de paquetes
- Timing
- Destinos
```

---

## Tecnicas para Sniffing en Switches

### MAC Flooding

```
1. Inundar switch con MACs falsas
2. Tabla CAM se llena
3. Switch actua como hub
4. Todo trafico broadcast
5. Sniffer ve todo

Herramienta: macof
```

### ARP Spoofing

```
Ver leccion de MITM
```

### SPAN/Mirror Port

```
Configuracion legitima en switch
que copia trafico a puerto de monitoreo

Atacante: Accede a puerto SPAN
```

### DHCP Spoofing

```
1. Atacante responde DHCP primero
2. Se pone como default gateway
3. Todo trafico pasa por el
```

---

## Sniffing WiFi

### Redes Abiertas

```
Todo el trafico es visible
Cualquiera en rango puede capturar
```

### Redes WEP

```
Cifrado debil, crackeado facilmente
Con clave, descifrar todo el trafico
```

### Redes WPA/WPA2-PSK

```
Con password, puede descifrar capturas
Necesita capturar handshake

Herramientas: aircrack-ng, hashcat
```

### Redes WPA2-Enterprise

```
Mas seguro
Cada usuario tiene sesion diferente
Sniffer no puede descifrar facilmente
```

---

## Relevancia SOC

### Sniffing Defensivo

```
Usos legitimos en SOC:
- Troubleshooting de red
- Analisis de incidentes
- Caza de amenazas
- Verificar que cifrado funciona
- Detectar exfiltracion
```

### Detectar Sniffing Malicioso

```
Indicadores:
- Modo promiscuo en hosts no autorizados
- ARP anomalies
- MAC flooding
- Incremento de trafico broadcast

Herramientas:
- Network TAP (captura sin deteccion)
- IDS con signatures de herramientas
- Monitoreo de switches (port security)
```

### Configurar Captura

```bash
# Capturar en servidor para analisis
tcpdump -i eth0 -w /tmp/capture.pcap &

# Captura rotativa (10 archivos de 100MB)
tcpdump -i eth0 -w capture.pcap -W 10 -C 100

# Solo guardar primeros bytes
tcpdump -i eth0 -s 96 -w capture.pcap
```

### Analizar Capturas

```
Buscar en Wireshark:
- Passwords en texto plano: http.request.method == "POST"
- DNS sospechoso: dns.qry.name contains "evil"
- Beacons C2: frame.len == 60 (tamaño fijo)
- Exfiltracion: tcp.len > 1000 and ip.dst != internal
```

### MITRE ATT&CK

```
T1040 - Network Sniffing
T1557 - Adversary-in-the-Middle
```

---

## Protecciones

```
Tecnologicas:
- Cifrado (HTTPS, TLS, VPN)
- Switches con port security
- DAI (Dynamic ARP Inspection)
- 802.1X

Monitoreo:
- Detectar modo promiscuo
- Alertar cambios de ARP
- Revisar switches por puertos espejo

Arquitectura:
- Segmentacion de red
- VLANs separadas
- Acceso fisico controlado
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre sniffing pasivo y activo?**
2. **Que es el modo promiscuo?**
3. **Que trafico puede ver un sniffer en red con switches?**

