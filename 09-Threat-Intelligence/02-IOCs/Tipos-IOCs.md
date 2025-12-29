---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 4
status: not-started
difficulty: beginner
tags:
  - concepto
  - threat-intelligence
  - iocs
---

# Tipos de IOCs

## Resumen

> [!abstract] En una frase
> Los IOCs (Indicators of Compromise) son artefactos observables que indican intrusion o actividad maliciosa, incluyendo hashes, IPs, dominios, URLs, y patrones de comportamiento.

---

## Que es un IOC

```
IOC = Indicator of Compromise

Evidencia forense de actividad maliciosa:
- Algo que dejo el atacante
- Algo que el atacante uso
- Algo que el atacante modifico

Proposito:
- Detectar compromisos
- Investigar incidentes
- Compartir inteligencia
- Cazar amenazas
```

---

## Categorias de IOCs

### Basados en Red

```
IP Addresses:
- C2 servers
- Scanning sources
- Proxies de atacante
- Ejemplo: 45.33.32.156

Dominios:
- Phishing domains
- C2 domains
- DGA domains
- Ejemplo: evil-payload.com

URLs:
- Payload URLs
- Phishing URLs
- Exploit kit URLs
- Ejemplo: hxxp://evil.com/payload.exe

Puertos:
- Puertos no estandar
- Puertos C2 conocidos
- Ejemplo: TCP/4444 (Meterpreter)
```

### Basados en Host

```
Hashes de Archivos:
- MD5 (legacy, colisiones)
- SHA1 (mejor)
- SHA256 (recomendado)
- Ejemplo: a1b2c3d4e5f6...

Nombres de Archivo:
- Malware conocido
- Archivos sospechosos
- Ejemplo: mimikatz.exe

Rutas de Archivo:
- Ubicaciones de malware
- Persistence locations
- Ejemplo: C:\Users\Public\malware.exe

Registry Keys:
- Persistence
- Configuration
- Ejemplo: HKCU\Software\Microsoft\Windows\CurrentVersion\Run

Mutexes:
- Identifica malware running
- Evita multiples instancias
- Ejemplo: Global\MUTEX_MALWARE_123
```

### Basados en Email

```
Sender Addresses:
- Phishing senders
- Spoofed addresses
- Ejemplo: ceo@ev1l-company.com

Subject Lines:
- Patrones de phishing
- Ejemplo: "Urgent: Invoice #12345"

Attachment Names:
- Documentos maliciosos
- Ejemplo: Invoice.doc

Attachment Hashes:
- Hash del adjunto malicioso
```

### Comportamentales

```
Patrones de Trafico:
- Beacon intervals regulares
- User-Agent anomalos
- Volumenes inusuales

Patrones de Ejecucion:
- Proceso padre/hijo sospechoso
- Lineas de comando
- Secuencias de eventos

Ejemplo:
"Excel spawning PowerShell que conecta a IP externa"
```

---

## Hashes en Detalle

### Tipos

```
MD5 (128 bits):
- 32 caracteres hex
- Rapido pero inseguro
- Ejemplo: d41d8cd98f00b204e9800998ecf8427e

SHA1 (160 bits):
- 40 caracteres hex
- Mejor que MD5
- Ejemplo: da39a3ee5e6b4b0d3255bfef95601890afd80709

SHA256 (256 bits):
- 64 caracteres hex
- Recomendado actual
- Ejemplo: e3b0c44298fc1c149afbf4c8996fb924...

Imphash:
- Hash de import table (PE files)
- Detecta variantes con mismas imports
- Ejemplo: abc123...

SSDEEP:
- Fuzzy hashing
- Detecta archivos similares
- Ejemplo: 96:xyz...
```

### Limitaciones

```
Problemas:
- Cambio minimo = hash diferente
- Packing/obfuscation evade
- Volumen masivo de variantes

Mitigacion:
- Usar fuzzy hashing (ssdeep)
- Usar import hash
- Combinar con otros IOCs
- Deteccion por comportamiento
```

---

## IPs y Dominios

### Tipos de IPs Maliciosas

```
C2 Servers:
- Servidores de comando y control
- Comunicacion del malware

Scanning:
- IPs que escanean
- Reconocimiento

Distribution:
- Distribucion de malware
- Exploit kits

Proxy/Relay:
- Infraestructura intermedia
- TOR exit nodes
```

### Consideraciones

```
Problemas:
- IPs cambian frecuentemente
- IPs compartidas (CDN, cloud)
- Falsos positivos

Contexto importante:
- Cuando fue reportada?
- Aun esta activa?
- Cuantas fuentes la reportan?
- Es IP residencial o datacenter?
```

### DGA (Domain Generation Algorithm)

```
Malware genera dominios automaticamente:
- Miles de dominios posibles
- Solo unos pocos activos
- Dificil de bloquear todos

Ejemplo Emotet DGA:
xyzabc123.com
defghi456.net
jklmno789.org

Deteccion:
- Entropy alta
- Longitud inusual
- TLD sospechoso
- Sin registros historicos
```

---

## IOCs Contextuales

### YARA Rules

```yara
rule Mimikatz_Memory
{
    strings:
        $s1 = "sekurlsa::logonpasswords"
        $s2 = "privilege::debug"
        $s3 = "sekurlsa::"

    condition:
        2 of them
}
```

### Sigma Rules

```yaml
title: Mimikatz Keywords
detection:
  selection:
    CommandLine|contains:
      - 'sekurlsa::'
      - 'kerberos::'
      - 'privilege::debug'
  condition: selection
```

### Snort/Suricata Rules

```
alert tcp any any -> any any (
  msg:"Possible C2 Beacon";
  content:"POST"; http_method;
  content:"/beacon"; http_uri;
  sid:1000001;
)
```

---

## Calidad de IOCs

### Criterios

```
Especificidad:
- Muy especifico = bajo FP, bajo coverage
- Muy generico = alto FP, alto coverage

Temporalidad:
- IOCs tienen vida util
- C2 IPs cambian en dias
- Hashes duran mas

Confianza:
- Fuente confiable?
- Verificado?
- Cuantas fuentes lo reportan?

Contexto:
- Para que campana/malware?
- Cuando fue observado?
- En que fase del ataque?
```

### Scoring

```
Confidence Levels:

High (80-100%):
- Multiples fuentes confirman
- Visto en incidentes reales
- Verificado por analisis

Medium (50-79%):
- Algunas fuentes confirman
- Analisis parcial
- Posibles FPs

Low (0-49%):
- Una sola fuente
- No verificado
- Alto riesgo de FP
```

---

## Preguntas de Repaso

1. **Cuales son las principales categorias de IOCs?**
2. **Por que SHA256 es preferido sobre MD5?**
3. **Que factores determinan la calidad de un IOC?**

