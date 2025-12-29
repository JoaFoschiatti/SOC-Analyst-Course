---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 4
status: not-started
difficulty: intermediate
tags:
  - concepto
  - contencion
  - erradicacion
  - recuperacion
---

# Contencion, Erradicacion y Recuperacion

## Resumen

> [!abstract] En una frase
> Contencion limita el daño, erradicacion elimina la amenaza, y recuperacion restaura sistemas a operacion normal.

---

## Contencion

### Corto Plazo (minutos)
```
Endpoint: Aislar via EDR, desconectar red
Red: Bloquear IP/dominio en firewall
Cuenta: Deshabilitar, forzar logout
Email: Quarantine mensajes
```

### Largo Plazo (horas/dias)
```
Segmentar red, bloqueos permanentes,
aumentar logging, restricciones adicionales
```

---

## Preservar Evidencia ANTES de Contener

```
Memoria: Memory dump (WinPmem, DumpIt)
Disco: Triage collection (KAPE, CyLR)
Red: PCAP, NetFlow, firewall logs
Screenshots: Pantalla, ransom notes
```

---

## Erradicacion

```
□ Remover malware y artefactos
□ Eliminar persistence (registry, tasks, services)
□ Reset passwords comprometidas
□ Patch vulnerabilidades
□ Cerrar backdoors
```

---

## Recuperacion

```
Opciones:
1. Clean/Repair - Rapido, riesgo residuos
2. Rebuild - Reinstalar OS, mas seguro
3. Restore Backup - Verificar backup limpio

Validacion:
□ Scan limpio
□ IOC scan negativo
□ Funcionalidad OK
□ Monitoreo aumentado 48h
```

---

## Preguntas de Repaso

1. **Por que preservar evidencia antes de contener?**
2. **Diferencia entre contencion corto y largo plazo?**
3. **Cuando rebuild vs repair?**
