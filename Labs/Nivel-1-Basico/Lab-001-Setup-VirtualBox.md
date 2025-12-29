---
created: 2025-01-01
completed:
type: lab
module: 01-Fundamentos-IT
lab_number: 001
status: not-started
difficulty: beginner
time_estimate: 1h
actual_time:
platform: VirtualBox
tags:
  - lab
  - hands-on
  - virtualizacion
---

# Lab 001: Setup de VirtualBox

## Objetivo

> [!target] Objetivo Principal
> Instalar y configurar VirtualBox para crear un ambiente de laboratorio seguro para practicar ciberseguridad.

---

## Prerequisitos

### Conocimientos Requeridos
- [ ] [[01-Fundamentos-IT/03-Virtualizacion/Introduccion-Virtualizacion|Introduccion a Virtualizacion]]

### Herramientas Necesarias
- [ ] Computadora con minimo 8GB RAM
- [ ] 50GB de espacio libre en disco
- [ ] Acceso a internet

### Ambiente
- [ ] Windows 10/11, Linux o macOS

---

## Instrucciones

### Paso 1: Descargar VirtualBox

1. Ve a [virtualbox.org](https://www.virtualbox.org/wiki/Downloads)
2. Descarga la version para tu sistema operativo:
   - **Windows**: "Windows hosts"
   - **macOS**: "macOS / Intel hosts" o "macOS / Apple Silicon"
   - **Linux**: Selecciona tu distribucion
3. Descarga tambien el "VirtualBox Extension Pack"

### Paso 2: Instalar VirtualBox

#### Windows

1. Ejecuta el instalador descargado
2. Acepta la instalacion de drivers de red cuando pregunte
3. Completa la instalacion con opciones por defecto

#### Linux (Ubuntu/Debian)

```bash
# Agregar repositorio
sudo apt update
sudo apt install virtualbox virtualbox-ext-pack
```

#### macOS

1. Abre el archivo .dmg descargado
2. Arrastra VirtualBox a Applications
3. En System Preferences > Security, permite la extension

### Paso 3: Instalar Extension Pack

1. Abre VirtualBox
2. Ve a File > Preferences > Extensions
3. Haz clic en el icono "+" y selecciona el Extension Pack descargado
4. Acepta la licencia

### Paso 4: Configuracion Inicial

1. Ve a File > Preferences
2. Configura:
   - **General > Default Machine Folder**: Donde guardar las VMs
   - **Input**: Revisa la Host Key (default: Right Ctrl)

### Paso 5: Crear Primera Red

1. Ve a File > Host Network Manager
2. Clic en "Create"
3. Esto crea una red "Host-only" para labs aislados
4. Anota el nombre (ej: vboxnet0)

### Paso 6: Verificar Instalacion

1. Abre VirtualBox
2. Verifica que no haya errores en la interfaz
3. Ve a Help > About VirtualBox para ver la version

---

## Preguntas del Lab

### Pregunta 1

**Que version de VirtualBox instalaste?**

**Mi respuesta:**

### Pregunta 2

**Cual es la Host Key configurada?**

**Mi respuesta:**

### Pregunta 3

**Creaste la red Host-only? Cual es su nombre?**

**Mi respuesta:**

---

## Verificacion

> [!success] Completado cuando:
> - [ ] VirtualBox abre sin errores
> - [ ] Extension Pack instalado
> - [ ] Red Host-only creada
> - [ ] Conoces la Host Key

---

## Troubleshooting

### Error: VT-x no disponible

1. Reinicia y entra al BIOS/UEFI
2. Busca "Virtualization Technology" o "VT-x"
3. Habilitalo
4. Guarda y reinicia

### Conflicto con Hyper-V (Windows)

```powershell
# Deshabilitar Hyper-V
bcdedit /set hypervisorlaunchtype off
# Reiniciar
```

### Error de kernel module (Linux)

```bash
sudo /sbin/vboxconfig
```

---

## Siguiente Lab

Continua con: [[Lab-002-Instalar-Ubuntu|Lab 002: Instalar Ubuntu]]
