# 08 – Requisitos Funcionales y No Funcionales

---

## 1. Hipótesis de partida

Las familias interesadas en ceñirse a presupuesto familiar tienen un problema: no pueden anotar los gastos inmediatamente cuando hacen compras porque la libreta/ordenador está en casa. Dicha libreta/hoja de cálculo suele estar mantenida por un solo miembro de la familia, lo que dificulta la gestión y concienciación.

---

## 2. Requisitos Funcionales

| ID    | Requisito funcional                                                                              | Origen                   |
|-------|--------------------------------------------------------------------------------------------------|--------------------------|
| RF-01 | El usuario podrá gestionar sus ingresos mensuales.                                               | Hipótesis de usuario     |
| RF-02 | El usuario podrá gestionar sus gastos fijos mensuales.                                           | Hipótesis de usuario     |
| RF-03 | El usuario podrá gestionar su presupuesto mensual.                                               | Hipótesis de usuario     |
| RF-04 | El usuario podrá gestionar sus objetivos mensuales.                                              | Hipótesis de usuario     |
| RF-05 | El usuario podrá gestionar sus gastos diarios.                                                   | Hipótesis de usuario     |
| RF-06 | El usuario podrá consultar sus gastos semanales.                                                 | Hipótesis de usuario     |
| RF-07 | El usuario podrá consultar los datos y estadísticas mensuales.                                   | Hipótesis de usuario     |
| RF-08 | El usuario podrá consultar los datos y estadísticas anuales.                                     | Hipótesis de usuario     |
| RF-09 | El usuario podrá gestionar la reflexión mensual.                                                 | Hipótesis de usuario     |
| RF-10 | El usuario podrá gestionar la reflexión anual.                                                   | Hipótesis de usuario     |
| RF-11 | Varios usuarios podrán usar simultáneamente la misma cuenta desde distintos dispositivos.        | Decisión técnica inicial |

---

## 3. Requisitos No Funcionales

| ID     | Categoría    | Requisito no funcional                                                                                      | Origen                       |
|--------|--------------|-------------------------------------------------------------------------------------------------------------|------------------------------|
| RNF-01 | Usabilidad   | Un usuario nuevo deberá poder guardar un presupuesto sin ayuda en menos de 3 minutos.                       | Hipótesis de usuario         |
| RNF-02 | Rendimiento  | La consulta de gastos semanales deberá mostrarse en menos de 2 segundos en condiciones normales de uso.     | Decisión inicial del proyecto|
| RNF-03 | Seguridad    | El acceso de usuario a la aplicación requerirá autenticación mediante usuario y contraseña.                 | Necesidad del sistema        |
| RNF-04 | Accesibilidad| La interfaz deberá permitir aumentar el tamaño del texto sin impedir el uso de sus funciones principales.  | Hipótesis de usuario         |
| RNF-05 | Portabilidad | La aplicación móvil deberá poder usarse en iOS y Android.                                                   | Decisión técnica inicial     |

---

## 4. Priorización MoSCoW

| ID     | Prioridad |
|--------|-----------|
| RF-01  | Must      |
| RF-02  | Must      |
| RF-03  | Must      |
| RF-04  | Must      |
| RF-05  | Must      |
| RF-06  | Must      |
| RF-07  | Must      |
| RF-08  | Must      |
| RF-09  | Should    |
| RF-10  | Should    |
| RF-11  | Must      |
| RNF-01 | Should    |
| RNF-02 | Should    |
| RNF-03 | Should    |
| RNF-04 | Could     |
| RNF-05 | Must      |

---

## 5. Revisión

- ¿Cada requisito expresa una sola idea? Sí
- ¿Se entiende de forma clara? Sí
- ¿Responde a una necesidad real o a una decisión justificada? Sí
- ¿Podría comprobarse mediante una prueba? Sí
- ¿Los RNF son lo bastante concretos como para poder medirlos o verificarlos? Sí

---

## Para terminar

**¿Qué requisitos consideras imprescindibles para que tu proyecto tenga sentido?**

Los requisitos funcionales a excepción de la gestión de las reflexiones. Las reflexiones pueden ayudar pero pienso que es mucho más importante la parte de resumen de información económica.

**¿Hay algún requisito que todavía tengas dudas sobre si podrás desarrollar o probar?**

Sobre todo los requisitos funcionales; no sé si podrá conseguirse todos ellos.
