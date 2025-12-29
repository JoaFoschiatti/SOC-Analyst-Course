---
created: 2025-01-01
modified: 2025-01-01
type: lesson
module: 01-Fundamentos-IT
lesson: 6
status: not-started
difficulty: beginner
tags:
  - concepto
  - fundamentos
  - virtualizacion
  - lab
related:
  - "[[Tipos-Software]]"
  - "[[VirtualBox-Setup]]"
---

# Introduccion a Virtualizacion

## Resumen

> [!abstract] En una frase
> La virtualizacion permite ejecutar multiples sistemas operativos en una sola maquina fisica, creando ambientes aislados ideales para aprendizaje y analisis de seguridad.

## Objetivos de Aprendizaje

- [ ] Entender que es virtualizacion
- [ ] Conocer tipos de virtualizacion
- [ ] Comprender beneficios para seguridad
- [ ] Configurar un lab virtual basico

---

## Contenido Principal

### Que es Virtualizacion?

Virtualizacion es la tecnologia que permite crear versiones "virtuales" de recursos fisicos:
- Sistemas operativos completos
- Redes
- Almacenamiento

```
┌─────────────────────────────────────────────────────────┐
│                    MAQUINA FISICA                       │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐        │
│  │    VM 1    │  │    VM 2    │  │    VM 3    │        │
│  │  Windows   │  │   Kali     │  │  Ubuntu    │        │
│  │   Server   │  │   Linux    │  │  Server    │        │
│  └────────────┘  └────────────┘  └────────────┘        │
│  ═══════════════════════════════════════════════        │
│                     HYPERVISOR                          │
│            (VirtualBox, VMware, Hyper-V)                │
│  ═══════════════════════════════════════════════        │
│                 SISTEMA OPERATIVO HOST                  │
│                    (Windows 10/11)                      │
│  ═══════════════════════════════════════════════        │
│                      HARDWARE                           │
└─────────────────────────────────────────────────────────┘
```

### Tipos de Hypervisor

| Tipo | Descripcion | Ejemplos |
|------|-------------|----------|
| **Tipo 1** (Bare Metal) | Corre directamente sobre hardware | VMware ESXi, Hyper-V Server |
| **Tipo 2** (Hosted) | Corre sobre un OS existente | VirtualBox, VMware Workstation |

Para tu lab, usaras **Tipo 2** (VirtualBox o VMware).

### Terminologia

| Termino | Significado |
|---------|-------------|
| **Host** | Sistema operativo anfitrion (tu PC) |
| **Guest** | Sistema operativo dentro de la VM |
| **VM** | Maquina Virtual |
| **Snapshot** | Captura del estado de la VM |
| **ISO** | Imagen de instalacion del OS |

---

## Por que Virtualizacion para Seguridad

### 1. Ambiente Seguro para Malware

```
Tu PC Host (SEGURO)
      │
      ▼
┌─────────────────┐
│ VM de Analisis  │  ← Malware se ejecuta aqui
│ (AISLADA)       │  ← No afecta tu PC real
└─────────────────┘
```

### 2. Multiples Sistemas para Practicar

| VM | Proposito |
|----|-----------|
| Kali Linux | Herramientas de seguridad |
| Ubuntu | Servidor Linux |
| Windows Server | Active Directory |
| Windows 10 | Cliente, analisis |
| REMnux | Analisis de malware |
| Flare-VM | Forense Windows |

### 3. Snapshots para Recuperacion

```
Estado limpio ──► Snapshot 1
       │
       ▼
Instalar tools ──► Snapshot 2
       │
       ▼
Analizar malware ──► VM corrompida
       │
       ▼
Restaurar Snapshot 2 ──► VM limpia de nuevo!
```

---

## Software de Virtualizacion

### VirtualBox (Recomendado para empezar)

| Caracteristica | Detalle |
|----------------|---------|
| Costo | Gratuito |
| Plataformas | Windows, Linux, macOS |
| Pros | Facil, gratuito, buena comunidad |
| Contras | Menos features que VMware |

### VMware Workstation

| Caracteristica | Detalle |
|----------------|---------|
| Costo | Pago (Player gratuito con limitaciones) |
| Plataformas | Windows, Linux |
| Pros | Mas robusto, mejor rendimiento |
| Contras | Costo |

### Hyper-V

| Caracteristica | Detalle |
|----------------|---------|
| Costo | Incluido en Windows Pro/Enterprise |
| Plataformas | Solo Windows |
| Pros | Integrado, buen rendimiento |
| Contras | Solo Windows, puede conflictuar con VirtualBox |

---

## Configuracion Recomendada para Lab

### Requisitos Minimos

| Recurso | Minimo | Recomendado |
|---------|--------|-------------|
| RAM | 8 GB | 16+ GB |
| CPU | 4 cores | 6+ cores |
| Disco | 100 GB libres | 256+ GB SSD |

### Configuracion de VM Tipica

| OS | RAM | Disco | CPUs |
|----|-----|-------|------|
| Kali Linux | 2-4 GB | 40 GB | 2 |
| Ubuntu Server | 2 GB | 20 GB | 1-2 |
| Windows 10 | 4 GB | 50 GB | 2 |
| REMnux | 2 GB | 40 GB | 2 |

### Networking de VMs

| Modo | Descripcion | Uso |
|------|-------------|-----|
| NAT | VM usa IP del host | Internet para VM |
| Bridged | VM tiene IP propia en red | VM visible en red local |
| Host-only | Solo comunica con host | Lab aislado |
| Internal | Solo entre VMs | Lab aislado de red |

> [!warning] Para analisis de malware
> SIEMPRE usa **Host-only** o **Internal** para evitar que el malware se propague a tu red real.

---

## Ejemplos Practicos

> [!example] Crear lab de analisis
> 1. Instalar VirtualBox
> 2. Crear VM con REMnux (analisis malware)
> 3. Configurar red como "Host-only"
> 4. Crear snapshot "Clean State"
> 5. Analizar malware
> 6. Restaurar snapshot cuando termine

> [!example] Lab de Active Directory
> 1. VM: Windows Server (Domain Controller)
> 2. VM: Windows 10 (Cliente unido al dominio)
> 3. Red: Internal entre ambas
> 4. Practicar ataques y defensa

---

## Comandos VirtualBox (CLI)

```bash
# Listar VMs
VBoxManage list vms

# Iniciar VM
VBoxManage startvm "NombreVM" --type headless

# Crear snapshot
VBoxManage snapshot "NombreVM" take "NombreSnapshot"

# Restaurar snapshot
VBoxManage snapshot "NombreVM" restore "NombreSnapshot"

# Apagar VM
VBoxManage controlvm "NombreVM" poweroff
```

---

## Notas Importantes

> [!warning] Aislamiento
> - Malware avanzado puede detectar que esta en VM
> - Algunos malware intentan escapar de la VM (VM escape)
> - Para analisis real, usa maquinas dedicadas fisicas

> [!tip] Mejores practicas
> - Siempre crea snapshots antes de cambios importantes
> - Manten las Guest Additions/VMware Tools actualizadas
> - Usa redes aisladas para analisis de malware
> - Documenta la configuracion de cada VM

---

## Relacion con Otros Conceptos

| Tipo | Enlace |
|------|--------|
| Prerequisito | [[Tipos-Software]] |
| Siguiente | [[VirtualBox-Setup]] |
| Lab | [[Lab-001-Setup-VirtualBox]] |
| Lab | [[Lab-002-Instalar-Ubuntu]] |

---

## Preguntas de Repaso

1. **Cual es la diferencia entre hypervisor Tipo 1 y Tipo 2?**

2. **Por que debes usar una red aislada para analizar malware?**

3. **Que es un snapshot y por que es util?**

4. **Cuanta RAM necesita minimo tu host para correr 2-3 VMs?**

---

## Mis Notas Personales


