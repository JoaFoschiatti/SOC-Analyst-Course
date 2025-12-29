---
created: 2025-01-01
modified: 2025-01-01
type: lesson
module: 01-Fundamentos-IT
lesson: 4
status: not-started
difficulty: beginner
tags:
  - concepto
  - fundamentos
  - hardware
related:
  - "[[Que-es-una-Computadora]]"
  - "[[Tipos-Software]]"
---

# Componentes de Hardware

## Resumen

> [!abstract] En una frase
> Los componentes de hardware son las partes fisicas de una computadora que trabajan juntas para procesar, almacenar y transmitir datos.

## Objetivos de Aprendizaje

- [ ] Identificar los componentes principales de hardware
- [ ] Entender la funcion de cada componente
- [ ] Conocer especificaciones basicas
- [ ] Relacionar hardware con artefactos de seguridad

---

## Contenido Principal

### Diagrama de Componentes

```
┌─────────────────────────────────────────────────────────────┐
│                      MOTHERBOARD                            │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │   CPU   │  │   RAM   │  │   RAM   │  │   GPU   │        │
│  │         │  │ Slot 1  │  │ Slot 2  │  │         │        │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │
│       │            │            │            │              │
│  ═════╧════════════╧════════════╧════════════╧═══════       │
│                         BUS                                 │
│  ═══════════════════════════════════════════════════        │
│       │            │            │            │              │
│  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐        │
│  │   SSD   │  │   HDD   │  │   NIC   │  │  USB    │        │
│  │         │  │         │  │(Network)│  │ Ports   │        │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
          │              │              │              │
     ┌────┴────┐    ┌────┴────┐    ┌────┴────┐    ┌────┴────┐
     │ Monitor │    │ Teclado │    │  Mouse  │    │Ethernet │
     └─────────┘    └─────────┘    └─────────┘    └─────────┘
```

### CPU (Central Processing Unit)

**Funcion**: Ejecuta instrucciones y procesa datos.

| Especificacion | Descripcion |
|----------------|-------------|
| Nucleos (Cores) | Unidades de procesamiento independientes |
| Frecuencia (GHz) | Velocidad de operacion |
| Cache | Memoria ultrarapida integrada |
| Arquitectura | x86, x64, ARM |

**Relevancia en Seguridad**:
- Alto uso de CPU puede indicar cryptominer
- Procesos sospechosos ejecutandose
- Instrucciones maliciosas en ejecucion

### RAM (Random Access Memory)

**Funcion**: Almacenamiento temporal de datos en uso.

| Tipo | Caracteristica |
|------|----------------|
| DDR4/DDR5 | Tecnologia actual |
| Volatil | Se borra al apagar |
| Velocidad | Muy rapida (nanosegundos) |

**Relevancia en Seguridad**:
- Contiene malware en ejecucion
- Procesos, conexiones, credenciales
- Memory forensics es critico en IR
- Malware "fileless" solo existe en RAM

> [!warning] Importante para IR
> Si sospechas de un incidente, NO apagues la maquina. La RAM contiene evidencia valiosa que se pierde al apagar.

### Almacenamiento

#### HDD (Hard Disk Drive)
- Mecanico, usa platos magneticos
- Mas lento pero mas barato
- Gran capacidad

#### SSD (Solid State Drive)
- Sin partes moviles
- Mucho mas rapido
- Mas caro por GB

**Relevancia en Seguridad**:
- Almacena archivos, logs, evidencia
- Persistencia de malware
- Artefactos forenses
- Puede ser cifrado (ransomware, BitLocker)

### NIC (Network Interface Card)

**Funcion**: Conecta la computadora a la red.

- Tiene direccion MAC unica
- Puede ser Ethernet o WiFi
- Procesa trafico de red

**Relevancia en Seguridad**:
- Captura de trafico (Wireshark)
- MAC spoofing para evasion
- Conexiones C2 del malware

### GPU (Graphics Processing Unit)

**Funcion**: Procesa graficos.

**Relevancia en Seguridad**:
- Cryptominers abusan GPU
- Puede usarse para cracking de passwords

### BIOS/UEFI

**Funcion**: Firmware que inicia el hardware antes del SO.

**Relevancia en Seguridad**:
- Rootkits de BIOS (muy avanzados)
- Configuracion de Secure Boot
- Orden de booteo

---

## Artefactos por Componente

| Componente | Artefactos para Analisis |
|------------|--------------------------|
| RAM | Procesos, DLLs, conexiones, strings |
| Disco | Archivos, $MFT, logs, prefetch |
| NIC | Trafico capturado, conexiones |
| CPU | Performance counters |

---

## Comandos para Ver Hardware

### Windows

```powershell
# Informacion del sistema
systeminfo

# CPU
wmic cpu get name,numberofcores

# RAM
wmic memorychip get capacity,speed

# Discos
wmic diskdrive get model,size,status

# Adaptadores de red
ipconfig /all
Get-NetAdapter
```

### Linux

```bash
# Info general
lscpu          # CPU
free -h        # RAM
lsblk          # Discos
ip link        # Interfaces de red

# Hardware detallado
lshw
dmidecode

# Uso actual
top            # CPU/RAM en tiempo real
df -h          # Espacio en disco
```

---

## Ejemplos Practicos

> [!example] Investigar alto uso de CPU
> 1. Abrir Task Manager (Windows) o `top` (Linux)
> 2. Ordenar por uso de CPU
> 3. Identificar proceso sospechoso
> 4. Investigar hash del ejecutable

> [!example] Verificar conexiones de red
> ```
> # Windows
> netstat -ano | findstr ESTABLISHED
>
> # Linux
> ss -tunap | grep ESTABLISHED
> ```

---

## Notas Importantes

> [!tip] Para analisis forense
> - RAM: Volatility, Rekall
> - Disco: Autopsy, FTK
> - Red: Wireshark, tcpdump

> [!warning] Orden de volatilidad
> Al recolectar evidencia, hazlo en este orden (mas volatil primero):
> 1. Registros CPU, cache
> 2. RAM
> 3. Conexiones de red
> 4. Procesos en ejecucion
> 5. Disco

---

## Relacion con Otros Conceptos

| Tipo | Enlace |
|------|--------|
| Prerequisito | [[Que-es-una-Computadora]] |
| Siguiente | [[Tipos-Software]] |
| Relacionado | [[Volatility]] |
| Relacionado | [[Procesos-Servicios]] |

---

## Preguntas de Repaso

1. **Que diferencia hay entre RAM y disco duro en terminos de persistencia?**

2. **Por que es importante NO apagar una maquina comprometida?**

3. **Que componente abusa un cryptominer?**

4. **Que herramienta usarias para analizar la RAM?**

---

## Mis Notas Personales


