# ADR-0003 — Herencia de configuración mensual

*Fecha: 2026-12-12*

## Contexto

Al inicio de cada mes, el usuario debe configurar ingresos, gastos fijos y presupuesto. Hay que decidir si el sistema copia automáticamente la configuración del mes anterior o si el usuario empieza desde cero.

## Opciones consideradas

1. **Siempre desde cero** — el usuario introduce todos los datos cada mes.
2. **Copia automática** — el sistema copia la configuración del mes anterior sin preguntar.
3. **Propuesta con confirmación** — el sistema propone copiar la configuración del mes anterior; el usuario confirma o modifica antes de aplicarla.

## Decisión

**Opción 3 — Propuesta con confirmación.**

## Consecuencias

- Reduce la fricción del inicio de mes: el usuario no tiene que reintroducir datos que no han cambiado.
- El usuario mantiene el control — puede modificar cualquier valor antes de confirmar.
- Implementación algo más compleja que la opción 1, pero justificada por la mejora de usabilidad.
- Solo se heredan ingresos y gastos fijos. El presupuesto por categoría se recalcula a partir de ellos. Los objetivos y promesas del mes no se heredan — son personales de cada mes.
