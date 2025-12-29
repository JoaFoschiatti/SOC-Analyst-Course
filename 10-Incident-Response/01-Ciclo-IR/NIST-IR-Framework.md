---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - nist
  - framework
  - incident-response
---

# NIST Incident Response Framework

## Resumen

> [!abstract] En una frase
> El framework NIST SP 800-61 define 4 fases para respuesta a incidentes: Preparacion, Deteccion y Analisis, Contencion/Erradicacion/Recuperacion, y Actividad Post-Incidente.

---

## Las 4 Fases

```
┌─────────────────────────────────────────────────────────────┐
│                 CICLO DE RESPUESTA NIST                     │
└─────────────────────────────────────────────────────────────┘

    ┌──────────────────────────────────────────────────────┐
    │                 1. PREPARACION                        │
    │        Estar listo antes de que ocurra               │
    └────────────────────────┬─────────────────────────────┘
                             │
                             ▼
    ┌──────────────────────────────────────────────────────┐
    │           2. DETECCION Y ANALISIS                     │
    │        Identificar y entender el incidente           │
    └────────────────────────┬─────────────────────────────┘
                             │
                             ▼
    ┌──────────────────────────────────────────────────────┐
    │    3. CONTENCION, ERRADICACION Y RECUPERACION        │
    │        Limitar, eliminar y restaurar                 │
    └────────────────────────┬─────────────────────────────┘
                             │
                             ▼
    ┌──────────────────────────────────────────────────────┐
    │          4. ACTIVIDAD POST-INCIDENTE                  │
    │        Aprender y mejorar                            │
    └──────────────────────────────────────────────────────┘
```

---

## Fase 1: Preparacion

```
Elementos clave:
- Equipo IR formado y entrenado
- Playbooks documentados
- Herramientas listas (SIEM, EDR, forensics)
- Contactos actualizados
- Ejercicios regulares (tabletops)
```

## Fase 2: Deteccion y Analisis

```
Actividades:
- Detectar via SIEM/EDR/usuarios
- Determinar si es incidente real
- Clasificar tipo y severidad
- Documentar hallazgos
- Notificar stakeholders
```

## Fase 3: Contencion, Erradicacion, Recuperacion

```
Contencion: Limitar el daño (aislar, bloquear)
Erradicacion: Eliminar amenaza (remover malware, patch)
Recuperacion: Restaurar sistemas (rebuild, restore)
```

## Fase 4: Post-Incidente

```
- Lessons learned meeting
- Documentar timeline completo
- Actualizar playbooks
- Implementar mejoras
```

---

## Severidad de Incidentes

```
CRITICO (P1): Ransomware, data breach, sistemas criticos
ALTO (P2): Malware activo, lateral movement
MEDIO (P3): Malware contenido, phishing sin impacto
BAJO (P4): Intentos bloqueados, FPs investigados
```

---

## Preguntas de Repaso

1. **Cuales son las 4 fases del framework NIST?**
2. **Por que Preparacion es la fase mas importante?**
3. **Que se hace en Post-Incidente?**
