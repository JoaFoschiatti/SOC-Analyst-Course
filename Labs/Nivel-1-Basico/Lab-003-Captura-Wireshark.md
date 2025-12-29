---
created: 2025-01-01
completed:
type: lab
module: 02-Redes
lab_number: 003
status: not-started
difficulty: beginner
time_estimate: 1h
actual_time:
platform: Wireshark
tags:
  - lab
  - hands-on
  - wireshark
  - redes
---

# Lab 003: Primera Captura con Wireshark

## Objetivo

> [!target] Objetivo Principal
> Aprender a usar Wireshark para capturar y analizar trafico de red basico, identificando protocolos comunes.

---

## Prerequisitos

### Conocimientos Requeridos
- [ ] [[02-Redes/01-Modelo-OSI/Modelo-OSI-Overview|Modelo OSI]]
- [ ] [[02-Redes/04-Protocolos/Puertos-Comunes|Puertos Comunes]]

### Herramientas Necesarias
- [ ] Wireshark instalado ([descargar](https://www.wireshark.org))
- [ ] Conexion a internet

### Ambiente
- [ ] Tu computadora (Windows, Linux o macOS)

---

## Instrucciones

### Paso 1: Instalar Wireshark

#### Windows
1. Descarga de wireshark.org
2. Instala incluyendo Npcap (necesario para captura)

#### Linux
```bash
sudo apt install wireshark
sudo usermod -aG wireshark $USER
# Cerrar sesion y volver a entrar
```

#### macOS
```bash
brew install --cask wireshark
```

### Paso 2: Iniciar Captura

1. Abre Wireshark
2. Veras una lista de interfaces de red
3. Selecciona tu interfaz principal (la que tiene trafico)
   - Windows: "Ethernet" o "Wi-Fi"
   - Linux: "eth0" o "wlan0"
4. Haz doble clic para iniciar la captura

### Paso 3: Generar Trafico

Mientras capturas, genera trafico:

1. Abre un navegador
2. Visita `http://example.com` (HTTP, no HTTPS)
3. Haz ping a google.com:
   ```
   ping google.com
   ```
4. Abre una pagina HTTPS como google.com

### Paso 4: Detener y Guardar

1. Clic en el boton rojo de "Stop"
2. Guarda la captura: File > Save As > `mi-primera-captura.pcapng`

### Paso 5: Analizar la Captura

#### Identificar Protocolos

Usa los filtros de display:

```
# Solo HTTP
http

# Solo DNS
dns

# Solo ICMP (ping)
icmp

# Solo TCP
tcp

# Solo de una IP
ip.addr == 8.8.8.8
```

#### Explorar un Paquete HTTP

1. Filtra por `http`
2. Busca un paquete "GET"
3. En el panel inferior, expande:
   - Frame (Capa 2)
   - Ethernet II
   - Internet Protocol (Capa 3)
   - Transmission Control Protocol (Capa 4)
   - Hypertext Transfer Protocol (Capa 7)

### Paso 6: Follow TCP Stream

1. Click derecho en un paquete HTTP
2. Selecciona "Follow > TCP Stream"
3. Veras la conversacion HTTP completa

---

## Preguntas del Lab

### Pregunta 1

**Cuantos paquetes capturaste en total?**

**Mi respuesta:**

### Pregunta 2

**Que IP tiene el servidor de example.com?** (Filtra por `http` y busca en el paquete)

**Mi respuesta:**

### Pregunta 3

**Puedes ver el contenido de una pagina HTTPS en la captura? Por que si o por que no?**

**Mi respuesta:**

### Pregunta 4

**Cual fue el primer servidor DNS que respondio a tu consulta?** (Filtra por `dns`)

**Mi respuesta:**

---

## Hallazgos

### Protocolos Identificados

| Protocolo | Puerto | Cantidad Paquetes |
|-----------|--------|-------------------|
| HTTP | 80 | |
| DNS | 53 | |
| ICMP | - | |
| HTTPS | 443 | |

### Informacion Extraida

| Campo | Valor |
|-------|-------|
| Mi IP local | |
| Gateway (router) | |
| Servidor DNS | |

---

## Filtros Aprendidos

```
http                      # Trafico HTTP
dns                       # Queries DNS
icmp                      # Ping
tcp.port == 80            # Puerto 80
ip.addr == X.X.X.X        # IP especifica
tcp.flags.syn == 1        # Paquetes SYN
```

---

## Notas Importantes

> [!warning] Privacidad
> Nunca captures trafico de redes que no te pertenecen. Es ilegal en la mayoria de jurisdicciones.

> [!tip] HTTPS
> No puedes ver el contenido de trafico HTTPS porque esta cifrado. Solo veras el handshake TLS.

---

## Siguiente Lab

Continua con: [[Lab-004-Analisis-HTTP|Lab 004: Analisis de Trafico HTTP]]
