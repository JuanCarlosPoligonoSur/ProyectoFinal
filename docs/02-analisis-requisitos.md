# 2. Análisis de Requisitos

## 2a. Requisitos Funcionales

Los requisitos funcionales describen qué debe poder hacer el usuario con la aplicación. Cada requisito incluye un identificador, una descripción, la prioridad MoSCoW y el caso de uso al que da soporte.

| ID    | Descripción                                                                              | MoSCoW  | Caso de uso |
|-------|------------------------------------------------------------------------------------------|---------|-------------|
| RF-12 | El usuario podrá registrarse con correo electrónico y contraseña, e iniciar y cerrar sesión. | Must    | CU-00       |
| RF-01 | El usuario podrá gestionar sus ingresos mensuales.                                       | Must    | CU-01       |
| RF-02 | El usuario podrá gestionar sus gastos fijos mensuales.                                   | Must    | CU-01       |
| RF-03 | El usuario podrá gestionar su presupuesto mensual.                                       | Must    | CU-01       |
| RF-04 | El usuario podrá gestionar sus objetivos mensuales.                                      | Should  | CU-01       |
| RF-05 | El usuario podrá gestionar sus gastos diarios.                                           | Must    | CU-02       |
| RF-06 | El usuario podrá consultar sus gastos semanales.                                         | Should  | CU-03       |
| RF-07 | El usuario podrá consultar los datos y estadísticas mensuales.                           | Must    | CU-03       |
| RF-08 | El usuario podrá consultar los datos y estadísticas anuales.                             | Could   | CU-03       |
| RF-09 | El usuario podrá gestionar la reflexión mensual.                                         | Should  | CU-04       |
| RF-10 | El usuario podrá gestionar la reflexión anual.                                           | Should  | CU-04       |
| RF-11 | Varios usuarios podrán usar la misma cuenta desde distintos dispositivos simultáneamente.| Must    | CU-05       |
| RF-13 | El usuario podrá solicitar el restablecimiento de su contraseña por correo electrónico.  | Should  | CU-06       |

**Distribución MoSCoW (RF):** 7 Must · 4 Should · 1 Could · 0 Won't

### Justificación de prioridades

- **RF-04 (Should):** los objetivos personales no son imprescindibles para que la app tenga valor desde el primer día; el usuario puede usarla sin definirlos.
- **RF-06 (Should):** RF-07 cubre la consulta mensual, que es la necesidad esencial. La vista semanal es un añadido útil pero no imprescindible.
- **RF-08 (Could):** solo tiene valor cuando el usuario lleva al menos un año completo de registros. No es necesario en el primer uso.
- **RF-11 (Must):** validado por las entrevistas (Vicente) y necesario para justificar la arquitectura cliente-servidor con API REST requerida por el proyecto DAM.

---

## 2b. Requisitos No Funcionales

Los requisitos no funcionales definen las restricciones de calidad del sistema. Cada uno incluye una métrica o criterio verificable.

| ID     | Categoría     | Descripción                                                                                                                                                      | Métrica / Criterio de verificación                                      | MoSCoW |
|--------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|--------|
| RNF-01 | Usabilidad    | Un usuario nuevo deberá poder configurar el presupuesto mensual sin ayuda externa.                                                                               | Completar la configuración inicial en menos de 3 minutos.               | Should |
| RNF-02 | Rendimiento   | Las consultas de datos deberán responder con rapidez en condiciones normales de uso.                                                                             | Cualquier listado o estadística se muestra en menos de 2 segundos.      | Should |
| RNF-03 | Seguridad     | El acceso a la aplicación requerirá autenticación. Las contraseñas se almacenarán cifradas en el servidor.                                                      | Ningún dato es accesible sin sesión iniciada. Contraseñas con bcrypt.   | Must   |
| RNF-04 | Accesibilidad | La interfaz deberá ser usable con texto ampliado.                                                                                                               | Escalar el texto al 200% no impide el uso de las funciones principales. | Could  |
| RNF-05 | Portabilidad  | La aplicación deberá funcionar en las dos plataformas móviles principales.                                                                                      | Ejecutable en iOS 15+ y Android 10+.                                    | Must   |
| RNF-06 | Usabilidad    | La interfaz deberá seguir la estética visual del Kakebo tradicional en papel.                                                                                   | Paleta de colores, tipografía y distribución coherentes con el método.  | Must   |

**Distribución MoSCoW (RNF):** 3 Must · 2 Should · 1 Could

---

## 2c. Casos de Uso

### Diagrama de casos de uso

![Diagrama de casos de uso](diagramas/img/casos-uso.png)
[Editar en draw.io](diagramas/casos-uso.drawio)

> *Pendiente: generar el diagrama draw.io.*

### Actores

| Actor | Descripción |
|---|---|
| **Usuario no registrado** | Persona que aún no tiene cuenta. Solo puede acceder a CU-00 (registro) y CU-06 (restablecer contraseña). |
| **Usuario registrado** | Miembro del hogar con cuenta activa. Puede realizar todas las operaciones sobre los datos del mes en curso. |
| **Sistema** | La aplicación móvil y el backend. Genera resúmenes y estadísticas automáticamente. |

### Fichas de casos de uso

---

#### CU-00 — Registrarse e iniciar sesión

| Campo | Descripción |
|---|---|
| **Actor principal** | Usuario no registrado / Usuario registrado |
| **RF cubiertos** | RF-12, RNF-03 |
| **Precondiciones** | La app está instalada y hay conexión a internet. |
| **Flujo principal (registro)** | 1. El usuario abre la app por primera vez. 2. Selecciona "Crear cuenta". 3. Introduce correo electrónico y contraseña. 4. La app crea la cuenta en el servidor. 5. El usuario queda autenticado y accede a la pantalla principal. |
| **Flujo principal (login)** | 1. El usuario abre la app. 2. Introduce correo y contraseña. 3. La app verifica las credenciales contra el servidor. 4. El usuario accede a la pantalla principal con sus datos sincronizados. |
| **Flujo alternativo A** | Si el correo ya está registrado en el momento de crear cuenta, la app informa del error y permite iniciar sesión. |
| **Flujo alternativo B** | Si las credenciales de login son incorrectas, la app muestra un mensaje de error y permite reintentar. |
| **Flujo alternativo C** | Si no hay conexión a internet, la app informa de que no puede registrarse ni iniciar sesión. |
| **Postcondiciones** | El usuario tiene sesión activa y sus datos están disponibles en el dispositivo. |

---

#### CU-01 — Configurar el mes

| Campo | Descripción |
|---|---|
| **Actor principal** | Usuario registrado |
| **RF cubiertos** | RF-01, RF-02, RF-03, RF-04 |
| **Precondiciones** | El usuario tiene sesión iniciada. No existe configuración para el mes en curso o quiere modificarla. |
| **Flujo principal** | 1. El usuario accede a la pantalla de configuración del mes. 2. Introduce sus ingresos mensuales. 3. La app muestra las plantillas de gastos fijos del hogar (alquiler, luz, teléfono, etc.); el usuario las revisa y confirma cuáles aplican al mes, generando un gasto por cada una seleccionada. 4. La app calcula automáticamente el dinero disponible para gastar. 5. El usuario define el presupuesto por categorías. 6. El usuario escribe sus promesas para el mes. 7. Opcionalmente, define un objetivo de ahorro o personal. 8. Guarda la configuración. |
| **Flujo alternativo A** | Si el usuario no selecciona ninguna plantilla de gasto fijo, la app usa 0 € de gastos fijos y continúa. |
| **Flujo alternativo B** | Si el presupuesto definido supera el dinero disponible, la app avisa con un mensaje de advertencia pero permite continuar. |
| **Postcondiciones** | El mes queda configurado y el usuario puede empezar a registrar gastos diarios. |

---

#### CU-02 — Registrar un gasto diario

| Campo | Descripción |
|---|---|
| **Actor principal** | Usuario registrado |
| **RF cubiertos** | RF-05 |
| **Precondiciones** | El usuario tiene sesión iniciada. Existe configuración para el mes en curso. |
| **Flujo principal** | 1. El usuario accede a la pantalla de registro de gasto. 2. Introduce el importe. 3. Selecciona la categoría. 4. Opcionalmente añade una descripción. 5. Guarda el gasto. 6. La app actualiza el saldo disponible de la categoría en tiempo real. |
| **Flujo alternativo A** | Si el gasto supera el presupuesto disponible de la categoría, la app avisa pero permite registrarlo. |
| **Flujo alternativo B** | Si no hay categorías definidas, la app pide al usuario que complete la configuración del mes primero. |
| **Postcondiciones** | El gasto queda registrado y todos los dispositivos vinculados a la cuenta muestran el saldo actualizado. |

---

#### CU-03 — Consultar estadísticas

| Campo | Descripción |
|---|---|
| **Actor principal** | Usuario registrado |
| **RF cubiertos** | RF-06, RF-07, RF-08 |
| **Precondiciones** | El usuario tiene sesión iniciada. Existen gastos registrados en el periodo consultado. |
| **Flujo principal** | 1. El usuario accede a la sección de estadísticas. 2. Selecciona el periodo (semana, mes o año). 3. La app muestra el desglose de gastos por categoría, el total gastado, el dinero disponible restante y una gráfica de evolución. |
| **Flujo alternativo A** | Si no hay gastos en el periodo seleccionado, la app muestra un mensaje informativo. |
| **Flujo alternativo B** | Si se selecciona la vista anual pero hay menos de 12 meses de datos, la app muestra solo los meses disponibles. |
| **Postcondiciones** | El usuario tiene visibilidad del estado financiero del periodo consultado. |

---

#### CU-04 — Realizar la reflexión mensual

| Campo | Descripción |
|---|---|
| **Actor principal** | Usuario registrado |
| **RF cubiertos** | RF-09, RF-10 |
| **Precondiciones** | El usuario tiene sesión iniciada. Ha llegado el final del mes (o el usuario accede manualmente a la sección). |
| **Flujo principal** | 1. El usuario accede a la sección de reflexión. 2. La app muestra un resumen automático del mes (ingresos, gastos, ahorro conseguido vs. objetivo). 3. El usuario escribe su reflexión en texto libre. 4. Guarda la reflexión. |
| **Flujo alternativo A** | El usuario puede dejar algunas preguntas sin responder y guardar igualmente. |
| **Postcondiciones** | La reflexión queda registrada y asociada al mes en curso. |

---

#### CU-06 — Restablecer contraseña

| Campo | Descripción |
|---|---|
| **Actor principal** | Usuario no registrado |
| **RF cubiertos** | RF-13 |
| **Precondiciones** | El usuario tiene una cuenta registrada y hay conexión a internet. |
| **Flujo principal** | 1. El usuario pulsa "¿Olvidaste tu contraseña?" en la pantalla de login. 2. Introduce su correo electrónico. 3. La app envía un email con un enlace de restablecimiento. 4. El usuario abre el enlace y establece una nueva contraseña. 5. La app confirma el cambio e inicia sesión. |
| **Flujo alternativo A** | Si el correo no está registrado, la app muestra el mismo mensaje de confirmación (por seguridad, no revela si el email existe). |
| **Flujo alternativo B** | Si el enlace ha caducado (más de 1 hora), la app informa y permite solicitar un nuevo enlace. |
| **Postcondiciones** | El usuario puede iniciar sesión con su nueva contraseña. |

---

#### CU-05 — Acceder desde otro dispositivo

| Campo | Descripción |
|---|---|
| **Actor principal** | Usuario registrado |
| **RF cubiertos** | RF-11 |
| **Precondiciones** | El usuario tiene cuenta creada. Accede desde un dispositivo distinto al habitual. |
| **Flujo principal** | 1. El usuario abre la app en el nuevo dispositivo. 2. Introduce sus credenciales. 3. La app descarga los datos actualizados del servidor. 4. El usuario ve el mismo estado que en cualquier otro dispositivo de la cuenta. |
| **Flujo alternativo A** | Si las credenciales son incorrectas, la app muestra un mensaje de error y permite reintentar. |
| **Flujo alternativo B** | Si no hay conexión a internet, la app informa de que no puede sincronizar y muestra los últimos datos disponibles en caché local. |
| **Postcondiciones** | El usuario opera con datos actualizados desde el nuevo dispositivo. |
