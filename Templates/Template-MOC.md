---
type: moc
module:
tags:
  - moc
  - index
---

# Map of Content: {{title}}

## Vision General

> [!info] Descripcion del Modulo
>

---

## Progreso del Modulo

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Dificultad"
FROM "{{folder}}"
WHERE type = "lesson"
SORT lesson ASC
```

### Estadisticas

```dataview
TABLE WITHOUT ID
  length(filter(rows, (r) => r.status = "completed")) as "Completadas",
  length(filter(rows, (r) => r.status = "in-progress")) as "En Progreso",
  length(filter(rows, (r) => r.status = "not-started")) as "Pendientes"
FROM "{{folder}}"
WHERE type = "lesson"
GROUP BY true
```

---

## Contenido

### Seccion 1:

- [[]]
- [[]]

### Seccion 2:

- [[]]
- [[]]

---

## Conceptos Clave

```dataview
LIST
FROM "{{folder}}"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Labs Relacionados

```dataview
LIST
FROM "Labs"
WHERE contains(module, "{{module_name}}")
```

---

## Recursos del Modulo

-

---

## Siguiente Modulo

Continua con: [[]]
