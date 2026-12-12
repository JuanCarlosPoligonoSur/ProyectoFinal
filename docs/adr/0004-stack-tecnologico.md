# ADR-0004 — Stack tecnológico: React Native + Node.js + PostgreSQL

*Fecha: 2026-12-12*

## Contexto

Hay que elegir las tecnologías para las tres capas del sistema: cliente móvil, servidor (API REST) y base de datos. Los criterios son:

- La app debe funcionar en iOS y Android (RNF-05 Must).
- La tecnología del cliente debe ser distinta de Kotlin (requisito del profesor).
- El alumno trabaja solo con ~75 horas disponibles — la curva de aprendizaje debe ser controlada.
- El servidor debe exponer una API REST para justificar la arquitectura cliente-servidor (requisito DAM).
- Presupuesto: gratuito o de coste mínimo.

---

## Capa 1 — Cliente móvil

### Opciones consideradas

| Opción | Ventajas | Inconvenientes |
|---|---|---|
| **React Native + TypeScript** | Multiplataforma iOS/Android; ecosistema JavaScript compartido con el backend; React es la librería frontend más demandada; amplia comunidad y documentación | Rendimiento inferior a apps nativas en animaciones complejas |
| **Flutter + Dart** | Excelente rendimiento visual; consistencia de UI entre plataformas | Dart es un lenguaje casi exclusivo de Flutter; ecosistema más pequeño; no reutiliza conocimientos de JavaScript |
| **Kotlin Multiplatform** | Kotlin nativo; buena integración con Android | Excluido por requisito del profesor |

### Decisión

**React Native + TypeScript.**

### Consecuencias

- El alumno aprende React, tecnología con alta transferibilidad al mercado laboral.
- Se usa TypeScript en cliente y servidor — coherencia de tipos y menor fricción entre capas.
- El ecosistema JavaScript/TypeScript permite reutilizar conocimientos entre frontend y backend.
- Se acepta el ligero compromiso de rendimiento en animaciones, que no es crítico para Kakebo Móvil.

---

## Capa 2 — Servidor (API REST)

### Opciones consideradas

| Opción | Ventajas | Inconvenientes |
|---|---|---|
| **Node.js + Express + TypeScript** | Mismo lenguaje que el cliente; ecosistema maduro; fácil de arrancar | No es el más eficiente para carga alta (no es el caso) |
| **Django (Python)** | Maduro, baterías incluidas, ORM potente | Lenguaje distinto al cliente; mayor fricción |
| **Spring Boot (Java/Kotlin)** | Muy robusto para producción | Excesivo para un proyecto de este tamaño; curva de aprendizaje alta |

### Decisión

**Node.js + Express + TypeScript.**

### Consecuencias

- Un solo lenguaje (TypeScript) para toda la aplicación — reduce la carga cognitiva.
- Express es minimalista y flexible, adecuado para una API REST de este alcance.
- La curva de aprendizaje es controlada dado que el alumno ya usa JavaScript/TypeScript en el cliente.

---

## Capa 3 — Base de datos

### Opciones consideradas

| Opción | Ventajas | Inconvenientes |
|---|---|---|
| **PostgreSQL** | Relacional, robusto, gratuito, soporte de tipos avanzados (enum, NUMERIC); estándar en la industria | Requiere servidor (no es embebida) |
| **SQLite** | Embebida, sin servidor, muy simple | No adecuada para datos compartidos entre dispositivos (RF-11) |
| **MongoDB** | Flexible para documentos JSON | El modelo de datos de Kakebo es claramente relacional; NoSQL añade complejidad sin beneficio |

### Decisión

**PostgreSQL.**

### Consecuencias

- El modelo relacional definido (10 tablas, enums, restricciones de integridad) encaja perfectamente con PostgreSQL.
- RF-11 (sincronización multi-dispositivo) requiere una base de datos centralizada en servidor — PostgreSQL lo cumple.
- SQLite queda descartada porque no permite acceso concurrente desde múltiples dispositivos.
- MongoDB queda descartado porque el modelo de datos es relacional por naturaleza (ADR-0001, ADR-0002).

---

## Despliegue

Para desarrollo y entrega del proyecto se usará un servidor local o un servicio gratuito (Railway, Render o similar) para alojar la API y PostgreSQL. No se requiere infraestructura de producción a escala.

---

## Resumen de decisiones

| Capa | Tecnología elegida |
|---|---|
| Cliente móvil | React Native + TypeScript |
| Servidor API REST | Node.js + Express + TypeScript |
| Base de datos | PostgreSQL |
| Control de versiones | Git + GitHub |
