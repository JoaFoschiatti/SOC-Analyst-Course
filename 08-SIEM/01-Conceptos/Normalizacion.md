---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 4
status: not-started
difficulty: beginner
tags:
  - concepto
  - siem
  - normalizacion
  - parsing
---

# Normalizacion de Logs

## Resumen

> [!abstract] En una frase
> La normalizacion es el proceso de convertir logs de diferentes formatos y fuentes a un esquema comun y consistente, permitiendo correlacion y busquedas unificadas.

---

## Por Que Normalizar

```
Sin normalizacion:
✗ Cada fuente tiene campos diferentes
✗ Mismo dato con diferentes nombres
✗ Correlacion manual y dificil
✗ Queries diferentes por fuente

Con normalizacion:
✓ Campos estandar (src_ip, user, action)
✓ Busqueda unificada
✓ Correlacion automatica
✓ Dashboards cross-source
```

---

## Ejemplo del Problema

```
Mismo evento (login fallido) en 3 fuentes:

Windows Security Log:
<Event>
  <EventID>4625</EventID>
  <TargetUserName>admin</TargetUserName>
  <IpAddress>192.168.1.100</IpAddress>
</Event>

Linux auth.log:
Jan 15 10:30:45 server sshd[1234]: Failed password for admin from 192.168.1.100

Firewall Syslog:
<34>Jan 15 10:30:45 fw1 auth: user=admin src=192.168.1.100 result=DENY

PROBLEMA:
- "TargetUserName" vs "admin" vs "user=admin"
- "IpAddress" vs "from X" vs "src=X"
- Formato XML vs texto vs key-value

DESPUES DE NORMALIZAR:
{
  "timestamp": "2025-01-15T10:30:45Z",
  "event_type": "authentication",
  "action": "failure",
  "user": "admin",
  "src_ip": "192.168.1.100",
  "source": "windows|linux|firewall"
}
```

---

## Proceso de Normalizacion

### Pipeline

```
RAW LOG
    │
    ▼
┌─────────────┐
│   PARSING   │ → Extraer campos del texto
└──────┬──────┘
       ▼
┌─────────────┐
│   MAPPING   │ → Renombrar a esquema comun
└──────┬──────┘
       ▼
┌─────────────┐
│ ENRICHMENT  │ → Agregar contexto
└──────┬──────┘
       ▼
┌─────────────┐
│ VALIDATION  │ → Verificar campos requeridos
└──────┬──────┘
       ▼
NORMALIZED EVENT
```

---

## Parsing

### Expresiones Regulares

```
Log original:
"Jan 15 10:30:45 server sshd[1234]: Failed password for admin from 192.168.1.100"

Regex:
^(\w{3}\s+\d{1,2}\s+[\d:]+)\s+(\S+)\s+(\w+)\[(\d+)\]:\s+(.*)$

Captura:
- Group 1: timestamp → "Jan 15 10:30:45"
- Group 2: host → "server"
- Group 3: process → "sshd"
- Group 4: pid → "1234"
- Group 5: message → "Failed password for admin from 192.168.1.100"

Segundo regex para mensaje:
Failed password for (\w+) from ([\d.]+)
- Group 1: user → "admin"
- Group 2: src_ip → "192.168.1.100"
```

### Grok Patterns

```
Grok = regex con nombre predefinidos

Pattern:
%{SYSLOGTIMESTAMP:timestamp} %{HOSTNAME:host} %{WORD:process}\[%{NUMBER:pid}\]: %{GREEDYDATA:message}

Patrones comunes:
- %{IP} → direccion IP
- %{HOSTNAME} → nombre de host
- %{NUMBER} → numero
- %{WORD} → palabra
- %{GREEDYDATA} → todo lo restante

Mas legible que regex puro
```

### JSON Parsing

```
Si el log ya es JSON:

{"timestamp": "2025-01-15T10:30:45Z", "user": "admin", "result": "fail"}

Parsing automatico, solo mapeo necesario
```

---

## Mapping (Esquema Comun)

### Esquemas Estandar

```
Common Information Model (Splunk CIM):
- src, dest, src_ip, dest_ip
- user, action, status
- Categorias: Authentication, Network, Endpoint

Elastic Common Schema (ECS):
- source.ip, destination.ip
- user.name, event.action
- Taxonomia jerarquica

OCSF (Open Cybersecurity Schema):
- Estandar abierto emergente
- Cloud-native

Custom Schema:
- Definido por organizacion
- Basado en necesidades
```

### Ejemplo de Mapping

```
Fuente           Campo Original    → Campo Normalizado
─────────────────────────────────────────────────────
Windows          IpAddress         → src_ip
Linux            (from pattern)    → src_ip
Firewall         src=              → src_ip

Windows          TargetUserName    → user
Linux            (for pattern)     → user
Firewall         user=             → user

Windows          4625              → event_type=auth_failure
Linux            "Failed password" → event_type=auth_failure
Firewall         result=DENY       → event_type=auth_failure
```

---

## Campos Comunes

### Identificadores

```
src_ip          - IP origen
dest_ip         - IP destino
src_port        - Puerto origen
dest_port       - Puerto destino
user            - Usuario
host            - Hostname
process         - Nombre de proceso
pid             - Process ID
```

### Metadata de Evento

```
timestamp       - Cuando ocurrio (UTC)
event_type      - Tipo de evento
action          - Accion (allow, deny, create, delete)
status          - Resultado (success, failure)
severity        - Severidad
source_type     - Tipo de fuente (windows, linux, firewall)
```

### Campos de Contexto

```
geo.country     - Pais (de IP)
geo.city        - Ciudad
asset.criticality - Criticidad del asset
user.department - Departamento del usuario
```

---

## Enrichment

### GeoIP

```
Agregar ubicacion basado en IP:

Original:
{src_ip: "8.8.8.8"}

Enriched:
{
  src_ip: "8.8.8.8",
  src_geo: {
    country: "United States",
    city: "Mountain View",
    lat: 37.4056,
    lon: -122.0775
  }
}
```

### Asset Information

```
Agregar info del inventario:

Original:
{host: "WKS-FINANCE-01"}

Enriched:
{
  host: "WKS-FINANCE-01",
  asset: {
    type: "workstation",
    department: "Finance",
    owner: "jsmith",
    criticality: "high"
  }
}
```

### Threat Intelligence

```
Marcar IOCs conocidos:

Original:
{dest_ip: "45.33.32.156"}

Enriched:
{
  dest_ip: "45.33.32.156",
  threat: {
    known_bad: true,
    category: "C2",
    source: "ThreatFeed-ABC",
    confidence: "high"
  }
}
```

---

## Implementacion en SIEMs

### Splunk

```
Props.conf (parsing):
[source::syslog]
TRANSFORMS-extract = extract_ssh_fields

Transforms.conf:
[extract_ssh_fields]
REGEX = Failed password for (\w+) from ([\d.]+)
FORMAT = user::$1 src_ip::$2

Field aliases (mapping):
[source::windows:security]
FIELDALIAS-user = TargetUserName AS user
FIELDALIAS-srcip = IpAddress AS src_ip
```

### Elastic

```
Ingest Pipeline (parsing):
{
  "grok": {
    "field": "message",
    "patterns": ["%{SYSLOGTIMESTAMP:timestamp} %{GREEDYDATA:msg}"]
  }
}

Index Template (mapping):
{
  "mappings": {
    "properties": {
      "src_ip": {"type": "ip"},
      "user": {"type": "keyword"},
      "timestamp": {"type": "date"}
    }
  }
}
```

---

## Desafios

### Formato Desconocido

```
Problema:
Nuevo log source sin documentacion

Solucion:
1. Obtener samples de logs
2. Identificar patrones
3. Crear parser
4. Validar con datos reales
5. Iterar y mejorar
```

### Campos Variables

```
Problema:
Mismo campo con diferentes valores/formatos

Ejemplo:
- timestamp: "Jan 15" vs "2025-01-15" vs epoch

Solucion:
- Normalizar a formato unico (ISO 8601 UTC)
- Multiples patterns en parser
```

### Performance

```
Problema:
Parsing consume recursos

Solucion:
- Parsear solo lo necesario
- Pre-parsear en forwarder
- Campos indexed vs no indexed
- Agregar eventos repetitivos
```

---

## Best Practices

```
1. DOCUMENTAR PARSERS
   - Que campos extrae
   - De que formato
   - Ejemplos

2. VALIDAR
   - Probar con datos reales
   - Verificar edge cases
   - Monitorear errores de parsing

3. MANTENER CONSISTENCIA
   - Mismo nombre = mismo significado
   - Mismos tipos de datos
   - Documentar esquema

4. NO PERDER DATOS
   - Guardar raw log tambien
   - Si parsing falla, preservar original

5. ITERAR
   - Esquema evoluciona
   - Nuevas fuentes = nuevos campos
   - Review periodico
```

---

## Preguntas de Repaso

1. **Por que es importante normalizar logs de diferentes fuentes?**
2. **Cual es la diferencia entre parsing y mapping?**
3. **Que es enrichment y que tipos de datos se agregan?**

