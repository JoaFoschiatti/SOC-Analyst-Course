---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 9
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - tcp
  - handshake
---

# Three-Way Handshake

## Resumen

> [!abstract] En una frase
> El Three-Way Handshake es el proceso de 3 pasos (SYN, SYN-ACK, ACK) que TCP usa para establecer una conexion confiable entre cliente y servidor.

---

## El Proceso

```
    Cliente                          Servidor
       │                                │
       │──────── 1. SYN ───────────────►│
       │         (seq=100)              │
       │                                │
       │◄─────── 2. SYN-ACK ────────────│
       │      (seq=300, ack=101)        │
       │                                │
       │──────── 3. ACK ───────────────►│
       │      (seq=101, ack=301)        │
       │                                │
       │◄═══════ CONEXION ═════════════►│
       │        ESTABLECIDA             │
```

### Paso a Paso

| Paso | Flag | Direccion | Significado |
|------|------|-----------|-------------|
| 1 | SYN | Cliente → Servidor | "Quiero conectarme" |
| 2 | SYN-ACK | Servidor → Cliente | "OK, yo tambien quiero" |
| 3 | ACK | Cliente → Servidor | "Perfecto, empezamos" |

---

## Flags TCP

| Flag | Nombre | Proposito |
|------|--------|-----------|
| SYN | Synchronize | Iniciar conexion |
| ACK | Acknowledge | Confirmar recepcion |
| FIN | Finish | Terminar conexion |
| RST | Reset | Abortar conexion |
| PSH | Push | Enviar datos inmediatamente |
| URG | Urgent | Datos urgentes |

---

## Terminar Conexion (Four-Way)

```
    Cliente                          Servidor
       │                                │
       │──────── FIN ──────────────────►│
       │◄─────── ACK ───────────────────│
       │◄─────── FIN ───────────────────│
       │──────── ACK ──────────────────►│
       │                                │
       │        CONEXION CERRADA        │
```

---

## Estados de Conexion

```
CLOSED → SYN_SENT → ESTABLISHED → FIN_WAIT → CLOSED
                         ↑
         SYN_RECEIVED ───┘
```

### Ver estados en sistema

```bash
# Linux
ss -tan state established
netstat -tan | grep ESTABLISHED

# Windows
netstat -an | findstr ESTABLISHED
```

---

## Relevancia SOC

### SYN Flood Attack

```
Atacante envia miles de SYN
         │
         ▼
Servidor responde SYN-ACK
         │
         ▼
Atacante NUNCA envia ACK
         │
         ▼
Servidor agota recursos esperando
         │
         ▼
    DENEGACION DE SERVICIO
```

### Detectar SYN Flood

```
# Wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0

# Muchos SYN desde una IP = sospechoso
```

### Port Scanning

Nmap usa el handshake para detectar puertos:

| Respuesta | Significa |
|-----------|-----------|
| SYN-ACK | Puerto abierto |
| RST | Puerto cerrado |
| Nada | Puerto filtrado |

---

## Filtros Wireshark

```
# Solo SYN (inicio conexion)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# Solo SYN-ACK
tcp.flags.syn == 1 && tcp.flags.ack == 1

# Solo RST (reset/rechazo)
tcp.flags.reset == 1

# Handshake completo
tcp.flags.syn == 1 || (tcp.flags.syn == 1 && tcp.flags.ack == 1)
```

---

## Preguntas de Repaso

1. **Que flags se usan en el three-way handshake?**
2. **Que pasa si el servidor no recibe el tercer ACK?**
3. **Como detectarias un SYN flood en Wireshark?**
