---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 3
status: not-started
difficulty: intermediate
tags:
  - concepto
  - deteccion
  - analisis
  - incident-response
---

# Deteccion y Analisis de Incidentes

## Resumen

> [!abstract] En una frase
> La fase de deteccion identifica eventos de seguridad, determina si son incidentes reales, y establece su alcance y severidad.

---

## Fuentes de Deteccion

```
Automatizadas:          Manuales:
- SIEM alerts           - User reports
- EDR detections        - Threat hunting
- IDS/IPS               - External notifications
- Email gateway         - Vendor alerts
```

---

## Triage de 5 Minutos

```
1. LEER (30s): Que dice la alerta?
2. CONTEXTO (1m): Sistema critico? Usuario?
3. VERIFICAR (2m): FP conocido? Actividad relacionada?
4. DECIDIR (1m): FP/Investigar/Escalar
5. DOCUMENTAR (30s): Registrar decision
```

---

## Preguntas Clave del Analisis

```
Quien? - Usuario/atacante
Que?   - Tipo de incidente, sistemas afectados
Cuando? - Timeline de eventos
Como?  - Vector de entrada, tecnicas
Alcance? - Cuantos sistemas, que datos
```

---

## Red Flags - Escalar Inmediato

```
⚠ Ransomware note
⚠ Data exfiltration activa
⚠ C2 beaconing confirmado
⚠ Lateral movement
⚠ Credential dumping (LSASS)
⚠ Domain admin comprometido
```

---

## Timeline Analysis

```
TIMESTAMP | SOURCE | EVENT | DETAILS
──────────────────────────────────────
09:14:23 | Email | Phishing received
09:17:45 | Proxy | Click malicious URL
09:18:15 | Sysmon | Malware executed
09:20:00 | EDR | C2 connection
```

---

## Preguntas de Repaso

1. **Cuales son las principales fuentes de deteccion?**
2. **Que preguntas clave responde el analisis?**
3. **Cuando escalar inmediatamente?**
