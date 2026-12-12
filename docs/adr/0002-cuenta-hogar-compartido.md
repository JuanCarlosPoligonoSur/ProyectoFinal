# ADR-0002 — Modelo de cuenta compartida por hogar

*Fecha: 2026-12-12*

## Contexto

Varios miembros de una familia pueden usar la app. Hay que decidir si cada usuario tiene sus propios datos independientes o si comparten una cuenta común del hogar.

## Opciones consideradas

1. **Cuenta individual** — cada usuario tiene sus propios datos. No hay sincronización entre miembros.
2. **Hogar compartido** — existe una entidad "Hogar" a la que pertenecen uno o varios usuarios. Todos comparten los mismos datos financieros.
3. **Mixto** — el usuario puede tener datos personales y datos del hogar separados.

## Decisión

**Opción 2 — Hogar compartido.**

## Consecuencias

- Las finanzas familiares son visibles para todos los miembros del hogar — refleja la realidad del control de gastos familiar.
- El modelo de datos incluye una entidad `Hogar` y los usuarios tienen FK a ella.
- RF-11 (sincronización multi-dispositivo) queda cubierto de forma natural.
- Un usuario solo puede pertenecer a un hogar a la vez (restricción de la v1). Cambiar de hogar es una mejora futura.
- Si un usuario quiere un control personal independiente, debe crear un hogar unipersonal.
