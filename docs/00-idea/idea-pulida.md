# Idea pulida — Kakebo Móvil

*Elaborada: 2026-12-12*

---

## 1. Usuario principal y situación

El usuario principal son familias que quieren llevar un control de gastos y que, en el momento de hacer una compra, no pueden anotarla porque la libreta o el ordenador están en casa.

---

## 2. Hipótesis de problema

> Creo que las familias que quieren controlar sus gastos tienen el problema de abandonar el hábito de anotarlos porque el método exige dos pasos para registrar cada gasto y pasos adicionales para obtener resúmenes. Esto provoca lagunas en el control y, con el tiempo, el abandono definitivo del método.

**Estado:** Parcialmente confirmada con 6 entrevistas.
- ✅ Confirmado: el problema de anotar a posteriori existe (Vicente, Tita Carmen).
- ✅ Confirmado: el abandono del hábito es una barrera real (Tita Carmen).
- ⚠️ Parcialmente confirmado: la sincronización familiar en tiempo real (Vicente — un solo caso).
- ❓ Supuesto: la estética Kakebo ayuda a mantener el hábito.

---

## 3. Cómo se resuelve hoy y el hueco que deja

Hoy las familias que quieren llevar las cuentas usan libretas, Excel o aplicaciones. Las libretas y el Excel obligan a recordar los gastos y anotarlos a posteriori, lo que provoca olvidos y abandono del hábito. Las aplicaciones existentes basadas en Kakebo resuelven el registro en el momento, pero no permiten sincronización entre dispositivos de forma gratuita.

---

## 4. Propuesta de valor y diferenciación

> Ayudamos a familias que han intentado llevar sus cuentas y lo han abandonado a mantener el control de sus gastos mes a mes mediante una app móvil con metodología Kakebo que permite anotar gastos en el momento y sincronizarlos entre todos los miembros de la familia, a diferencia de la libreta en papel o el Excel, que obligan a recordar los gastos a posteriori, hacer los cálculos a mano y no permiten coordinación en tiempo real.

**Diferenciación frente a la competencia directa:**

| Alternativa | Ventaja de Kakebo Móvil | Desventaja de Kakebo Móvil |
|---|---|---|
| Libreta / Kakebo papel | Anota en el momento, cálculos automáticos, sincronización familiar | Menos íntimo que escribir a mano |
| Excel | No hay que recordar ni traspasar gastos | Menos flexible para análisis avanzado |
| Kakebo (app) | Sincronización gratuita entre dispositivos | Sin chatbot ni IA integrada |
| Kakeibo (app) | Sincronización entre dispositivos; categorías personalizables | Kakeibo tiene recordatorios configurables que pueden no estar en v1 |

---

## 5. Alcance mínimo

El usuario debe poder definir sus ingresos, gastos fijos y presupuesto mensual, anotar gastos diarios en el momento de producirse, consultar cuánto le queda disponible en cada categoría y sincronizar todo ello entre los dispositivos de la familia. La autenticación y la estética Kakebo son también imprescindibles.

**Requisitos Must (8):**

| ID | Descripción |
|---|---|
| RF-01 | Gestionar ingresos mensuales |
| RF-02 | Gestionar gastos fijos mensuales |
| RF-03 | Gestionar presupuesto mensual |
| RF-05 | Gestionar gastos diarios |
| RF-07 | Consultar estadísticas mensuales |
| RF-11 | Sincronización multi-dispositivo |
| RNF-03 | Autenticación con usuario y contraseña |
| RNF-06 | Estética visual inspirada en el Kakebo físico |

---

## 6. Qué ha cambiado respecto a las entregas originales y por qué

| Cambio | Motivo |
|---|---|
| La hipótesis de AC7 se amplió: el abandono del hábito es un problema central, no solo la imposibilidad de anotar en el momento | Confirmado por Tita Carmen (entrevista 3) |
| La priorización MoSCoW de AC8 se corrigió: de 9 Must a 8 Must más equilibrados (RF-04, RF-06, RF-08 bajaron) | Razonamiento con la pregunta "¿qué 3 RF entregarías el último día?" |
| La competencia directa (apps Kakebo y Kakeibo) se incorporó al análisis; no estaba en AC6 | Investigación propia del alumno durante el proyecto |
| RF-12 (estética) se reubicó como RNF-06 en lugar de RF | Un RF describe qué puede hacer el usuario, no cómo se ve la app |
| RNF-03 (autenticación) subió a Must | Es consecuencia directa de RF-11: sin autenticación, cualquier usuario accedería a datos financieros ajenos |

---

## 7. Riesgos y dudas abiertas

1. **Sincronización en tiempo real (RF-11)** — es el requisito técnicamente más complejo. Requiere backend, autenticación, gestión de conflictos y seguridad de datos. Si da problemas de implementación, es el que más tiempo puede consumir y el que más puede condicionar el resto del proyecto.

2. **Estética Kakebo (RNF-06)** — es un supuesto no validado con usuarios. Ningún entrevistado mencionó la estética como factor de elección. Es un requisito del profesor, pero no hay evidencia de que sea un factor decisivo para el usuario final.

3. **Alcance iOS + Android (RNF-05 Must)** — implica desarrollo multiplataforma desde el principio con React Native. Condiciona toda la arquitectura y añade complejidad de pruebas en dos plataformas.

4. **Usuario dispuesto a anotar manualmente** — el método Kakebo requiere anotación consciente. Juan de Dios (entrevista 6) confirma que hay un perfil de usuario que busca automatización y no encaja con este enfoque. El proyecto debe comunicar claramente que es una herramienta de anotación manual deliberada, no una app de seguimiento automático.

---

*Documento generado al cierre de la Fase Asesor de Negocio / Mentor. El siguiente paso es el modo Arquitecto de Soluciones de TI, que partirá de este documento y de `docs/00-idea/` para la Introducción y el Análisis de Requisitos de la memoria.*
