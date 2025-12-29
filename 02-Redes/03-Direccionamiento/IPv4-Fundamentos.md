---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 10
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - ipv4
  - direccionamiento
---

# IPv4 Fundamentos

## Resumen

> [!abstract] En una frase
> IPv4 es el sistema de direccionamiento de 32 bits que identifica cada dispositivo en una red, usando el formato familiar de cuatro numeros separados por puntos (192.168.1.1).

---

## Estructura de IPv4

### Formato

```
   192  .  168  .   1   .   1
    │       │       │       │
    └───────┴───────┴───────┘
          32 bits total
       (4 octetos de 8 bits)
```

### Rango de valores

- Cada octeto: 0-255 (8 bits)
- Total direcciones posibles: 2^32 = ~4.3 billones

---

## Clases de IP (Historico)

| Clase | Rango Primer Octeto | Uso | Rango |
|-------|---------------------|-----|-------|
| A | 1-126 | Grandes redes | 1.0.0.0 - 126.255.255.255 |
| B | 128-191 | Medianas | 128.0.0.0 - 191.255.255.255 |
| C | 192-223 | Pequeñas | 192.0.0.0 - 223.255.255.255 |
| D | 224-239 | Multicast | 224.0.0.0 - 239.255.255.255 |
| E | 240-255 | Reservado | 240.0.0.0 - 255.255.255.255 |

> [!info] Nota
> El sistema de clases ya no se usa. Hoy usamos CIDR (ej: /24)

---

## Direcciones Privadas (RFC 1918)

Rangos reservados para redes internas (NO van a Internet):

| Clase | Rango | CIDR | Uso Comun |
|-------|-------|------|-----------|
| A | 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 | Empresas grandes |
| B | 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 | Medianas |
| C | 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 | Hogares, PyMEs |

> [!warning] Importante para SOC
> Si ves trafico a IPs privadas saliendo a Internet, algo esta mal (NAT deberia traducirlas).

---

## Direcciones Especiales

| Direccion | Uso |
|-----------|-----|
| 127.0.0.1 | Localhost (tu propia maquina) |
| 0.0.0.0 | "Cualquier direccion" |
| 255.255.255.255 | Broadcast global |
| 169.254.x.x | APIPA (sin DHCP) |

---

## Componentes de una IP

```
IP:      192.168.  1  .  100
         └──┬───┘     └──┬──┘
        Network       Host
        Portion       Portion
```

- **Network Portion**: Identifica la red
- **Host Portion**: Identifica el dispositivo en esa red
- **Subnet Mask**: Define donde termina network y empieza host

### Ejemplo con mascara

```
IP:           192.168.1.100
Mascara:      255.255.255.0  (/24)
              └─────┬─────┘  └─┬─┘
              Network=Red    Host=1-254
```

---

## Mascara de Subred Comunes

| CIDR | Mascara | Hosts | Uso |
|------|---------|-------|-----|
| /8 | 255.0.0.0 | 16,777,214 | Clase A |
| /16 | 255.255.0.0 | 65,534 | Clase B |
| /24 | 255.255.255.0 | 254 | Clase C (comun) |
| /30 | 255.255.255.252 | 2 | Enlaces punto a punto |
| /32 | 255.255.255.255 | 1 | Host unico |

---

## Comandos Utiles

```bash
# Linux
ip addr                    # Ver IPs
ip route                   # Ver rutas

# Windows
ipconfig                   # Ver IPs
ipconfig /all              # Detalles completos
route print                # Ver rutas
```

---

## Relevancia SOC

### Que buscar

- **IPs privadas en logs externos**: Posible fuga de configuracion
- **IPs de paises sospechosos**: Geolocalizacion de atacantes
- **IPs en listas negras**: Verificar en AbuseIPDB
- **IPs APIPA (169.254.x.x)**: Problemas de DHCP

### Herramientas

- `whois IP`: Informacion del propietario
- `geoiplookup IP`: Ubicacion geografica
- AbuseIPDB: Reputacion

---

## Preguntas de Repaso

1. **Cuantos bits tiene una direccion IPv4?**
2. **Cual es el rango de IPs privadas clase C?**
3. **Que significa 169.254.x.x en una maquina?**
