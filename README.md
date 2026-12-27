# 🛒 Retail Price Scraper: Automated ETL & BI Pipeline

[![ETL Frávega](https://github.com/jlandaa/Retail-Price-Scraper/actions/workflows/etl_fravega.yml/badge.svg?branch=main)](https://github.com/jlandaa/Retail-Price-Scraper/actions/workflows/etl_fravega.yml)
[![CI Quality](https://github.com/jlandaa/Retail-Price-Scraper/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jlandaa/Retail-Price-Scraper/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/jlandaa/Retail-Price-Scraper?color=blue&label=Release)](https://github.com/jlandaa/Retail-Price-Scraper/releases/latest)

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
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

## 🏗️ Arquitectura de Datos (End-to-End)

El flujo de datos sigue las mejores prácticas de automatización, calidad de datos, arquitectura desacoplada (*event-driven*) y escalabilidad en la nube:

1. **Orquestación (CI/CD):** **GitHub Actions** (Python 3.13) separa la operación en dos workflows independientes: un pipeline **ETL bi-semanal** (`etl_fravega.yml`) mediante *Cron Jobs* (lunes y jueves a las 6:23 AM UTC-3, fuera de horarios pico, con soporte de ejecución manual y **reintento automático con enfriamiento de 10 minutos** ante fallos transitorios), eliminando la intervención manual, y un flujo de **CI de calidad** (`ci.yml`) que ejecuta `Ruff` y `Pytest` en cada `push` relevante o Pull Request sobre `main` (con `paths-ignore` para `data/`, `dashboard/`, `notebooks/` y `README.md`).
2. **Ingesta Resiliente y Data Quality Gate (Web Scraping):** Scraper modular en Python con `requests.Session()`, `ScraperAPI` sobre HTTPS, manejo de excepciones, reintentos automáticos (*retries*), ***circuit breaker*** ante fallos consecutivos al inicio, rotación de proxies, *logging* estructurado, **SKUs canónicos por ID numérico (`FRA-<id>`)**, **filtrado de precios sin impuestos nacionales** (análisis DOM + red matemática para cocientes impositivos argentinos) y zona horaria explícita de Argentina (`America/Argentina/Buenos_Aires`). Antes de exportar el CSV, un **Data Quality Gate** valida volumen mínimo (≥100 productos únicos), cobertura de categorías (≥50%) e integridad de precios (≥50% con precio de oferta válido); los archivos crudos aprobados se versionan en `data/` y se suben directamente al Volumen de **Unity Catalog** en Databricks mediante su Files API REST (`PUT`).
3. **Procesamiento Distribuido Event-Driven (ETL):** La llegada del nuevo archivo CSV al Volumen (`/Volumes/workspace/datos_retail/raw_scraping_data/`) dispara automáticamente el Job de **Databricks** mediante un **File Arrival Trigger**, desacoplando la ingesta del procesamiento sin necesidad de *polling* ni llamadas manuales a la API de Jobs. PySpark gestiona la limpieza de strings, casteo estricto de tipos de datos, normalización retroactiva de SKUs y precios sin impuestos, escritura idempotente y consultas SQL de auditoría de KPIs.
4. **Almacenamiento (Delta Lake):** Modelado dimensional optimizado bajo un **Esquema Estrella**, generando Claves Subrogadas (*Surrogate Keys*) numéricas (`id_producto`) para máxima performance, con actualización incremental mediante `MERGE INTO` en la dimensión (`dim_producto`) y reemplazo dinámico de particiones (`replaceWhere`) por fecha en la tabla de hechos (`fact_precios_diarios`).
5. **Capa Semántica y Actualización Programada (BI):** **Power BI Service** ejecuta una **actualización programada (*Scheduled Refresh*)** bi-semanal (martes y viernes a las 7:00 AM UTC-3, sincronizada tras las corridas de ingesta) conectada a Databricks en modo *Import*, garantizando alta disponibilidad 24/7 y consultas instantáneas sin depender del cómputo activo del clúster.

```mermaid
flowchart TB
    subgraph CI ["CI de Calidad (ci.yml)"]
        direction LR
        PR["Push / PR<br/>en main"] --> QUALITY["Ruff y Formato<br/>Pytest (21)"]
    end

    subgraph GHA ["1. Ingesta y Calidad (GitHub Actions - etl_fravega.yml)"]
        direction LR
        SCRAPER["Cron Lun/Jue<br/>6:23 AM Arg<br/>ScraperAPI"] --> DQ{{"Control de<br/>Calidad (DQ)<br/>100+ / 50%+ OK"}}
        DQ -->|"Aprobado"| REPO[("Repo data/<br/>Ret. 30 días")]
        DQ -.->|"Rechazado"| STOP["Ejecución<br/>detenida<br/>Sin CSV"]
    end

    subgraph DBX ["2. ETL y Almacenamiento (Databricks - Delta Lake)"]
        direction LR
        VOL[("Volumen CSV<br/>Unity Catalog")] -->|"Disparo al<br/>llegar CSV"| SPARK["Proceso ETL<br/>en PySpark"]
        SPARK --> DIM[("dim_producto<br/>MERGE + IDs")]
        SPARK --> FACT[("fact_precios<br/>Partición día")]
    end

    subgraph PBI ["3. Capa Semántica y BI (Power BI Service)"]
        direction LR
        REFRESH["Actualización<br/>Modo Import<br/>Mar/Vie<br/>7:00 AM Arg"] --> DASH(["Dashboard<br/>Interactivo"])
    end

    CI -.->|"Valida código"| GHA
    GHA -->|"Aprobado<br/>Subida API REST"| DBX
    DBX -->|"Tablas Delta Lake"| PBI

    classDef ciStyle fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#111827
    classDef ghaStyle fill:#dbeafe,stroke:#1f6feb,stroke-width:2px,color:#111827
    classDef gateStyle fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#111827
    classDef stopStyle fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#111827
    classDef dbxStyle fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#111827
    classDef pbiStyle fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#111827

    class PR,QUALITY ciStyle
    class SCRAPER,REPO ghaStyle
    class DQ gateStyle
    class STOP stopStyle
    class VOL,SPARK,DIM,FACT dbxStyle
    class REFRESH,DASH pbiStyle
```

## ⚙️ Características Técnicas Destacadas

- **CI de Calidad y Pruebas Unitarias:** Workflow dedicado con **Ruff** (linting y formateo configurados en `pyproject.toml` para Python 3.13) y **Pytest** (21 tests unitarios en memoria) que validan parseo de precios argentinos y filtrado de precios sin impuestos, extracción de cuotas, desambiguación de marcas y submarcas por regex (`LG`, `BLACK+DECKER`, `GA.MA`, `LENOVO`, `MOTOROLA`), generación de SKUs canónicos (`FRA-<id>` con fallback MD5), *Data Quality Gate* y retención sin depender de red ni gastar créditos de API.
- **Integración CI/CD y Arquitectura Event-Driven:** Flujo 100% automatizado y desacoplado que conecta GitHub Actions, **Unity Catalog Volumes** (Files API REST), disparo nativo en Databricks vía **File Arrival Trigger** y actualización programada en Power BI Service.
- **Performance Optimizada:** Implementación de un modelo de datos en estrella (*Star Schema*) en Databricks, reemplazando cadenas de texto largas por identificadores numéricos únicos (`id_producto`) para cruzar hechos y dimensiones con máxima velocidad.
- **Código Limpio y Modular:** Lógica de extracción organizada por categorías estratégicas y un diccionario ampliado de **>80 marcas y alias de submarcas** con reglas anti-falsos positivos, manteniendo separación estricta entre funciones puras de parseo/validación y la capa de orquestación HTTP para facilitar el mantenimiento y el testing.
- **Manejo de Historial:** Política de retención de datos con rutinas automáticas de limpieza para archivos en crudo mayores a 30 días en el repositorio (`data/`), sumado a la partición idempotente de tablas temporales en Delta Lake para preservar el histórico completo y habilitar el análisis evolutivo.
- **Data Storytelling:** Diseño de dashboard en Power BI optimizado para lectura rápida de KPIs ejecutivos (*Artículos Relevados*, *% Catálogo en Oferta*, *% Descuento Ofertas* sobre promociones activas y *Mediana Precio Oferta*), selector dinámico con vista por defecto en *Última actualización*, análisis de dispersión de precios, detección de outliers y evolución histórica en página dedicada.

## 📂 Estructura del Repositorio

```text
📦 Retail-Price-Scraper
 ┣ 📂 .github/                         # Configuración de CI/CD y automatización
 ┃ ┣ 📂 workflows/                     # Orquestación CI/CD (GitHub Actions)
 ┃ ┃ ┣ 📜 ci.yml                       # CI de calidad (Ruff + Pytest) en cada push/PR
 ┃ ┃ ┗ 📜 etl_fravega.yml              # Pipeline ETL bi-semanal (ingesta + carga a Unity Catalog)
 ┃ ┗ 📜 dependabot.yml                 # Actualización mensual agrupada de GitHub Actions
 ┣ 📂 dashboard/                       # Capa de visualización (Power BI Project)
 ┃ ┣ 📂 Scraping_retail.Report/        # Definición visual de páginas y gráficos (PBIR)
 ┃ ┣ 📂 Scraping_retail.SemanticModel/ # Modelo estrella, Power Query (M) y medidas DAX (TMDL)
 ┃ ┣ 📜 Scraping_retail.pbip           # Archivo puntero del proyecto para Power BI Desktop
 ┃ ┗ 📜 .gitignore                     # Exclusión automática de caché local (.pbi/cache.abf)
 ┣ 📂 data/                            # Almacenamiento histórico local (ventana móvil de 30 días)
 ┣ 📂 notebooks/                       # Procesamiento distribuido
 ┃ ┗ 📜 Scraping_Retail.ipynb          # Transformaciones ETL en PySpark / SQL
 ┣ 📂 scraper/                         # Módulo de ingesta en Python
 ┃ ┗ 📜 Fravega_Completo.py            # Scraper modular con Data Quality Gate
 ┣ 📂 tests/                           # Pruebas unitarias en memoria
 ┃ ┗ 📜 test_scraper.py                # Suite de tests (parseo, marcas, calidad y retención)
 ┣ 📜 pyproject.toml                   # Configuración de Ruff y Pytest
 ┣ 📜 requirements.txt                 # Dependencias del entorno de ingesta
 ┣ 📜 .gitignore                       # Exclusión de cachés y entornos locales
 ┣ 📜 LICENSE                          # Licencia MIT
 ┗ 📜 README.md                        # Documentación técnica
```

> **Nota técnica:** El reporte está versionado en formato `.pbip` (TMDL/PBIR) sin caché de datos por seguridad. Para explorar el tablero con datos actualizados utiliza el [enlace público en vivo](https://app.powerbi.com/view?r=eyJrIjoiYzFhNWJmMzQtNTllYS00ODNkLTlkOTYtMDQyNmMzNzRiYjQ4IiwidCI6IjZjYmMyOTllLWIxZDUtNDJjZi1hMWRjLTgwNjZmMTdiN2QwNyIsImMiOjR9); para auditar medidas DAX, relaciones y Power Query revisa los archivos `.tmdl` en `dashboard/Scraping_retail.SemanticModel/` o clona el repositorio y abre `dashboard/Scraping_retail.pbip` en Power BI Desktop.

## 🚀 Despliegue y Ejecución

### Opción A: Pipeline Automatizado (Producción)

El proyecto está desplegado en producción. El flujo de trabajo `.github/workflows/etl_fravega.yml` se ejecuta automáticamente mediante un *cron schedule* bi-semanal (lunes y jueves a las 6:23 AM UTC-3) y deposita el archivo validado en el Volumen de Databricks para disparar el **File Arrival Trigger**, mientras que **Power BI Service** refresca el modelo semántico de forma programada (martes y viernes a las 7:00 AM UTC-3). En paralelo, `.github/workflows/ci.yml` audita la calidad del código en cada cambio relevante sobre `main`. Los logs de ingesta y CI pueden auditarse directamente en la pestaña `Actions` del repositorio.

### Opción B: Ejecución Local y Pruebas (Desarrollo)

Para replicar el entorno y validar la suite de calidad en local (requiere Python 3.13):

1. **Clonar el repositorio:**

```bash
git clone https://github.com/jlandaa/Retail-Price-Scraper.git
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

👨‍💻 **Juan Manuel Landa** — *Computer Engineer | Data & Analytics Engineer (BI & AI)* 

🔗 [LinkedIn](https://www.linkedin.com/in/juan-manuel-landa/) • 🌐 [Portfolio](https://juan-manuel-landa.netlify.app/) • ✉️ [Contacto](mailto:juanmanuel93@duck.com)
