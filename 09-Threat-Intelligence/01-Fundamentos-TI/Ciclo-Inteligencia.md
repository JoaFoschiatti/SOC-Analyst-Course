---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 3
status: not-started
difficulty: beginner
tags:
  - concepto
  - threat-intelligence
  - ciclo
---

# Ciclo de Inteligencia

## Resumen

> [!abstract] En una frase
> El ciclo de inteligencia es el proceso continuo de planificacion, recoleccion, procesamiento, analisis, diseminacion y retroalimentacion que transforma datos brutos en inteligencia accionable.

---

## Las 6 Fases

```
     ┌──────────────────────────────────────────┐
     │                                          │
     ▼                                          │
┌─────────────┐                                 │
│ PLANEACION  │                                 │
│ Y DIRECCION │                                 │
└──────┬──────┘                                 │
       │                                        │
       ▼                                        │
┌─────────────┐                                 │
│ RECOLECCION │                                 │
└──────┬──────┘                                 │
       │                                        │
       ▼                                        │
┌─────────────┐                                 │
│PROCESAMIENTO│                                 │
└──────┬──────┘                                 │
       │                                        │
       ▼                                        │
┌─────────────┐                                 │
│  ANALISIS   │                                 │
└──────┬──────┘                                 │
       │                                        │
       ▼                                        │
┌─────────────┐                                 │
│DISEMINACION │                                 │
└──────┬──────┘                                 │
       │                                        │
       ▼                                        │
┌─────────────┐                                 │
│  FEEDBACK   │─────────────────────────────────┘
└─────────────┘
```

---

## Fase 1: Planeacion y Direccion

### Objetivo

```
Definir:
- Que necesitamos saber?
- Por que lo necesitamos?
- Quien lo usara?
- En que formato?
- Con que urgencia?
```

### Priority Intelligence Requirements (PIRs)

```
Preguntas clave para el negocio:

1. Que actores de amenaza son relevantes para nosotros?
   - Por sector
   - Por geografia
   - Por motivacion

2. Que campanas activas nos afectan?
   - Targeting similar
   - Vectores que usamos

3. Que vulnerabilidades son explotadas activamente?
   - En nuestra tecnologia
   - En nuestro sector

4. Que TTPs debemos detectar prioritariamente?
   - Mas usados
   - Mas impactantes
```

### Ejemplo

```
Organizacion: Banco en LATAM

PIRs definidos:
1. Que grupos APT atacan sector financiero en LATAM?
2. Campanas activas de troyanos bancarios?
3. Vulnerabilidades explotadas en Swift/core banking?
4. TTPs de grupos como FIN7, Carbanak, Lazarus?
```

---

## Fase 2: Recoleccion

### Fuentes

```
HUMINT (Human Intelligence):
- Informantes
- Conferencias
- Dark web forums

SIGINT (Signals Intelligence):
- Honeypots propios
- Network monitoring
- Malware analysis

OSINT (Open Source):
- Threat feeds publicos
- Reportes de vendors
- Blogs de investigacion
- Social media
- CVE databases

Internas:
- SIEM/EDR logs
- Incidentes previos
- IR reports
```

### Herramientas de Recoleccion

```
Feeds automatizados:
- TAXII servers
- API integrations
- RSS feeds

Manuales:
- Investigacion en dark web
- Analisis de malware
- Lectura de reportes

Plataformas:
- MISP
- OpenCTI
- TheHive/Cortex
```

---

## Fase 3: Procesamiento

### Objetivo

```
Convertir datos crudos en formato utilizable:
- Limpiar datos
- Normalizar formatos
- Estructurar informacion
- Eliminar duplicados
- Validar calidad
```

### Actividades

```
1. Parsing
   - Extraer IOCs de reportes PDF
   - Parsear logs de sandbox

2. Normalizacion
   - IPs en formato consistente
   - Timestamps en UTC
   - Hashes en mayusculas/minusculas

3. Enriquecimiento
   - GeoIP
   - WHOIS
   - VirusTotal lookup
   - Categorization

4. De-duplicacion
   - Eliminar IOCs repetidos
   - Consolidar fuentes
```

### Ejemplo

```
Input: Reporte PDF de campana malware

Procesamiento:
1. Extraer IOCs con regex
   - Hashes: 5 SHA256
   - IPs: 3 C2 servers
   - Dominios: 2 domains

2. Normalizar
   - Hashes a lowercase
   - IPs validadas

3. Enriquecer
   - VirusTotal: 3 hashes conocidos
   - GeoIP: IPs en Rusia y Ucrania

4. Estructurar en STIX

Output: Objetos STIX listos para usar
```

---

## Fase 4: Analisis

### Objetivo

```
Transformar informacion en inteligencia:
- Que significa esto?
- Por que importa?
- Que debemos hacer?
```

### Tecnicas de Analisis

```
Analisis de Patrones:
- Que tienen en comun estos IOCs?
- Hay campana coordinada?

Atribucion:
- Quien esta detras?
- Que grupo/actor?

Tendencias:
- Aumentando o disminuyendo?
- Nuevas tecnicas emergentes?

Gap Analysis:
- Que no sabemos?
- Donde necesitamos mas datos?

Hypothesis Testing:
- Nuestra teoria se confirma?
- Evidencia suficiente?
```

### Frameworks de Analisis

```
Diamond Model:
- Adversary
- Capability
- Infrastructure
- Victim

MITRE ATT&CK:
- Mapear TTPs observados
- Identificar gaps de deteccion

Kill Chain:
- En que fase esta el ataque?
- Como interrumpir?
```

### Ejemplo

```
Datos procesados:
- 5 hashes de malware
- 3 C2 IPs en Rusia
- Victimas en sector financiero

Analisis:
1. Malware = Emotet (por codigo)
2. C2 infrastructure = Epoch 4 botnet
3. Campana activa desde hace 2 semanas
4. Target: Bancos LATAM via phishing

Conclusion:
"Emotet Epoch 4 campana activa targetea
bancos LATAM con phishing. IOCs adjuntos.
Recomendar bloqueo inmediato y awareness."
```

---

## Fase 5: Diseminacion

### Objetivo

```
Entregar inteligencia a quien la necesita:
- Formato correcto
- Audiencia correcta
- Tiempo correcto
- Canal correcto
```

### Formatos por Audiencia

```
Ejecutivos:
- Briefings de 1 pagina
- Tendencias high-level
- Impacto al negocio

SOC/IR:
- IOCs automatizados
- Playbooks
- Alertas en SIEM

Threat Hunters:
- Reportes detallados
- TTPs con ejemplos
- Hipotesis de hunting
```

### Canales

```
Automatizado:
- STIX/TAXII feeds
- API integrations
- SIEM enrichment

Manual:
- Email reports
- Briefings
- Dashboards
- Wiki/knowledge base
```

---

## Fase 6: Feedback

### Objetivo

```
Evaluar efectividad:
- La inteligencia fue util?
- Se uso en decisiones?
- Que faltó?
- Que mejorar?
```

### Metricas

```
Cuantitativas:
- IOCs que generaron alertas
- Incidentes prevenidos
- Tiempo de respuesta

Cualitativas:
- Feedback de analistas
- Satisfaccion de stakeholders
- Relevancia percibida
```

### Loop de Mejora

```
1. Recolectar feedback
2. Analizar gaps
3. Ajustar PIRs si necesario
4. Mejorar fuentes
5. Refinar procesos
6. Repetir ciclo
```

---

## Ciclo Continuo

```
El ciclo nunca termina:
- Amenazas evolucionan
- Prioridades cambian
- Nueva informacion disponible
- Feedback mejora proceso

Frecuencia:
- Tactica: Diario/semanal
- Operacional: Semanal/mensual
- Estrategica: Trimestral/anual
```

---

## Preguntas de Repaso

1. **Cuales son las 6 fases del ciclo de inteligencia?**
2. **Que son los PIRs y por que son importantes?**
3. **Como difiere la diseminacion para ejecutivos vs SOC?**

