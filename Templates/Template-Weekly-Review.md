---
type: weekly-review
week: "{{week}}"
created: "{{date}}"
tags:
  - review
  - diario
---

# Weekly Review: {{week}}

## Resumen de la Semana

### Lecciones Completadas

```dataview
LIST
FROM ""
WHERE type = "lesson"
  AND status = "completed"
  AND contains(completed_date, "{{week}}")
```

### Labs Realizados

```dataview
LIST
FROM "Labs"
WHERE status = "completed"
  AND contains(completed, "{{week}}")
```

### Tiempo Total Invertido

> Registrar manualmente el tiempo dedicado esta semana

**Horas totales:**

---

## Reflexion

### Que aprendi esta semana?

1.
2.
3.

### Que fue lo mas dificil?

-

### Que conceptos necesito repasar?

- [ ] [[]]
- [ ] [[]]

### Que me gusto mas?

-

---

## Logros

- [ ]
- [ ]
- [ ]

---

## Plan para la Proxima Semana

### Objetivos Principales

- [ ]
- [ ]
- [ ]

### Lecciones Planeadas

- [ ] [[]]
- [ ] [[]]
- [ ] [[]]

### Labs Planeados

- [ ] [[]]
- [ ] [[]]

### Otros

- [ ]

---

## Notas Adicionales


