---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 14
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - dhcp
---

# DHCP (Dynamic Host Configuration Protocol)

## Resumen

> [!abstract] En una frase
> DHCP asigna automaticamente direcciones IP y configuracion de red a los dispositivos, eliminando la necesidad de configuracion manual.

---

## Proceso DORA

```
    Cliente                          Servidor DHCP
       │                                   │
       │──── 1. DISCOVER (broadcast) ─────►│
       │     "Hay algun servidor DHCP?"    │
       │                                   │
       │◄─── 2. OFFER ─────────────────────│
       │     "Te ofrezco 192.168.1.100"    │
       │                                   │
       │──── 3. REQUEST (broadcast) ──────►│
       │     "Acepto 192.168.1.100"        │
       │                                   │
       │◄─── 4. ACK ───────────────────────│
       │     "Confirmado, es tuya"         │
       │                                   │
```

| Paso | Nombre | Tipo | Descripcion |
|------|--------|------|-------------|
| D | Discover | Broadcast | Cliente busca servidor |
| O | Offer | Unicast | Servidor ofrece IP |
| R | Request | Broadcast | Cliente acepta |
| A | Acknowledge | Unicast | Servidor confirma |

---

## Informacion que Proporciona DHCP

| Parametro | Descripcion |
|-----------|-------------|
| IP Address | Direccion IP del cliente |
| Subnet Mask | Mascara de subred |
| Default Gateway | Router para salir de la red |
| DNS Servers | Servidores DNS |
| Lease Time | Tiempo de validez de la IP |
| Domain Name | Nombre del dominio |

---

## Puertos

- **Servidor**: UDP 67
- **Cliente**: UDP 68

---

## Lease Time

```
Cliente recibe IP con lease de 24 horas
            │
            ▼
    Usa IP normalmente
            │
    Al 50% del tiempo (12h)
            │
            ▼
    Intenta renovar (DHCP Request)
            │
   ┌────────┴────────┐
   │                 │
  Exito           Fallo
   │                 │
Renueva lease    Al 87.5% intenta
   │             con cualquier servidor
   │                 │
   └─────────────────┘
```

---

## Comandos

### Windows

```powershell
# Ver configuracion DHCP
ipconfig /all

# Liberar IP
ipconfig /release

# Obtener nueva IP
ipconfig /renew
```

### Linux

```bash
# Ver lease actual
cat /var/lib/dhcp/dhclient.leases

# Liberar y renovar
sudo dhclient -r
sudo dhclient
```

---

## Relevancia SOC

### DHCP Starvation Attack

```
Atacante envia miles de DISCOVER
          │
          ▼
Servidor agota pool de IPs
          │
          ▼
Clientes legitimos no obtienen IP
          │
          ▼
    DENEGACION DE SERVICIO
```

### Rogue DHCP Server

```
Atacante instala servidor DHCP malicioso
          │
          ▼
Ofrece su IP como gateway
          │
          ▼
Todo el trafico pasa por el atacante
          │
          ▼
    MAN IN THE MIDDLE
```

### Que Monitorear

```
✓ Multiples DISCOVER desde misma MAC (starvation)
✓ OFFER desde IPs no autorizadas (rogue server)
✓ Cambios en gateway o DNS asignados
✓ IPs APIPA (169.254.x.x) - DHCP no funciona
```

---

## Filtros Wireshark

```
# Todo DHCP
dhcp

# Solo Discover
dhcp.option.dhcp == 1

# Solo Offer
dhcp.option.dhcp == 2

# Solo Request
dhcp.option.dhcp == 3

# Solo ACK
dhcp.option.dhcp == 5
```

---

## Preguntas de Repaso

1. **Que significa DORA?**
2. **Que pasa cuando el lease expira?**
3. **Como detectarias un rogue DHCP server?**
