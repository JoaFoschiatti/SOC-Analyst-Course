---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 9
status: not-started
difficulty: intermediate
tags:
  - playbook
  - brute-force
  - authentication
  - incident-response
---

# Playbook: Brute Force Attack

## Resumen

> [!abstract] En una frase
> Procedimiento para detectar, investigar y responder a ataques de fuerza bruta contra sistemas de autenticacion.

---

## Metadata

```
Tipo: Brute Force / Password Attack
Severidad Default: Media-Alta
Tiempo Estimado: 30-90 minutos
Owner: SOC Team
Version: 1.0
```

---

## Tipos de Ataques

```
1. Simple Brute Force
   - Probar todas las combinaciones
   - Muy lento, facil de detectar

2. Dictionary Attack
   - Lista de passwords comunes
   - Mas rapido, comun

3. Password Spraying
   - 1 password vs muchos usuarios
   - Evita lockouts
   - Dificil de detectar

4. Credential Stuffing
   - Credenciales de breaches
   - Usuario:password pairs
   - Muy efectivo si hay reuso
```

---

## Flujo General

```
┌─────────────┐
│   ALERTA    │
│ Failed Auth │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  ANALIZAR   │
│   PATRON    │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│         TIPO DE ATAQUE?             │
├───────────┬───────────┬─────────────┤
│  EXTERNO  │ INTERNO   │  LATERAL    │
│     ▼     │     ▼     │      ▼      │
│  BLOQUEAR │INVESTIGAR │  CONTENER   │
│    IP     │  ORIGEN   │  ENDPOINT   │
└───────────┴───────────┴─────────────┘
       │
       ▼
┌─────────────┐
│  VERIFICAR  │
│ COMPROMISE  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  REMEDIAR   │
└─────────────┘
```

---

## Fase 1: Deteccion

### Indicadores Tipicos

```
□ Multiple failed logins desde misma IP
□ Failed logins a multiples cuentas
□ Failed logins seguidos de success
□ Logins desde ubicaciones inusuales
□ Logins fuera de horario

Thresholds sugeridos:
- 5+ fails en 5 min → Alerta
- 10+ fails en 1 hora → Alerta alta
- 50+ fails cualquier tiempo → Investigar
```

### Fuentes de Datos

```
Windows:
- Event 4625: Failed logon
- Event 4624: Successful logon
- Event 4771: Kerberos pre-auth failed

Linux:
- /var/log/auth.log
- /var/log/secure
- Failed password for...

Aplicaciones:
- Web application logs
- VPN logs
- O365/Azure AD Sign-in logs
```

---

## Fase 2: Analisis

```
□ 2.1 Recolectar eventos relacionados:

      Query SIEM (ejemplo Splunk):
      index=security EventCode=4625
      | stats count by src_ip, user, dest
      | where count > 5

□ 2.2 Analizar patron:

      Preguntas:
      - Cuantos intentos?
      - Cuantas cuentas targeted?
      - Desde cuantas IPs?
      - Hubo exito eventual?
      - Que sistema es el target?

□ 2.3 Clasificar tipo de ataque:

      ┌─────────────────────────────────────────┐
      │ 1 IP → 1 cuenta, muchos intentos        │
      │ = Simple brute force                    │
      ├─────────────────────────────────────────┤
      │ 1 IP → muchas cuentas, pocos intentos   │
      │ = Password spraying                     │
      ├─────────────────────────────────────────┤
      │ Muchas IPs → muchas cuentas             │
      │ = Distributed / Credential stuffing     │
      ├─────────────────────────────────────────┤
      │ IP interna → otros sistemas internos    │
      │ = Lateral movement / Compromiso         │
      └─────────────────────────────────────────┘
```

---

## Fase 3: Determinar Origen

### Ataque Externo

```
□ 3.1 Verificar IP origen:
      - GeoIP location
      - Reputation (AbuseIPDB, VirusTotal)
      - Es proxy/VPN/Tor?
      - ASN information

□ 3.2 Verificar si IP es legitima:
      - Empleado remoto?
      - Vendor conocido?
      - Oficina remota?

      → Si legitima, puede ser credential stuffing
        de credenciales robadas
```

### Ataque Interno

```
□ 3.3 Si IP es interna:

      ALERTA ROJA - Posible compromiso

      - Que host es esa IP?
      - Quien es el usuario logueado?
      - Hay malware en ese host?
      - Es actividad del usuario o automatizada?

□ 3.4 Investigar el host origen:
      - Revisar procesos
      - Revisar conexiones
      - Revisar eventos recientes
```

---

## Fase 4: Verificar Compromiso

```
□ 4.1 CRITICO - Hubo login exitoso?

      Buscar Event 4624 despues de los 4625
      para las mismas cuentas

      index=security (EventCode=4624 OR EventCode=4625)
      | transaction user maxspan=1h
      | where eventcount > 1

□ 4.2 Si hubo exito, verificar:
      - Es horario normal del usuario?
      - Es ubicacion normal?
      - Que hizo despues del login?
      - Accedio a datos sensibles?
      - Creo persistence?

□ 4.3 Revisar actividad post-login:
      - Cambios de password
      - Creacion de cuentas
      - Acceso a archivos
      - Email forwarding rules
```

---

## Fase 5: Contencion

### Ataque Externo (sin compromiso)

```
□ 5.1 Bloquear IP(s) atacante:
      - Firewall perimetral
      - WAF
      - Fail2ban (si aplica)

□ 5.2 Considerar geo-blocking:
      - Si ataques de paises sin negocio
      - Bloquear rangos completos

□ 5.3 Implementar rate limiting:
      - Limitar intentos por IP
      - Aumentar delays despues de fails
```

### Ataque con Compromiso Confirmado

```
□ 5.4 Deshabilitar cuenta comprometida:
      - Disable en AD
      - Revocar tokens/sessions

□ 5.5 Si origen es interno:
      - Aislar endpoint sospechoso
      - Seguir [[Playbook-Malware]]

□ 5.6 Reset password obligatorio:
      - Para cuenta comprometida
      - Considerar reset masivo si spraying exitoso
```

---

## Fase 6: Remediacion

```
□ 6.1 Para cuentas afectadas:
      - Forzar cambio de password
      - Habilitar MFA si no tiene
      - Revisar sesiones activas
      - Verificar no hay backdoors (email rules, etc)

□ 6.2 Mejorar controles:
      - Implementar account lockout
      - Configurar rate limiting
      - Aumentar logging
      - Considerar CAPTCHA

□ 6.3 Actualizar detecciones:
      - Ajustar thresholds si muy ruidoso
      - Agregar IPs a watchlist
      - Crear alertas especificas
```

---

## Fase 7: Documentacion

```
□ 7.1 Documentar incidente:
      - Timeline de ataques
      - IPs origen
      - Cuentas targetadas
      - Hubo compromiso?
      - Acciones tomadas

□ 7.2 IOCs a guardar:
      - IPs atacantes
      - User agents usados
      - Patrones de ataque

□ 7.3 Cerrar ticket con clasificacion:
      - Brute Force Blocked
      - Brute Force con Compromiso
      - False Positive (testing, etc)
```

---

## Queries de Deteccion

```sql
# Splunk - Failed logins por IP
index=security EventCode=4625
| stats count by src_ip, user
| where count > 5
| sort -count

# Splunk - Password Spray Detection
index=security EventCode=4625
| bucket _time span=5m
| stats dc(user) as unique_users, count by src_ip, _time
| where unique_users > 10

# Splunk - Successful after Failed
index=security (EventCode=4625 OR EventCode=4624)
| transaction user maxspan=30m
| search EventCode=4625 EventCode=4624
| table _time, user, src_ip, EventCode

# KQL - Azure AD Brute Force
SigninLogs
| where ResultType != 0
| summarize FailedAttempts=count() by IPAddress, UserPrincipalName
| where FailedAttempts > 5
```

---

## Criterios de Escalacion

```
Escalar a Tier 2 / IR si:
□ Compromiso confirmado
□ Ataque desde IP interna
□ Multiples cuentas comprometidas
□ Cuenta privilegiada targeted
□ Patrones de APT
□ Data access post-compromiso
```

---

## Prevencion

```
Implementar:
□ MFA en todas las cuentas
□ Account lockout policies
□ Password complexity requirements
□ Monitoreo de breached passwords
□ Rate limiting en aplicaciones
□ Geo-blocking donde posible
□ Regular password rotation (controversial)
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre brute force y password spray?**
2. **Que indica un ataque desde IP interna?**
3. **Que hacer si hubo login exitoso despues de fails?**
