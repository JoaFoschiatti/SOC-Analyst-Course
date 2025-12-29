---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 2
status: not-started
difficulty: beginner
tags:
  - concepto
  - threat-intelligence
  - piramide-dolor
---

# Piramide del Dolor

## Resumen

> [!abstract] En una frase
> La Piramide del Dolor clasifica los indicadores de compromiso segun el costo que representa para el atacante cambiarlos, desde trivial (hashes) hasta muy dificil (TTPs).

---

## Concepto

```
Creada por David Bianco (2013)

Pregunta central:
"Si detectamos/bloqueamos este indicador,
cuanto le duele al atacante?"

Objetivo:
Enfocar esfuerzos en indicadores que
causan mayor impacto al adversario
```

---

## La Piramide

```
                    △
                   /|\
                  / | \
                 /  |  \
                /  TTPs  \        ← MUY DIFICIL
               /____|____\           de cambiar
              /     |     \
             /   Tools    \       ← DIFICIL
            /______|______\
           /       |       \
          / Network/Host   \      ← MOLESTO
         /   Artifacts      \
        /_________|_________\
       /          |          \
      /      Domain Names     \   ← SIMPLE
     /___________|___________\
    /            |            \
   /       IP Addresses        \  ← FACIL
  /______________|______________\
 /               |               \
/           Hash Values           \ ← TRIVIAL
/_______________|_________________\
```

---

## Niveles Detallados

### Hash Values (Trivial)

```
Que son:
- MD5, SHA1, SHA256 de archivos maliciosos
- Identifican un archivo exacto

Esfuerzo del atacante para cambiar:
- Modificar 1 byte = nuevo hash
- Agregar espacio en blanco
- Recompilar malware
- Segundos de trabajo

Uso defensivo:
✓ Bloquear malware conocido
✗ No detecta variantes
✗ Facil de evadir
```

### IP Addresses (Facil)

```
Que son:
- IPs de servidores C2
- IPs de scanning
- IPs de infraestructura atacante

Esfuerzo del atacante para cambiar:
- Comprar nuevo VPS
- Usar otro proveedor cloud
- Usar CDN/proxy
- Minutos u horas de trabajo

Uso defensivo:
✓ Bloquear IPs conocidas maliciosas
✗ IPs cambian frecuentemente
✗ Falsos positivos (IPs compartidas)
```

### Domain Names (Simple)

```
Que son:
- Dominios de phishing
- Dominios de C2
- Dominios de distribucion de malware

Esfuerzo del atacante para cambiar:
- Registrar nuevo dominio
- Usar DGA (Domain Generation Algorithm)
- Costo: ~$10 por dominio
- Horas de trabajo

Uso defensivo:
✓ Bloquear dominios maliciosos
✓ Algo mas persistente que IPs
✗ DGA genera miles de dominios
✗ Dominios legitimos comprometidos
```

### Network/Host Artifacts (Molesto)

```
Que son:
- User-Agents especificos
- Patrones de trafico (beacon intervals)
- URIs caracteristicos
- Archivos creados en ubicaciones especificas
- Cambios en registry

Esfuerzo del atacante para cambiar:
- Modificar codigo del malware
- Cambiar configuracion de herramientas
- Requiere desarrollo
- Dias de trabajo

Uso defensivo:
✓ Detecta variantes del mismo malware
✓ Mas resistente a cambios simples
✓ Buen balance esfuerzo/valor
```

### Tools (Dificil)

```
Que son:
- Malware especifico (Cobalt Strike, Mimikatz)
- Herramientas custom del grupo
- Exploits utilizados

Esfuerzo del atacante para cambiar:
- Desarrollar nueva herramienta
- Reescribir malware
- Encontrar nuevos exploits
- Semanas/meses de trabajo

Uso defensivo:
✓ Detecta grupo/campana especifica
✓ Atribucion mas facil
✓ Defensas mas duraderas
```

### TTPs (Muy Dificil)

```
Que son:
- Tacticas: Por que (objetivo)
- Tecnicas: Que (metodo)
- Procedimientos: Como (implementacion)

Ejemplos:
- "Usa spear-phishing con macros Office"
- "Escala privilegios via DLL hijacking"
- "Exfiltra via DNS tunneling"

Esfuerzo del atacante para cambiar:
- Cambiar metodologia completa
- Reentrenar operadores
- Desarrollar nuevas capacidades
- Meses/años de trabajo

Uso defensivo:
✓ Detecta comportamiento, no indicadores
✓ Mas resistente a evasion
✓ Detecta variantes desconocidas
✓ Mayor impacto en operaciones adversarias
```

---

## Aplicacion Practica

### Priorizar Detecciones

```
Enfoque tradicional:
"Tengo 10,000 hashes maliciosos,
los bloqueo todos"
→ Baja efectividad, atacante cambia hashes

Enfoque con Piramide:
"El grupo APT28 usa macro → powershell → C2"
→ Detecto el TTP, funciona contra variantes
```

### Estrategia de Capas

```
Layer 1 (Base):
- IOCs tradicionales (hashes, IPs)
- Actualizados frecuentemente
- Catch conocidos

Layer 2 (Media):
- Artifacts de red/host
- User-Agents, URIs, paths
- Detecta variantes

Layer 3 (Top):
- TTPs y comportamiento
- Reglas MITRE ATT&CK
- Threat hunting
→ Maxima efectividad
```

### Ejemplo Real

```
Amenaza: Emotet

Nivel Hash:
- 10 nuevos hashes por hora
- Imposible mantener actualizado

Nivel IP/Domain:
- 50+ C2 servers rotativos
- DGA genera cientos de dominios

Nivel Artifact:
- Excel con macro → PowerShell
- Registry persistence en Run key
- Trafico HTTP especifico
→ Mas estable

Nivel TTP:
- Phishing con documento adjunto
- Macro descarga payload
- Persistence via registry/tasks
- C2 HTTP con polling regular
→ Detecta cualquier variante
```

---

## Integracion en SOC

### Alertas por Nivel

```
Hash/IP/Domain:
- Severidad: Media
- Accion: Investigar, posible FP
- Enriquecer con contexto

Artifact:
- Severidad: Alta
- Accion: Investigar urgente
- Mas confianza en deteccion

TTP:
- Severidad: Muy Alta
- Accion: Respuesta inmediata
- Alta probabilidad de incidente
```

### Threat Hunting

```
Enfocarse en TTPs:
1. Elegir TTP relevante (ej: T1059.001 PowerShell)
2. Desarrollar hipotesis
3. Buscar evidencia en logs
4. Si encuentra → investigar
5. Si no → mejorar visibilidad
```

---

## Preguntas de Repaso

1. **Por que los hashes estan en la base de la piramide?**
2. **Que ventaja tienen las detecciones basadas en TTPs?**
3. **Como aplicarias la piramide al priorizar detecciones?**

