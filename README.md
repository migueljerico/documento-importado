# ☕ Dashboard Ejecutivo Power BI — Academia Imagine

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Estado](https://img.shields.io/badge/Estado-Completado-4CAF50?style=for-the-badge)
![Licencia](https://img.shields.io/badge/Licencia-MIT-0078D4?style=for-the-badge)
![Tipo](https://img.shields.io/badge/Práctica-Análisis%20de%20Datos%20con%20Excel:%20Power%20Query%20,%20Power%20Pivot%20y%20Power%20BI-FF6B6B?style=for-the-badge)

> **Ejercicio Práctico — Análisis de Datos con Excel: Power Query, Power Pivot y Power BI.**
> Caso de negocio: academia de formación ficticia **Academia Imagine**

---

## 📸 Vista Previa del Dashboard

![Vista Previa del Dashboard de Academia Imagine](./screenshots/Captura_Dashboard_Academia_Imagine.png)
---

## 🔗 Acceso / Demo

[![Descargar .pbix](https://img.shields.io/badge/⬇️%20Descargar%20Dashboard-Power%20BI%20(.pbix)-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://github.com/migueljerico/powerbi-dashboard-academia-imagine/raw/main/Ejercicio_Practico_Visualizacion_Power_BI_Miguel_Jerico.pbix)

[![Ver Release v1.0](https://img.shields.io/badge/📦%20Release-v1.0-0078D4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/migueljerico/powerbi-dashboard-academia-imagine/releases/tag/v1.0)

> Requiere **Microsoft Power BI Desktop** (descarga gratuita en [powerbi.microsoft.com](https://powerbi.microsoft.com/es-es/desktop/))

---

## 📋 Descripción

Dashboard ejecutivo desarrollado en **Microsoft Power BI Desktop** bajo un escenario ficticio como responsable de datos en una academia de formación. La secretaría ha entregado tres tablas en un mismo libro de Excel (`Caso_Academia_Query_PowerBI.xlsx`), y dos de ellas presentan datos "sucios" con errores de tecleo, formatos mezclados y filas duplicadas.

El proyecto se estructura en **dos fases principales**:

1. **Fase 1 — Power Query**: Importación de las tres tablas, limpieza de datos y correcto tipado de columnas.
2. **Fase 2 — Power BI**: Relacionamiento de tablas bajo modelo estrella y construcción de visualizaciones interactivas para el análisis de matrículas.

El objetivo principal es facilitar la **toma de decisiones estratégicas** mediante KPIs visuales e interactivos, permitiendo a los responsables de la academia identificar patrones de matrícula, distribución demográfica y rendimiento por categoría de curso.

---

## ✨ Funcionalidades

| Funcionalidad | Descripción |
|---------------|-------------|
| **KPIs ejecutivos** | Tarjetas con Importe Total, Número de Matrículas y Número de Alumnos |
| **Análisis por categoría** | Gráfico de barras horizontales con importe por categoría de curso |
| **Distribución geográfica** | Gráfico de anillas con reparto porcentual de alumnos por ciudad |
| **Análisis demográfico** | Gráfico de columnas agrupadas con importe de matrículas por sexo |
| **Evolución temporal** | Gráfico de líneas con evolución mensual de matrículas |
| **Rendimiento por curso** | Gráfico de columnas agrupadas con matrículas por curso |
| **Filtrado interactivo** | Segmentador por Categoría que afecta a todas las visualizaciones |
| **Restablecimiento de vista** | Botón con marcador "Estado Inicial" para eliminar filtros aplicados |

---

## ⚙️ Instalación

1. **Clonar el repositorio** o descargar el archivo `.pbix` directamente desde la sección de [Releases](https://github.com/migueljerico/powerbi-dashboard-academia-imagine/releases/tag/v1.0).

2. **Instalar Power BI Desktop** (si no lo tienes):
   - Descarga gratuita desde [powerbi.microsoft.com/es-es/desktop/](https://powerbi.microsoft.com/es-es/desktop/)

3. **Abrir el dashboard**:
   - Ejecuta Power BI Desktop
   - Selecciona `Archivo → Abrir` y navega hasta el archivo `Ejercicio_Practico_Visualizacion_Power_BI_Miguel_Jerico.pbix`

4. **Explorar los datos**:
   - El archivo contiene el modelo de datos completo y todas las visualizaciones configuradas
   - No requiere conexión a fuentes externas; los datos están incrustados

---

## 🚀 Uso

Una vez abierto el dashboard en Power BI Desktop, puedes interactuar con él de la siguiente manera:

### Navegación básica
- **Segmentador de Categoría**: Selecciona una categoría de curso para filtrar todas las visualizaciones simultáneamente.
- **Botón "Estado Inicial"**: Haz clic para restablecer todos los filtros y volver a la vista predeterminada.
- **Drill-down**: Haz clic en elementos de los gráficos para explorar datos a diferentes niveles de detalle.

### Interpretación de KPIs
- **Importe Total**: Suma de todos los importes de matrícula registrados.
- **Nº de Matrículas**: Conteo total de registros en la tabla de hechos.
- **Nº de Alumnos**: Conteo de alumnos únicos matriculados.

### Análisis disponibles
- Identifica la **ciudad con mayor concentración de alumnos** mediante el gráfico de anillas.
- Compara el **importe de matrículas por sexo** para detectar patrones demográficos.
- Observa la **evolución mensual** para identificar tendencias estacionales.
- Determina el **curso con mayor demanda** mediante el gráfico de columnas agrupadas.

---

## 📁 Estructura del Proyecto

```
powerbi-dashboard-academia-imagine/
│
├── 📊 Ejercicio_Practico_Visualizacion_Power_BI_Miguel_Jerico.pbix
│       └── Archivo Power BI Desktop con el dashboard completo
│           ├── Modelo de datos (3 tablas relacionadas)
│           ├── 6 visualizaciones interactivas
│           ├── 3 tarjetas KPI
│           ├── 1 segmentador por Categoría
│           └── 1 botón de restablecimiento
│
├── 📖 README.md
│       └── Documentación del proyecto
│
└── 📜 LICENSE
        └── Licencia MIT
```

---

## 🗂️ Modelo de Datos

El modelo estrella contiene **3 tablas relacionadas** con relaciones Muchos a Uno (*:1):

| Tabla | Rol | Descripción |
|-------|-----|-------------|
| **Matrículas** | Hechos | Tabla central con registros de matrículas |
| **Cursos** | Dimensión | Catálogo de cursos con categorías |
| **Alumnos** | Dimensión | Datos demográficos de los alumnos |

**Relaciones:**
- `Alumnos[ID_Alumno]` → `Matriculas[ID_Alumno]` (1 → *)
- `Cursos[ID_Curso]` → `Matriculas[ID_Curso]` (1 → *)

La flecha de filtro va desde las dimensiones hacia la tabla de hechos (Matrículas).

---

## 🛠️ Tecnologías

| Herramienta | Versión/Detalle | Uso en el proyecto |
|-------------|-----------------|-------------------|
| **Microsoft Power BI Desktop** | Versión gratuita | Creación del dashboard ejecutivo y modelado de datos |
| **Power Query** | Integrado en Power BI | Transformación, limpieza y tipado de datos |
| **Excel** | Fuente de datos | Archivo `Caso_Academia_Query_PowerBI.xlsx` con las 3 tablas origen |
| **Lenguaje DAX** | Medidas calculadas | Cálculo de KPIs y métricas agregadas |
| **Modelo Estrella** | Esquema dimensional | Estructura de datos con tabla de hechos y dimensiones |

---

## 📊 Visualizaciones del Dashboard

| Visual | Tipo | Objetivo |
|--------|------|----------|
| 3 Tarjetas KPI | Tarjeta | Importe Total · Nº de Matrículas · Nº de Alumnos |
| Importe por categoría | Barras horizontales | Ver la categoría con mayor importe de matrícula |
| Reparto por ciudad | Gráfico de anillas | Ver la ciudad con mayor % de alumnos |
| Importe por sexo | Gráfico de columnas agrupadas | Ver distribución de importe de matrículas según sexo |
| Matrículas por mes | Gráfico de líneas | Ver la evolución mensual de las matrículas |
| Matrículas por curso | Gráfico de columnas agrupadas | Ver las matrículas por curso |

---

## 📈 Resultados del Dashboard

| KPI | Valor |
|-----|-------|
| Importe Total | **5.867 €** |
| Número de Matrículas | **13** |
| Número de alumnos | **8** |
| Categoría líder | **Programación (1.920 €)** |
| Ciudad líder | **Valencia (22,16%)** |
| Sexo líder | **Mujer (3.256 €)** |
| Curso líder | **Excel Avanzado (4 matrículas)** |
| Período de datos | **Ene 2025 – Mar 2025** |

---

## 📚 Contexto formativo

Este ejercicio forma parte del programa de formación en **Análisis de Datos**, dentro del módulo **Análisis de Datos con Excel: Power Query, Power Pivot y Power BI**. El objetivo es desarrollar competencias en:

- **Limpieza de datos** con Power Query (corrección de errores, tipado, eliminación de duplicados)
- **Modelado dimensional** bajo esquema estrella
- **Diseño de dashboards ejecutivos** interactivos
- **Análisis visual** para la toma de decisiones

**Ejercicio relacionado:** [Dashboard Ejecutivo Power BI — Urban Coffee](https://github.com/migueljerico/powerbi-dashboard-urban-coffee) — misma herramienta, otro caso de negocio.

---

<p align="center">Creado por @migueljerico y documentado por OpenCode Zen (LongCat-2.0 (free)) · 2026</p>
