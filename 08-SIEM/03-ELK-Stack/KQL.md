---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 12
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - siem
  - elastic
  - kql
---

# KQL (Kibana Query Language)

## Resumen

> [!abstract] En una frase
> KQL es el lenguaje de consulta de Kibana, disenado para ser intuitivo y permitir busquedas rapidas en datos de Elasticsearch con sintaxis simple.

---

## Sintaxis Basica

### Busqueda de Texto

```kql
# Texto libre (busca en todos los campos)
failed password

# En campo especifico
message: "failed password"

# Frases exactas
message: "failed password for root"
```

### Operadores de Campo

```kql
# Igual a
event.code: 4625

# Contiene (wildcards)
user.name: admin*
user.name: *admin*
host.name: srv-*

# Rango numerico
response.status >= 400
response.status < 500
bytes > 1000000
```

---

## Operadores Logicos

### AND

```kql
# Implicito (espacio)
event.code: 4625 user.name: admin

# Explicito
event.code: 4625 AND user.name: admin
event.code: 4625 and user.name: admin
```

### OR

```kql
event.code: 4625 OR event.code: 4624
user.name: admin or user.name: administrator
```

### NOT

```kql
NOT event.code: 4624
event.code: 4625 AND NOT user.name: admin
```

### Parentesis

```kql
(event.code: 4625 OR event.code: 4624) AND user.name: admin
event.code: 4625 AND (source.ip: 10.* OR source.ip: 192.168.*)
```

---

## Wildcards

### Asterisco (*)

```kql
# Al final (prefix)
host.name: srv-*

# Al inicio (suffix)
file.name: *.exe

# En medio
user.name: *admin*

# Multiples
host.name: srv-*-prod-*
```

### Notas sobre Wildcards

```kql
# Solo para campos de texto (keyword, text)
# No funciona para numeros o fechas

# Busqueda sensible a case
user.name: Admin*    # Diferente de admin*

# Performance: prefijos son mas rapidos que sufijos
user.name: admin*    # Rapido
user.name: *admin    # Lento
```

---

## Campos Nested

### Acceso a Subcampos

```kql
# Notacion de punto
host.name: server1
source.ip: 192.168.1.100
event.category: authentication

# Campos nested profundos
user.effective.name: admin
process.parent.name: cmd.exe
```

### Existe

```kql
# Campo existe
user.name: *

# Campo no existe
NOT user.name: *
```

---

## Ejemplos de Seguridad

### Autenticacion

```kql
# Login fallido
event.code: 4625

# Login fallido de admin
event.code: 4625 AND user.name: *admin*

# Login fallido desde IP externa
event.code: 4625 AND NOT source.ip: 10.* AND NOT source.ip: 192.168.*

# Login exitoso despues de fallos
event.code: 4624 AND user.name: admin
```

### Procesos

```kql
# PowerShell ejecutado
process.name: powershell.exe

# PowerShell con encoded command
process.command_line: *-enc* OR process.command_line: *-encoded*

# Procesos desde ubicaciones sospechosas
process.executable: *\\Temp\\* OR process.executable: *\\AppData\\*

# Proceso hijo de Office
process.parent.name: (WINWORD.EXE OR EXCEL.EXE) AND process.name: (cmd.exe OR powershell.exe)
```

### Red

```kql
# Trafico a puertos sospechosos
destination.port: (4444 OR 5555 OR 8080 OR 1337)

# Conexiones a IPs externas
NOT destination.ip: (10.* OR 172.16.* OR 192.168.*)

# DNS queries sospechosos
dns.question.name: *.top OR dns.question.name: *.xyz
```

### Archivos

```kql
# Ejecutables creados
file.extension: exe AND event.action: creation

# Archivos en Temp
file.path: *\\Temp\\* AND file.extension: (exe OR dll OR ps1)

# Cambios en System32
file.path: *\\System32\\* AND event.action: modification
```

---

## Comparacion con Lucene

```
KQL es una simplificacion de Lucene:

Lucene:                          KQL:
─────────────────────────────────────────────────
event.code:4625                  event.code: 4625
user.name:admin*                 user.name: admin*
+event.code:4625 +user:admin     event.code: 4625 AND user.name: admin
event.code:(4625 OR 4624)        event.code: (4625 OR 4624)

KQL:
- Mas intuitivo
- Menos caracteres especiales
- Autocomplete en Kibana
- Default en Kibana

Lucene:
- Mas potente (regex, fuzzy, boosting)
- Necesario para queries avanzadas
```

---

## Cambiar a Lucene

```
En Kibana Discover:
1. Click en "KQL" junto a la barra de busqueda
2. Toggle a "Lucene"

Cuando usar Lucene:
- Regex: user.name:/admin.*/
- Fuzzy: user.name:admin~
- Boosting: event.code:4625^2
```

---

## Queries para Detection Rules

### Elastic Security Rules

```kql
# Regla: Brute Force Detection
event.code: 4625 AND winlog.logon.type: 10

# Regla: Suspicious PowerShell
process.name: powershell.exe AND
(process.command_line: *-enc* OR
 process.command_line: *bypass* OR
 process.command_line: *hidden*)

# Regla: Lateral Movement RDP
event.code: 4624 AND winlog.logon.type: 10 AND
source.ip: (10.* OR 192.168.*) AND
NOT source.ip: localhost
```

### EQL (Event Query Language)

```
Para secuencias de eventos, Elastic usa EQL:

sequence by host.name with maxspan=5m
  [authentication where event.code == 4625] by user.name
  [authentication where event.code == 4625] by user.name
  [authentication where event.code == 4625] by user.name
  [authentication where event.code == 4624] by user.name

(3 fallos seguidos de exito en 5 min)
```

---

## Tips y Best Practices

```kql
# 1. Usar autocompletado
# Kibana sugiere campos y valores

# 2. Ser especifico
# Mejor: event.code: 4625
# Peor:  4625

# 3. Evitar wildcards al inicio cuando posible
# Rapido: user.name: admin*
# Lento:  user.name: *admin

# 4. Usar parentesis para claridad
(event.code: 4625 OR event.code: 4624) AND user.name: admin

# 5. Guardar queries frecuentes
# Saved searches en Discover
```

---

## Ejercicios

```
1. Buscar todos los eventos de login fallido

2. Buscar logins exitosos del usuario "admin"

3. Buscar PowerShell ejecutado desde cmd.exe

4. Buscar conexiones a puertos 443 o 80

5. Buscar archivos .exe creados en la carpeta Temp
```

---

## Preguntas de Repaso

1. **Como buscas en un campo especifico vs texto libre?**
2. **Cual es la diferencia entre AND implicito y explicito?**
3. **Cuando usarias Lucene en lugar de KQL?**

