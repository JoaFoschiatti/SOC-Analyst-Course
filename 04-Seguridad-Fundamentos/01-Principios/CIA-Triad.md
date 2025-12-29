---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - seguridad
  - cia-triad
  - fundamentos
---

# CIA Triad (Triada CIA)

## Resumen

> [!abstract] En una frase
> La Triada CIA (Confidencialidad, Integridad, Disponibilidad) es el modelo fundamental de seguridad que define los tres objetivos principales que toda estrategia de seguridad debe proteger.

---

## Los Tres Pilares

```
                    ┌─────────────────┐
                    │ CONFIDENTIALITY │
                    │ (Confidencialidad)│
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
    ┌─────────────────┐           ┌─────────────────┐
    │    INTEGRITY    │           │  AVAILABILITY   │
    │   (Integridad)  │           │(Disponibilidad) │
    └─────────────────┘           └─────────────────┘
```

---

## Confidentiality (Confidencialidad)

### Definicion

**Solo las personas autorizadas pueden acceder a la informacion.**

### Amenazas

- Robo de credenciales
- Escucha de trafico (sniffing)
- Ingenieria social
- Acceso no autorizado a bases de datos

### Controles

| Control | Descripcion |
|---------|-------------|
| **Cifrado** | Datos ilegibles sin la clave |
| **Control de acceso** | Solo usuarios autorizados |
| **Clasificacion de datos** | Niveles de sensibilidad |
| **MFA** | Autenticacion multifactor |

### Ejemplos

```
✓ HTTPS cifra trafico web
✓ Passwords hasheados en base de datos
✓ VPN para conexiones remotas
✓ Permisos de archivos restrictivos
```

---

## Integrity (Integridad)

### Definicion

**Los datos no han sido modificados de forma no autorizada.**

### Amenazas

- Manipulacion de datos
- Malware que modifica archivos
- Man-in-the-middle
- Corrupcion de datos

### Controles

| Control | Descripcion |
|---------|-------------|
| **Hashing** | Verificar que datos no cambiaron |
| **Firmas digitales** | Autenticar origen |
| **Control de versiones** | Tracking de cambios |
| **Checksums** | Verificar integridad de archivos |

### Ejemplos

```
✓ SHA256 hash de archivo descargado
✓ Firma GPG en software
✓ Logs inmutables
✓ Backups con verificacion
```

---

## Availability (Disponibilidad)

### Definicion

**Los sistemas y datos estan accesibles cuando se necesitan.**

### Amenazas

- Ataques DDoS
- Fallas de hardware
- Desastres naturales
- Ransomware

### Controles

| Control | Descripcion |
|---------|-------------|
| **Redundancia** | Sistemas duplicados |
| **Backups** | Copias de seguridad |
| **Load balancing** | Distribuir carga |
| **DRP** | Plan de recuperacion |

### Ejemplos

```
✓ Servidores en multiples data centers
✓ RAID para discos
✓ CDN para distribuir contenido
✓ UPS para cortes de energia
```

---

## Balanceando CIA

> [!warning] Trade-offs
> Los tres pilares a veces entran en conflicto. Mejorar uno puede afectar a otro.

### Ejemplos de Trade-offs

| Mejora | Posible Impacto |
|--------|-----------------|
| Mas cifrado (C) | Menor rendimiento (A) |
| Backups frecuentes (A) | Mas puntos de fuga (C) |
| Acceso restringido (C) | Menos disponible (A) |

### Balance Segun Contexto

```
Hospital:      A > C > I  (Disponibilidad critica)
Banco:         C > I > A  (Confidencialidad critica)
Periodico:     I > A > C  (Integridad de noticias)
```

---

## Relevancia SOC

### Clasificar Incidentes por CIA

| Incidente | Impacto Principal |
|-----------|-------------------|
| Data breach | Confidencialidad |
| Website defacement | Integridad |
| DDoS attack | Disponibilidad |
| Ransomware | Disponibilidad + Integridad |
| Phishing | Confidencialidad |

### Preguntas de Triaje

Al analizar una alerta, preguntate:

1. **Confidencialidad**: Se expuso informacion sensible?
2. **Integridad**: Se modificaron datos o sistemas?
3. **Disponibilidad**: Hay servicios afectados?

### Priorizar Respuesta

```
Impacto en CIA → Determina severidad → Define SLA de respuesta
```

---

## Extensiones de CIA

### CIA + AAA

Algunos frameworks agregan:
- **Autenticacion** - Verificar identidad
- **Autorizacion** - Verificar permisos
- **Auditoria** - Registrar acciones

### Parkerian Hexad

6 elementos de seguridad:
1. Confidencialidad
2. Integridad
3. Disponibilidad
4. Posesion
5. Autenticidad
6. Utilidad

---

## Preguntas de Repaso

1. **Que ataque afecta principalmente la disponibilidad?**
2. **Como protege el hashing la integridad?**
3. **Cual es un ejemplo de trade-off entre confidencialidad y disponibilidad?**

