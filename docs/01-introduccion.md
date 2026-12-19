# 1. Introducción

## 1a. Definición del problema

Muchas familias intentan llevar un control de sus gastos mensuales para ceñirse a un presupuesto y ahorrar, pero acaban abandonando el hábito. El problema no es la falta de motivación inicial, sino la fricción que genera el método: las herramientas tradicionales —libreta en papel u hoja de cálculo— obligan a recordar los gastos realizados durante el día y anotarlos a posteriori al llegar a casa. Este proceso de dos pasos provoca olvidos, registros incompletos y, con el tiempo, el abandono definitivo del control de gastos.

Además, en los hogares con más de un miembro que realiza compras, la gestión suele recaer sobre una sola persona, que depende de que el resto le comunique sus gastos. Esta dependencia añade una carga adicional y genera lagunas en el registro.

Esta aplicación permite a familias que quieren controlar sus gastos anotarlos en el momento de producirse, desde el móvil, y sincronizarlos entre todos los miembros del hogar, para mantener el hábito sin fricción y con las cuentas siempre al día.

---

## 1b. Antecedentes

El método Kakebo (家計簿, *libro de cuentas del hogar*) fue creado por la periodista japonesa Motoko Hani en 1904. Su funcionamiento se basa en cuatro acciones mensuales: registrar los ingresos y gastos fijos al inicio del mes, definir un objetivo de ahorro, anotar los gastos diarios categorizados y hacer una reflexión al final del mes. Su sencillez y enfoque en la conciencia del gasto lo han convertido en un método con presencia editorial y de consumo sostenida: cada año se comercializan nuevas ediciones de libretas Kakebo en librerías, grandes superficies y tiendas online, lo que demuestra que existe un público interesado en este tipo de herramienta.

Con la extensión de los smartphones, han aparecido diversas soluciones digitales para el control de gastos. Las más conocidas de carácter general son **Fintonic**, **Wallet**, **Goodbudget** y **YNAB** (*You Need A Budget*), que permiten registrar gastos e ingresos, establecer presupuestos y consultar estadísticas. También existen aplicaciones específicamente basadas en el método Kakebo:

- **Kakebo (app):** estética cuidada, categorías múltiples y funcionalidades de IA. La sincronización entre dispositivos solo está disponible mediante suscripción de pago.
- **Kakeibo (app):** estética más sobria, sección de reflexiones y recordatorios configurables. Los datos se almacenan únicamente en el dispositivo local, sin sincronización entre dispositivos. Las categorías están limitadas a las cuatro tradicionales del método.

Ninguna de las dos aplicaciones ofrece sincronización entre dispositivos de forma gratuita, lo que impide que varios miembros de un hogar compartan la misma cuenta sin coste adicional.

---

## 1c. Objetivos

### Objetivo general

Desarrollar una aplicación móvil multiplataforma (iOS y Android) que implemente el método Kakebo de control de gastos familiares, permitiendo el registro inmediato de gastos y la sincronización en tiempo real entre los dispositivos de los miembros del hogar.

### Objetivos específicos

1. Implementar el flujo completo del método Kakebo: registro de ingresos, gastos fijos, presupuesto mensual, gastos diarios categorizados, resumen mensual y reflexión.
2. Permitir el registro de un gasto desde el móvil en el momento de realizarse, sin pasos adicionales posteriores.
3. Sincronizar los datos entre los dispositivos de los miembros del hogar en tiempo real, mediante una API REST y una base de datos centralizada.
4. Generar automáticamente estadísticas y resúmenes mensuales sin intervención del usuario.
5. Garantizar el acceso seguro mediante autenticación por usuario y contraseña.
6. Ofrecer una interfaz con estética visual coherente con el Kakebo físico tradicional.

---

## 1d. Estudio de mercado

### Metodología de validación

Las afirmaciones de este apartado no parten de suposiciones del autor sino de un proceso de investigación estructurado en dos fases.

**Fase 1 — Diagnóstico.** Se realizó un análisis crítico de las entregas previas del proyecto, identificando tres problemas principales: la ausencia de competidores directos en el análisis inicial, la falta de validación del requisito de sincronización multi-dispositivo y la generalidad del perfil de usuario definido.

**Fase 2 — Entrevistas de problema.** Se realizaron 9 entrevistas semiestructuradas con personas del entorno próximo y de grupos de interés. El guion se centró en cinco preguntas: si llevan control de gastos y cómo, cuándo fue la última vez que no anotaron un gasto, si lo gestionan solos o en familia, si han probado apps o Excel y por qué los dejaron, y qué les ha frustrado más del método que usan.

| Entrevistado | Perfil | ¿Es el usuario objetivo? | Insight principal |
|---|---|---|---|
| Miguel | Hombre, no lleva control | ❌ | No siente la necesidad |
| Vicente | Hombre, usuario de ActualBudget | ✅ | Frustración con sincronización entre dispositivos cuando hay gap temporal |
| Tita Carmen | Mujer, libreta en papel | ✅ parcial | Abandono del hábito; *"ya tengo la idea de que ahorrar es imposible"* |
| Nico | Hombre, no lleva control | ❌ | Le sobra algo cada mes, no siente necesidad |
| Fani | Mujer, gestiona de cabeza | ❌ | Sin frustración, sin método |
| Juan de Dios | Hombre, Excel con 5 cuentas | ❌ | Quiere automatización e integración bancaria; incompatible con anotación manual |
| Papá | Hombre, libreta en pareja | ✅ | Gasto no anotado el día anterior por estar de viaje; confirma las tres hipótesis simultáneamente |
| Nerea | Mujer, usa WhatsApp como registro | ✅ | Gastos hormiga; Fintonic falló por confusión con cuentas múltiples; pareja no anotaba |
| Lourdes | Mujer, usa Google Calendar | ✅ parcial | Abandonó el Excel por barrera de acceso (portátil incómodo); gastos sin anotar como problema cotidiano |

De las 9 personas entrevistadas, 4 no tienen el problema — lo que confirma que el usuario no es "todo el mundo". Las 5 personas que sí lo tienen presentan un patrón común: intentaron llevar un control, encontraron fricción con la herramienta disponible e improvisan soluciones inadecuadas (WhatsApp, Google Calendar, libreta).

---

### Hallazgos clave

Las entrevistas permiten afirmar con evidencia lo siguiente:

1. **El problema de anotar a posteriori existe y provoca olvidos.** Papá tuvo un gasto no anotado el día anterior porque estaba de viaje; Lourdes deja gastos sin contabilizar de forma habitual; Nerea resumió la situación con *"es día 12 y ya estoy a final de mes"*.

2. **El abandono del hábito es una barrera más profunda que la herramienta.** Tita Carmen lleva la libreta desde hace años y no cierra bien las cuentas. Papá reconoce que *"hay que ser perseverante"*. Lourdes dejó el Excel por pereza y falta de acceso desde el móvil.

3. **La sincronización entre dispositivos es una frustración real y confirmada.** Vicente sufre fallos de sincronización cuando hay un gap temporal (tiene que exportar el fichero por email e importarlo a mano). Nerea identificó que su pareja no anotaba gastos. Papá no pudo anotar porque la libreta estaba en casa.

4. **Las apps de integración bancaria automática (Fintonic) no resuelven el problema de este usuario.** Nerea usó Fintonic y lo dejó porque la automatización bancaria se confundía con cuentas múltiples y transferencias internas. Esto confirma que el enfoque de anotación manual consciente es una ventaja diferencial, no una limitación.

5. **La gente improvisa herramientas inadecuadas.** Nerea usa un grupo personal de WhatsApp; Lourdes usa el calendario de Google. El hueco de mercado existe y no está bien resuelto.

---

### Perfil del usuario objetivo

El usuario de Kakebo Móvil es una **persona o unidad familiar** que quiere controlar sus gastos mensuales de forma activa, que lleva las cuentas de forma irregular o las ha abandonado, y que está dispuesta a anotar los gastos de forma manual como parte de un ritual consciente (a diferencia del usuario que busca automatización bancaria).

Sus principales frustraciones son:

1. Tiene que recordar los gastos a posteriori — se olvidan y el registro queda incompleto.
2. Los cálculos y resúmenes los tiene que hacer sola a mano.
3. Su pareja hace gastos que no siempre le comunica a tiempo.
4. Empieza el método con motivación pero lo abandona antes de cerrar el año.
5. No tiene visión rápida de cuánto le queda disponible en cada categoría.

---

### Soluciones existentes y posición competitiva

| Solución | Tipo | Registro en el momento | Sincronización multi-dispositivo | Coste | Categorías personalizables |
|---|---|---|---|---|---|
| Libreta / Kakebo papel | Físico | ❌ | ❌ | Bajo | ✅ |
| Hoja de cálculo (Excel / Google Sheets) | Digital escritorio | ❌ | Parcial (manual) | Bajo | ✅ |
| Fintonic / Wallet / YNAB | App general | ✅ | ✅ | Freemium / Pago | ✅ |
| Kakebo (app) | App Kakebo | ✅ | Solo suscripción | Freemium | ✅ |
| Kakeibo (app) | App Kakebo | ✅ | ❌ (local) | Freemium | ❌ (4 fijas) |
| **Kakebo Móvil** | **App Kakebo** | **✅** | **✅ gratuita** | **Gratuito** | **✅** |

Las apps de control de gastos generalistas (Fintonic, YNAB) no están orientadas al método Kakebo y tienen mayor complejidad de uso. Las apps específicas de Kakebo existen pero presentan dos limitaciones validadas en entrevistas: la sincronización entre dispositivos es de pago o no existe (confirmado por Vicente), y las categorías son rígidas. Ninguna de las dos resuelve el problema de coordinación familiar gratuita.

Kakebo Móvil se posiciona en el segmento de apps Kakebo para familias y personas con hábito de anotación manual, ofreciendo sincronización gratuita entre dispositivos y categorías personalizables, con una interfaz coherente con el espíritu visual del método original.
