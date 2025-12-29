---
created: 2025-01-01
type: lesson
module: 05-Tipos-Ataques
lesson: 7
status: not-started
difficulty: beginner
tags:
  - concepto
  - ataques
  - arp
  - network
---

# ARP Spoofing / Poisoning

## Resumen

> [!abstract] En una frase
> ARP Spoofing es un ataque donde el atacante envia respuestas ARP falsas para asociar su MAC con la IP de otro host, redirigiendo trafico a traves de su maquina.

---

## Fundamentos de ARP

### Que es ARP?

```
ARP = Address Resolution Protocol
Traduce IP → MAC address

Problema que resuelve:
- Ethernet usa direcciones MAC
- IP usa direcciones IP
- Necesita mapear una a otra
```

### Funcionamiento Normal

```
1. PC1 quiere comunicar con 192.168.1.1
2. PC1 no conoce MAC de 192.168.1.1
3. PC1 broadcast: "Quien tiene 192.168.1.1?"
4. Router responde: "Yo, mi MAC es AA:BB:CC:DD:EE:FF"
5. PC1 guarda en cache ARP
6. PC1 envia paquete a esa MAC

Tabla ARP:
IP              MAC
192.168.1.1     AA:BB:CC:DD:EE:FF
192.168.1.100   11:22:33:44:55:66
```

### Debilidad de ARP

```
✗ Sin autenticacion
✗ Acepta respuestas no solicitadas
✗ Cualquiera puede enviar ARP replies
✗ Cache se actualiza automaticamente
```

---

## El Ataque

### Proceso

```
Red normal:
[Victima] ←───────→ [Router] ←───→ Internet
   ↑                    ↑
   │    [Atacante]      │
   └────────────────────┘

1. Atacante envia ARP a Victima:
   "192.168.1.1 (Router) tiene MAC de Atacante"

2. Atacante envia ARP a Router:
   "192.168.1.100 (Victima) tiene MAC de Atacante"

3. Trafico fluye:
   Victima → Atacante → Router → Internet
   Internet → Router → Atacante → Victima

Atacante ahora es MITM
```

### Comandos de Ataque

```bash
# Solo para entendimiento defensivo

# Habilitar forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

# Enviar ARPs falsos (arpspoof)
arpspoof -i eth0 -t 192.168.1.100 192.168.1.1
# Dice a victima que router tiene nuestra MAC

arpspoof -i eth0 -t 192.168.1.1 192.168.1.100
# Dice a router que victima tiene nuestra MAC
```

---

## Usos Maliciosos

```
Una vez en posicion MITM:

1. Sniffing
   - Capturar credenciales
   - Ver trafico HTTP

2. Session Hijacking
   - Robar cookies
   - Tomar sesiones activas

3. SSL Stripping
   - Degradar HTTPS a HTTP
   - Presentar certificados falsos

4. DNS Spoofing
   - Redirigir a sitios falsos

5. Injection
   - Modificar trafico en transito
   - Inyectar malware en descargas
```

---

## Deteccion

### Monitoreo de ARP

```bash
# Linux - ver tabla ARP
arp -a
ip neigh

# Detectar duplicados (misma MAC para IPs diferentes)
arp -a | awk '{print $4}' | sort | uniq -d

# Monitoreo continuo
watch -n 1 'arp -a'
```

### Herramientas de Deteccion

```
arpwatch:
- Monitorea cambios de ARP
- Alerta en flip-flops (cambios frecuentes)
- Detecta nuevos hosts

# Instalar
apt install arpwatch

# Ejecutar
arpwatch -i eth0

# Ver logs
tail -f /var/log/syslog | grep arpwatch
```

### IDS/IPS

```
Snort rules:
alert arp any any -> any any (msg:"ARP Spoofing Detected";
  arp.opcode == 2; threshold: type threshold, track by_src,
  count 30, seconds 1; sid:1000001;)
```

### Indicadores

```
✓ Misma MAC para multiples IPs
✓ MAC del gateway cambio
✓ Cambios frecuentes de ARP
✓ Multiples gratuitous ARP
✓ ARP floods
```

---

## Prevencion

### En Switches (Enterprise)

```
Dynamic ARP Inspection (DAI):
- Valida ARP contra DHCP snooping
- Solo ARPs validos pasan

Port Security:
- Limita MACs por puerto
- Previene MAC flooding

802.1X:
- Autenticacion de dispositivos
- Solo autorizados en red
```

### En Hosts

```
ARP estatico (no escala):
arp -s 192.168.1.1 AA:BB:CC:DD:EE:FF

Software de deteccion:
- XArp (Windows)
- ArpON (Linux)
```

### En Red

```
Segmentacion:
- VLANs separadas
- Limita alcance del ataque

Private VLANs:
- Hosts no pueden verse entre si
- Solo a través de router

VPN/Cifrado:
- Trafico cifrado
- MITM ve paquetes pero no contenido
```

---

## Relevancia SOC

### Alertas

```
Configurar alertas para:
- DAI violations en switches
- arpwatch: flip flop, new station
- IDS signatures de herramientas
- Cambios de MAC del gateway
```

### Investigacion

```
1. Identificar posible atacante
   - Que MAC esta suplantando?
   - De que puerto de switch viene?

2. Correlacionar con otros eventos
   - Intentos de login despues?
   - Trafico sospechoso?

3. Contener
   - Deshabilitar puerto de switch
   - Aislar segmento

4. Verificar daño
   - Credenciales comprometidas?
   - Datos exfiltrados?
```

### MITRE ATT&CK

```
T1557.002 - ARP Cache Poisoning

Usado para:
- Credential Access (T1557)
- Collection (sniffing)
```

### Playbook

```
1. Alerta de ARP anomaly recibida

2. Verificar legitimidad
   - Es un cambio autorizado?
   - Nuevo equipo en red?

3. Si no autorizado:
   a. Identificar puerto de origen
   b. Deshabilitar puerto
   c. Preservar logs
   d. Notificar equipo de red

4. Investigar impacto
   - Que trafico fue interceptado?
   - Cuanto tiempo activo?

5. Remediar
   - Cambiar passwords afectados
   - Notificar usuarios

6. Documentar
```

---

## Preguntas de Repaso

1. **Por que ARP es vulnerable a spoofing?**
2. **Como detectas ARP spoofing en tu red?**
3. **Que es Dynamic ARP Inspection?**

