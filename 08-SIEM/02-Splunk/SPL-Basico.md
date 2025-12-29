---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 6
status: not-started
difficulty: beginner
tags:
  - herramienta
  - siem
  - splunk
  - spl
---

# SPL Basico

## Resumen

> [!abstract] En una frase
> SPL (Search Processing Language) es el lenguaje de consulta de Splunk que permite buscar, filtrar, transformar y visualizar datos de logs.

---

## Estructura de SPL

```
Busqueda base → | comando1 → | comando2 → | ...

Los comandos se conectan con PIPE (|)
Cada comando transforma los resultados del anterior
```

### Ejemplo

```spl
index=security EventCode=4625
| stats count by Account_Name
| sort -count
| head 10

Flujo:
1. Buscar eventos 4625 en index security
2. Contar por usuario
3. Ordenar descendente
4. Tomar top 10
```

---

## Busqueda Basica

### Filtros Fundamentales

```spl
# Por index
index=main
index=security

# Por sourcetype
sourcetype=syslog
sourcetype=WinEventLog:Security

# Por host
host=server1
host="dc*"  # wildcard

# Por tiempo (inline)
earliest=-24h latest=now
earliest=-7d@d  # alineado a dia
```

### Operadores de Comparacion

```spl
# Igual
EventCode=4625

# No igual
EventCode!=4624

# Mayor/menor
status>400
bytes<1000

# Contiene (wildcard)
user="*admin*"
host="srv-*"
```

### Operadores Logicos

```spl
# AND (implicito)
index=security EventCode=4625

# AND (explicito)
index=security AND EventCode=4625

# OR
EventCode=4624 OR EventCode=4625

# NOT
index=security NOT EventCode=4624

# Parentesis para agrupar
(EventCode=4624 OR EventCode=4625) AND user="admin"
```

---

## Comandos de Filtrado

### search

```spl
# Filtrar por texto
index=main
| search "error"

# Filtrar por campo
index=main
| search status=500

# Util para filtrar despues de transformaciones
index=main
| stats count by host
| search count>100
```

### where

```spl
# Comparaciones mas avanzadas
index=main
| where status >= 400 AND status < 500

# Comparar campos
index=network
| where src_ip = dest_ip

# Funciones
index=main
| where len(user) > 10
```

### dedup

```spl
# Eliminar duplicados
index=security EventCode=4624
| dedup Account_Name

# Multiples campos
index=security
| dedup src_ip, dest_ip

# Mantener N primeros
index=security
| dedup 5 Account_Name
```

---

## Comandos de Seleccion

### fields

```spl
# Seleccionar campos
index=security EventCode=4625
| fields _time, Account_Name, Source_Network_Address

# Excluir campos
index=security
| fields - _raw, _indextime

# Renombrar al seleccionar
index=security
| fields _time, Account_Name AS user
```

### table

```spl
# Mostrar como tabla
index=security EventCode=4625
| table _time, Account_Name, Source_Network_Address

# Mejor para resultados finales
# fields es mejor para performance intermedia
```

### rename

```spl
# Renombrar campos
index=security
| rename Account_Name AS user, Source_Network_Address AS src_ip
```

---

## Comandos de Ordenamiento

### sort

```spl
# Ordenar ascendente
index=security
| sort _time

# Ordenar descendente
index=security
| sort -_time

# Multiples campos
index=security
| sort -status, _time

# Limitar resultados
index=security
| sort -_time limit=100
```

### head / tail

```spl
# Primeros N
index=security
| head 10

# Ultimos N
index=security
| tail 10
```

---

## Comandos de Conteo

### stats count

```spl
# Contar total
index=security EventCode=4625
| stats count

# Contar por campo
index=security EventCode=4625
| stats count by Account_Name

# Multiples agrupaciones
index=security
| stats count by Account_Name, Source_Network_Address

# Alias
index=security
| stats count AS total_events
```

### top / rare

```spl
# Top valores
index=security
| top Account_Name

# Top N
index=security
| top 10 Account_Name

# Sin porcentaje
index=security
| top 10 Account_Name showperc=false

# Raros (menos frecuentes)
index=security
| rare Account_Name
```

---

## Comandos de Agregacion

### stats (funciones)

```spl
# Suma
index=network
| stats sum(bytes) by src_ip

# Promedio
index=web
| stats avg(response_time) by uri

# Minimo/Maximo
index=security
| stats min(_time), max(_time) by Account_Name

# Multiples funciones
index=network
| stats count, sum(bytes), avg(bytes) by src_ip

# Valores unicos
index=security
| stats dc(Account_Name) AS unique_users
```

### Funciones Comunes de stats

```spl
count        - Numero de eventos
sum(field)   - Suma
avg(field)   - Promedio
min(field)   - Minimo
max(field)   - Maximo
dc(field)    - Distinct count (unicos)
values(field)- Lista de valores
list(field)  - Lista con duplicados
first(field) - Primer valor
last(field)  - Ultimo valor
```

---

## Ejemplos Practicos

### Top IPs con Login Fallido

```spl
index=security EventCode=4625 earliest=-24h
| stats count by Source_Network_Address
| sort -count
| head 10
| rename Source_Network_Address AS src_ip, count AS failed_logins
```

### Usuarios con Actividad Sospechosa

```spl
index=security (EventCode=4625 OR EventCode=4624) earliest=-1h
| stats
    count(eval(EventCode=4625)) AS failures,
    count(eval(EventCode=4624)) AS successes
    by Account_Name
| where failures > 5 AND successes > 0
| table Account_Name, failures, successes
```

### Trafico de Red por Hora

```spl
index=network earliest=-24h
| bin _time span=1h
| stats sum(bytes) AS total_bytes by _time
| sort _time
```

### Errores por Servidor

```spl
index=main "error" earliest=-7d
| stats count by host
| sort -count
| head 20
```

---

## Tips y Best Practices

### Performance

```spl
# BUENO: Filtrar temprano
index=security EventCode=4625
| stats count by user

# MALO: Filtrar tarde
index=security
| search EventCode=4625
| stats count by user

# BUENO: Ser especifico con index y sourcetype
index=security sourcetype=WinEventLog:Security

# MALO: Buscar en todo
index=*
```

### Depuracion

```spl
# Ver que tienes antes de transformar
index=security EventCode=4625
| head 10
| table _raw

# Agregar pasos incrementalmente
# 1. Verificar busqueda base
index=security EventCode=4625

# 2. Agregar stats
index=security EventCode=4625
| stats count by Account_Name

# 3. Agregar sort
index=security EventCode=4625
| stats count by Account_Name
| sort -count
```

---

## Ejercicios

```
1. Buscar todos los eventos del index "main"
   de las ultimas 24 horas

2. Contar eventos por sourcetype

3. Encontrar top 10 hosts por volumen de eventos

4. Buscar eventos que contengan "error" o "fail"

5. Listar usuarios unicos que tuvieron
   login fallido (4625)
```

---

## Preguntas de Repaso

1. **Como se conectan los comandos en SPL?**
2. **Cual es la diferencia entre `search` y `where`?**
3. **Como cuentas eventos agrupados por un campo?**

