---
created: 2025-01-01
type: lesson
module: 05-Tipos-Ataques
lesson: 3
status: not-started
difficulty: beginner
tags:
  - concepto
  - ataques
  - social-engineering
  - pretexting
---

# Otras Tecnicas de Ingenieria Social

## Resumen

> [!abstract] En una frase
> La ingenieria social abarca multiples tecnicas mas alla del phishing, incluyendo pretexting, baiting, tailgating y otras manipulaciones psicologicas.

---

## Pretexting

### Definicion

Crear un escenario falso (pretexto) para obtener informacion o acceso.

### Ejemplos

```
Escenario 1: "Soporte de TI"
"Hola, soy del helpdesk. Tenemos un problema con tu cuenta
y necesito verificar tu password para solucionarlo."

Escenario 2: "Auditor externo"
"Soy del equipo de auditoria de la empresa X. Necesito acceso
al data center para completar la revision anual."

Escenario 3: "Nuevo empleado"
"Es mi primer dia, me enviaron a buscar la lista de empleados
del departamento de finanzas."
```

### Por que Funciona

```
✓ Autoridad (pretende ser alguien con poder)
✓ Urgencia (necesita la info ahora)
✓ Familiaridad (usa jerga/nombres internos)
✓ Reciprocidad (ofrece algo a cambio)
```

---

## Baiting

### Definicion

Dejar "cebo" tentador para que la victima tome una accion.

### Ejemplos

```
Fisico:
- USB con etiqueta "Salarios 2025" en estacionamiento
- CD "Fotos privadas" en recepcion
- Laptop "olvidada" en cafeteria

Digital:
- "Descarga gratis de software premium"
- "Peliculas gratis" con malware
- Torrent de software pirata con backdoor
```

### Flujo de Ataque

```
1. Atacante prepara USB con malware
2. USB tiene autorun o archivo tentador
3. Victima encuentra USB
4. Victima conecta USB a computadora
5. Malware se ejecuta automaticamente o victima abre archivo
6. Atacante tiene acceso
```

---

## Tailgating / Piggybacking

### Definicion

Seguir a una persona autorizada a traves de puertas de seguridad.

### Escenario

```
Atacante espera fuera del edificio
     ↓
Empleado pasa su badge y abre puerta
     ↓
Atacante: "Disculpa, ¿me sostienes? Se me olvidó el badge"
     ↓
Empleado sostiene puerta por cortesia
     ↓
Atacante dentro del edificio sin autorizacion
```

### Variantes

```
- Disfraz de delivery/mensajero
- Cargando cajas (manos ocupadas)
- Vestimenta de mantenimiento
- Pretexto de reunion urgente
```

---

## Quid Pro Quo

### Definicion

Ofrecer algo a cambio de informacion o acceso.

### Ejemplo

```
Atacante llama a empleados aleatorios:

"Hola, soy de soporte tecnico. Estamos haciendo mejoras
de seguridad. Si me das acceso remoto a tu computadora
por 5 minutos, tu internet sera mas rapido."

Victima da acceso → Atacante instala backdoor
```

---

## Impersonation

### Definicion

Hacerse pasar por otra persona.

### Personas Comunes de Suplantar

```
Autoridad:
- Policia / Gobierno
- Ejecutivo de la empresa
- Auditor

Servicio:
- Soporte tecnico
- Proveedor
- Delivery

Confianza:
- Colega de otra oficina
- Amigo de un conocido
```

---

## Shoulder Surfing

### Definicion

Observar por encima del hombro para ver informacion.

### Que Buscan

```
- PINs en cajeros
- Passwords al escribir
- Datos en pantalla
- Documentos en escritorio
- Conversaciones telefonicas
```

### Proteccion

```
- Filtros de privacidad para pantallas
- Conciencia en lugares publicos
- No discutir info sensible en voz alta
```

---

## Dumpster Diving

### Definicion

Buscar informacion en la basura.

### Que Buscan

```
- Documentos sin destruir
- Post-its con passwords
- Organigramas
- Manuales tecnicos
- Hardware descartado
```

### Proteccion

```
- Politica de shredding
- Destruccion segura de hardware
- Limpieza de escritorio
```

---

## Watering Hole

### Definicion

Comprometer sitio web frecuentado por el objetivo.

### Proceso

```
1. Identificar sitio que visita el target
   (foro de industria, blog especializado)
2. Comprometer el sitio web
3. Inyectar exploit o redirect
4. Target visita sitio y es comprometido
5. Atacante tiene acceso
```

---

## Principios Psicologicos

### Por que Funciona la Ingenieria Social

| Principio | Descripcion | Ejemplo |
|-----------|-------------|---------|
| **Autoridad** | Obedecemos a figuras de autoridad | "Soy del departamento legal" |
| **Urgencia** | Bajo presion cometemos errores | "Necesito esto en 10 minutos" |
| **Miedo** | El miedo nubla el juicio | "Tu cuenta sera suspendida" |
| **Reciprocidad** | Devolvemos favores | "Te ayudo si me ayudas" |
| **Social Proof** | Hacemos lo que otros hacen | "Todos tus colegas ya lo hicieron" |
| **Liking** | Ayudamos a quienes nos agradan | Atacante amigable y simpatico |

---

## Relevancia SOC

### Detectar Intentos

```
Canales de reporte:
- Llamadas sospechosas a helpdesk
- Visitantes sin cita
- USBs encontrados
- Emails inusuales de "colegas"

Red flags:
- Urgencia excesiva
- Evita procedimientos normales
- Pide info que no deberia necesitar
- Historia inconsistente
```

### Respuesta

```
1. Documentar el intento
2. No confrontar directamente
3. Escalar a seguridad/management
4. Preservar evidencia
5. Alertar a otros potenciales targets
6. Revisar logs relacionados
```

### Metricas

```
- Intentos reportados por empleados
- Resultado de simulaciones
- Tiempo de reporte
- USB tests (cuantos reportados vs conectados)
```

### MITRE ATT&CK

```
T1566 - Phishing (varias subtecnicas)
T1189 - Drive-by Compromise (watering hole)
T1091 - Replication Through Removable Media (USB)
T1199 - Trusted Relationship
```

---

## Preguntas de Repaso

1. **Que es pretexting y como se diferencia de phishing?**
2. **Como funciona un ataque de baiting con USB?**
3. **Cuales son los principios psicologicos usados en ingenieria social?**

