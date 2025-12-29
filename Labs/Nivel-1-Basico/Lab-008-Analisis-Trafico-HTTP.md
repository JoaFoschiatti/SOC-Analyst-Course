---
created: 2025-01-01
type: lab
level: 1
lab-number: 8
estimated-time: 45min
status: not-started
tags:
  - lab
  - wireshark
  - http
  - trafico
---

# Lab 008: Analisis de Trafico HTTP

## Objetivo

Capturar y analizar trafico HTTP para entender el protocolo y detectar actividad sospechosa.

---

## Prerequisitos

- Wireshark instalado
- Navegador web
- Sitio HTTP para pruebas (no HTTPS)

---

## Parte 1: Captura de Trafico HTTP

### Ejercicio 1.1: Iniciar captura

```
1. Abrir Wireshark
2. Seleccionar interfaz de red activa
3. Aplicar filtro de captura: port 80
4. Iniciar captura (boton azul)
```

### Ejercicio 1.2: Generar trafico

```
1. Abrir navegador
2. Visitar: http://httpbin.org
3. Navegar algunas paginas
4. Detener captura en Wireshark
```

---

## Parte 2: Filtros de Display

### Ejercicio 2.1: Filtros basicos HTTP

```
# Solo trafico HTTP
http

# Solo requests
http.request

# Solo responses
http.response

# Metodo especifico
http.request.method == "GET"
http.request.method == "POST"

# Codigo de respuesta
http.response.code == 200
http.response.code == 404
http.response.code >= 400
```

### Ejercicio 2.2: Filtros avanzados

```
# Host especifico
http.host == "httpbin.org"
http.host contains "httpbin"

# URI especifica
http.request.uri contains "/get"

# User-Agent
http.user_agent contains "Mozilla"

# Combinados
http.request && http.host == "httpbin.org"
```

### Tarea

1. Filtra solo requests GET
2. Encuentra requests a /get
3. Busca respuestas 200

---

## Parte 3: Analizar HTTP Request

### Ejercicio 3.1: Estructura del Request

```
Selecciona un paquete HTTP request:

GET /get HTTP/1.1
Host: httpbin.org
User-Agent: Mozilla/5.0 ...
Accept: text/html,application/xhtml+xml
Accept-Language: en-US,en
Accept-Encoding: gzip, deflate
Connection: keep-alive
```

### Componentes a identificar

```
1. Metodo: GET, POST, PUT, DELETE
2. URI: /path/to/resource
3. Version: HTTP/1.1
4. Headers:
   - Host: destino
   - User-Agent: navegador/cliente
   - Accept: tipos aceptados
   - Cookie: sesion/auth
   - Referer: pagina origen
```

### Tarea

1. Encuentra 3 requests diferentes
2. Documenta el metodo y URI de cada uno
3. Identifica el User-Agent

---

## Parte 4: Analizar HTTP Response

### Ejercicio 4.1: Estructura del Response

```
Selecciona un paquete HTTP response:

HTTP/1.1 200 OK
Date: Mon, 01 Jan 2024 10:00:00 GMT
Content-Type: application/json
Content-Length: 256
Server: gunicorn/19.9.0
```

### Componentes a identificar

```
1. Status Code:
   - 200 OK
   - 301/302 Redirect
   - 400 Bad Request
   - 401 Unauthorized
   - 403 Forbidden
   - 404 Not Found
   - 500 Internal Server Error

2. Headers:
   - Content-Type: tipo de contenido
   - Content-Length: tamano
   - Set-Cookie: cookies
   - Server: software servidor
```

### Tarea

1. Encuentra responses con diferentes codigos
2. Identifica el Content-Type
3. Anota el servidor web usado

---

## Parte 5: Follow HTTP Stream

### Ejercicio 5.1: Ver conversacion completa

```
1. Click derecho en paquete HTTP
2. Follow → HTTP Stream
3. Ver request y response juntos
4. Cambiar formato: Raw, ASCII, Hex
```

### Ejercicio 5.2: Analizar contenido

```
En el stream puedes ver:
- Request completo con headers
- Response con body
- Datos enviados en POST
- JSON/HTML retornado
```

### Tarea

1. Haz Follow Stream de un request
2. Identifica los headers del request
3. Ve el contenido del response

---

## Parte 6: Detectar Actividad Sospechosa

### Ejercicio 6.1: Indicadores maliciosos

```
Buscar:
# Herramientas automatizadas
http.user_agent contains "curl"
http.user_agent contains "wget"
http.user_agent contains "python"

# Scanners
http.user_agent contains "nikto"
http.user_agent contains "sqlmap"

# Paths sospechosos
http.request.uri contains "../"
http.request.uri contains "admin"
http.request.uri contains ".php?"
http.request.uri contains "cmd="
http.request.uri contains "exec="
```

### Ejercicio 6.2: Posible data exfiltration

```
# POST con mucho contenido
http.request.method == "POST" && http.content_length > 10000

# Requests a IPs (no dominios)
http.host matches "^[0-9]+\\."

# Encoded data en URL
http.request.uri contains "%"
```

### Tarea

1. Busca requests con User-Agents inusuales
2. Encuentra URIs con caracteres especiales
3. Identifica POST requests grandes

---

## Parte 7: Extraer Archivos

### Ejercicio 7.1: Export HTTP Objects

```
1. File → Export Objects → HTTP
2. Ver lista de objetos transferidos
3. Seleccionar archivo a extraer
4. Save o Save All
```

### Tipos de objetos

```
- HTML pages
- Images (jpg, png, gif)
- JavaScript files
- CSS files
- Downloads (pdf, exe, zip)
```

### Tarea

1. Exporta objetos HTTP de tu captura
2. Identifica tipos de archivos
3. Guarda un archivo HTML

---

## Ejercicio Final: Analisis de Captura

### Scenario

Analiza la captura de navegacion y responde:

```
1. A que sitios se conecto?
2. Cuantos requests GET hubo?
3. Cuantos POST hubo?
4. Hubo errores 4xx o 5xx?
5. Que navegador se uso?
6. Se descargaron archivos?
```

### Reporte

```markdown
# HTTP Traffic Analysis Report

## Summary
- Duration: X seconds
- Total HTTP packets: X
- Unique hosts: X

## Hosts Visited
1. [host1]
2. [host2]

## Methods Used
- GET: X requests
- POST: X requests

## Response Codes
- 200: X
- 302: X
- 404: X

## Notable Findings
- [hallazgo1]
- [hallazgo2]

## Suspicious Activity
- [si aplica]
```

---

## Verificacion

Responde:
1. Que filtro muestra solo requests POST?
2. Como ves el body de un POST?
3. Que header indica el navegador?
4. Como exportas archivos de una captura?

---

## Tips para SOC

```
Cuando analices HTTP en incidentes:

1. Buscar C2:
   - Requests periodicos (beaconing)
   - User-Agents inusuales
   - POST a IPs directas

2. Buscar exfiltracion:
   - POST grandes
   - Encoding sospechoso
   - Destinos inusuales

3. Buscar ataques web:
   - SQL injection patterns
   - Path traversal (../)
   - Command injection
```
