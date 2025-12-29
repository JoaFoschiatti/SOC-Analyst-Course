---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 8
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - tcp
  - udp
---

# TCP vs UDP

## Resumen

> [!abstract] En una frase
> TCP es confiable pero lento, UDP es rapido pero sin garantias - elegir el correcto depende de si necesitas certeza de entrega o velocidad.

---

## Comparacion

| Caracteristica | TCP | UDP |
|----------------|-----|-----|
| Conexion | Orientado a conexion | Sin conexion |
| Confiabilidad | Garantiza entrega | No garantiza |
| Orden | Mantiene orden | No garantiza orden |
| Velocidad | Mas lento | Mas rapido |
| Header | 20 bytes minimo | 8 bytes |
| Control flujo | Si | No |
| Uso tipico | Web, email, archivos | Streaming, DNS, gaming |

---

## TCP (Transmission Control Protocol)

### Caracteristicas

- **Connection-oriented**: Establece conexion antes de enviar datos
- **Reliable**: Retransmite paquetes perdidos
- **Ordered**: Entrega datos en orden correcto
- **Error checking**: Verifica integridad con checksums

### Cuando usar TCP

```
✓ Navegacion web (HTTP/HTTPS)
✓ Email (SMTP, IMAP, POP3)
✓ Transferencia archivos (FTP)
✓ Acceso remoto (SSH)
✓ Cualquier dato que NO puede perderse
```

### Header TCP

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |       |C|E|U|A|P|R|S|F|                               |
| Offset|  Res  |W|C|R|C|S|S|Y|I|            Window             |
|       |       |R|E|G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

## UDP (User Datagram Protocol)

### Caracteristicas

- **Connectionless**: No establece conexion
- **Unreliable**: No confirma recepcion
- **Fast**: Minimo overhead
- **Simple**: Header pequeño

### Cuando usar UDP

```
✓ DNS queries (rapidez importa)
✓ Streaming video/audio (perder un frame no importa)
✓ Gaming online (latencia critica)
✓ VoIP (voz en tiempo real)
✓ DHCP
```

### Header UDP

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            Length             |           Checksum            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

## Relevancia SOC

### Ataques comunes

| Protocolo | Ataque | Descripcion |
|-----------|--------|-------------|
| TCP | SYN Flood | Inunda con SYN sin completar handshake |
| TCP | Port Scan | Detecta puertos abiertos |
| UDP | DNS Amplification | DDoS usando DNS |
| UDP | UDP Flood | Inunda con paquetes UDP |

### Filtros Wireshark

```
tcp                     # Solo TCP
udp                     # Solo UDP
tcp.port == 80          # TCP puerto 80
udp.port == 53          # DNS (UDP)
tcp.flags.syn == 1      # Paquetes SYN
```

---

## Preguntas de Repaso

1. **Por que usarias UDP para streaming de video?**
2. **Que protocolo usarias para transferir un archivo importante?**
3. **Cual es la diferencia de tamaño entre headers TCP y UDP?**
