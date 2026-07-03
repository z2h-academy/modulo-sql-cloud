# ROADMAP SQL-for-Cloud

Aprender SQL transferible a cualquier cloud data platform (Snowflake, BigQuery, Databricks SQL, Redshift), resolviendo preguntas de negocio reales. Snowflake es el vehículo de práctica; el SQL es la habilidad transferible.

---

## Visión General

**SQL-for-Cloud** es un módulo standalone, independiente de los niveles 0-6 del roadmap principal DE-2026. Está diseñado para llevarte desde cero absoluto en SQL hasta consultas analíticas avanzadas y pipelines reales.

> ⚠️ **Importante:** Este NO es un curso de Snowflake. Snowflake es el **vehículo de práctica** que te permite ejecutar SQL a escala real (millones de filas) sin instalar servidores. El SQL que aprendes aquí es **transferible** a BigQuery, Databricks SQL, Redshift, DuckDB y cualquier plataforma SQL moderna.

### Enfoque business-first

Cada nivel se define por el **tipo de pregunta de negocio que puedes responder**, no por la sintaxis SQL que memorizas. El SQL es la herramienta; el objetivo es resolver problemas reales que directivos, gerentes y equipos de analytics piden a diario.

Progresión natural de la complejidad:

```
Pregunta simple de conteo
  → Pregunta de comparación entre grupos
    → Pregunta de tendencia y ranking
      → Pregunta de estructura de datos
        → Pregunta de rendimiento y operaciones
          → Pregunta de automatización y pipeline
```

### Stack tecnológico

| Componente | Elección |
|---|---|
| Plataforma de práctica | Snowflake (free trial, Standard Edition) — SQL transferible a BigQuery, Databricks SQL, Redshift, DuckDB |
| Conexión | jupysql + snowflake-sqlalchemy + sqlalchemy<2 (una celda Python al inicio; el resto es SQL puro con `%%sql`) |
| Entorno | JupyterLab + jupysql (celdas `%%sql` nativas) |
| Datasets | SNOWFLAKE_SAMPLE_DATA (TPC-H en SF1 y SF10) |

---

## Cómo leer este roadmap

Cada nivel representa un salto en la complejidad de las preguntas de negocio que sabes responder.

| Símbolo | Significado |
|---|---|
| ✅ | Nivel completado o existente |
| 🔧 | Nivel en construcción |
| ⏳ | Nivel planificado, no iniciado |

La progresión es estrictamente secuencial dentro de cada nivel (las sections se numeran como `N-section`). No saltarse niveles.

---

## Convenciones Pedagógicas

### Tips y Notas

A lo largo de cada section encontrarás:

- **💡 Tip**: Consejo práctico o atajo útil.
- **⚠️ Cuidado**: Error común o punto de atención.
- **📘 Nota**: Contexto adicional o aclaración.

### Ejemplos comerciales

Cada concepto SQL se introduce con un ejemplo de negocio real: una pregunta que alguien en una empresa haría. No queries abstractas sin contexto.

### Exámenes al final de cada section

Cada section termina con un examen de verificación. Las respuestas están ocultas usando `<details>` para que intentes responder antes de ver la solución.

Ejemplo del formato:

```
### Examen

**1.** ¿Qué cláusula usas para filtrar filas en SQL?

<details>
<summary>Ver respuesta</summary>

`WHERE`

</details>
```

### Sections paso a paso (for-dummies)

Cada section sigue el patrón:

1. **TL;DR** — qué lograrás al terminar
2. **Paso a paso** — instrucciones explícitas, cada comando/celda explicado
3. **Output verificado** — el resultado real que debes ver
4. **Examen** — preguntas con respuestas ocultas

No se asume conocimiento previo. Todo se explica desde cero la primera vez que aparece.

---

## Datasets de Snowflake

Todos los niveles usan exclusivamente datasets nativos de Snowflake. No se requiere subir datos externos.

### TPC-H

Datos transaccionales simulados de una empresa de logística global. Es el dataset principal del módulo, usado en **todos los niveles prácticos (1-6)**:

- Consultas básicas y agregaciones (nivel 1)
- JOINs entre múltiples tablas (nivel 2)
- Subqueries, CTEs y Window Functions (nivel 3)
- DDL/DML con tabla de hechos (nivel 4)
- Time Travel, Clones, Views, EXPLAIN (nivel 5)
- SQL Scripting, Procedures, Tasks y Streams (nivel 6)

Tablas principales: `CUSTOMER`, `ORDERS`, `LINEITEM`, `PART`, `SUPPLIER`, `PARTSUPP`, `NATION`, `REGION`.

### TPC-DS (disponible, no usado en este material)

El dataset TPC-DS simula un negocio minorista con mayor complejidad relacional (25+ tablas). Snowflake lo incluye en `SNOWFLAKE_SAMPLE_DATA` pero **no se usa en este módulo**. Si buscas practicar con esquemas más complejos, puedes explorarlo por tu cuenta.

Tablas principales: `CUSTOMER`, `STORE_SALES`, `CATALOG_SALES`, `WEB_SALES`, `INVENTORY`, `PROMOTION`.

> 💡 **Tip:** TPC-DS es ideal para practicar modelado dimensional (estrella/copo de nieve) y consultas analíticas complejas. Viene en las mismas escalas: SF1 (~1 GB), SF10 (~10 GB), SF100 (~100 GB).

### Escalas disponibles (SF)

| Escala | Tamaño aproximado | Uso en este módulo |
|---|---|---|
| SF1 | ~1 GB | Práctica principal (niveles 1-6) |
| SF10 | ~10 GB | Comparativa de performance (nivel 5, section 6) |

### Acceso

Los datasets viven dentro de `SNOWFLAKE_SAMPLE_DATA` en Snowflake, disponible automáticamente en toda cuenta trial:

```sql
SHOW DATABASES LIKE 'SNOWFLAKE_SAMPLE_DATA';
```

---

## Progresión por Niveles

| Nivel | Nombre | Foco | Dataset | Pregunta de negocio tipo |
|---|---|---|---|---|
| 0 | Fundamentos Conceptuales | Contexto del ecosistema moderno de datos | — | ¿Por qué SQL? ¿Qué es Snowflake? |
| 1 | Conexión + SQL Básico | JupyterLab, conceptos BD (tabla/fila/columna), SELECT, WHERE, ORDER BY, LIMIT, alias AS, DISTINCT, COUNT, GROUP BY, SUM, AVG, MIN, MAX, ROUND | TPCH_SF1 | "¿Cuántos clientes tenemos por segmento y cuál es su saldo promedio?" |
| 2 | SQL Intermedio | JOINs (INNER, LEFT), ON, alias de tabla, JOIN + WHERE/ORDER BY/GROUP BY, JOIN triple, JOIN con ORDERS, análisis de ventas, HAVING, COALESCE | TPCH_SF1 | "¿Cuánto vendimos por país y región?" |
| 3 | SQL Analítico | Subqueries escalares y correlacionadas, EXISTS/NOT EXISTS, CTEs (WITH), Window Functions (ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, SUM OVER, AVG OVER, PARTITION BY, ROWS BETWEEN) | TPCH_SF1 | "¿Cómo cambiaron las ventas mes a mes?" |
| 4 | SQL Avanzado | DDL, DML, MERGE, VARIANT (JSON) | TPCH_SF1 | "Crear la tabla de hechos para el dashboard de Gerencia" |
| 5 | SQL Experto | Time Travel, Clones, Materialized Views, Query Profile | TPCH_SF1 (SF10 en section 6) | "¿Por qué este reporte tarda 5 minutos?" |
| 6 | SQL + DE Real | SQL Scripting (variables, IF/ELSE, loops), Stored Procedures, Tasks (programación), Streams (CDC), pipeline end-to-end Stream+Task+Procedure | TPCH_SF1 | "Automatizar el pipeline diario para el dashboard del CMO" |

### Estado actual en Developer Docs

| Nivel | Estado | Sections |
|---|---|---|
| 0 | ✅ Completo | 11 sections (0-section.md a 10-section.md) |
| 1 | ✅ Completo | 9 sections (1-section.md a 9-section.md) — ritmo principiante real, tutorial JupyterLab, ejemplos comerciales, exámenes |
| 2 | ✅ Completo | 7 sections (1-section.md a 7-section.md) — progresión JOINs gradual, ejemplos comerciales, exámenes |
| 3 | ✅ Completo | 7 sections (1-section.md a 7-section.md) — subqueries, CTEs, window functions, ejemplos comerciales, exámenes |
| 4 | ✅ Completo | 6 sections (1-section.md a 6-section.md) — DDL, DML, MERGE, VARIANT/JSON, tabla de hechos, ejemplos comerciales, exámenes |
| 5 | ✅ Completo | 6 sections (1-section.md a 6-section.md) — Time Travel, UNDROP, Clones, Views, Materialized Views, EXPLAIN, performance SF1 vs SF10 |
| 6 | ✅ Completo | 6 sections (1-section.md a 6-section.md) — SQL Scripting, Stored Procedures, Tasks, Streams, pipeline end-to-end Stream+Task+Procedure |

---

*Este roadmap se actualiza a medida que se completan niveles. Módulo completo: niveles 1-6 finalizados. Pendiente: revisión nivel-0.*
