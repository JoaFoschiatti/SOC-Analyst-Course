---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 13
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - regex
  - analisis
---

# Regex Para Logs

## Resumen

> [!abstract] En una frase
> Las expresiones regulares (regex) son patrones de busqueda que permiten extraer, filtrar y analizar datos especificos de logs de forma eficiente.

---

## Sintaxis Basica

### Metacaracteres

| Caracter | Significado | Ejemplo |
|----------|-------------|---------|
| `.` | Cualquier caracter | `a.c` → abc, aXc |
| `*` | 0 o mas del anterior | `ab*c` → ac, abc, abbc |
| `+` | 1 o mas del anterior | `ab+c` → abc, abbc |
| `?` | 0 o 1 del anterior | `ab?c` → ac, abc |
| `^` | Inicio de linea | `^Error` |
| `$` | Fin de linea | `end$` |
| `\` | Escape | `\.` → literal punto |

### Clases de Caracteres

| Clase | Significado |
|-------|-------------|
| `[abc]` | a, b, o c |
| `[a-z]` | Minusculas a-z |
| `[A-Z]` | Mayusculas A-Z |
| `[0-9]` | Digitos 0-9 |
| `[^abc]` | NO a, b, ni c |
| `\d` | Digito (igual que [0-9]) |
| `\w` | Word char [a-zA-Z0-9_] |
| `\s` | Whitespace |
| `\S` | No whitespace |

### Cuantificadores

| Patron | Significado |
|--------|-------------|
| `{n}` | Exactamente n |
| `{n,}` | n o mas |
| `{n,m}` | Entre n y m |
| `*?` | 0+ (no greedy) |
| `+?` | 1+ (no greedy) |

### Grupos

| Patron | Significado |
|--------|-------------|
| `(abc)` | Grupo captura |
| `(?:abc)` | Grupo sin captura |
| `\1` | Referencia al grupo 1 |
| `(a|b)` | a OR b |

---

## Patrones para Logs

### Direcciones IP

```regex
# IPv4 basico
[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+

# IPv4 mas preciso
\b(?:\d{1,3}\.){3}\d{1,3}\b

# IPv4 validando rangos (complejo)
\b(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\b
```

### Timestamps

```regex
# syslog: Jan 15 10:30:45
[A-Z][a-z]{2}\s+\d{1,2}\s+\d{2}:\d{2}:\d{2}

# ISO 8601: 2025-01-15T10:30:45
\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}

# Apache: [15/Jan/2025:10:30:45 +0000]
\[\d{2}/\w{3}/\d{4}:\d{2}:\d{2}:\d{2}\s+[+-]\d{4}\]
```

### URLs

```regex
# HTTP/HTTPS URL
https?://[^\s]+

# Dominio
(?:[a-zA-Z0-9-]+\.)+[a-zA-Z]{2,}
```

### Emails

```regex
[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}
```

### Hashes

```regex
# MD5 (32 hex)
[a-fA-F0-9]{32}

# SHA1 (40 hex)
[a-fA-F0-9]{40}

# SHA256 (64 hex)
[a-fA-F0-9]{64}
```

---

## Uso con grep

```bash
# Buscar IPs
grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' access.log

# Extended regex (-E)
grep -E 'error|warning|critical' syslog

# Ignorar case (-i)
grep -iE 'error|fail' syslog

# Mostrar contexto
grep -E -A 3 -B 3 'error' syslog

# Solo nombres de archivo
grep -l 'password' *.log

# Contar coincidencias
grep -c 'Failed password' auth.log
```

---

## Uso con awk

```bash
# Imprimir campo que matchea
awk '/Failed password/ {print $11}' auth.log

# Regex en campo especifico
awk '$9 ~ /^5[0-9]{2}$/ {print $0}' access.log

# Extraer con match()
awk 'match($0, /[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/) {print substr($0, RSTART, RLENGTH)}' access.log
```

---

## Uso con sed

```bash
# Reemplazar IP con [REDACTED]
sed -E 's/[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/[REDACTED]/g' access.log

# Extraer solo matches
sed -n 's/.*\(Failed password for \w*\).*/\1/p' auth.log

# Eliminar lineas que matchean
sed '/DEBUG/d' app.log
```

---

## Patrones de Ataque

### SQL Injection

```regex
# Patrones SQLi
(?i)(union\s+select|'.*or.*'|1\s*=\s*1|select.*from|insert.*into|delete.*from|drop\s+table|information_schema)
```

### XSS

```regex
(?i)(<script|javascript:|onerror\s*=|onload\s*=|onclick\s*=)
```

### Path Traversal

```regex
(\.\./|\.\.\\|%2e%2e%2f|%252e)
```

### Command Injection

```regex
(;\s*(ls|cat|wget|curl|bash|sh|nc)|`[^`]+`|\$\([^\)]+\))
```

### Base64 Encoded

```regex
# Posible Base64
[A-Za-z0-9+/]{20,}={0,2}
```

---

## Ejemplos Practicos

### Extraer IPs Unicas

```bash
grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' access.log | sort -u
```

### Contar Errores por Tipo

```bash
grep -oE '(error|warning|critical)' syslog | sort | uniq -c
```

### Usuarios con Login Fallido

```bash
grep "Failed password" auth.log | grep -oP 'for \K\w+' | sort | uniq -c | sort -rn
```

### Requests con Potencial SQLi

```bash
grep -iE "union.*select|'.*or.*'|1=1" access.log | head -20
```

### Timeline de Eventos

```bash
# Extraer hora y evento
grep -oE '[0-9]{2}:[0-9]{2}:[0-9]{2}.*Failed' auth.log | cut -d' ' -f1 | uniq -c
```

---

## Herramientas Online

```
Para probar regex:
- regex101.com (excelente, explica el patron)
- regexr.com
- debuggex.com (visualiza)
```

---

## Tips

```
1. Empieza simple, agrega complejidad
2. Usa modo no-greedy (.*?) cuando sea posible
3. Escapa caracteres especiales
4. Prueba con muestra pequeña primero
5. Usa grupos con nombre para legibilidad
6. Considera rendimiento en archivos grandes
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre * y + en regex?**
2. **Como escribes un regex para direcciones IPv4?**
3. **Como extraes solo las IPs de un log usando grep?**

