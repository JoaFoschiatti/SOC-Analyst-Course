---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 11
status: not-started
difficulty: intermediate
tags:
  - concepto
  - redes
  - subnetting
  - cidr
---

# Subnetting

## Resumen

> [!abstract] En una frase
> Subnetting es dividir una red grande en redes mas pequeñas para mejorar organizacion, seguridad y eficiencia del uso de IPs.

---

## Conceptos Clave

### CIDR Notation

```
192.168.1.0/24
            └── Numero de bits para la red (network bits)
```

| /24 significa:
- 24 bits para red
- 8 bits para hosts (32-24=8)
- 2^8 - 2 = 254 hosts usables

### Formula de Hosts

```
Hosts usables = 2^(32-CIDR) - 2

Ejemplo /24:
2^(32-24) - 2 = 2^8 - 2 = 256 - 2 = 254 hosts
```

> [!info] Por que -2?
> Se restan la direccion de red (primera) y broadcast (ultima).

---

## Tabla de Referencia Rapida

| CIDR | Mascara | Hosts | Redes desde /24 |
|------|---------|-------|-----------------|
| /24 | 255.255.255.0 | 254 | 1 |
| /25 | 255.255.255.128 | 126 | 2 |
| /26 | 255.255.255.192 | 62 | 4 |
| /27 | 255.255.255.224 | 30 | 8 |
| /28 | 255.255.255.240 | 14 | 16 |
| /29 | 255.255.255.248 | 6 | 32 |
| /30 | 255.255.255.252 | 2 | 64 |

### Potencias de 2 (Memorizar)

```
2^1 = 2      2^5 = 32     2^9 = 512
2^2 = 4      2^6 = 64     2^10 = 1024
2^3 = 8      2^7 = 128
2^4 = 16     2^8 = 256
```

---

## Ejemplo Practico

### Dividir 192.168.1.0/24 en 4 subredes

**Paso 1**: Necesitamos 4 subredes, entonces prestamos 2 bits (2^2 = 4)

**Paso 2**: Nueva mascara = /24 + 2 = /26

**Paso 3**: Cada subred tiene 2^6 - 2 = 62 hosts

**Resultado**:

| Subred | Rango | Broadcast | Hosts Usables |
|--------|-------|-----------|---------------|
| 192.168.1.0/26 | .1 - .62 | .63 | 62 |
| 192.168.1.64/26 | .65 - .126 | .127 | 62 |
| 192.168.1.128/26 | .129 - .190 | .191 | 62 |
| 192.168.1.192/26 | .193 - .254 | .255 | 62 |

---

## Calcular Subred de una IP

### Ejemplo: 192.168.1.100/26

**Paso 1**: Mascara /26 = 255.255.255.192

**Paso 2**: Ultimo octeto en binario:
- 100 = 01100100
- 192 = 11000000 (mascara)
- AND = 01000000 = 64

**Paso 3**: Subred = 192.168.1.64/26

```
Direccion de red: 192.168.1.64
Primer host:      192.168.1.65
Ultimo host:      192.168.1.126
Broadcast:        192.168.1.127
```

---

## Metodo Rapido

### "Saltos Magicos"

Para /26, el "salto" es 64 (256 - 192 = 64)

```
Subredes: 0, 64, 128, 192
```

Para cualquier mascara:
```
Salto = 256 - ultimo octeto de mascara
```

| CIDR | Mascara | Salto |
|------|---------|-------|
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |

---

## Relevancia SOC

### Por que importa

- **Segmentacion de red**: Aislar departamentos, servidores
- **Logs de firewall**: Entender que trafico es interno vs externo
- **Investigacion**: Determinar si una IP pertenece a tu red

### Ejemplo de analisis

```
Alerta: Conexion sospechosa desde 192.168.1.100 a 10.0.0.50

Pregunta: Estan en la misma red?

Red 1: 192.168.1.0/24
Red 2: 10.0.0.0/8

Respuesta: NO, son redes diferentes.
Esto deberia pasar por un firewall.
```

---

## Herramientas

### Calculadoras Online

- ipcalc.net
- subnet-calculator.com

### Comandos

```bash
# Linux
ipcalc 192.168.1.100/26

# Output:
# Network:   192.168.1.64/26
# Broadcast: 192.168.1.127
# HostMin:   192.168.1.65
# HostMax:   192.168.1.126
# Hosts:     62
```

---

## Preguntas de Repaso

1. **Cuantos hosts usables hay en una red /27?**
2. **A que subred pertenece 10.0.0.200/25?**
3. **Cual es el broadcast de 192.168.5.0/26?**
