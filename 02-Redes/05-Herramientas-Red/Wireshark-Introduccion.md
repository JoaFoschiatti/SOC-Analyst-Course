---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 16
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - wireshark
  - herramienta
---

# Wireshark Introduccion

## Resumen

> [!abstract] En una frase
> Wireshark es el analizador de protocolos de red mas popular del mundo, permitiendo capturar y examinar trafico de red en tiempo real o desde archivos guardados.

---

## Interface de Wireshark

```
┌─────────────────────────────────────────────────────────────┐
│ [Barra de menus]  File  Edit  View  Go  Capture  Analyze   │
├─────────────────────────────────────────────────────────────┤
│ [Barra de filtros]  ┌──────────────────────────┐ [Apply]   │
│                     │ http.request             │            │
│                     └──────────────────────────┘            │
├─────────────────────────────────────────────────────────────┤
│ [Lista de Paquetes]                                         │
│  No.  Time    Source        Dest         Protocol  Info    │
│  1    0.000   192.168.1.1   8.8.8.8      DNS       Query   │
│  2    0.050   8.8.8.8       192.168.1.1  DNS       Response│
├─────────────────────────────────────────────────────────────┤
│ [Detalles del Paquete]                                      │
│  ► Frame 1: 74 bytes                                        │
│  ► Ethernet II                                              │
│  ► Internet Protocol Version 4                              │
│  ► User Datagram Protocol                                   │
│  ► Domain Name System (query)                               │
├─────────────────────────────────────────────────────────────┤
│ [Bytes Hexadecimales]                                       │
│  0000  00 1a 2b 3c 4d 5e 00 11 22 33 44 55 08 00 45 00     │
└─────────────────────────────────────────────────────────────┘
```

---

## Capturar Trafico

### Iniciar Captura

1. Seleccionar interfaz (Ethernet, Wi-Fi)
2. Doble clic o boton de tiburon azul
3. Capturar trafico
4. Boton rojo para detener

### Guardar Captura

- File > Save As
- Formato: `.pcapng` (recomendado) o `.pcap`

---

## Filtros de Display

### Sintaxis Basica

```
# Por protocolo
http
dns
tcp
udp
icmp

# Por IP
ip.addr == 192.168.1.1
ip.src == 192.168.1.1
ip.dst == 8.8.8.8

# Por puerto
tcp.port == 80
tcp.srcport == 443
udp.port == 53

# Combinaciones
ip.addr == 192.168.1.1 && tcp.port == 80
http || dns
!(arp || icmp)
```

### Operadores

| Operador | Significado | Ejemplo |
|----------|-------------|---------|
| == | Igual | ip.addr == 1.1.1.1 |
| != | No igual | tcp.port != 80 |
| > < | Mayor/menor | frame.len > 1000 |
| && | AND | http && ip.src == X |
| \|\| | OR | dns \|\| dhcp |
| ! | NOT | !arp |
| contains | Contiene | http.host contains "evil" |

---

## Filtros Esenciales SOC

```
# Trafico HTTP
http

# Queries DNS
dns

# Solo POST (posible exfiltracion)
http.request.method == "POST"

# Trafico a IP sospechosa
ip.addr == MALICIOUS_IP

# TCP SYN (inicio conexiones)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# Passwords en claro
http contains "password" || ftp contains "PASS"

# Errores
http.response.code >= 400
```

---

## Follow Stream

Para ver una conversacion completa:

1. Click derecho en un paquete
2. Follow > TCP Stream (o UDP, HTTP)
3. Muestra toda la comunicacion en texto

Muy util para:
- Ver HTTP requests/responses completos
- Analizar sesiones
- Extraer archivos

---

## Estadisticas Utiles

### Conversations

Statistics > Conversations

Muestra todas las conexiones entre IPs:
- Bytes transferidos
- Paquetes
- Duracion

### Protocol Hierarchy

Statistics > Protocol Hierarchy

Muestra distribucion de protocolos:
- % de trafico HTTP vs DNS vs otros
- Identificar protocolos inusuales

### Endpoints

Statistics > Endpoints

Lista todos los hosts:
- IPs que mas trafico generan
- Puertos mas usados

---

## Exportar Objetos

File > Export Objects > HTTP

Extrae archivos transferidos:
- Imagenes
- PDFs
- Ejecutables
- HTML

> [!warning] Cuidado
> No ejecutes archivos extraidos de capturas sospechosas.

---

## Colorear Paquetes

View > Coloring Rules

Colores por defecto:
- **Verde claro**: HTTP
- **Azul claro**: TCP
- **Amarillo**: Routing
- **Negro/Rojo**: Errores, problemas

---

## Atajos de Teclado

| Atajo | Funcion |
|-------|---------|
| Ctrl+E | Iniciar/detener captura |
| Ctrl+F | Buscar |
| Ctrl+G | Ir a paquete |
| Ctrl+M | Marcar paquete |
| Ctrl+Shift+E | Exportar paquetes |

---

## Relevancia SOC

### Casos de Uso

1. **Analisis de malware**: Ver C2 traffic
2. **Investigacion de incidentes**: Que paso exactamente
3. **Deteccion de exfiltracion**: Datos saliendo
4. **Analisis de phishing**: Conexiones al sitio malicioso

### Tips

```
✓ Filtra temprano para no abrumarte
✓ Usa Follow Stream para ver conversaciones
✓ Busca patrones anomalos
✓ Guarda capturas para evidencia
```

---

## Preguntas de Repaso

1. **Que filtro usarias para ver solo trafico HTTP?**
2. **Como extraerias un archivo descargado de una captura?**
3. **Como verias toda la conversacion HTTP entre cliente y servidor?**
