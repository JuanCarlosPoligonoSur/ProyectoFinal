# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Crear `docs/diagramas/wireframes.html` con wireframes de baja fidelidad de las 6 pantallas del flujo principal (P-01 Login, P-02 Resumen del mes, P-03 Configurar el mes, P-04 Registrar gasto, P-05 Estadísticas, P-06 Reflexión de fin de mes)

- Añadir entrevista 9 (Lourdes, Meet ups) a `docs/00-idea/entrevistas.md`: perfil individual, barrera de acceso (portátil → Excel abandonado, Google Calendar como workaround), gastos sin anotar; actualizar resumen, hallazgos e hipótesis revisada a 9 entrevistas
- Crear `docs/diagramas/casos-uso.drawio` y `docs/diagramas/er.drawio` — XML válido; pendiente exportar PNG desde draw.io
- Crear `docs/adr/0004-stack-tecnologico.md` con justificación de React Native + Node.js + PostgreSQL frente a alternativas — validado por el alumno
- Crear `docs/04-planificacion.md` con cronograma de 5 fases, desglose de tareas con estimación de horas, diagrama de Gantt en Mermaid y estrategia Git (ramas feature/, Conventional Commits, etiquetas por hito) — validado por el alumno
- Crear `docs/03-especificacion-diseno.md` con arquitectura cliente-servidor, mapa de navegación y descripción de 6 pantallas, modelo E-R (9 entidades) y modelo relacional (10 tablas SQL) — validado por el alumno
- Crear `docs/adr/0001-categorias-fijas.md`, `docs/adr/0002-cuenta-hogar-compartido.md`, `docs/adr/0003-herencia-configuracion-mensual.md`
- Crear `docs/02-analisis-requisitos.md` con RF (incluyendo RF-12 registro/login y RF-13 recuperación contraseña), RNF con métricas verificables y 7 casos de uso (CU-00 a CU-06) con fichas completas — validado por el alumno
- Crear `docs/01-introduccion.md` con definición del problema, antecedentes (método Kakebo y competencia directa), 6 objetivos específicos y estudio de mercado con tabla comparativa — validado por el alumno
- Crear `docs/hitos.md` con calendario de hitos, datos de planificación y contenido exigido para el Hito 1
- Crear `docs/00-idea/idea-pulida.md` con ficha resumen del proyecto: usuario, hipótesis, cómo se resuelve hoy, propuesta de valor, alcance mínimo (8 Must), cambios respecto a entregas originales y riesgos; cierre de la fase Asesor de Negocio
- Crear `docs/00-idea/propuesta-valor.md` con Value Proposition Canvas completo: perfil de usuario, mapa de valor, encaje frente a alternativas y frase de propuesta de valor validada
- Crear `docs/00-idea/requisitos-revisados.md` con priorización MoSCoW revisada (8 Must · 5 Should · 1 Could vs. 9 Must originales), hipótesis actualizada, núcleo mínimo de 6 RF, RNF-03 subido a Must y RNF-06 (estética Kakebo) añadido como Must
- Crear `docs/00-idea/diagnostico.md` con diagnóstico crítico de AC1–AC8, tabla de coherencia entre documentos y los 3 problemas principales ordenados por gravedad
- Crear `docs/00-idea/entrevistas.md` con guion, transcripción de 4 entrevistas (Miguel, Vicente, Tita Carmen, Nico) y resumen de hallazgos; entrevista 5 pendiente
- Revisar hipótesis de AC7 tras entrevistas: se añade el abandono del hábito como problema central y se concreta la causa (dos pasos para anotar, pasos adicionales para resúmenes)

### Changed

- Reescribir apartado `1d. Estudio de mercado` de `docs/01-introduccion.md`: añadir metodología de validación (diagnóstico + 9 entrevistas), tabla de entrevistados con perfil e insight, hallazgos clave con evidencia directa (citas y nombres), perfil del usuario objetivo con frustraciones validadas, y renombrar la tabla comparativa de competidores como "Soluciones existentes y posición competitiva"
- Actualizar `docs/02-analisis-requisitos.md` tabla de actores: añadir `Usuario no registrado` (interactúa con CU-00 y CU-06), alineando con el diagrama `casos-uso.drawio`; corregir actor principal de CU-06 de `Usuario registrado` a `Usuario no registrado`
- Actualizar `docs/02-analisis-requisitos.md` CU-01: el paso de gastos fijos ahora refleja que se generan desde las plantillas del hogar (`PlantillaGastoFijo`); añadir paso de Promesas al flujo principal
- Actualizar `docs/02-analisis-requisitos.md` CU-04: sustituir "cuatro preguntas del método Kakebo" por texto libre con resumen automático del mes, alineando el flujo con el campo `reflexion TEXT` del modelo
- Actualizar modelo de datos en `docs/03-especificacion-diseno.md` y diagramas: renombrar `GastoFijo` → `PlantillaGastoFijo` (elimina `id_mes` e `id_categoria`); añadir `tipo` y `FK id_plantilla` a `Gasto`; cambiar relación `Hogar ↔ Usuario` de M:M (tabla `usuario_tiene_hogar`) a 1:M (FK `id_hogar` en `Usuario`); eliminar `FK id_usuario` de `Ingreso`; actualizar tabla de relaciones y notas de diseño en consecuencia
- Añadir tabla `Presupuesto` en la página «Modelo Relacional» de `docs/diagramas/er.drawio` (estaba ausente del diagrama aunque ya estaba definida en `docs/03-especificacion-diseno.md`); actualizar `docs/diagramas/img/Modelo Relacional.png` con la nueva exportación
- Reemplazar diagrama ER en `docs/diagramas/er.drawio` por versión completa en notación Chen clásica (rectángulos, rombos, óvalos PK/atributo) con 11 entidades, 18 relaciones y cardinalidades (x,y) extraídas del diagrama original en papel
- Añadir segunda página «Modelo Relacional» en `docs/diagramas/er.drawio` con 12 tablas (texto horizontal, color uniforme) y flechas FK→PK entre todas las claves foráneas y sus tablas de referencia
- Actualizar `docs/03-especificacion-diseno.md` sección 3b para alinear con el modelo relacional corregido: relación Hogar↔Usuario pasa a M:M con tabla `usuario_tiene_hogar`; `Categoría` pasa a ser tabla propia (antes enum); `Ingreso` y `GastoFijo` se asocian al Hogar directamente; `Presupuesto` y `Objetivo` incluyen FK a Hogar; `Gasto` añade campo `fecha`; SQL y notas de diseño actualizados en consecuencia
- Revisar modelo de datos completo en `docs/diagramas/er.drawio` y `docs/03-especificacion-diseno.md`: añadir entidad `Ingreso` (id, importe, descripcion, fecha, FK mes_id, FK usuario_id); añadir `telefono` a `Usuario`; eliminar `nombre`, `creado_en` e `ingresos_totales` sobrantes; añadir `categoria` y `fecha` a `GastoFijo`; renombrar `PresupuestoCategoria` → `Presupuesto` e `importe_limite` → `importe`; cambiar `ObjetivoMes.importe_objetivo` por `objetivo (texto)`; añadir `promesa (texto)` y `FK usuario_id` a `Promesa`; añadir `reflexion (texto)` y `FK usuario_id` a `Reflexion`; actualizar diagrama conceptual con rombos «hace» para Promesa, Reflexión e Ingreso
- Actualizar `docs/00-idea/diagnostico.md`: Problema 1 parcialmente resuelto (competidores identificados), Problema 2 matizado (RF-11 con justificación real tras entrevista Vicente), Problema 3 en progreso (hipótesis revisada)

- Añadir transcripciones en Markdown de **AC1** (`entregas/AC1/AC1.md`), **AC2** (`entregas/AC2/AC2.md`), **AC3** (`entregas/AC3/AC3.md`) y **AC4** (`entregas/AC4/AC4.md`) a partir de los `.docx` originales, con formato coherente: título `# ACn – …`, fecha en cursiva, secciones numeradas y tablas donde aplica
- Convertir transcripciones de **AC6** (`entregas/AC6/AC6.md`) y **AC7** (`entregas/AC7/AC7.md`) de `.txt` a `.md` con el mismo formato unificado que el resto de entregas
- Añadir transcripción de **AC8** en `entregas/AC8/AC8.md` (requisitos funcionales y no funcionales): 11 RF (RF-01 a RF-11) y 5 RNF (RNF-01 a RNF-05) con origen y priorización MoSCoW; imprescindibles los RF excepto reflexiones; dudas sobre implementar todos los RF
- Añadir transcripción de **AC7** en `entregas/AC7/AC7.txt` (hipótesis de usuario y problema): usuario principal = familias que quieren anotar gastos y ceñirse a un presupuesto; problema = no pueden anotar los gastos inmediatamente porque la libreta/ordenador está en casa y la lleva un solo miembro; hipótesis formulada
- Añadir transcripción de **AC6** en `entregas/AC6/AC6-transcripcion.txt` (análisis de soluciones y alternativas existentes): tres alternativas comparadas (plantilla Excel, libreta/Kakebo papel, método sobres) con tabla de criterios y conclusión; necesidad no cubierta: imposible anotar gastos en el momento
- Añadir transcripción de **AC5** en `entregas/AC5/AC5.md` (análisis del sector de actividad): sector Finanzas familiares; actores (bancos/plataformas, influencers, plataformas educativas); ejemplos reales (MyInvestor, Robert Kiyosaki, Rankia); retos (poca info de ahorro, ahorro visto como paso previo a inversión, presupuesto como primer paso); foco en ahorro y colchón de seguridad coincide con el objetivo del proyecto
- Inicializar repositorio Git local y conectarlo al remoto `git@github.com:JuanCarlosPoligonoSur/ProyectoFinal.git`
- Añadir estructura base del proyecto: `.bob/`, `AGENTS.md`, `COMO-EMPEZAR.md`
- Añadir entregas de la UD1 en `entregas/`:
  - **AC1 – Reflexión final (lluvia y ruedas de ideas):** el alumno elige **Kakebo Móvil** como idea principal frente a "Registro de llamadas exportable"; valora su mayor motivación, utilidad y alcance técnico asumible; destaca como mejora potencial la captura de notificaciones bancarias para registrar gastos automáticamente
  - **AC2 – Mi idea inicial de proyecto:** aplicación Android que digitaliza el método Kakebo para controlar gastos en el momento de producirse, con categorización, estadísticas automáticas en tiempo real y sincronización entre dispositivos familiares; público objetivo: personas que quieren ahorrar y controlar sus gastos de forma sencilla
  - **AC3 – Identificación del sector:** sector principal **Finanzas familiares**; subámbito: fomento del ahorro y gestión de la contabilidad familiar; justificación: herramienta simple para registrar gastos sobre la marcha y consultar el saldo disponible por categoría en el mes en curso
  - **AC4 – Análisis del macroentorno:** tres factores identificados:
    - *Económico* — empobrecimiento relativo de la población (el sueldo mediano apenas ha crecido frente al coste de vida, fuente: INE); favorece la aplicación al aumentar la necesidad de ceñirse a un presupuesto
    - *Social* — auge del interés por las finanzas personales, la inversión y la libertad financiera (fuente: informe Banco Santander); amplía los usuarios potenciales ya concienciados con el control del gasto como primer paso
    - *Tecnológico* — adopción masiva del smartphone: 99,7 % de hogares españoles con smartphone, 96,3 % de personas entre 16 y 74 años conectadas a internet en los últimos 3 meses (fuente: INE); favorece directamente la viabilidad de la app
