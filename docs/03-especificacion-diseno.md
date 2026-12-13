# 3. Especificación de Diseño

## 3a. Diseño funcional del sistema

### Arquitectura

La aplicación sigue una arquitectura **cliente-servidor en dos capas**:

- **Cliente:** app móvil multiplataforma (React Native + TypeScript). Gestiona la interfaz de usuario, la validación de formularios y los cálculos de presentación (totales, saldos disponibles, estadísticas).
- **Servidor:** API REST (Node.js). Gestiona las operaciones sobre los datos, verifica permisos de acceso y garantiza la integridad de la información.
- **Base de datos:** PostgreSQL alojada en el servidor. Almacena todos los datos de forma centralizada.

La sincronización entre dispositivos se realiza a través de la API REST: cada operación de escritura (crear gasto, configurar mes…) se envía al servidor, que actualiza la base de datos. Al abrir la app o al volver a primer plano, el cliente solicita los datos actualizados.

---

## 3.ii. Wireframes

> *Pendiente: crear el fichero `docs/diagramas/wireframes.drawio` en Figma o draw.io.*
> *A continuación se describe cada pantalla para guiar el diseño.*

### Mapa de navegación

```
Splash / Login
    └── Registro
    └── Login
        └── Pantalla principal (resumen del mes)
            ├── Configurar mes (inicio de mes)
            │   ├── Ingresos
            │   ├── Gastos fijos
            │   ├── Presupuesto por categoría
            │   ├── Objetivo de ahorro
            │   └── Promesas del mes
            ├── Registrar gasto (acceso rápido)
            ├── Estadísticas
            │   ├── Vista semanal
            │   ├── Vista mensual
            │   └── Vista anual
            └── Reflexión de fin de mes
```

### Descripción de pantallas

#### P-01 — Login / Registro
- **Elementos:** logo, campo email, campo contraseña, botón "Iniciar sesión", enlace "Crear cuenta".
- **Acciones:** iniciar sesión → Pantalla principal; crear cuenta → formulario de registro.

#### P-02 — Pantalla principal (resumen del mes)
- **Elementos:** mes y año en curso, ingresos totales, gastos totales, dinero ahorrado, barra de progreso por categoría (Supervivencia, Ocio, Cultura, Extras), botón flotante "+" para registrar gasto, menú inferior (Principal, Estadísticas, Reflexión).
- **Acciones:** "+" → P-04; tocar categoría → detalle de gastos de esa categoría; menú → navegación.

#### P-03 — Configurar el mes
- **Elementos:** formulario en pasos: (1) ingresos, (2) gastos fijos, (3) presupuesto por categoría, (4) objetivo de ahorro, (5) promesas del mes. Si existe mes anterior, se muestra propuesta de herencia con opción de confirmar/modificar.
- **Acciones:** guardar → Pantalla principal.

#### P-04 — Registrar gasto
- **Elementos:** campo importe (teclado numérico), selector de categoría (4 botones), campo descripción opcional, botón guardar.
- **Acciones:** guardar → vuelve a Pantalla principal con saldo actualizado.

#### P-05 — Estadísticas
- **Elementos:** selector de periodo (semana / mes / año), gráfica de barras o tarta por categoría, tabla de totales, dinero disponible restante por categoría.
- **Acciones:** cambiar periodo → actualiza gráficas.

#### P-06 — Reflexión de fin de mes
- **Elementos:** resumen automático del mes (ingresos, gastos, ahorro conseguido vs. objetivo), campo de texto libre "¿Cómo puedo mejorar?", botón guardar.
- **Acciones:** guardar → marca el mes como cerrado.

---

## 3b. Diseño de datos

### 3b.i. Modelo Entidad-Relación

![Diagrama E-R](diagramas/img/er.png)
[Editar en draw.io](diagramas/er.drawio)

#### Entidades y atributos

**Hogar**
- id (PK)
- Nombre

**Usuario**
- id (PK)
- Nombre
- email
- Teléfono
- Password_hash

**UsuarioTieneHogar** *(tabla intermedia — relación M:M)*
- id_Hogar (PK/FK → Hogar)
- id_Usuario (PK/FK → Usuario)

**Mes**
- id (PK)
- nombre
- año

**Categoría**
- id (PK)
- Nombre

**Gasto**
- id (PK)
- Descripción
- Importe
- fecha
- id_usuario (FK → Usuario)
- id_categoria (FK → Categoría)
- id_mes (FK → Mes)

**GastoFijo**
- id (PK)
- importe
- Descripción
- id_mes (FK → Mes)
- id_categoria (FK → Categoría)
- id_hogar (FK → Hogar)

**Presupuesto**
- id (PK)
- importe
- id_categoria (FK → Categoría)
- id_mes (FK → Mes)
- id_hogar (FK → Hogar)

**Ingreso**
- id (PK)
- Importe
- Descripción
- fecha
- id_mes (FK → Mes)
- id_hogar (FK → Hogar)

**Promesa**
- id (PK)
- Promesa
- id_usuario (FK → Usuario)
- id_mes (FK → Mes)

**Reflexión**
- id (PK)
- Reflexion
- id_usuario (FK → Usuario)
- id_mes (FK → Mes)

**Objetivo**
- id (PK)
- objetivo
- id_Hogar (FK → Hogar)
- id_mes (FK → Mes)

#### Relaciones

| Entidad A | Cardinalidad | Entidad B | Descripción |
|---|---|---|---|
| Hogar | (1,M) — (1,M) | Usuario | Relación M:M resuelta con tabla `UsuarioTieneHogar` |
| Hogar | (1,1) — (0,M) | Presupuesto | Un hogar tiene cero o varios presupuestos |
| Hogar | (1,1) — (0,M) | GastoFijo | Un hogar tiene cero o varios gastos fijos |
| Hogar | (1,1) — (0,M) | Ingreso | Un hogar registra cero o varios ingresos |
| Hogar | (1,1) — (1,1) | Objetivo | Un hogar tiene exactamente un objetivo |
| Usuario | (1,1) — (1,M) | Gasto | Un usuario registra uno o varios gastos |
| Usuario | (1,1) — (1,M) | Reflexión | Un usuario registra una o varias reflexiones |
| Usuario | (1,M) — (1,M) | Promesa | Relación M:M (un usuario puede hacer varias promesas en varios meses) |
| Gasto | (1,M) — (1,1) | Categoría | Un gasto pertenece a una categoría |
| Gasto | (1,M) — (1,1) | Mes | Un gasto pertenece a un mes |
| GastoFijo | (0,M) — (1,1) | Categoría | Un gasto fijo tiene una categoría |
| GastoFijo | (0,M) — (1,1) | Mes | Un gasto fijo pertenece a un mes |
| Presupuesto | (1,M) — (1,1) | Categoría | Un presupuesto se asigna a una categoría |
| Presupuesto | (0,M) — (1,1) | Mes | Un presupuesto pertenece a un mes |
| Ingreso | (1,M) — (1,1) | Mes | Un ingreso pertenece a un mes |
| Promesa | (1,M) — (1,1) | Mes | Una promesa pertenece a un mes |
| Reflexión | (1,M) — (1,1) | Mes | Una reflexión pertenece a un mes |
| Objetivo | (1,M) — (1,1) | Mes | Un objetivo pertenece a un mes |

---

### 3b.ii. Modelo Relacional

![Modelo relacional](diagramas/img/er.png)
[Editar en draw.io](diagramas/er.drawio) — pestaña "Modelo Relacional"

```sql
-- Hogar
CREATE TABLE hogar (
    id      SERIAL PRIMARY KEY,
    nombre  VARCHAR(100) NOT NULL
);

-- Usuario
CREATE TABLE usuario (
    id             SERIAL PRIMARY KEY,
    nombre         VARCHAR(100) NOT NULL,
    email          VARCHAR(255) NOT NULL UNIQUE,
    telefono       VARCHAR(20),
    password_hash  VARCHAR(255) NOT NULL
);

-- Tabla intermedia M:M Hogar ↔ Usuario
CREATE TABLE usuario_tiene_hogar (
    id_hogar   INTEGER NOT NULL REFERENCES hogar(id) ON DELETE CASCADE,
    id_usuario INTEGER NOT NULL REFERENCES usuario(id) ON DELETE CASCADE,
    PRIMARY KEY (id_hogar, id_usuario)
);

-- Categoría
CREATE TABLE categoria (
    id     SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

-- Mes
CREATE TABLE mes (
    id     SERIAL PRIMARY KEY,
    nombre VARCHAR(20) NOT NULL,
    anyo   SMALLINT    NOT NULL
);

-- Ingreso
CREATE TABLE ingreso (
    id          SERIAL PRIMARY KEY,
    importe     NUMERIC(10,2) NOT NULL,
    descripcion VARCHAR(200),
    fecha       DATE NOT NULL DEFAULT CURRENT_DATE,
    id_mes      INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE,
    id_hogar    INTEGER NOT NULL REFERENCES hogar(id)
);

-- Gasto fijo
CREATE TABLE gasto_fijo (
    id           SERIAL PRIMARY KEY,
    importe      NUMERIC(10,2) NOT NULL,
    descripcion  VARCHAR(200),
    id_mes       INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE,
    id_categoria INTEGER NOT NULL REFERENCES categoria(id),
    id_hogar     INTEGER NOT NULL REFERENCES hogar(id)
);

-- Presupuesto por categoría
CREATE TABLE presupuesto (
    id           SERIAL PRIMARY KEY,
    importe      NUMERIC(10,2) NOT NULL,
    id_categoria INTEGER NOT NULL REFERENCES categoria(id),
    id_mes       INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE,
    id_hogar     INTEGER NOT NULL REFERENCES hogar(id),
    UNIQUE (id_mes, id_categoria, id_hogar)
);

-- Objetivo
CREATE TABLE objetivo (
    id       SERIAL PRIMARY KEY,
    objetivo TEXT NOT NULL,
    id_hogar INTEGER NOT NULL REFERENCES hogar(id),
    id_mes   INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE
);

-- Promesa
CREATE TABLE promesa (
    id         SERIAL PRIMARY KEY,
    promesa    TEXT NOT NULL,
    id_usuario INTEGER NOT NULL REFERENCES usuario(id),
    id_mes     INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE
);

-- Reflexión
CREATE TABLE reflexion (
    id         SERIAL PRIMARY KEY,
    reflexion  TEXT NOT NULL,
    id_usuario INTEGER NOT NULL REFERENCES usuario(id),
    id_mes     INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE
);

-- Gasto diario
CREATE TABLE gasto (
    id           SERIAL PRIMARY KEY,
    descripcion  VARCHAR(200),
    importe      NUMERIC(10,2) NOT NULL,
    fecha        DATE NOT NULL DEFAULT CURRENT_DATE,
    id_usuario   INTEGER NOT NULL REFERENCES usuario(id),
    id_categoria INTEGER NOT NULL REFERENCES categoria(id),
    id_mes       INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE
);
```

#### Notas de diseño

- La relación **Hogar ↔ Usuario es M:M**, resuelta con la tabla `usuario_tiene_hogar`. Un usuario puede pertenecer a varios hogares (p.ej. familia + pareja) y un hogar tiene varios usuarios.
- **Categoría** es ahora una tabla propia, lo que permite añadir categorías dinámicamente sin modificar el esquema.
- **Ingreso** y **GastoFijo** se asocian al **Hogar** directamente (no al usuario), ya que son recursos del hogar compartido.
- **Presupuesto** incluye `id_hogar` para facilitar las consultas de presupuesto por hogar sin necesidad de joins adicionales.
- **Objetivo** tiene `id_hogar` e `id_mes`: cada hogar puede tener un objetivo distinto por mes.
- Los importes se almacenan como `NUMERIC(10,2)` para evitar errores de redondeo.
- Los totales (gasto mensual, ahorro) se calculan mediante consultas, no se almacenan.
