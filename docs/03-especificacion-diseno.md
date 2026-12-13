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

> *Pendiente: generar el diagrama draw.io.*

#### Entidades y atributos

**Hogar**
- id (PK)
- nombre

**Usuario**
- id (PK)
- email (único)
- password_hash
- telefono
- hogar_id (FK → Hogar)

**Mes**
- id (PK)
- hogar_id (FK → Hogar)
- anyo
- mes (1–12)

**Ingreso**
- id (PK)
- mes_id (FK → Mes)
- usuario_id (FK → Usuario)
- descripcion
- importe
- fecha

**GastoFijo**
- id (PK)
- mes_id (FK → Mes)
- descripcion
- importe
- categoria (enum: SUPERVIVENCIA, OCIO, CULTURA, EXTRAS)
- fecha

**Presupuesto**
- id (PK)
- mes_id (FK → Mes)
- categoria (enum: SUPERVIVENCIA, OCIO, CULTURA, EXTRAS)
- importe

**Objetivo**
- id (PK)
- mes_id (FK → Mes, único)
- objetivo (texto)

**Promesa**
- id (PK)
- mes_id (FK → Mes, único)
- usuario_id (FK → Usuario)
- promesa (texto)

**Gasto**
- id (PK)
- mes_id (FK → Mes)
- usuario_id (FK → Usuario)
- descripcion
- categoria (enum: SUPERVIVENCIA, OCIO, CULTURA, EXTRAS)
- importe

**Reflexion**
- id (PK)
- mes_id (FK → Mes, único)
- usuario_id (FK → Usuario)
- reflexion (texto)

#### Relaciones

| Entidad A | Cardinalidad | Entidad B | Descripción |
|---|---|---|---|
| Hogar | 1 — N | Usuario | Un hogar tiene uno o varios usuarios |
| Hogar | 1 — N | Mes | Un hogar tiene un mes por cada mes del año |
| Mes | 1 — N | Ingreso | Un mes tiene cero o varios ingresos |
| Usuario | 1 — N | Ingreso | Un usuario registra cero o varios ingresos |
| Mes | 1 — N | GastoFijo | Un mes tiene cero o varios gastos fijos |
| Mes | 1 — 4 | Presupuesto | Un mes tiene exactamente 4 presupuestos (uno por categoría) |
| Mes | 1 — 0..1 | Objetivo | Un mes puede tener cero o un objetivo |
| Mes | 1 — 0..1 | Promesa | Un mes puede tener cero o una promesa |
| Usuario | 1 — N | Promesa | Un usuario registra cero o varias promesas |
| Mes | 1 — N | Gasto | Un mes tiene cero o varios gastos diarios |
| Usuario | 1 — N | Gasto | Un usuario registra cero o varios gastos |
| Mes | 1 — 0..1 | Reflexion | Un mes puede tener cero o una reflexión de cierre |
| Usuario | 1 — N | Reflexion | Un usuario registra cero o varias reflexiones |

---

### 3b.ii. Modelo Relacional

![Modelo relacional](diagramas/img/relacional.png)
[Editar en draw.io](diagramas/relacional.drawio)

> *Pendiente: generar el diagrama draw.io.*

```sql
-- Hogar
CREATE TABLE hogar (
    id      SERIAL PRIMARY KEY,
    nombre  VARCHAR(100) NOT NULL
);

-- Usuario
CREATE TABLE usuario (
    id             SERIAL PRIMARY KEY,
    email          VARCHAR(255) NOT NULL UNIQUE,
    password_hash  VARCHAR(255) NOT NULL,
    telefono       VARCHAR(20),
    hogar_id       INTEGER NOT NULL REFERENCES hogar(id)
);

-- Mes
CREATE TABLE mes (
    id       SERIAL PRIMARY KEY,
    hogar_id INTEGER NOT NULL REFERENCES hogar(id),
    anyo     SMALLINT NOT NULL,
    mes      SMALLINT NOT NULL CHECK (mes BETWEEN 1 AND 12),
    UNIQUE (hogar_id, anyo, mes)
);

-- Categoría (enum)
CREATE TYPE categoria_enum AS ENUM (
    'SUPERVIVENCIA', 'OCIO', 'CULTURA', 'EXTRAS'
);

-- Ingreso
CREATE TABLE ingreso (
    id          SERIAL PRIMARY KEY,
    mes_id      INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE,
    usuario_id  INTEGER NOT NULL REFERENCES usuario(id),
    descripcion VARCHAR(200),
    importe     NUMERIC(10,2) NOT NULL,
    fecha       DATE NOT NULL DEFAULT CURRENT_DATE
);

-- Gasto fijo
CREATE TABLE gasto_fijo (
    id          SERIAL PRIMARY KEY,
    mes_id      INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE,
    descripcion VARCHAR(200) NOT NULL,
    importe     NUMERIC(10,2) NOT NULL,
    categoria   categoria_enum NOT NULL,
    fecha       DATE NOT NULL DEFAULT CURRENT_DATE
);

-- Presupuesto por categoría
CREATE TABLE presupuesto (
    id        SERIAL PRIMARY KEY,
    mes_id    INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE,
    categoria categoria_enum NOT NULL,
    importe   NUMERIC(10,2) NOT NULL,
    UNIQUE (mes_id, categoria)
);

-- Objetivo del mes
CREATE TABLE objetivo (
    id       SERIAL PRIMARY KEY,
    mes_id   INTEGER NOT NULL UNIQUE REFERENCES mes(id) ON DELETE CASCADE,
    objetivo TEXT NOT NULL
);

-- Promesa del mes
CREATE TABLE promesa (
    id         SERIAL PRIMARY KEY,
    mes_id     INTEGER NOT NULL UNIQUE REFERENCES mes(id) ON DELETE CASCADE,
    usuario_id INTEGER NOT NULL REFERENCES usuario(id),
    promesa    TEXT NOT NULL
);

-- Gasto diario
CREATE TABLE gasto (
    id          SERIAL PRIMARY KEY,
    mes_id      INTEGER NOT NULL REFERENCES mes(id) ON DELETE CASCADE,
    usuario_id  INTEGER NOT NULL REFERENCES usuario(id),
    descripcion VARCHAR(200),
    categoria   categoria_enum NOT NULL,
    importe     NUMERIC(10,2) NOT NULL
);

-- Reflexión de fin de mes
CREATE TABLE reflexion (
    id         SERIAL PRIMARY KEY,
    mes_id     INTEGER NOT NULL UNIQUE REFERENCES mes(id) ON DELETE CASCADE,
    usuario_id INTEGER NOT NULL REFERENCES usuario(id),
    reflexion  TEXT NOT NULL
);

-- Token de restablecimiento de contraseña (RF-13)
CREATE TABLE token_recuperacion (
    id          SERIAL PRIMARY KEY,
    usuario_id  INTEGER NOT NULL REFERENCES usuario(id) ON DELETE CASCADE,
    token       VARCHAR(255) NOT NULL UNIQUE,
    caduca_en   TIMESTAMP NOT NULL,
    usado       BOOLEAN NOT NULL DEFAULT FALSE
);
```

#### Notas de diseño

- El modelo está en **3FN**: no hay dependencias transitivas ni parciales.
- `categoria_enum` evita valores inválidos y hace innecesaria una tabla de categorías (ADR-0001).
- La restricción `UNIQUE (hogar_id, anyo, mes)` en `mes` garantiza que no haya dos meses duplicados para el mismo hogar.
- `ON DELETE CASCADE` en las tablas dependientes de `mes` asegura integridad referencial al borrar un mes.
- Los importes se almacenan como `NUMERIC(10,2)` para evitar errores de redondeo con decimales.
- Los totales (gasto mensual, ahorro conseguido) se calculan mediante consultas, no se almacenan — evita inconsistencias.
- `Ingreso` es una entidad propia separada de `Gasto`: semánticamente distintos y con roles diferentes en el flujo Kakebo.
