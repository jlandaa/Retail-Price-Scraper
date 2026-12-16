# 🛒 Retail Price Scraper: Automated ETL & BI Pipeline

[![ETL Frávega](https://github.com/jlandaa/Retail-Price-Scraper/actions/workflows/etl_fravega.yml/badge.svg?branch=main)](https://github.com/jlandaa/Retail-Price-Scraper/actions/workflows/etl_fravega.yml)
[![CI Quality](https://github.com/jlandaa/Retail-Price-Scraper/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jlandaa/Retail-Price-Scraper/actions/workflows/ci.yml)

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://www.databricks.com/)
[![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![Ruff](https://img.shields.io/badge/Ruff-261230?style=for-the-badge&logo=ruff&logoColor=D7FF64)](https://docs.astral.sh/ruff/)

## 📌 Visión General del Proyecto

Este proyecto es una solución integral de Business Intelligence y Data Engineering diseñada para monitorear la competitividad periódica en el sector retail. A través de un pipeline 100% automatizado, se extraen precios, stock, financiación y descuentos del e-commerce de **Frávega** en múltiples categorías estratégicas (tecnología, electrodomésticos, hogar, entretenimiento y bebés). Los datos atraviesan controles de calidad, se procesan mediante computación distribuida y se disponibilizan en un modelo semántico para análisis estratégico.

🔗 **[Ver Dashboard Interactivo (Publicado en Power BI)](https://app.powerbi.com/view?r=eyJrIjoiYzFhNWJmMzQtNTllYS00ODNkLTlkOTYtMDQyNmMzNzRiYjQ4IiwidCI6IjZjYmMyOTllLWIxZDUtNDJjZi1hMWRjLTgwNjZmMTdiN2QwNyIsImMiOjR9)**

## 💼 Impacto de Negocio

En la industria del retail, la agilidad para ajustar precios frente a la competencia define la cuota de mercado. Esta arquitectura permite a los equipos de Pricing y Comercial:

- **Analizar la agresividad de descuentos** por categoría de producto (Audio, Climatización, Smartphones, etc.).
- **Monitorear el posicionamiento de marcas** (ej. Samsung, Motorola, LG) frente a rebajas de competidores.
- **Detectar oportunidades de margen** mediante el análisis de dispersión entre el precio regular y el precio de oferta.

```mermaid
flowchart TD
    subgraph CI ["🔍 CI de Calidad (ci.yml)"]
        PR["Push / PR en main"] --> QUALITY["Ruff (Lint & Format)<br/>+ Pytest (13 tests en memoria)"]
    end

    subgraph GHA ["🕷️ Ingesta y Calidad (GitHub Actions - etl_fravega.yml)"]
        CRON(["⏰ Cron Bi-semanal<br/>Lun & Jue 6:23 AM UTC-3"]) --> SCRAPER["🐍 Fravega_Completo.py<br/>Python 3.13 + ScraperAPI"]
        SCRAPER --> DQ{"🛡️ Data Quality Gate<br/>≥100 prod • ≥50% cat • ≥50% precios"}
        DQ -->|"❌ Rechazado"| STOP["🛑 Ejecución detenida<br/>Sin escritura de CSV"]
        DQ -->|"✅ Aprobado"| REPO[("📁 Repo data/<br/>Commit + Retención 30 días")]
        DQ -->|"✅ Aprobado"| PUT["📤 Files API REST (PUT)"]
    end

    subgraph DBX ["⚡ ETL Event-Driven & Almacenamiento (Databricks)"]
        VOL[("🗂️ Unity Catalog Volume<br/>raw_scraping_data/")] -->|"⚡ File Arrival Trigger"| SPARK["🔥 Job PySpark<br/>Scraping_Retail.ipynb"]
        SPARK --> DIM[("⭐ Delta Lake: dim_producto<br/>MERGE INTO + Surrogate Keys")]
        SPARK --> FACT[("⭐ Delta Lake: fact_precios_diarios<br/>Partición idempotente replaceWhere")]
    end

    subgraph PBI ["📊 Capa Semántica & BI (Power BI Service)"]
        REFRESH["🔄 Scheduled Refresh (Modo Import)<br/>Mar & Vie 7:00 AM UTC-3"] --> DASH(["📈 Dashboard Interactivo Público<br/>KPIs, Dispersión y Evolución"])
    end

    PUT --> VOL
    DIM --> REFRESH
    FACT --> REFRESH

    classDef ciStyle fill:#2da44e,stroke:#1f7a38,color:#ffffff
    classDef ghaStyle fill:#1f6feb,stroke:#1158c7,color:#ffffff
    classDef gateStyle fill:#9e6a03,stroke:#d29922,color:#ffffff
    classDef stopStyle fill:#cf222e,stroke:#a40e26,color:#ffffff
    classDef dbxStyle fill:#e25a1c,stroke:#b8430e,color:#ffffff
    classDef pbiStyle fill:#f2c811,stroke:#c69000,color:#111111

    class PR,QUALITY ciStyle
    class CRON,SCRAPER,REPO,PUT ghaStyle
    class DQ gateStyle
    class STOP stopStyle
    class VOL,SPARK,DIM,FACT dbxStyle
    class REFRESH,DASH pbiStyle
```

## 🏗️ Arquitectura de Datos (End-to-End)

El flujo de datos sigue las mejores prácticas de automatización, calidad de datos, arquitectura desacoplada (*event-driven*) y escalabilidad en la nube:

1. **Orquestación (CI/CD):** **GitHub Actions** (Python 3.13) separa la operación en dos workflows independientes: un pipeline **ETL bi-semanal** (`etl_fravega.yml`) mediante *Cron Jobs* (lunes y jueves a las 6:23 AM UTC-3, fuera de horarios pico, con soporte de ejecución manual), eliminando la intervención manual, y un flujo de **CI de calidad** (`ci.yml`) que ejecuta `Ruff` y `Pytest` en cada `push` relevante o Pull Request sobre `main` (con `paths-ignore` para `data/`, `dashboard/`, `notebooks/` y `README.md`).
2. **Ingesta Resiliente y Data Quality Gate (Web Scraping):** Scraper modular en Python con `requests.Session()`, `ScraperAPI` sobre HTTPS, manejo de excepciones, reintentos automáticos (*retries*), rotación de proxies, *logging* estructurado, deduplicación por SKU y zona horaria explícita de Argentina (`America/Argentina/Buenos_Aires`). Antes de exportar el CSV, un **Data Quality Gate** valida volumen mínimo (≥100 productos únicos), cobertura de categorías (≥50%) e integridad de precios (≥50% con precio de oferta válido); los archivos crudos aprobados se versionan en `data/` y se suben directamente al Volumen de **Unity Catalog** en Databricks mediante su Files API REST (`PUT`).
3. **Procesamiento Distribuido Event-Driven (ETL):** La llegada del nuevo archivo CSV al Volumen (`/Volumes/workspace/datos_retail/raw_scraping_data/`) dispara automáticamente el Job de **Databricks** mediante un **File Arrival Trigger**, desacoplando la ingesta del procesamiento sin necesidad de *polling* ni llamadas manuales a la API de Jobs. PySpark gestiona la limpieza de strings, casteo estricto de tipos de datos, aplicación de lógica de negocio y escritura idempotente.
4. **Almacenamiento (Delta Lake):** Modelado dimensional optimizado bajo un **Esquema Estrella**, generando Claves Subrogadas (*Surrogate Keys*) numéricas (`id_producto`) para máxima performance, con actualización incremental mediante `MERGE INTO` en la dimensión (`dim_producto`) y reemplazo dinámico de particiones (`replaceWhere`) por fecha en la tabla de hechos (`fact_precios_diarios`).
5. **Capa Semántica y Actualización Programada (BI):** **Power BI Service** ejecuta una **actualización programada (*Scheduled Refresh*)** bi-semanal (martes y viernes a las 7:00 AM UTC-3, sincronizada tras las corridas de ingesta) conectada a Databricks en modo *Import*, garantizando alta disponibilidad 24/7 y consultas instantáneas sin depender del cómputo activo del clúster.

## ⚙️ Características Técnicas Destacadas

- **CI de Calidad y Pruebas Unitarias:** Workflow dedicado con **Ruff** (linting y formateo configurados en `pyproject.toml` para Python 3.13) y **Pytest** (13 tests unitarios en memoria) que validan parseo de precios argentinos, desambiguación de marcas por regex (`LG`, `BLACK+DECKER`, `GA.MA`), generación determinística de SKUs (MD5), *Data Quality Gate* y retención sin depender de red ni gastar créditos de API.
- **Integración CI/CD y Arquitectura Event-Driven:** Flujo 100% automatizado y desacoplado que conecta GitHub Actions, **Unity Catalog Volumes** (Files API REST), disparo nativo en Databricks vía **File Arrival Trigger** y actualización programada en Power BI Service.
- **Performance Optimizada:** Implementación de un modelo de datos en estrella (*Star Schema*) en Databricks, reemplazando cadenas de texto largas por identificadores numéricos únicos (`id_producto`) para cruzar hechos y dimensiones con máxima velocidad.
- **Código Limpio y Modular:** Lógica de extracción organizada por categorías estratégicas y diccionarios de marcas, con separación estricta entre funciones puras de parseo/validación y la capa de orquestación HTTP para facilitar el mantenimiento y el testing.
- **Manejo de Historial:** Política de retención de datos con rutinas automáticas de limpieza para archivos en crudo mayores a 30 días en el repositorio (`data/`), sumado a la partición idempotente de tablas temporales en Delta Lake para preservar el histórico completo y habilitar el análisis evolutivo.
- **Data Storytelling:** Diseño de dashboard en Power BI optimizado para lectura rápida de KPIs ejecutivos (*Artículos Relevados*, *% Catálogo en Oferta*, *% Descuento Promedio* y *Mediana Precio Oferta*), selector dinámico con vista por defecto en *Última actualización*, análisis de dispersión de precios, detección de outliers y evolución histórica en página dedicada.

## 📂 Estructura del Repositorio

```text
📦 Retail-Price-Scraper
 ┣ 📂 .github/workflows/       # Orquestación CI/CD (GitHub Actions)
 ┃ ┣ 📜 ci.yml                 # CI de calidad (Ruff + Pytest) en cada push/PR
 ┃ ┗ 📜 etl_fravega.yml        # Pipeline ETL bi-semanal (ingesta + carga a Unity Catalog)
 ┣ 📂 data/                    # Almacenamiento histórico local (ventana móvil de 30 días)
 ┣ 📂 scraper/                 # Módulo de ingesta en Python
 ┃ ┗ 📜 Fravega_Completo.py    # Scraper modular con Data Quality Gate
 ┣ 📂 tests/                   # Pruebas unitarias en memoria
 ┃ ┗ 📜 test_scraper.py        # Suite de tests (parseo, marcas, calidad y retención)
 ┣ 📂 notebooks/               # Procesamiento distribuido
 ┃ ┗ 📜 Scraping_Retail.ipynb  # Transformaciones ETL en PySpark / SQL
 ┣ 📂 dashboard/               # Capa de visualización
 ┃ ┗ 📜 Scraping_retail.pbix   # Modelo semántico y reporte en Power BI
 ┣ 📜 pyproject.toml           # Configuración de Ruff y Pytest
 ┣ 📜 requirements.txt         # Dependencias del entorno de ingesta
 ┣ 📜 .gitignore               # Exclusión de cachés y entornos locales
 ┣ 📜 LICENSE                  # Licencia MIT
 ┗ 📜 README.md                # Documentación técnica
```

## 🚀 Despliegue y Ejecución

### Opción A: Pipeline Automatizado (Producción)

El proyecto está desplegado en producción. El flujo de trabajo `.github/workflows/etl_fravega.yml` se ejecuta automáticamente mediante un *cron schedule* bi-semanal (lunes y jueves a las 6:23 AM UTC-3) y deposita el archivo validado en el Volumen de Databricks para disparar el **File Arrival Trigger**, mientras que **Power BI Service** refresca el modelo semántico de forma programada (martes y viernes a las 7:00 AM UTC-3). En paralelo, `.github/workflows/ci.yml` audita la calidad del código en cada cambio relevante sobre `main`. Los logs de ingesta y CI pueden auditarse directamente en la pestaña `Actions` del repositorio.

### Opción B: Ejecución Local y Pruebas (Desarrollo)

Para replicar el entorno y validar la suite de calidad en local (requiere Python 3.13):

1. **Clonar el repositorio:**

```bash
git clone [https://github.com/jlandaa/Retail-Price-Scraper.git](https://github.com/jlandaa/Retail-Price-Scraper.git)
cd Retail-Price-Scraper
```

2. **Instalar dependencias de Python y herramientas de calidad:**

```bash
pip install -r requirements.txt
pip install ruff pytest
```

3. **Ejecutar linting, formateo y pruebas unitarias (sin necesidad de API Key):**

```bash
ruff check .
ruff format --check .
pytest -v
```

4. **Ejecutar el scraper (requiere configurar `SCRAPER_API_KEY` en variables de entorno):**

```bash
export SCRAPER_API_KEY="tu_api_key"
python scraper/Fravega_Completo.py
```

5. **Procesar en la nube:**
   - Importar `notebooks/Scraping_Retail.ipynb` a un Workspace de Databricks.
   - Adjuntar a un clúster activo (o configurar el Job con *File Arrival Trigger* sobre el Volumen) y ejecutar las celdas de transformación.

---

👨‍💻 **Juan Manuel Landa** — *Computer Engineer | Data Analyst & BI Consultant*  
🔗 [LinkedIn](https://ar.linkedin.com/in/juan-manuel-landa/en) • 🌐 [Portfolio](https://juan-manuel-landa.netlify.app/) • ✉️ [Contacto](mailto:jmlanda93@gmail.com)
