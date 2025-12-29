---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 15
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - http
  - https
  - web
---

# HTTP y HTTPS

## Resumen

> [!abstract] En una frase
> HTTP es el protocolo de comunicacion web en texto plano, mientras HTTPS añade cifrado TLS para proteger los datos en transito.

---

## Comparacion

| Aspecto | HTTP | HTTPS |
|---------|------|-------|
| Puerto | 80 | 443 |
| Cifrado | No | Si (TLS) |
| Seguridad | Vulnerable | Seguro |
| URL | http:// | https:// |
| Visible en Wireshark | Todo el contenido | Solo metadata |

---

## Estructura HTTP

### Request (Peticion)

```http
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123

[Body opcional para POST]
```

### Response (Respuesta)

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234
Set-Cookie: session=xyz789

<!DOCTYPE html>
<html>...
```

---

## Metodos HTTP

| Metodo | Uso | Idempotente |
|--------|-----|-------------|
| GET | Obtener recurso | Si |
| POST | Enviar datos | No |
| PUT | Crear/reemplazar recurso | Si |
| DELETE | Eliminar recurso | Si |
| PATCH | Modificar parcialmente | No |
| HEAD | Solo headers | Si |
| OPTIONS | Metodos permitidos | Si |

---

## Codigos de Estado

| Rango | Categoria | Ejemplos |
|-------|-----------|----------|
| 1xx | Informativo | 100 Continue |
| 2xx | Exito | 200 OK, 201 Created |
| 3xx | Redireccion | 301 Moved, 302 Found |
| 4xx | Error cliente | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found |
| 5xx | Error servidor | 500 Internal Error, 502 Bad Gateway, 503 Service Unavailable |

### Codigos Importantes para SOC

| Codigo | Significado | Relevancia |
|--------|-------------|------------|
| 200 | OK | Peticion exitosa |
| 301/302 | Redirect | Posible phishing |
| 401 | Unauthorized | Login fallido |
| 403 | Forbidden | Acceso denegado |
| 404 | Not Found | Scanning de directorios |
| 500 | Server Error | Posible ataque |

---

## HTTPS y TLS

### Handshake TLS

```
Cliente                          Servidor
   │                                │
   │──── ClientHello ──────────────►│
   │     (versiones TLS, ciphers)   │
   │                                │
   │◄─── ServerHello ───────────────│
   │     (version, cipher elegido)  │
   │◄─── Certificado ───────────────│
   │                                │
   │──── Key Exchange ─────────────►│
   │                                │
   │◄═══ Comunicacion Cifrada ═════►│
```

### Que Protege HTTPS

```
✓ Confidencialidad (nadie puede leer)
✓ Integridad (nadie puede modificar)
✓ Autenticacion (servidor es quien dice ser)
```

### Que NO Protege HTTPS

```
✗ IP destino (visible)
✗ Nombre del dominio (SNI)
✗ Tamaño de datos
✗ Timing de comunicacion
```

---

## Relevancia SOC

### Ataques Web Comunes

| Ataque | Donde Buscar |
|--------|--------------|
| SQL Injection | Parametros URL, body POST |
| XSS | Parametros reflejados |
| Path Traversal | URL con ../ |
| Credential Theft | POST a /login |

### Indicadores Sospechosos

```
✓ User-Agent inusual
✓ Muchos 404 (directory scanning)
✓ Muchos 401/403 (brute force)
✓ Requests muy largos (buffer overflow)
✓ Caracteres especiales en URL (' " < >)
```

---

## Filtros Wireshark

```
# Todo HTTP
http

# Solo requests
http.request

# Solo responses
http.response

# Metodo especifico
http.request.method == "POST"

# Codigo especifico
http.response.code == 404

# URL contiene
http.request.uri contains "login"

# Host especifico
http.host contains "evil"
```

### HTTPS (limitado)

```
# Handshake TLS
tls.handshake

# Solo ClientHello
tls.handshake.type == 1

# SNI (nombre del servidor)
tls.handshake.extensions_server_name
```

---

## Headers Importantes

| Header | Proposito | Relevancia SOC |
|--------|-----------|----------------|
| User-Agent | Identifica navegador | Detectar bots |
| Referer | Pagina anterior | Origen del trafico |
| X-Forwarded-For | IP real tras proxy | IP del cliente |
| Cookie | Sesion del usuario | Session hijacking |
| Authorization | Credenciales | Basic auth en claro |

---

## Preguntas de Repaso

1. **Que diferencia HTTP de HTTPS?**
2. **Que significa un codigo 403?**
3. **Puedes ver el contenido de HTTPS en Wireshark?**
