---
created: 2025-01-01
type: lesson
module: 05-Tipos-Ataques
lesson: 4
status: not-started
difficulty: beginner
tags:
  - concepto
  - ataques
  - mitm
  - network
---

# Man-in-the-Middle (MITM)

## Resumen

> [!abstract] En una frase
> MITM es un ataque donde el atacante se posiciona entre dos partes que se comunican, pudiendo interceptar, leer y modificar el trafico sin que las victimas lo sepan.

---

## Concepto

```
Comunicacion Normal:
[Alice] ←─────────────────────────→ [Bob]

Comunicacion con MITM:
[Alice] ←────→ [Atacante] ←────→ [Bob]
                    ↑
              Intercepta, lee,
              modifica trafico
```

---

## Tipos de MITM

### ARP Spoofing/Poisoning

```
Red Local:
1. Atacante envia ARP replies falsas
2. "La IP del gateway soy yo"
3. Victima envia trafico al atacante
4. Atacante reenvia al gateway real

Resultado: Todo el trafico pasa por atacante
```

### DNS Spoofing

```
1. Victima pregunta: "¿IP de banco.com?"
2. Atacante responde: "Es 192.168.1.100" (su servidor)
3. Victima conecta a servidor falso
4. Atacante roba credenciales
```

### HTTPS Interception (SSL Stripping)

```
1. Cliente pide http://banco.com
2. Servidor redirige a https://banco.com
3. Atacante intercepta redirect
4. Muestra HTTP a victima, HTTPS al servidor

Victima ←HTTP→ Atacante ←HTTPS→ Servidor
```

### WiFi MITM (Evil Twin)

```
1. Atacante crea AP con mismo nombre que legitimo
2. "CoffeeShop_WiFi" (falso)
3. Victimas se conectan
4. Todo trafico pasa por atacante
```

### BGP Hijacking

```
A nivel de Internet:
1. Atacante anuncia rutas BGP falsas
2. Trafico para ciertas IPs pasa por atacante
3. Escala: paises, ISPs

Ejemplo: China Telecom redirigiendo trafico
```

---

## Herramientas de Ataque

> [!warning] Solo para entendimiento defensivo
> Conocer las herramientas ayuda a detectar su uso.

```
ARP Spoofing:
- arpspoof (dsniff)
- ettercap
- bettercap

SSL Stripping:
- sslstrip
- mitmproxy
- bettercap

WiFi:
- hostapd (evil twin)
- airbase-ng
- WiFi Pineapple
```

---

## Deteccion

### A Nivel de Red

```
# Detectar ARP duplicados
arp -a | sort | uniq -d

# IDS signatures para ARP spoofing
alert arp any any -> any any (msg:"ARP Spoof"; ...)

# Monitorear cambios de MAC
Tabla ARP cambia frecuentemente = sospechoso
```

### A Nivel de Host

```
# Tabla ARP con multiples IPs para misma MAC
arp -a
# 192.168.1.1   aa:bb:cc:dd:ee:ff
# 192.168.1.100 aa:bb:cc:dd:ee:ff ← Mismo MAC!

# Alertas de certificados invalidos
# El navegador avisa si cert no es valido
```

### A Nivel de Aplicacion

```
Indicadores:
✓ Certificado invalido/self-signed inesperado
✓ HTTP donde deberia ser HTTPS
✓ Latencia aumentada
✓ Errores de conexion intermitentes
```

---

## Protecciones

### Contra ARP Spoofing

```
1. ARP estatico (no escala)
   arp -s 192.168.1.1 aa:bb:cc:dd:ee:ff

2. Dynamic ARP Inspection (DAI) en switches
   Valida ARP contra DHCP snooping

3. 802.1X (autenticacion de puerto)
   Solo dispositivos autorizados

4. Segmentacion de red
   Limita alcance del ataque
```

### Contra SSL Stripping

```
1. HSTS (HTTP Strict Transport Security)
   Navegador recuerda que sitio es solo HTTPS

2. HSTS Preload
   Sitio incluido en lista del navegador

3. Certificate pinning
   App solo acepta certificados especificos

4. Educacion
   Verificar HTTPS antes de ingresar datos
```

### Contra Evil Twin

```
1. VPN en redes publicas
2. Verificar red antes de conectar
3. 802.1X en redes enterprise
4. WIDS/WIPS (deteccion de rogues)
```

### Cifrado End-to-End

```
Si hay E2E encryption:
- MITM ve trafico cifrado
- No puede leer contenido
- Puede detectar conexion pero no contenido

Ejemplos: Signal, WhatsApp (parcial)
```

---

## Relevancia SOC

### Detectar MITM en la Red

```
Alertas utiles:
- Cambios frecuentes de ARP
- Multiples MACs para misma IP
- ARP floods
- Certificados invalidos reportados
- WIDS: AP no autorizado detectado

Logs a revisar:
- Switch: DAI violations
- Firewall: conexiones a CAs inusuales
- Proxy: errores de certificado
- WLAN controller: rogue APs
```

### Investigar Sospecha de MITM

```
1. Capturar trafico
   tcpdump, wireshark

2. Verificar tablas ARP
   Comparar con baseline conocido

3. Verificar certificados
   Ver cadena de confianza

4. Revisar DNS
   Respuestas correctas?

5. Escanear red
   Detectar dispositivos no autorizados
```

### MITRE ATT&CK

```
T1557 - Adversary-in-the-Middle
  T1557.001 - LLMNR/NBT-NS Poisoning
  T1557.002 - ARP Cache Poisoning
  T1557.003 - DHCP Spoofing

T1040 - Network Sniffing
```

---

## Ejemplo de Ataque

```
Escenario: Cafeteria con WiFi abierto

1. Atacante configura laptop como AP
   SSID: "CoffeeShop_Free_WiFi"

2. Victima conecta (señal mas fuerte)

3. Atacante corre mitmproxy
   - Intercepta HTTP
   - Intenta SSL strip

4. Victima va a email.com
   - Atacante presenta HTTP
   - Captura credenciales

5. Atacante tiene acceso al email

Defensa de victima:
- VPN hubiera cifrado todo
- Verificar HTTPS hubiera alertado
```

---

## Preguntas de Repaso

1. **Como funciona ARP spoofing?**
2. **Que es SSL stripping y como protegerse?**
3. **Como detectas un MITM en tu red?**

