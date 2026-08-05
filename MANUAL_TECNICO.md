# MANUAL TÉCNICO — Dashboard Ejecutivo Power BI: Academia Imagine

---

## 1. Arquitectura General

El proyecto sigue una arquitectura de tres capas típica de soluciones de Business Intelligence con Microsoft Power BI, donde la herramienta actúa simultáneamente como capa de transformación, modelado y presentación.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CAPA DE PRESENTACIÓN                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Dashboard Power BI (.pbix)                                     │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │   │
│  │  │  KPIs   │ │ Gráf.   │ │ Gráf.   │ │ Gráf.   │ │ Gráf.   │  │   │
│  │  │ Tarjetas│ │ Barras  │ │ Anillas │ │ Columnas│ │ Líneas  │  │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      CAPA DE LÓGICA / MODELO                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Modelo de Datos Estrella (Star Schema)                         │   │
│  │                                                                 │   │
│  │       ┌──────────┐         ┌──────────────┐                     │   │
│  │       │  Alumnos │◄────────┤  Matrículas  ├────────►┌─────────┐ │   │
│  │       │(Dimensión│  1 : N  │  (Hechos)    │  N : 1 │  Cursos │ │   │
│  │       └──────────┘         └──────────────┘         │(Dimensión│ │   │
│  │                                                      └─────────┘ │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Medidas DAX                                                     │   │
│  │  • Importe Total    • Nº Matrículas    • Nº Alumnos             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    CAPA DE DATOS / TRANSFORMACIÓN                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Origen: Excel (Caso_Academia_Query_PowerBI.xlsx)               │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │   │
│  │  │  Hoja:      │  │  Hoja:      │  │  Hoja:      │              │   │
│  │  │  Matrículas │  │  Cursos     │  │  Alumnos    │              │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Power Query (ETL)                                              │   │
│  │  • Limpieza de errores de tecleo                                │   │
│  │  • Normalización de formatos                                    │   │
│  │  • Eliminación de duplicados                                    │   │
│  │  • Tipado de columnas                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Descripción de Módulos y Componentes

### 2.1 Estructura de Archivos del Repositorio

| Archivo / Carpeta | Tipo | Responsabilidad |
|-------------------|------|-----------------|
| `Caso_Academia_Query_PowerBI_Miguel_Jericó.pbix` | Archivo binario | Contiene el dashboard completo: consultas Power Query, modelo de datos, medidas DAX y visualizaciones |
| `docs/Caso_Caso_Academia_Query_PowerBI_Miguel_Jericó.pdf` | Documento | Documentación técnica paso a paso del proceso de construcción |
| `README.md` | Documentación | Descripción general del proyecto, instrucciones de descarga y vista previa del dashboard |
| `LICENSE` | Licencia | Términos de uso bajo licencia MIT |

### 2.2 Componentes Internos del Archivo .pbix

#### Módulo de Power Query (ETL)

| Componente | Descripción |
|------------|-------------|
| `Matrículas` (Query) | Tabla de hechos con registros de cada matrícula. Contiene campos: ID_Matricula, ID_Alumno, ID_Curso, Fecha_Matricula, Importe, etc. |
| `Cursos` (Query) | Tabla dimensional con catálogo de cursos. Contiene campos: ID_Curso, Nombre_Curso, Categoría, etc. |
| `Alumnos` (Query) | Tabla dimensional con datos de alumnos. Contiene campos: ID_Alumno, Nombre, Sexo, Ciudad, etc. |

**Transformaciones aplicadas en Power Query:**

| Transformación | Tabla(s) Afectada(s) | Propósito |
|----------------|----------------------|-----------|
| Eliminación de filas duplicadas | Matrículas, Alumnos | Garantizar integridad referencial y evitar conteos inflados |
| Corrección de errores de tecleo | Matrículas, Alumnos | Normalizar valores categóricos (ej: ciudades, nombres) |
| Conversión de tipos de datos | Todas | Asegurar tipos correctos: fechas como Date, importes como Decimal, IDs como Text/Whole Number |
| Relleno o eliminación de nulos | Según caso | Tratar valores faltantes según regla de negocio |
| Renombrado de columnas | Todas | Nomenclatura consistente y legible |

#### Módulo de Modelo de Datos

| Componente | Tipo | Descripción |
|------------|------|-------------|
| `Matrículas` | Tabla de Hechos | Entidad central que registra eventos de matriculación. Cardinalidad: múltiples filas por alumno y por curso |
| `Cursos` | Tabla de Dimensión | Catálogo maestro de cursos ofrecidos por la academia |
| `Alumnos` | Tabla de Dimensión | Registro único de alumnos matriculados |

**Relaciones del modelo:**

| Relación | Desde | Hacia | Cardinalidad | Campo de Unión |
|----------|-------|-------|--------------|----------------|
| 1 | `Alumnos[ID_Alumno]` | `Matrículas[ID_Alumno]` | 1 : N | ID_Alumno |
| 2 | `Cursos[ID_Curso]` | `Matrículas[ID_Curso]` | 1 : N | ID_Curso |

**Dirección de filtro:** Ambas relaciones filtran en dirección única (Single) desde las tablas de dimensión hacia la tabla de hechos.

#### Módulo de Medidas DAX

| Medida | Fórmula (referencial) | Descripción |
|--------|----------------------|-------------|
| `Importe Total` | `SUM(Matrículas[Importe])` | Suma total de importes de todas las matrículas |
| `Nº Matrículas` | `COUNTROWS(Matrículas)` | Conteo total de registros de matrícula |
| `Nº Alumnos` | `DISTINCTCOUNT(Matrículas[ID_Alumno])` | Conteo de alumnos únicos con al menos una matrícula |

#### Módulo de Visualizaciones (Report)

| Visualización | Tipo de Objeto | Campos Utilizados | Propósito Analítico |
|---------------|----------------|-------------------|---------------------|
| KPI Importe Total | Tarjeta | `[Importe Total]` | Indicador clave de ingresos |
| KPI Nº Matrículas | Tarjeta | `[Nº Matrículas]` | Volumen total de matrículas |
| KPI Nº Alumnos | Tarjeta | `[Nº Alumnos]` | Base de alumnos activos |
| Importe por Categoría | Barras horizontales | `Cursos[Categoría]`, `[Importe Total]` | Identificar categoría más rentable |
| Reparto por Ciudad | Anillas (Donut) | `Alumnos[Ciudad]`, `[Nº Alumnos]` | Distribución geográfica de alumnos |
| Importe por Sexo | Columnas agrupadas | `Alumnos[Sexo]`, `[Importe Total]` | Análisis de género en ingresos |
| Matrículas por Mes | Líneas | `Matrículas[Fecha_Matricula]` (jerarquía mes), `[Nº Matrículas]` | Tendencia temporal de matriculaciones |
| Matrículas por Curso | Columnas agrupadas | `Cursos[Nombre_Curso]`, `[Nº Matrículas]` | Popularidad de cada curso |

---

## 3. APIs y Endpoints

Este proyecto **no expone APIs ni endpoints**. Es una solución de escritorio basada en Microsoft Power BI Desktop que consume datos desde un archivo Excel local. No incluye:

- Servicios web REST/GraphQL
- Conexiones a bases de datos externas
- Integraciones con Power BI Service (publicación en la nube)
- APIs personalizadas

**Origen de datos:** El archivo Excel (`Caso_Academia_Query_PowerBI.xlsx`) se importa localmente mediante Power Query y se incrusta en el archivo `.pbix`.

---

## 4. Variables de Entorno

Este proyecto **no utiliza variables de entorno**. Al ser una solución de Power BI Desktop de archivo local:

- No requiere configuración de conexión a bases de datos externas
- No utiliza secretos, tokens o credenciales
- No tiene archivos `.env` ni configuración de compilación
- Los datos se incrustan directamente en el archivo `.pbix`

**Nota:** Si en el futuro se migra a Power BI Service con actualización programada, sería necesario configurar:
- Credenciales de origen de datos
- Gateway de datos (si el origen es local)
- Programación de actualización

---

## 5. Guía de Despliegue

### 5.1 Requisitos Previos

| Requisito | Versión Mínima | Descripción |
|-----------|----------------|-------------|
| Microsoft Power BI Desktop | 2.120 o superior | Aplicación gratuita de Microsoft para creación de reportes |
| Sistema Operativo | Windows 10 / Windows 11 | Power BI Desktop solo está disponible para Windows |
| Memoria RAM | 4 GB mínimo (8 GB recomendado) | Para manejo fluido del modelo y visualizaciones |
| Archivo de datos | Excel (.xlsx) | El archivo de origen debe estar accesible |

### 5.2 Proceso de Instalación y Despliegue

#### Paso 1: Instalar Microsoft Power BI Desktop

1. Descargar Power BI Desktop desde el sitio oficial:
   ```
   https://powerbi.microsoft.com/es-es/desktop/
   ```
2. Ejecutar el instalador (PBIDesktopSetup_x64.exe)
3. Seguir las instrucciones del asistente de instalación
4. Reiniciar el equipo si se solicita

#### Paso 2: Obtener los Archivos del Proyecto

**Opción A — Descarga directa del dashboard:**
1. Ir a la sección de Releases del repositorio
2. Descargar el archivo `Ejercicio_Practico_Visualizacion_Power_BI_Miguel_Jerico.pbix`

**Opción B — Clonar el repositorio:**
```bash
git clone https://github.com/migueljerico/powerbi-dashboard-academia-imagine.git
```

#### Paso 3: Abrir el Dashboard

1. Navegar hasta la ubicación del archivo `.pbix`
2. Doble clic sobre el archivo o abrir desde Power BI Desktop:
   - `Archivo → Abrir → Examinar`
3. Power BI Desktop cargará el modelo de datos y renderizará el dashboard

#### Paso 4: Verificar el Modelo de Datos

1. En Power BI Desktop, cambiar a la **Vista de Modelo** (icono de diagrama en panel izquierdo)
2. Verificar que las tres tablas estén presentes: `Matrículas`, `Cursos`, `Alumnos`
3. Confirmar las relaciones:
   - `Alumnos[ID_Alumno] → Matrículas[ID_Alumno]`
   - `Cursos[ID_Curso] → Matrículas[ID_Curso]`

#### Paso 5: Explorar el Dashboard

1. Cambiar a la **Vista de Reporte** (icono de gráfico en panel izquierdo)
2. Interactuar con las visualizaciones:
   - Hacer clic en segmentos de datos para filtrar cruzado
   - Usar slicers si están disponibles
   - Pasar el cursor sobre gráficos para ver tooltips detallados

#### Paso 6 (Opcional): Actualizar Datos

Si se desea refrescar con datos actualizados:
1. `Inicio → Actualizar` o `Transformar datos`
2. En el Editor de Power Query, verificar que la ruta al archivo Excel sea correcta
3. `Cerrar y Aplicar` para recargar

### 5.3 Publicación en Power BI Service (Opcional)

Para compartir el dashboard en línea:

1. `Archivo → Publicar → Publicar en Power BI`
2. Iniciarse sesión con cuenta Microsoft organizativa
3. Seleccionar el área de trabajo destino
4. Acceder al servicio web para configurar actualización programada

---

## 6. Limitaciones Conocidas y Mejoras Futuras

### 6.1 Limitaciones Actuales

| Limitación | Descripción | Impacto |
|------------|-------------|---------|
| **Origen de datos estático** | Los datos se incrustan en el archivo .pbix sin conexión dinámica | Requiere reapertura manual del archivo Excel para actualizar; no hay actualización en tiempo real |
| **Sin publicación en la nube** | El dashboard es exclusivamente de escritorio | No es accesible desde navegador web ni dispositivos móviles sin Power BI Service |
| **Modelo de datos simplificado** | Solo 3 tablas con relaciones básicas | No contempla dimensiones de tiempo explícitas, jerarquías geográficas ni tablas de categorías normalizadas |
| **Sin seguridad a nivel de fila (RLS)** | No hay configuración de roles de seguridad | Todos los usuarios ven los mismos datos; no hay segregación por sede, rol o departamento |
| **Dependencia de Windows** | Power BI Desktop solo funciona en Windows | Usuarios de macOS o Linux no pueden abrir el archivo nativamente |
| **Sin documentación de linaje** | No hay diagrama de flujo de datos embebido | La trazabilidad de transformaciones solo existe en el PDF externo |
| **Formato de archivo binario** | El .pbix no es versionable en Git de forma legible | No se pueden hacer diffs ni code reviews sobre los cambios del dashboard |

### 6.2 Mejoras Futuras Propuestas

| Mejora | Prioridad | Descripción |
|--------|-----------|-------------|
| **Migración a Power BI Service** | Alta | Publicar el dashboard en la nube para acceso web y móvil con actualización programada |
| **Implementación de RLS** | Alta | Configurar roles de seguridad para que cada sede/gerente vea solo sus datos |
| **Tabla de fechas dedicada** | Media | Crear dimensión de calendario con jerarquías Año→Trimestre→Mes→Día para análisis temporal avanzado |
| **Conexión a base de datos** | Media | Reemplazar el Excel por conexión a SQL Server, PostgreSQL o Azure SQL para datos en tiempo real |
| **Parámetros dinámicos** | Media | Implementar parámetros de Power Query para que el usuario seleccione el archivo de origen sin editar consultas |
| **Tooltips enriquecidos** | Baja | Crear páginas de tooltip personalizadas con contexto adicional al pasar el cursor |
| **Marca corporativa** | Baja | Aplicar tema visual personalizado con colores, logotipos y tipografía de Academia Imagine |
| **Alertas de datos** | Baja | Configurar alertas en Power BI Service cuando KPIs superen umbrales definidos |
| **Descomposición en componentes** | Baja | Separar el .pbix en un dataset compartido y múltiples reportes para reutilización |
| **Pruebas automatizadas** | Baja | Implementar herramientas como DAX Studio o Tabular Editor para validación de medidas y rendimiento |

### 6.3 Deuda Técnica

| Elemento | Estado | Recomendación |
|----------|--------|---------------|
| Documentación de transformaciones Power Query | Parcial (en PDF externo) | Mover documentación al README o crear un `DATA_DICTIONARY.md` |
| Nomenclatura de columnas | Mezcla de idiomas | Estandarizar a español o inglés consistente |
| Validación de calidad de datos | No implementada | Agregar columnas de control en Power Query para detectar anomalías |
| Control de versiones del modelo | No aplicable | Considerar uso de ALM Toolkit o Tabular Editor para comparar versiones |

---

## Anexo A: Glosario de Términos

| Término | Definición |
|---------|------------|
| **Power Query** | Motor de transformación y limpieza de datos integrado en Power BI |
| **Power Pivot** | Motor de modelado de datos y cálculo DAX dentro de Power BI |
| **DAX** | Data Analysis Expressions — lenguaje de fórmulas para medidas y columnas calculadas |
| **Star Schema** | Modelo de datos con tabla central de hechos rodeada de tablas de dimensiones |
| **KPI** | Key Performance Indicator — indicador clave de rendimiento |
| **ETL** | Extract, Transform, Load — proceso de extracción, transformación y carga de datos |
| **RLS** | Row-Level Security — seguridad a nivel de fila |

---

*Documento generado para el repositorio `migueljerico/powerbi-dashboard-academia-imagine` — v1.0*