---
created: 2025-01-01
type: lab
level: 1
lab-number: 5
estimated-time: 60min
status: not-started
tags:
  - lab
  - siem
  - splunk
  - queries
---

# Lab 005: Queries Basicas en SIEM

## Objetivo

Escribir queries basicas de busqueda en Splunk para encontrar eventos de seguridad.

---

## Prerequisitos

- Acceso a Splunk (free/trial)
- O usar BOTSv1 dataset

---

## Parte 1: Busqueda Basica

### Ejercicio 1.1: Primeras busquedas

```spl
# Buscar todo en un indice
index=main

# Limitar tiempo
index=main earliest=-1h

# Buscar texto
index=main "error"

# Buscar campo especifico
index=main status=404
```

### Ejercicio 1.2: Operadores

```spl
# AND (implicito)
index=main status=404 src_ip=192.168.1.100

# OR
index=main (status=404 OR status=500)

# NOT
index=main status!=200

# Wildcards
index=main user=admin*
```

### Tarea

1. Busca todos los eventos de la ultima hora
2. Filtra por eventos que contengan "failed"
3. Busca eventos de un IP especifica

---

## Parte 2: Comandos de Estadisticas

### Ejercicio 2.1: stats

```spl
# Contar eventos
index=main | stats count

# Contar por campo
index=main | stats count by src_ip

# Multiples estadisticas
index=main | stats count, avg(bytes) by src_ip
```

### Ejercicio 2.2: top y rare

```spl
# Top 10 source IPs
index=main | top 10 src_ip

# Valores menos comunes
index=main | rare user
```

### Tarea

1. Encuentra las 5 IPs que mas eventos generan
2. Cuenta eventos por codigo de status HTTP
3. Identifica usuarios con menos actividad

---

## Parte 3: Tabla y Formato

### Ejercicio 3.1: table

```spl
# Crear tabla con campos especificos
index=main
| table _time, src_ip, dest_ip, action

# Ordenar
index=main
| table _time, src_ip, dest_ip
| sort -_time
```

### Ejercicio 3.2: rename y fields

```spl
# Renombrar campos
index=main
| rename src_ip as "Source IP"
| table "Source IP", dest_ip

# Seleccionar campos
index=main
| fields _time, src_ip, user
```

### Tarea

1. Crea una tabla con time, source, destination, action
2. Ordena por tiempo descendente
3. Renombra los campos para que sean legibles

---

## Parte 4: Busqueda de Seguridad

### Ejercicio 4.1: Logins fallidos

```spl
# Buscar failed logins
index=main EventCode=4625
| table _time, Account_Name, Source_Network_Address

# Contar por cuenta
index=main EventCode=4625
| stats count by Account_Name
| sort -count
```

### Ejercicio 4.2: Brute force detection

```spl
# Multiples fallos desde misma IP
index=main EventCode=4625
| stats count by Source_Network_Address
| where count > 5
```

### Tarea

1. Busca todos los eventos 4625 de la ultima hora
2. Encuentra IPs con mas de 10 intentos fallidos
3. Lista las cuentas mas atacadas

---

## Parte 5: Timeline

### Ejercicio 5.1: timechart

```spl
# Eventos por tiempo
index=main
| timechart count

# Por campo
index=main
| timechart count by status

# Span especifico
index=main
| timechart span=1h count
```

### Tarea

1. Crea un grafico de eventos por hora
2. Visualiza errores 404 vs 200 en el tiempo
3. Identifica picos de actividad

---

## Parte 6: Subsearch

### Ejercicio 6.1: Subsearch basico

```spl
# Encontrar actividad de IPs que fallaron login
index=main EventCode=4624
  [search index=main EventCode=4625
   | dedup Source_Network_Address
   | fields Source_Network_Address]
```

### Tarea

1. Encuentra IPs que primero fallaron y luego lograron login
2. Documenta el patron encontrado

---

## Ejercicio Final

### Scenario: Detectar Ataque

```
Indicadores de brute force:
- Multiples 4625 desde misma IP
- Seguido de 4624 exitoso
- En corto periodo de tiempo
```

### Query de Deteccion

```spl
# Paso 1: IPs con muchos fallos
index=main EventCode=4625
| stats count by Source_Network_Address
| where count > 10
| rename Source_Network_Address as src_ip

# Paso 2: Ver si alguna logro login
index=main EventCode=4624
  [search index=main EventCode=4625
   | stats count by Source_Network_Address
   | where count > 10
   | fields Source_Network_Address]
| table _time, Source_Network_Address, Account_Name
```

---

## Verificacion

Responde:
1. Como cuentas eventos agrupados por un campo?
2. Que comando usas para crear una tabla?
3. Como filtras resultados con mas de X ocurrencias?
4. Que es un subsearch?

---

## Cheatsheet

```spl
# Busqueda
index=main field=value
index=main "texto libre"
index=main field=* (cualquier valor)

# Estadisticas
| stats count by field
| top 10 field
| rare field

# Formato
| table field1, field2
| sort -field (descendente)
| rename old as new

# Tiempo
| timechart count by field
| timechart span=1h count

# Filtros
| where count > 5
| head 10
| dedup field
```
