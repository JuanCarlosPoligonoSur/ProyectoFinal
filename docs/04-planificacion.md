# 4. Planificación y Gestión del Proyecto

## 4a. Cronograma y fases

El proyecto se desarrolla desde el 12/12/2026 hasta la entrega del 16/05/2027, con una disponibilidad de 4 horas semanales (~75 horas efectivas tras reservar un 15% para imprevistos).

| Fase | Periodo | Horas | Hito |
|---|---|---|---|
| Análisis y diseño (documentación) | 12/12/2026 – 20/12/2026 | 15 h | Hito 1 |
| Iteración 1 — Núcleo Must | 21/12/2026 – 25/01/2027 | 20 h | Hito 2 |
| Iteración 2 — Must resto + Should prioritarios | 26/01/2027 – 15/03/2027 | 20 h | Hito 3 |
| Iteración 3 — Should restantes + pruebas | 16/03/2027 – 26/04/2027 | 15 h | Hito 4 |
| Documentación final y preparación de la defensa | 27/04/2027 – 16/05/2027 | 5 h | Hito 5 |
| **Total** | | **75 h** | |

---

## 4b. Tareas por fase

### Fase 1 — Análisis y diseño (Hito 1) · 15 h

| Tarea | Horas |
|---|---|
| Redactar introducción (1a, 1b, 1c, 1d) | 2 h |
| Redactar análisis de requisitos (2a, 2b, 2c) | 3 h |
| Diseñar modelo E-R y modelo relacional | 2 h |
| Diseñar wireframes en Figma (6 pantallas) | 4 h |
| Generar diagramas draw.io (casos de uso, E-R, relacional) | 2 h |
| Redactar planificación y Gantt | 1 h |
| Configurar repositorio GitHub y estructura inicial del proyecto | 1 h |

### Fase 2 — Iteración 1: Núcleo Must (Hito 2) · 20 h

Objetivo: app funcional con registro/login, configuración del mes y registro de gastos.

| Tarea | RF | Horas |
|---|---|---|
| Configurar proyecto React Native + TypeScript | — | 2 h |
| Configurar servidor Node.js + API REST base | — | 2 h |
| Configurar PostgreSQL y migraciones iniciales | — | 1 h |
| Implementar registro e inicio de sesión (JWT) | RF-12, RNF-03 | 3 h |
| Implementar pantalla de configuración del mes | RF-01, RF-02, RF-03 | 4 h |
| Implementar pantalla de registro de gasto | RF-05 | 3 h |
| Implementar pantalla principal con saldos disponibles | RF-07 parcial | 3 h |
| Pruebas manuales de la iteración | — | 2 h |

### Fase 3 — Iteración 2: Must resto + Should prioritarios (Hito 3) · 20 h

Objetivo: sincronización entre dispositivos, estadísticas mensuales y reflexión.

| Tarea | RF | Horas |
|---|---|---|
| Implementar sincronización multi-dispositivo (RF-11) | RF-11, RNF-03 | 5 h |
| Implementar estadísticas mensuales con gráficas | RF-07 completo | 4 h |
| Implementar reflexión de fin de mes | RF-09 | 3 h |
| Implementar herencia de configuración mensual | ADR-0003 | 2 h |
| Aplicar estética Kakebo (tipografía, paleta, layout) | RNF-06 | 4 h |
| Pruebas manuales de la iteración | — | 2 h |

### Fase 4 — Iteración 3: Should restantes + pruebas (Hito 4) · 15 h

Objetivo: funcionalidades Should y pruebas de calidad.

| Tarea | RF | Horas |
|---|---|---|
| Implementar objetivos mensuales | RF-04 | 2 h |
| Implementar vista de gastos semanales | RF-06 | 2 h |
| Implementar reflexión anual | RF-10 | 2 h |
| Implementar recuperación de contraseña por email | RF-13 | 3 h |
| Pruebas de usabilidad (RNF-01) y rendimiento (RNF-02) | RNF-01, RNF-02 | 3 h |
| Corrección de errores detectados | — | 3 h |

### Fase 5 — Documentación final y defensa (Hito 5) · 5 h

| Tarea | Horas |
|---|---|
| Redactar apartados 5 (implementación) y 6 (pruebas) de la memoria | 3 h |
| Preparar presentación para la defensa | 2 h |

---

## 4c. Diagrama de Gantt

```mermaid
gantt
    title Kakebo Móvil — Planificación
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m

    section Fase 1 · Análisis y diseño
    Introducción y requisitos         :done, f1a, 2026-12-12, 2026-12-14
    Modelo datos y wireframes         :done, f1b, 2026-12-14, 2026-12-18
    Diagramas y planificación         :done, f1c, 2026-12-18, 2026-12-20
    Hito 1                            :milestone, h1, 2026-12-20, 0d

    section Fase 2 · Iteración 1
    Configuración proyecto            :f2a, 2026-12-21, 3d
    Auth registro/login               :f2b, 2026-12-24, 5d
    Configuración del mes             :f2c, 2026-12-29, 7d
    Registro de gasto + pantalla principal :f2d, 2027-01-05, 7d
    Pruebas iteración 1               :f2e, 2027-01-19, 5d
    Hito 2                            :milestone, h2, 2027-01-25, 0d

    section Fase 3 · Iteración 2
    Sincronización multi-dispositivo  :f3a, 2027-01-26, 10d
    Estadísticas y gráficas           :f3b, 2027-02-05, 8d
    Reflexión mensual                 :f3c, 2027-02-13, 5d
    Herencia config. mensual          :f3d, 2027-02-18, 4d
    Estética Kakebo                   :f3e, 2027-02-22, 8d
    Pruebas iteración 2               :f3f, 2027-03-08, 6d
    Hito 3                            :milestone, h3, 2027-03-15, 0d

    section Fase 4 · Iteración 3
    Objetivos y gastos semanales      :f4a, 2027-03-16, 7d
    Reflexión anual                   :f4b, 2027-03-23, 5d
    Recuperación de contraseña        :f4c, 2027-03-28, 7d
    Pruebas y correcciones            :f4d, 2027-04-10, 14d
    Hito 4                            :milestone, h4, 2027-04-26, 0d

    section Fase 5 · Documentación y defensa
    Memoria apartados 5 y 6           :f5a, 2027-04-27, 12d
    Preparación defensa               :f5b, 2027-05-09, 7d
    Hito 5                            :milestone, h5, 2027-05-16, 0d
    Defensa                           :milestone, def, 2027-05-19, 0d
```

---

## 4d. Control de versiones

### Repositorio

- **Plataforma:** GitHub — `git@github.com:JuanCarlosPoligonoSur/ProyectoFinal.git`
- **Rama principal:** `main` — siempre en estado estable.
- **Ramas de trabajo:** `feature/<nombre>` por cada funcionalidad (ej. `feature/auth`, `feature/registro-gasto`).

### Flujo de trabajo

1. Crear rama `feature/` desde `main`.
2. Desarrollar y hacer commits frecuentes con mensajes en formato **Conventional Commits**:
   - `feat:` nueva funcionalidad
   - `fix:` corrección de error
   - `docs:` cambios en documentación
   - `test:` añadir o modificar pruebas
   - `refactor:` mejora de código sin cambio funcional
3. Cuando la funcionalidad está completa, hacer merge a `main`.
4. Etiquetar versiones en `main` coincidiendo con los hitos: `v0.1`, `v0.25`, `v0.5`, `v0.75`, `v1.0`.

### CHANGELOG

Se mantiene un [`CHANGELOG.md`](../CHANGELOG.md) en formato [Keep a Changelog](https://keepachangelog.com) que registra cada cambio relevante. Se actualiza en cada validación de funcionalidad.
