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

### Soluciones existentes

| Solución | Tipo | Registro en el momento | Sincronización multi-dispositivo | Coste | Categorías personalizables |
|---|---|---|---|---|---|
| Libreta / Kakebo papel | Físico | ❌ | ❌ | Bajo | ✅ |
| Hoja de cálculo (Excel / Google Sheets) | Digital escritorio | ❌ | Parcial (manual) | Bajo | ✅ |
| Fintonic / Wallet / YNAB | App general | ✅ | ✅ | Freemium / Pago | ✅ |
| Kakebo (app) | App Kakebo | ✅ | Solo suscripción | Freemium | ✅ |
| Kakeibo (app) | App Kakebo | ✅ | ❌ (local) | Freemium | ❌ (4 fijas) |
| **Kakebo Móvil** | **App Kakebo** | **✅** | **✅ gratuita** | **Gratuito** | **✅** |

### Hueco de mercado

Las aplicaciones de control de gastos generalistas (Fintonic, YNAB) no están orientadas al método Kakebo y tienen mayor complejidad de uso. Las aplicaciones específicas de Kakebo existen pero presentan dos limitaciones principales: la sincronización entre dispositivos es de pago o no existe, y las categorías son rígidas.

Kakebo Móvil se posiciona en el segmento de aplicaciones Kakebo para familias, ofreciendo sincronización gratuita entre dispositivos y categorías personalizables, con una interfaz fiel al espíritu visual del método original.

### Público objetivo

Familias o personas que quieren adoptar el método Kakebo para controlar sus gastos mensuales, que llevan las cuentas de forma irregular o las han abandonado, y que pueden tener más de un miembro del hogar realizando gastos.
