---
type: moc
module: 04-Seguridad-Fundamentos
tags:
  - moc
  - seguridad
  - fase-2
---

# Seguridad Fundamentos

> [!info] Descripcion
> Modulo que cubre los principios fundamentales de ciberseguridad. Aqui aprenderas los conceptos core que guian todas las decisiones de seguridad: CIA Triad, AAA, criptografia basica y frameworks de seguridad.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Explicar la CIA Triad y su importancia
- [ ] Describir los principios AAA
- [ ] Entender conceptos basicos de criptografia
- [ ] Diferenciar tipos de amenazas y actores
- [ ] Conocer los principales frameworks de seguridad

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "04-Seguridad-Fundamentos"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Principios de Seguridad

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[04-Seguridad-Fundamentos/01-Principios/CIA-Triad\|CIA Triad]] | Confidencialidad, Integridad, Disponibilidad |
| 1.2 | [[04-Seguridad-Fundamentos/01-Principios/AAA\|AAA]] | Autenticacion, Autorizacion, Accounting |
| 1.3 | [[04-Seguridad-Fundamentos/01-Principios/Defensa-Profundidad\|Defensa en Profundidad]] | Capas de seguridad |
| 1.4 | [[04-Seguridad-Fundamentos/01-Principios/Least-Privilege\|Principio de Minimo Privilegio]] | Solo acceso necesario |

### 2. Criptografia

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[04-Seguridad-Fundamentos/02-Criptografia/Introduccion-Criptografia\|Introduccion a Criptografia]] | Conceptos basicos |
| 2.2 | [[04-Seguridad-Fundamentos/02-Criptografia/Hashing\|Hashing]] | MD5, SHA, funciones hash |
| 2.3 | [[04-Seguridad-Fundamentos/02-Criptografia/Cifrado-Simetrico\|Cifrado Simetrico]] | AES, DES, misma clave |
| 2.4 | [[04-Seguridad-Fundamentos/02-Criptografia/Cifrado-Asimetrico\|Cifrado Asimetrico]] | RSA, claves publica/privada |
| 2.5 | [[04-Seguridad-Fundamentos/02-Criptografia/PKI-Certificados\|PKI y Certificados]] | Infraestructura de clave publica |

### 3. Frameworks

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[04-Seguridad-Fundamentos/03-Frameworks/NIST-CSF\|NIST Cybersecurity Framework]] | Framework de NIST |
| 3.2 | [[04-Seguridad-Fundamentos/03-Frameworks/ISO-27001\|ISO 27001]] | Estandar internacional |
| 3.3 | [[04-Seguridad-Fundamentos/03-Frameworks/CIS-Controls\|CIS Controls]] | Controles criticos |

---

## Conceptos Clave

### CIA Triad

```
        Confidencialidad
              /\
             /  \
            /    \
           /      \
          /________\
   Integridad    Disponibilidad
```

- **Confidencialidad**: Solo personas autorizadas acceden a la informacion
- **Integridad**: La informacion no ha sido modificada sin autorizacion
- **Disponibilidad**: La informacion esta accesible cuando se necesita

### Tipos de Actores de Amenaza

| Tipo | Motivacion | Recursos |
|------|------------|----------|
| Script Kiddies | Diversion, ego | Bajos |
| Hacktivistas | Ideologia | Medios |
| Criminales | Dinero | Medios-Altos |
| APT/Nation-State | Espionaje, sabotaje | Muy altos |
| Insiders | Varios | Variable |

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-1-Basico/Lab-010-Hash-Verification\|Lab 010]] | Verificar integridad con hashes |
| [[Labs/Nivel-1-Basico/Lab-011-Base64-Decode\|Lab 011]] | Decodificar Base64 |

---

## Recursos

- [[Recursos/Cheatsheets/Hash-Types\|Cheatsheet: Tipos de Hash]]
- [NIST CSF Official](https://www.nist.gov/cyberframework)

---

## Siguiente Modulo

Continua con: [[05-Tipos-Ataques/MOC-Tipos-Ataques|Tipos de Ataques]]
