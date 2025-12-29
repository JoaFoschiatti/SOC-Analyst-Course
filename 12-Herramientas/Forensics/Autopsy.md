---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 8
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - autopsy
  - disk
  - forensics
---

# Autopsy

## Resumen

> [!abstract] En una frase
> Autopsy es una plataforma de forense digital open-source para analizar discos, imagenes y dispositivos, con modulos para timeline, keyword search y file carving.

---

## Que es Autopsy

```
Plataforma forense GUI:
- Analisis de disk images
- File system analysis
- Keyword searching
- Timeline analysis
- File carving (recuperar borrados)
- Hash matching
- Extensible con modulos

Gratis y open-source
Basado en The Sleuth Kit (TSK)
```

---

## Instalacion

```
Windows:
1. Descargar de autopsy.com
2. Ejecutar installer
3. Seguir wizard

Linux:
1. Descargar .zip
2. Extraer
3. Ejecutar bin/autopsy
```

---

## Crear Caso

```
1. Case → New Case
2. Nombre del caso
3. Base directory (donde guardar)
4. Case type: Single-user o Multi-user
5. Agregar Data Source
```

---

## Data Sources

```
Tipos soportados:
- Disk Image (E01, DD, RAW)
- Local Disk
- Logical Files (folder)
- Unallocated Space
- XRY exports
- Autopsy logical imager

Agregar:
Case → Add Data Source → Seleccionar tipo
```

---

## Modulos de Ingest

```
Al agregar data source, seleccionar modulos:

□ Recent Activity
  Browser history, downloads, cookies

□ Hash Lookup
  Comparar con NSRL, custom hashsets

□ File Type Identification
  Identificar tipos reales

□ Keyword Search
  Buscar terminos

□ Email Parser
  Parsear emails

□ Extension Mismatch
  Detectar extension falsas

□ Interesting Files
  Detectar archivos especificos

□ PhotoRec Carver
  Recuperar archivos borrados
```

---

## Interface

```
┌─────────────────────────────────────────────────────────────┐
│  Tree View  │         Content View           │  Details    │
│             │                                │             │
│  - Case     │  Lista de archivos/items      │  Metadata   │
│    - Data   │                                │  Preview    │
│      - Vol  │                                │  Hex        │
│        - Dir│                                │  Strings    │
│             │                                │             │
└─────────────────────────────────────────────────────────────┘
```

---

## Analisis por Area

### File System

```
Tree view → Data Source → Volumes → Partitions

Explorar:
- Estructura de directorios
- Archivos por carpeta
- Permisos y metadata
```

### Deleted Files

```
Deleted Files node:
- Archivos borrados recuperables
- Metadata intacta
- Contenido (si no sobrescrito)

Carving:
- Recuperar de unallocated space
- PhotoRec module
```

### Web Artifacts

```
Results → Extracted Content → Web History

Incluye:
- URLs visitadas
- Bookmarks
- Downloads
- Cookies
- Form autofill
- Searches
```

### Timeline

```
Timeline view:
- Visualizacion temporal
- Filtrar por fecha
- Identificar actividad
- Correlacionar eventos

Tools → Timeline
```

---

## Keyword Search

```
Tools → Keyword Search

1. Crear lista de keywords:
   - Terminos sospechosos
   - IOCs
   - Nombres
   - IPs, dominios

2. Ejecutar busqueda

3. Ver resultados en Results → Keyword Hits
```

---

## Tagging y Comentarios

```
Para documentar hallazgos:

Tag:
- Click derecho → Add Tag
- Tags predefinidos o custom
- Notable, Follow Up, etc.

Comentarios:
- Click derecho → Add Comment
- Documentar hallazgo
```

---

## Reportes

```
Generate Report:
1. Case → Generate Report
2. Seleccionar formato:
   - HTML
   - Excel
   - Text
   - KML (geo)
3. Seleccionar que incluir
4. Generar

Output:
- Resumen del caso
- Archivos taggeados
- Keyword hits
- Timeline
```

---

## Casos de Uso SOC

### Investigar Estacion Comprometida

```
1. Crear imagen del disco
2. Agregar a Autopsy
3. Modulos: Recent Activity, File Type, Keyword

4. Revisar:
   - Web History (downloads)
   - Recent Documents
   - Program Execution
   - Deleted Files

5. Timeline alrededor de fecha de incidente

6. Keyword search para IOCs conocidos
```

### Buscar Exfiltracion

```
1. Keyword search:
   - Nombres de archivos sensibles
   - Terminos confidenciales

2. USB/External devices:
   - Results → Extracted Content → USB

3. Cloud storage:
   - Dropbox, OneDrive folders
   - Browser history
```

### Malware Persistence

```
1. Revisar:
   - Startup folders
   - Registry Run keys (si parseado)
   - Scheduled tasks

2. Deleted files:
   - Malware borrado

3. Timeline:
   - Cuando aparecio malware
```

---

## Tips

```
Performance:
- Disk images en SSD
- Suficiente RAM
- No todos los modulos siempre

Workflow:
- Empezar con Recent Activity
- Luego keyword search
- Timeline para correlacion

Documentacion:
- Usar tags consistentemente
- Comentar hallazgos importantes
- Generar reporte al final
```

---

## Preguntas de Repaso

1. **Que modulo usas para recuperar archivos borrados?**
2. **Como buscas terminos especificos en todo el disco?**
3. **Que muestra la vista Timeline?**
