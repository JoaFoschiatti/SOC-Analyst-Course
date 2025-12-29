---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 4
status: not-started
difficulty: beginner
tags:
  - herramienta
  - networkminer
  - forensics
  - pcap
---

# NetworkMiner

## Resumen

> [!abstract] En una frase
> NetworkMiner es una herramienta de analisis forense de red que extrae automaticamente archivos, imagenes, credenciales y metadata de capturas PCAP.

---

## Que es NetworkMiner

```
Herramienta forense pasiva:
- Analiza PCAPs
- Extrae archivos automaticamente
- Identifica hosts
- Extrae credenciales
- Reconstruye sesiones

Diferencia con Wireshark:
- Wireshark: Ver paquetes
- NetworkMiner: Ver contenido extraido

Versiones:
- Free: Funcionalidad basica
- Professional: Mas features
```

---

## Instalacion

```
Windows:
- Descargar de netresec.com
- Extraer ZIP
- Ejecutar NetworkMiner.exe

Linux:
- Requiere Mono
sudo apt install mono-complete
mono NetworkMiner.exe
```

---

## Interface

```
┌─────────────────────────────────────────────────────────────┐
│  Hosts │ Files │ Images │ Messages │ Credentials │ ...     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Lista de items extraidos segun tab seleccionado            │
│                                                              │
│                                                              │
├─────────────────────────────────────────────────────────────┤
│  Details Panel                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Tabs Principales

### Hosts

```
Lista de todos los hosts detectados:
- IP address
- MAC address
- Hostname (si resuelve)
- OS fingerprint
- Open ports detectados
- Trafico enviado/recibido

Uso:
- Identificar hosts en captura
- Ver que hizo cada host
- Detectar hosts sospechosos
```

### Files

```
Archivos extraidos de la captura:
- Nombre de archivo
- Tamano
- Source/Destination
- Protocolo
- Timestamp

Click derecho:
- Open file
- Open folder
- Calculate hash
- Submit to VirusTotal
```

### Images

```
Imagenes extraidas:
- JPG, PNG, GIF, etc
- Preview integrado
- Source URL

Util para:
- Ver que imagenes descargo
- Detectar contenido inapropiado
- Screenshots de exfiltracion
```

### Messages

```
Emails y mensajes extraidos:
- SMTP messages
- Chat messages
- Email headers
- Attachments
```

### Credentials

```
Credenciales capturadas:
- HTTP Basic auth
- Form submissions
- FTP logins
- Email credentials

⚠️ Solo texto plano
   HTTPS no muestra contenido
```

### Sessions

```
Sesiones TCP/UDP:
- Source/Dest
- Bytes transferidos
- Timeline
```

### DNS

```
Queries DNS:
- Domain consultado
- Respuesta
- Timestamp

Util para:
- Ver dominios consultados
- Detectar C2
- DGA detection
```

---

## Workflow de Analisis

```
1. CARGAR PCAP
   File → Open → Seleccionar .pcap

2. ESPERAR PARSEO
   Puede tomar tiempo en capturas grandes

3. REVISAR HOSTS
   - Cuantos hosts?
   - Cuales son internos/externos?
   - Alguno sospechoso?

4. REVISAR FILES
   - Que archivos se descargaron?
   - Executables?
   - Documentos?

5. REVISAR CREDENTIALS
   - Credenciales en texto plano?
   - Logins capturados?

6. REVISAR DNS
   - Dominios consultados
   - C2 potencial?

7. EXTRAER IOCs
   - IPs, dominios, hashes
   - Archivos para analisis
```

---

## Caso de Uso: Malware PCAP

```
1. Cargar PCAP de maquina infectada

2. Tab Hosts:
   - Identificar IP del host infectado
   - Ver a que IPs se conecto

3. Tab Files:
   - Ver ejecutables descargados
   - Extraer para analisis
   - Calcular hashes
   - Verificar en VT

4. Tab DNS:
   - Ver dominios C2
   - Identificar DGA

5. Tab Images:
   - Capturas de pantalla exfiltradas?

6. Documentar IOCs:
   - IPs destino
   - Dominios
   - Hashes de archivos
```

---

## Caso de Uso: Investigacion Usuario

```
1. Cargar PCAP de trafico sospechoso

2. Tab Hosts:
   - Identificar host del usuario

3. Tab Files:
   - Que descargo?
   - Tipos de archivo

4. Tab Images:
   - Contenido visual

5. Tab Credentials:
   - Logins capturados

6. Tab Messages:
   - Comunicaciones
```

---

## Extraccion de Archivos

```
Los archivos se guardan en:
/AssembledFiles/

Estructura:
/SourceIP/Protocol/Filename

Ejemplo:
/192.168.1.100/HTTP/malware.exe
/10.0.0.1/FTP/document.pdf
```

---

## Integracion VirusTotal

```
1. Obtener API key de VT
2. Tools → Settings → VirusTotal API Key
3. Click derecho en archivo → Submit to VirusTotal
4. Ver resultados
```

---

## Limitaciones

```
- No descifra HTTPS
- Capturas muy grandes = lento
- Free version limitada
- Solo analisis pasivo

Para HTTPS:
- Necesitas private key
- O SSLKEYLOGFILE
- O usar proxy de intercepcion
```

---

## Comparacion

```
┌───────────────┬────────────────────────────────────┐
│ NetworkMiner  │ Wireshark                          │
├───────────────┼────────────────────────────────────┤
│ Forense       │ Analisis detallado                 │
│ Extraccion    │ Ver paquetes                       │
│ Automatico    │ Manual                             │
│ GUI simple    │ GUI compleja                       │
│ Solo offline  │ Online y offline                   │
└───────────────┴────────────────────────────────────┘

Usarlos juntos:
NetworkMiner para overview y extraccion
Wireshark para analisis profundo
```

---

## Preguntas de Repaso

1. **Para que sirve NetworkMiner vs Wireshark?**
2. **Donde se guardan los archivos extraidos?**
3. **Que tab usas para ver dominios C2?**
