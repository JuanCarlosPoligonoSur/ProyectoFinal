# Requisitos revisados — Kakebo Móvil

*Revisión: 2026-12-12 — basada en AC8 original + 4 entrevistas de problema*

---

## Hipótesis de partida (revisada)

Creo que las familias que quieren controlar sus gastos tienen el problema de abandonar el hábito de anotarlos porque el método exige dos pasos para registrar cada gasto y pasos adicionales para obtener resúmenes. Esto provoca lagunas en el control y, con el tiempo, el abandono definitivo del método.

*(Hipótesis original de AC7 actualizada tras entrevistas. Ver `docs/00-idea/entrevistas.md`.)*

---

## Requisitos Funcionales

| ID    | Requisito funcional                                                                       | Origen                                      |
|-------|-------------------------------------------------------------------------------------------|---------------------------------------------|
| RF-12 | El usuario podrá registrarse con correo electrónico y contraseña, e iniciar y cerrar sesión. | Necesidad del sistema (RF-11)            |
| RF-01 | El usuario podrá gestionar sus ingresos mensuales.                                        | Hipótesis de usuario                        |
| RF-02 | El usuario podrá gestionar sus gastos fijos mensuales.                                    | Hipótesis de usuario                        |
| RF-03 | El usuario podrá gestionar su presupuesto mensual.                                        | Hipótesis de usuario                        |
| RF-04 | El usuario podrá gestionar sus objetivos mensuales.                                       | Hipótesis de usuario                        |
| RF-05 | El usuario podrá gestionar sus gastos diarios.                                            | Hipótesis de usuario                        |
| RF-06 | El usuario podrá consultar sus gastos semanales.                                          | Hipótesis de usuario                        |
| RF-07 | El usuario podrá consultar los datos y estadísticas mensuales.                            | Hipótesis de usuario                        |
| RF-08 | El usuario podrá consultar los datos y estadísticas anuales.                              | Hipótesis de usuario                        |
| RF-09 | El usuario podrá gestionar la reflexión mensual.                                          | Hipótesis de usuario + problema de abandono |
| RF-10 | El usuario podrá gestionar la reflexión anual.                                            | Hipótesis de usuario                        |
| RF-11 | Varios usuarios podrán usar la misma cuenta desde distintos dispositivos.                 | Validado por entrevistas + requisito DAM    |

---

## Requisitos No Funcionales

| ID     | Categoría     | Requisito no funcional                                                                                     | Origen                        |
|--------|---------------|------------------------------------------------------------------------------------------------------------|-------------------------------|
| RNF-01 | Usabilidad    | Un usuario nuevo deberá poder guardar un presupuesto sin ayuda en menos de 3 minutos.                      | Hipótesis de usuario          |
| RNF-02 | Rendimiento   | La consulta de gastos semanales deberá mostrarse en menos de 2 segundos en condiciones normales de uso.    | Decisión inicial del proyecto |
| RNF-03 | Seguridad     | El acceso de usuario a la aplicación requerirá autenticación mediante usuario y contraseña.                | Necesidad del sistema (RF-11) |
| RNF-04 | Accesibilidad | La interfaz deberá permitir aumentar el tamaño del texto sin impedir el uso de sus funciones principales.  | Hipótesis de usuario          |
| RNF-05 | Portabilidad  | La aplicación móvil deberá poder usarse en iOS y Android.                                                  | Decisión técnica inicial      |
| RNF-06 | Usabilidad    | La interfaz deberá seguir la estética visual del Kakebo tradicional en papel (paleta de colores, tipografía y distribución de elementos coherentes con el método). | Requisito del profesor / decisión de diseño |

---

## Priorización MoSCoW revisada

| ID     | Prioridad original | Prioridad revisada | Motivo del cambio |
|--------|--------------------|--------------------|-------------------|
| RF-01  | Must               | Must               | —                 |
| RF-02  | Must               | Must               | —                 |
| RF-03  | Must               | Must               | —                 |
| RF-04  | Must               | **Should**         | No es obligatorio para usar la app; sin presupuesto definido la app ya funciona |
| RF-05  | Must               | Must               | —                 |
| RF-06  | Must               | **Should**         | RF-07 cubre la necesidad esencial; semanas es un añadido útil pero no imprescindible |
| RF-07  | Must               | Must               | —                 |
| RF-08  | Must               | **Could**          | Solo tiene valor cuando el usuario lleva al menos un año; no necesario en el primer uso |
| RF-09  | Should             | Should             | Conecta con el problema del abandono detectado en entrevistas |
| RF-10  | Should             | Should             | Capa adicional sobre la reflexión mensual; menos urgente |
| RF-11  | Must               | Must               | Validado por Vicente (entrevista 2); justificación técnica DAM (backend + API REST) |
| RF-12  | —                  | **Must**           | Sin registro de usuario no hay cuenta ni sincronización posible |
| RNF-01 | Should             | Should             | —                 |
| RNF-02 | Should             | Should             | —                 |
| RNF-03 | Should             | **Must**           | RF-11 implica datos en servidor; sin autenticación cualquier usuario accedería a datos financieros ajenos |
| RNF-04 | Could              | Could              | —                 |
| RNF-05 | Must               | Must               | —                 |
| RNF-06 | —                  | **Must**           | Requisito del profesor; verificable en revisión del proyecto |

**Distribución revisada: 9 Must · 5 Should · 1 Could**
*(Original: 9 Must · 4 Should · 1 Could)*

---

## Núcleo mínimo con sentido (los 6 Must)

Para que la app tenga valor desde el primer día el usuario necesita:
1. **RF-01** — Registrar sus ingresos del mes.
2. **RF-02** — Registrar sus gastos fijos.
3. **RF-03** — Definir su presupuesto mensual por categoría.
4. **RF-05** — Anotar un gasto diario en el momento de producirse.
5. **RF-07** — Consultar el resumen mensual (cuánto queda disponible).
6. **RF-11** — Acceder desde cualquier dispositivo sin exportar/importar.

---

## Pendiente

- Revisar RF-11 tras entrevista 5 (persona con hábito consolidado desde 1994).
- ~~Decidir si RNF-03 (autenticación) sube a Must~~ — resuelto: sube a Must por implicación de RF-11.
