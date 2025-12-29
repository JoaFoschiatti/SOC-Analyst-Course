---
type: moc
module: 01-Fundamentos-IT
tags:
  - moc
  - fundamentos
  - fase-1
---

# Fundamentos de IT

> [!info] Descripcion
> Este modulo cubre los conceptos basicos de tecnologia de la informacion que todo profesional de ciberseguridad debe conocer. Desde como funciona una computadora hasta conceptos de virtualizacion.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Entender la diferencia entre hardware y software
- [ ] Comprender los sistemas de numeracion binario y hexadecimal
- [ ] Explicar como funciona la memoria y el almacenamiento
- [ ] Describir que es Internet y como funciona la web
- [ ] Configurar y usar maquinas virtuales

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "01-Fundamentos-IT"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Conceptos Basicos de Computacion

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[01-Fundamentos-IT/01-Conceptos-Basicos/Que-es-una-Computadora\|Que es una Computadora]] | Introduccion al hardware y software |
| 1.2 | [[01-Fundamentos-IT/01-Conceptos-Basicos/Sistema-Binario\|Sistema Binario]] | Numeracion binaria y su importancia |
| 1.3 | [[01-Fundamentos-IT/01-Conceptos-Basicos/Sistema-Hexadecimal\|Sistema Hexadecimal]] | Numeracion hexadecimal |

### 2. Hardware y Software

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[01-Fundamentos-IT/02-Hardware-Software/Componentes-Hardware\|Componentes de Hardware]] | CPU, RAM, Storage, Motherboard |
| 2.2 | [[01-Fundamentos-IT/02-Hardware-Software/Tipos-Software\|Tipos de Software]] | SO, aplicaciones, firmware |

### 3. Virtualizacion

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[01-Fundamentos-IT/03-Virtualizacion/Introduccion-Virtualizacion\|Introduccion a Virtualizacion]] | Conceptos y beneficios |
| 3.2 | [[01-Fundamentos-IT/03-Virtualizacion/VirtualBox-Setup\|Setup de VirtualBox]] | Instalacion y configuracion |

---

## Conceptos Clave

- **CPU** - Cerebro de la computadora, ejecuta instrucciones
- **RAM** - Memoria volatil de acceso rapido
- **Storage** - Almacenamiento persistente (HDD, SSD)
- **Bit** - Unidad minima de informacion (0 o 1)
- **Byte** - 8 bits
- **Hypervisor** - Software que permite ejecutar maquinas virtuales

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-1-Basico/Lab-001-Setup-VirtualBox\|Lab 001]] | Configurar VirtualBox |
| [[Labs/Nivel-1-Basico/Lab-002-Instalar-Ubuntu\|Lab 002]] | Instalar Ubuntu en VM |

---

## Recursos

- [[Recursos/Cheatsheets/Conversiones-Numericas\|Cheatsheet: Conversiones Numericas]]
- [Video: How Computers Work - Crash Course](https://www.youtube.com/watch?v=AkFi90lZmXA)

---

## Siguiente Modulo

Continua con: [[02-Redes/MOC-Redes|Redes]]
