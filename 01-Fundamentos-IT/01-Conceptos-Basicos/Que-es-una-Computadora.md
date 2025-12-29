---
created: 2025-01-01
modified: 2025-01-01
type: lesson
module: 01-Fundamentos-IT
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - fundamentos
  - hardware
  - software
related:
  - "[[Sistema-Binario]]"
  - "[[Componentes-Hardware]]"
---

# Que es una Computadora

## Resumen

> [!abstract] En una frase
> Una computadora es una maquina electronica que procesa datos siguiendo instrucciones (programas) para producir informacion util.

## Objetivos de Aprendizaje

- [ ] Definir que es una computadora
- [ ] Diferenciar entre hardware y software
- [ ] Entender el ciclo basico de procesamiento
- [ ] Conocer los componentes principales

---

## Contenido Principal

### Definicion

Una **computadora** es un dispositivo electronico que:
1. **Recibe** datos de entrada (input)
2. **Procesa** esos datos siguiendo instrucciones
3. **Almacena** datos e instrucciones
4. **Produce** resultados (output)

### Hardware vs Software

| Concepto | Definicion | Ejemplos |
|----------|------------|----------|
| **Hardware** | Componentes fisicos, tangibles | Monitor, teclado, CPU, RAM |
| **Software** | Programas e instrucciones | Windows, Chrome, Word |

> [!tip] Analogia
> Piensa en el hardware como el "cuerpo" y el software como la "mente" de la computadora.

### Ciclo de Procesamiento

```
┌─────────┐    ┌─────────────┐    ┌─────────┐
│  INPUT  │───►│ PROCESSING  │───►│ OUTPUT  │
│         │    │             │    │         │
│ Teclado │    │    CPU      │    │ Monitor │
│ Mouse   │    │   (Proceso) │    │ Sonido  │
│ Escaner │    │             │    │ Impre.  │
└─────────┘    └──────┬──────┘    └─────────┘
                      │
                      ▼
               ┌───────────┐
               │  STORAGE  │
               │           │
               │   Disco   │
               │   RAM     │
               └───────────┘
```

### Componentes Principales

#### CPU (Central Processing Unit)
- "Cerebro" de la computadora
- Ejecuta las instrucciones
- Medido en GHz (velocidad)

#### RAM (Random Access Memory)
- Memoria temporal (volatil)
- Almacena datos en uso
- Se borra al apagar

#### Almacenamiento (Storage)
- Memoria permanente
- HDD (disco duro mecanico)
- SSD (disco de estado solido)

#### Placa Madre (Motherboard)
- Conecta todos los componentes
- Contiene el chipset

---

## Por que es Importante para SOC

Como SOC Analyst necesitas entender:

1. **Como funciona el sistema** para detectar anomalias
2. **Donde se almacenan los datos** para investigaciones
3. **Como interactuan los componentes** para entender ataques
4. **Diferencia entre procesos normales y maliciosos**

> [!warning] Ejemplo de Ataque
> Un cryptominer abusa de la CPU para minar criptomonedas. Si no entiendes que es la CPU y su uso normal, no podras detectar este comportamiento.

---

## Ejemplos Practicos

> [!example] Ejemplo 1: Escribir un documento
> 1. **Input**: Escribes texto con el teclado
> 2. **Proceso**: CPU procesa las teclas, Word formatea
> 3. **Storage**: RAM guarda temporalmente, disco guarda permanente
> 4. **Output**: Ves el texto en el monitor

> [!example] Ejemplo 2: Navegar web
> 1. **Input**: Escribes URL, haces clic
> 2. **Proceso**: CPU ejecuta navegador, procesa HTML
> 3. **Storage**: RAM carga pagina, cache en disco
> 4. **Output**: Ves la pagina web

---

## Notas Importantes

> [!warning] No confundir
> - RAM es temporal, se borra al apagar
> - Disco duro es permanente, persiste al apagar
> - Un atacante puede borrar RAM reiniciando, pero el disco mantiene evidencia

> [!tip] Para investigaciones
> La RAM contiene procesos activos, conexiones de red, y malware en ejecucion. El disco tiene archivos, logs, y persistencia del malware.

---

## Relacion con Otros Conceptos

| Tipo | Enlace |
|------|--------|
| Siguiente | [[Sistema-Binario]] |
| Relacionado | [[Componentes-Hardware]] |
| Relacionado | [[Tipos-Software]] |

---

## Preguntas de Repaso

1. **Cual es la diferencia entre hardware y software?**

2. **Que hace la CPU?**

3. **Cual es la diferencia entre RAM y disco duro?**

4. **Por que es importante entender esto para un SOC Analyst?**

---

## Mis Notas Personales


