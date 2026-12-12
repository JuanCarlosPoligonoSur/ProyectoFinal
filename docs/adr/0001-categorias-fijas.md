# ADR-0001 — Categorías de gasto fijas del sistema

*Fecha: 2026-12-12*

## Contexto

El método Kakebo tradicional divide los gastos en 4 categorías: Supervivencia, Ocio, Cultura y Extras. Hay que decidir si estas categorías son fijas en el sistema o si el usuario puede personalizarlas.

## Opciones consideradas

1. **Categorías fijas** — el sistema define las 4 categorías del método y no permite modificarlas.
2. **Categorías personalizables** — el usuario puede crear, editar y eliminar categorías.
3. **Mixto** — 4 categorías fijas + posibilidad de añadir subcategorías.

## Decisión

**Opción 1 — Categorías fijas.**

## Consecuencias

- El modelo de datos es más simple: no hace falta una tabla de categorías con FK a usuario/hogar.
- La categoría puede almacenarse como un enum en la base de datos.
- El desarrollo es más rápido y el alcance más controlado.
- Pérdida de flexibilidad para usuarios que quieran más granularidad. Se deja como posible mejora futura.
