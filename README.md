# 📊 Ruta a Analista de Datos Junior

Plan de aprendizaje de **Carlos** para llegar a nivel de analista de datos junior y conseguir una **residencia profesional**.

- **Meta:** nivel junior en SQL, Excel/Sheets, Python, estadística aplicada, Power BI y comunicación de hallazgos.
- **Tiempo disponible:** ~8 h/semana (semanas 1–8) y ~6 h/semana después → **~170 horas** en total.
- **Plazo:** ~6 meses, o menos si avanzo más rápido en algunos temas.
- **Regla:** esto es un **temario, no un cronograma**. Avanzo a mi ritmo; un tema se palomea solo cuando apruebo su ejercicio de cierre.

---

## 🧭 Cómo uso este repo

1. Cada tema tiene una casilla: `[ ]` pendiente → `[x]` dominado.
2. Cada tema sigue el mismo ciclo: **explicación corta → ejemplo → ejercicio que resuelvo solo → revisión**.
3. Cada ejercicio termina con **3 frases para un jefe no técnico** (conclusión, dato, recomendación).
4. Cada **2 semanas**: checkpoint con ejercicio integrador y calificación honesta.
5. Cada **semana**: registro de lo que aprendí y lo que debo reforzar (al final de este archivo).
6. Si un tema ya lo domino, hago el ejercicio de cierre, lo palomeo y sigo. El tiempo que ahorro se va al portafolio.

---

## 🩺 Fase 0 — Diagnóstico ✅

| Área | Nivel inicial | Notas |
|---|---|---|
| SQL | Básico | `SELECT`/`WHERE` sí; `JOIN` y `GROUP BY` con mucha guía. Uní columnas que no se relacionaban. |
| Excel / Sheets | Básico-intermedio | Fórmulas, `$`, `SUMAR.SI`, `BUSCARX` y tablas dinámicas con poca guía. Detecté datos sucios solo. |
| Python / pandas | Inicial en sintaxis | No conocía los comandos, pero interpreté bien vacíos, tipos de dato y negativos. |
| Estadística | Buena intuición | Correlación vs. causalidad, sesgo y estacionalidad casi solo. Me falta nombrar conceptos y **comparar parejo**. |
| Comunicación | Oportunidad principal | Tiendo a leer números en vez de decir qué significan. Mi experiencia en ventas es la ventaja a explotar. |

**Puntos a reforzar en todo el curso:**
- [ ] Revisar que una query o fórmula **tenga sentido**, no solo que corra.
- [ ] Comparar parejo (por persona, por día, por cliente) cuando los grupos son de distinto tamaño.
- [ ] Empezar las conclusiones por **lo importante**, no por la descripción.

---

## 🗺️ Temario general

| Fase | Tema | Horas aprox. | Entregable |
|---|---|---|---|
| 1 | SQL fundamentos + Sheets en paralelo | ~30 h | Checkpoints 1 y 2 |
| 2 | SQL intermedio-avanzado + Sheets avanzado | ~30 h | **Proyecto 1** (SQL + Sheets) |
| 3 | Python para datos (pandas, limpieza, EDA, visualización) | ~35 h | **Proyecto 2** (Python) |
| 4 | Estadística aplicada (integrada en fases 3 y 5) | ~15 h | Análisis A/B dentro de un proyecto |
| 5 | Power BI | ~30 h | **Proyecto 3** (dashboard) |
| 6 | Proyecto integrador + búsqueda de residencia | ~30 h | **Proyecto 4**, CV, LinkedIn, entrevistas |

> **Nota honesta:** si el tiempo aprieta, el Proyecto 4 se fusiona con el 3. Tres proyectos sólidos valen más que cuatro a medias.

---

## 🔵 Fase 1 — SQL fundamentos + Sheets en paralelo (DETALLADA)

**Objetivo:** escribir solo, sin guía, queries con filtros, limpieza, agregaciones y `JOIN`, y **verificar** que el resultado tenga sentido.

**Datasets:**
- **Pagila** (PostgreSQL): base de ejemplo de una tienda de renta de películas, con muchas tablas relacionadas. Está **limpia**, así que es ideal para practicar `JOIN` sin distracciones. Repositorio: https://github.com/xzilla/pagila
- **Online Retail (UCI):** ventas reales de una tienda en línea del Reino Unido, 541,909 filas, **sucias**. La cargo en PostgreSQL para el checkpoint de cierre. Fuente: https://archive.ics.uci.edu/dataset/352/online+retail

### 1.1 Filtrar y ordenar
- [ ] `SELECT` de columnas específicas, alias con `AS`
- [ ] `WHERE` con `=`, `<>`, `>`, `<`, `AND`, `OR`
- [ ] `IN`, `BETWEEN`, `LIKE`
- [ ] `IS NULL` / `IS NOT NULL` (y por qué `= NULL` no funciona)
- [ ] `ORDER BY` y `LIMIT`
- [ ] ✅ Ejercicio de cierre

### 1.2 Limpiar y transformar
- [ ] Texto: `TRIM`, `UPPER`, `LOWER`, `INITCAP`, `REPLACE`
- [ ] Fechas: `DATE_TRUNC`, `EXTRACT`, `::date`
- [ ] Conversión de tipos: `CAST` / `::`
- [ ] Vacíos: `COALESCE`
- [ ] Lógica condicional: `CASE WHEN`
- [ ] ✅ Ejercicio de cierre

### 1.3 Agregar
- [ ] `COUNT`, `COUNT(DISTINCT)`, `SUM`, `AVG`, `MIN`, `MAX`
- [ ] `GROUP BY` (y la regla: lo que no se agrega, se agrupa)
- [ ] `HAVING` vs. `WHERE`
- [ ] **Granularidad:** ¿qué representa una fila de mi resultado?
- [ ] ✅ Ejercicio de cierre

### 1.4 Unir tablas
- [ ] Llaves primarias y foráneas: cómo encontrar la columna que conecta
- [ ] `INNER JOIN`
- [ ] `LEFT JOIN` y encontrar "los que no tienen pareja" con `IS NULL`
- [ ] Unir 3 o más tablas
- [ ] **Verificar un JOIN:** contar filas antes y después, y revisar que las llaves coincidan
- [ ] ✅ Ejercicio de cierre

### 1.5 Juntar todo
- [ ] Query completa: `JOIN` + limpieza + filtro + `GROUP BY` + `ORDER BY`
- [ ] Leer y entender queries de otros
- [ ] ✅ Ejercicio de cierre

### Sheets en paralelo (~1 h por semana)
- [ ] `SI.ERROR` con `BUSCARX` (qué hacer cuando no encuentra)
- [ ] `CONTAR.SI.CONJUNTO` y `SUMAR.SI.CONJUNTO` (varias condiciones)
- [ ] Tabla dinámica agrupando por mes
- [ ] Formato condicional para resaltar lo importante
- [ ] Gráfica correcta según la pregunta (barras, líneas, pastel solo con pocas partes)

### Checkpoints de la Fase 1
- [ ] **Checkpoint 1** (al terminar 1.3): ejercicio integrador en Pagila. Calificación: ___ /10
- [ ] **Checkpoint 2** (al terminar 1.5): cargar Online Retail en PostgreSQL, limpiarlo y responder 5 preguntas de negocio con 3 frases para el jefe. Calificación: ___ /10

---

## 🟢 Fase 2 — SQL intermedio-avanzado + Proyecto 1 (resumen)
- [ ] Subconsultas (en `WHERE`, `FROM` y `SELECT`)
- [ ] CTE con `WITH`
- [ ] Funciones de ventana: `ROW_NUMBER`, `RANK`, `LAG`/`LEAD`, `SUM() OVER` (acumulados), `PARTITION BY`
- [ ] Ejercicios tipo entrevista (DataLemur, LeetCode SQL, StrataScratch)
- [ ] Sheets avanzado: dashboard sencillo en una hoja
- [ ] **Proyecto 1:** análisis de ventas con SQL + resumen ejecutivo en Sheets

## 🟡 Fase 3 — Python para datos + Proyecto 2 (resumen)
- [ ] Jupyter, `DataFrame`, `Series`, leer CSV/Excel
- [ ] Explorar: `shape`, `head`, `info`, `describe`, `isna`, `value_counts`
- [ ] Seleccionar y filtrar: `loc`, `iloc`, condiciones
- [ ] Limpiar: tipos, fechas (`to_datetime`), duplicados, vacíos, texto
- [ ] Agrupar y unir: `groupby`, `merge`, `pivot_table`
- [ ] Visualización con matplotlib
- [ ] Análisis exploratorio (EDA) completo
- [ ] **Proyecto 2:** limpieza + EDA de un dataset real sucio

## 🟠 Fase 4 — Estadística aplicada (resumen, integrada)
- [ ] Media, mediana, moda y cuándo usar cada una
- [ ] Dispersión: rango, desviación estándar, cuartiles, valores atípicos
- [ ] Distribuciones y por qué importan
- [ ] Correlación vs. causalidad, variables de confusión
- [ ] Muestreo, sesgo de selección, tamaño de muestra
- [ ] Pruebas de hipótesis e intuición del p-valor
- [ ] Pruebas A/B de principio a fin
- [ ] Regresión lineal básica (interpretar, no solo calcular)

## 🔴 Fase 5 — Power BI + Proyecto 3 (resumen)
- [ ] Power Query: cargar y limpiar
- [ ] Modelo estrella: tablas de hechos y dimensiones, relaciones
- [ ] DAX básico: medidas vs. columnas calculadas, `CALCULATE`, inteligencia de tiempo
- [ ] Diseño de dashboards: qué mostrar y qué no
- [ ] Storytelling con datos
- [ ] **Proyecto 3:** dashboard publicado con un caso de negocio

> **¿Por qué Power BI y no Tableau?** Es el que más aparece en vacantes de datos en Latinoamérica (una comparativa de Coderhouse de 2026 lo ubica en ~68% de las búsquedas en Argentina, México, Colombia y Chile, contra ~32% de Tableau; tómalo como referencia, no como dato exacto). Además se integra con Excel, que ya usan casi todas las empresas mexicanas, y Power BI Desktop es gratis. **Ojo:** solo funciona en Windows, así que esta fase la hago en mi máquina con Windows. Tableau lo puedo explorar después, cuando ya domine Power BI.

## 🟣 Fase 6 — Proyecto integrador + búsqueda (resumen)
- [ ] **Proyecto 4:** pregunta de negocio → SQL → Python → estadística → Power BI → recomendación
- [ ] CV de una página orientado a datos
- [ ] Perfil de LinkedIn con proyectos
- [ ] GitHub ordenado: README claro en cada proyecto
- [ ] Simulacros de entrevista: SQL en vivo, caso práctico, preguntas de comportamiento
- [ ] Presentar un proyecto en 5 minutos a alguien no técnico

---

## 📁 Estándar de cada proyecto del portafolio

Cada proyecto vive en su propio repo con un README que incluye:
1. **Pregunta de negocio:** qué quiero responder y para quién.
2. **Datos:** fuente (con link), tamaño y problemas encontrados.
3. **Limpieza:** qué hice y por qué.
4. **Análisis:** hallazgos principales con gráficas.
5. **Conclusión accionable:** 3 frases para un jefe (conclusión, dato, recomendación).
6. **Limitaciones:** qué tan confiable es y qué faltaría.
7. **Cómo reproducirlo:** herramientas y pasos.

---

## 💼 Lo que de verdad piden en vacantes junior (y lo que es relleno)

**Lo que sí importa (prioridad):**
- **SQL:** es el filtro número uno en entrevistas técnicas. `JOIN`, `GROUP BY`, CTE y funciones de ventana.
- **Excel/Sheets:** tablas dinámicas, `BUSCARX`, limpieza. Casi todas las empresas lo usan a diario.
- **Una herramienta de BI** (Power BI en México).
- **Comunicación:** explicar hallazgos a gente no técnica. Es lo que más diferencia a un junior.
- **Criterio con los datos:** detectar datos sucios y no sacar conclusiones falsas.
- **Python básico:** pandas para limpieza y análisis. Suma mucho, pero rara vez es el filtro principal en un puesto junior de análisis.

**Lo que suele ser relleno en una vacante junior de analista:**
- Machine learning, deep learning, redes neuronales (eso es ciencia de datos, otro puesto).
- Big data (Spark, Hadoop) y nube avanzada.
- Listas de 15 herramientas: casi nunca usan todas. Si dominas lo principal, aplica igual.
- "3 años de experiencia" en un puesto junior: un buen portafolio puede compensarlo.

---

## 🤖 Cómo usa la IA un analista hoy

**Usos legítimos:**
- **Depurar:** pegar un error y pedir que te explique qué significa.
- **Revisar:** pedir que revise tu query o código y te señale problemas.
- **Documentar:** escribir comentarios, READMEs y explicaciones.
- **Aprender:** pedir que te explique una función o un concepto con un ejemplo.
- **Acelerar lo repetitivo:** plantillas de gráficas, código de limpieza estándar.

**Dónde NO confiar ciegamente:**
- **Números y cálculos:** la IA puede inventar resultados. Los números salen de tu query o tu código, nunca del chat.
- **Queries que "corren":** puede darte una query que funciona pero responde otra pregunta (como mi `JOIN` de `id` con `cantidad`). Siempre verifica conteos y llaves.
- **Conclusiones de negocio:** la IA no conoce el contexto de la empresa. La interpretación es tu trabajo.
- **Datos confidenciales:** nunca pegar datos de clientes o de la empresa en una IA pública.
- **Durante el aprendizaje:** primero lo intento solo. Si la IA lo resuelve por mí, no aprendo.

---

## 📝 Registro semanal

### Semana 1 — Diagnóstico
- **Aprendí:** `WHERE` con limpieza (`TRIM`/`UPPER`), `JOIN` de 3 tablas, `GROUP BY` + `SUM`, `DATE_TRUNC`, referencias `$` en Sheets, `SUMAR.SI`, `BUSCARX`, tablas dinámicas, comandos básicos de pandas, conceptos de mediana, correlación, sesgo y estacionalidad.
- **Debo reforzar:** elegir bien las llaves de un `JOIN`, verificar resultados, comparar parejo y estructurar conclusiones.

### Semana 2 —
- **Aprendí:**
- **Debo reforzar:**
