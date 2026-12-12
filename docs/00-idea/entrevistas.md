# Entrevistas de problema — Kakebo Móvil

*Realizadas: 2026-12-12*  
*Objetivo: contrastar la hipótesis de AC7 con usuarios reales*

---

## Guion utilizado

1. ¿Lleváis en casa algún control de lo que gastáis? ¿Cómo lo hacéis?
2. ¿Cuándo fue la última vez que hiciste un gasto y no lo apuntaste? ¿Qué pasó?
3. ¿Lo llevas tú solo o participa alguien más? ¿Cómo os coordinais?
4. ¿Habéis probado alguna app o Excel? ¿Por qué lo dejasteis o seguís con ello?
5. ¿Qué es lo que más te ha frustrado del método que usáis?

---

## Entrevista 1 — Miguel

**Perfil:** Hombre, entorno cercano.

| Pregunta | Respuesta |
|---|---|
| Control de gastos | No. Compra y controla los gastos de cabeza. |
| Gasto no apuntado | Nunca apunta los gastos. |
| ¿Solo o en familia? | No lo gestiona él. |
| Apps o Excel | Le hizo un Excel a sus padres, pero él nunca lo ha usado. Nunca fue para él. |
| Frustración | No usa ningún método, no tiene frustración. |

**Conclusión:** No es el usuario objetivo. No siente la necesidad de controlar gastos.

---

## Entrevista 2 — Vicente *(Meet ups)*

**Perfil:** Hombre, usuario avanzado de herramientas de control financiero.

| Pregunta | Respuesta |
|---|---|
| Control de gastos | Sí. Excel desde principio de año, ActualBudget (versión online similar a YNAB) desde agosto. |
| Gasto no apuntado | En agosto probablemente. Había gastos que no tenía en mente. |
| ¿Solo o en familia? | Solo él. |
| Apps o Excel | Empezó con Excel, pasó a ActualBudget por precio más reducido que YNAB. |
| Frustración | La sincronización entre dispositivos falla cuando pasa tiempo sin usarla. Si tiene vacaciones, el PC de oficina se queda desactualizado. Tiene que exportar el fichero del móvil, mandárselo por email e importarlo manualmente. *"Debería ser más inteligente. No sincroniza bien si ha pasado una semana."* |

**Conclusión:** Usuario objetivo claro. Su frustración principal es la **sincronización deficiente entre dispositivos** — no es falta de funcionalidad, es fiabilidad de la sincronización cuando hay un gap temporal.

---

## Entrevista 3 — Tita Carmen

**Perfil:** Mujer, mayor, gestiona las cuentas del hogar con libreta en papel.

| Pregunta | Respuesta |
|---|---|
| Control de gastos | Sí, con libreta. Divide por categorías: comida (supermercados), otros (ocio), y suministros (luz, teléfono) en el centro. |
| Gasto no apuntado | El tío Manolo compra y le dice lo que ha gastado. A veces se olvida de alguna cosilla, pero no pasa nada porque es para ellos. |
| ¿Solo o en familia? | Ella lleva la libreta; el tío informa a posteriori. |
| Apps o Excel | No mencionado. |
| Frustración | No termina el año cerrando bien las cuentas. *"Ya tengo la idea de que ahorrar es imposible."* |

**Conclusión:** Usuario objetivo parcial. Confirma la hipótesis: un miembro gestiona, el otro informa a posteriori. Añade un problema nuevo no previsto: **abandono del hábito** y desmotivación acumulada. La barrera no es solo la herramienta, es la constancia.

---

## Entrevista 4 — Nico

**Perfil:** Hombre, entorno cercano.

| Pregunta | Respuesta |
|---|---|
| Control de gastos | No hace ningún control. |
| Gasto no apuntado | No puede responder. |
| ¿Solo o en familia? | — |
| Apps o Excel | — |
| Frustración | Ninguna. Deduce que ahorra porque los ingresos superan los gastos, aunque sea poco. |

**Conclusión:** No es el usuario objetivo. No siente la necesidad porque sus ingresos superan sus gastos.

---

## Entrevista 5 — Pendiente

Perfil previsto: persona que lleva el control de gastos en cuartillas de papel desde 1994. Hábito muy consolidado.

---

## Resumen de hallazgos (parcial, con 4 entrevistas)

### ¿Qué se confirma?
- **La mitad de las personas no tienen el problema** — no llevan cuentas y no les importa. El usuario no es "todo el mundo".
- **La hipótesis de AC7 se confirma parcialmente**: en los hogares donde se lleva control, suele ser un solo miembro quien lo gestiona (Tita Carmen, Vicente).
- **La sincronización entre dispositivos es una frustración real** — Vicente lo confirma con un caso concreto y detallado.

### ¿Qué se desmiente o matiza?
- La hipótesis asumía que el problema era "no poder anotar en el momento". Las entrevistas añaden un segundo problema igual de importante: **el abandono del hábito** (Tita Carmen).
- La sincronización no es solo "varios miembros a la vez" — también es "un mismo usuario en varios dispositivos a lo largo del tiempo" (Vicente).

### ¿Qué ha sorprendido?
- *"Ya tengo la idea de que ahorrar es imposible"* (Tita Carmen) — la desmotivación es una barrera más profunda que la herramienta.
- Que alguien con un sistema tan rudimentario como una libreta con dos columnas lo mantenga durante años, mientras otros con herramientas más sofisticadas lo abandonan.

---

## Hipótesis revisada tras entrevistas

*(actualizada 2026-12-12, con 4 entrevistas)*

> Creo que las familias que quieren controlar sus gastos tienen el problema de abandonar el hábito de anotarlos porque el método exige dos pasos para registrar cada gasto y pasos adicionales para obtener resúmenes. Esto provoca lagunas en el control y, con el tiempo, el abandono definitivo del método.

**Cambios respecto a la hipótesis original de AC7:**
- Se añade el **abandono del hábito** como problema central, no solo la imposibilidad de anotar en el momento.
- La causa se concreta: **dos pasos para anotar + pasos adicionales para obtener resúmenes**, no solo "la libreta está en casa".
- RF-11 (sincronización) se matiza: no es solo varios miembros a la vez, sino también un mismo usuario en varios dispositivos de forma fiable a lo largo del tiempo.

*Pendiente: entrevista 5. Revisar hipótesis y requisitos cuando esté completa.*
