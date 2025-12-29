---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 13
status: not-started
difficulty: beginner
tags:
  - herramienta
  - urlscan
  - osint
  - phishing
---

# URLScan.io

## Resumen

> [!abstract] En una frase
> URLScan.io es un servicio gratuito para analizar URLs sospechosas de forma segura, capturando screenshots, requests, y comportamiento sin riesgo.

---

## Que es URLScan

```
Sandbox para URLs:
- Visita URL de forma segura
- Captura screenshot
- Registra requests HTTP
- Muestra DOM/HTML
- Identifica tecnologias
- Detecta phishing/malware

URL: urlscan.io
```

---

## Como Usar

### Escanear URL

```
1. Ir a urlscan.io
2. Pegar URL sospechosa
3. Seleccionar visibilidad:
   - Public: Visible para todos
   - Unlisted: Solo con link
   - Private: Solo tu (requiere cuenta)
4. Scan!
5. Esperar resultado
```

### Visibilidades

```
Public:
- Contribuye a comunidad
- Otros pueden ver
- Aparece en busquedas

Unlisted:
- No aparece en busquedas
- Accesible con URL directa
- Para IOCs sensibles

Private:
- Solo tu cuenta
- Requiere login
- Para investigaciones confidenciales
```

---

## Interpretar Resultados

### Summary

```
- Screenshot de la pagina
- Verdict (Malicious/Suspicious/Benign)
- URL final (despues de redirects)
- IPs contactadas
- Dominios contactados
- Tecnologias detectadas
```

### HTTP Transactions

```
Lista de requests:
- Request URL
- Method (GET/POST)
- Response code
- Content type
- Size

Util para:
- Ver payloads descargados
- Identificar redirects
- Encontrar recursos externos
```

### DOM

```
HTML de la pagina:
- Contenido renderizado
- Scripts cargados
- Forms (login, credentials)

Buscar:
- Input fields sospechosos
- JavaScript ofuscado
- Logos robados
```

### Links

```
Todos los links en la pagina:
- Internos
- Externos
- Recursos

Identificar:
- Destinos sospechosos
- Paginas relacionadas
```

### Certificates

```
Info de SSL/TLS:
- Issuer
- Subject
- Validity
- Fingerprint

Detectar:
- Certificados self-signed
- Let's Encrypt nuevos
- Mismatch de dominio
```

---

## Busqueda

```
Buscar scans previos:

domain:example.com       Por dominio
ip:"1.2.3.4"            Por IP
server:"nginx"          Por server header
page.domain:example.com Por dominio en pagina
filename:"malware.exe"  Por archivo descargado
hash:SHA256             Por hash de archivo
```

---

## API

```python
import requests

# Escanear URL
url = "https://urlscan.io/api/v1/scan/"
headers = {"API-Key": "YOUR_API_KEY"}
data = {"url": "http://suspicious.com", "visibility": "public"}

response = requests.post(url, headers=headers, json=data)
result = response.json()
scan_id = result['uuid']

# Obtener resultado (esperar unos segundos)
import time
time.sleep(10)

result_url = f"https://urlscan.io/api/v1/result/{scan_id}/"
result = requests.get(result_url).json()
print(result)
```

---

## Casos de Uso SOC

### Analizar Email Phishing

```
1. Usuario reporta email sospechoso
2. Extraer URLs del email
3. Escanear cada URL en urlscan
4. Revisar:
   - Screenshot (pagina de login falso?)
   - Dominio real vs mostrado
   - Certificado SSL
   - Contenido del DOM
```

### Verificar Link Antes de Click

```
1. Copiar URL sospechosa
2. Escanear en urlscan
3. Ver resultado sin visitar
4. Determinar si es seguro
```

### Investigar Dominio Malicioso

```
1. Buscar: domain:evil.com
2. Ver scans previos
3. Identificar:
   - Campanas relacionadas
   - Variaciones del ataque
   - Timeline de actividad
```

---

## Indicadores de Phishing

```
En urlscan buscar:

Screenshot:
- Logo de empresa conocida
- Pagina de login
- Urgencia ("Tu cuenta sera suspendida")

Dominio:
- Typosquatting (micros0ft.com)
- Dominio recien registrado
- Subdominios sospechosos

Certificado:
- Let's Encrypt muy reciente
- No match con dominio

Contenido:
- Forms pidiendo credenciales
- JavaScript ofuscado
- Redirects multiples
```

---

## Alternativas

```
Hybrid Analysis:
- Mas enfocado en archivos
- Sandbox completo

Any.Run:
- Interactivo
- Malware analysis

VirusTotal:
- URL scanning
- Menos detalles que urlscan
```

---

## Tips

```
Mejores practicas:
□ Usar unlisted para IOCs internos
□ Verificar redirects
□ Revisar todos los requests
□ Guardar evidencia (screenshot)

Automatizacion:
□ API para bulk scanning
□ Integrar con SOAR
□ Alertas de nuevos scans
```

---

## Preguntas de Repaso

1. **Que visibilidad usas para IOCs sensibles?**
2. **Donde ves los archivos descargados por la URL?**
3. **Como buscas scans previos de un dominio?**
