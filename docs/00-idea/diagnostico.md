# Diagnóstico crítico — Kakebo Móvil

*Generado en sesión 2026-12-12*

---

## Tabla por actividad

| AC | Estado | Problema detectado | Pregunta para el alumno |
|----|--------|-------------------|------------------------|
| AC1 | **Sólido** | Los criterios de descarte están razonados. La idea de capturar notificaciones del banco se menciona como mejora potencial pero no aparece después en ninguna entrega. | ¿Qué decidiste sobre la captura de notificaciones bancarias? ¿Está en los requisitos? |
| AC2 | **Mejorable** | El problema se formula como resultado a lograr ("incrementar el ahorro") en vez de desde la experiencia del usuario. El público objetivo es "personas que quieren ahorrar", demasiado genérico. La sincronización entre dispositivos aparece como valor diferencial pero no tiene origen en un problema detectado todavía. | ¿Quién es exactamente tu usuario? ¿Una persona sola o una unidad familiar? |
| AC3 | **Sólido** | El sector es correcto (Finanzas familiares, no "Informática"). El subámbito es concreto. | — |
| AC4 | **Mejorable** | Los tres factores son pertinentes y tienen fuente. Sin embargo, falta un factor **legal**: la app maneja datos personales financieros → aplica el RGPD y la LOPDGDD. No se menciona en ninguna entrega. | ¿Has pensado en qué datos personales va a guardar la app y quién tiene acceso a ellos? |
| AC5 | **Mejorable** | Los actores del sector son demasiado generales (bancos, influencers, plataformas). Ninguno es competidor directo de un gestor de gastos móvil. Los retos 1 y 2 no tienen fuente. La pregunta "¿cambiarías algo?" se responde con "No", sin justificar qué aprendió del sector. | ¿Investigaste apps de control de gastos (Fintonic, Spendee, Money Manager)? ¿Dónde están en este análisis? |
| AC6 | **Mejorable** | Las tres alternativas son **no digitales o semi-digitales**. No hay ninguna app de control de gastos comparada. Eso deja un hueco enorme: si ya existen Fintonic, Wallet, Money Manager, ¿por qué no están aquí? La fila "Accesibilidad" está en N/A en todas — ¿por qué? | ¿Buscaste apps de control de gastos antes de hacer esta tabla? |
| AC7 | **Sólido** | El usuario es concreto (familias), la situación es específica (en el momento del pago, sin libreta), el problema está narrado desde el usuario. La hipótesis es clara. Punto débil: "familias" puede incluir desde una pareja sin hijos hasta una familia numerosa — sigue siendo amplio. | ¿Tienes en mente un perfil más concreto? ¿Pareja joven, familia con hijos, persona sola que quiere ahorrar? |
| AC8 | **Mejorable** | 9 de 11 RF son Must — señal de alarma clara. RF-11 (sincronización multi-usuario) es el más complejo técnicamente y tiene origen "decisión técnica inicial", no en un problema validado. RNF-05 (iOS + Android) es Must pero implica desarrollo multiplataforma desde el principio, lo que condiciona toda la arquitectura. Los RF no cubren el **registro de un gasto nuevo** como acción central — es llamativo. | Si solo pudieras entregar 3 RF el día del proyecto, ¿cuáles serían y por qué? |

---

## Coherencia entre documentos

| Eslabón de la cadena | ¿Encaja? | Observación |
|---|---|---|
| AC2 → AC3 (idea → sector) | ✓ | El sector es coherente con la idea. |
| AC3 → AC4 (sector → macroentorno) | Parcial | Falta factor legal (RGPD) siendo una app con datos financieros personales. |
| AC4/AC5 → AC6 (entorno → alternativas) | ✗ | AC5 analiza el sector financiero general; AC6 compara solo alternativas manuales/papel. Las apps de la competencia directa no aparecen en ninguno de los dos. |
| AC6 → AC7 (alternativas → hipótesis) | ✓ | La limitación detectada en AC6 ("hay que recordar los gastos a posteriori") conecta directamente con la hipótesis de AC7. |
| AC7 → AC8 (hipótesis → requisitos) | Parcial | La hipótesis habla de "anotar gastos en el momento" pero RF-05 dice "gestionar gastos diarios" — es vago. El problema de que "la lleva un solo miembro" justifica RF-11, pero ese RF está marcado como Must siendo el más complejo. |

---

## Los 3 problemas más importantes (por gravedad)

### 🔴 Problema 1 — La competencia directa no existe en el análisis
En AC5 y AC6 no aparece ninguna app de control de gastos (Fintonic, Wallet, Spendee, Money Manager, 1Money…). Esto tiene dos consecuencias graves: (1) no se sabe si el problema ya está bien resuelto por alguna de ellas, y (2) la diferenciación de Kakebo Móvil no está justificada frente a nada real.

### 🟠 Problema 2 — RF-11 (sincronización multi-dispositivo) es Must siendo el más difícil
La sincronización en tiempo real entre dispositivos requiere backend, autenticación, gestión de conflictos y seguridad de datos. Ponerlo como Must sin haber validado si los usuarios realmente lo necesitan así (¿o les bastaría con exportar/importar?) puede hundir el proyecto en complejidad antes de tener lo básico funcionando.

### 🟡 Problema 3 — El usuario sigue siendo genérico
"Familias que quieren ahorrar" es todavía amplio. Una pareja de 25 años y una familia con tres hijos tienen hábitos, dispositivos y flujos de gasto muy distintos. Mientras el usuario no sea más concreto, los requisitos no pueden priorizarse bien.

---

## Puntos fuertes

- **El problema central está bien identificado** (evidencia: AC7 §3 — "tiene que recordar los gastos en el momento en que se anota / se olvidan gastos").
- **El sector está bien elegido** — Finanzas familiares, no "Informática" (AC3).
- **Los factores del macroentorno tienen fuente real** — INE y Banco Santander (AC4).
- **La hipótesis está formulada con la estructura correcta** — usuario, situación, problema, consecuencia (AC7).
- **El alumno ya distingue lo imprescindible de lo accesorio** — reconoce que las reflexiones son menos críticas que el resumen económico (AC8 §5).

---

*Estado de los problemas:*
- 🔴 Problema 1 — **Parcialmente resuelto** — se identificaron dos competidores directos (Kakebo app, Kakeibo app); pendiente actualizar AC6 con esta comparativa.
- 🟠 Problema 2 — **Matizado** — RF-11 tiene ahora justificación real (Vicente, entrevista 2); pendiente revisar prioridad tras entrevista 5.
- 🟡 Problema 3 — **En progreso** — hipótesis revisada tras 4 entrevistas; pendiente entrevista 5 para cerrar el perfil de usuario.
