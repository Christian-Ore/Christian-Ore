<div align="center">

<sub>INGENIERÍA INFORMÁTICA · UNFV · LIMA, PE 🇵🇪</sub>

# 🐒 Christian Ore

**Aspiring Data Engineer**  
Construyo pipelines de datos auditables: ingesta desde fuentes reales, *data quality gates*, modelamiento dimensional y orquestación con CI/CD.

[LinkedIn](https://www.linkedin.com/in/christian-ore-444105358/) · [Email](mailto:ore72157@gmail.com)

</div>

---

### Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,postgres,docker,githubactions,git,linux,sklearn,pytorch" height="45" alt="Stack principal: Python, PostgreSQL, Docker, GitHub Actions, Git, Linux, scikit-learn y PyTorch" />

</div>

| Capa | Tecnologías |
| :--- | :--- |
| **Ingesta & Orquestación** | Apache Airflow · Python · APIs REST · pandas · PyArrow (Parquet) |
| **Almacenamiento & Modelamiento** | PostgreSQL 16 · SQL Server · *Star Schema* · Vistas analíticas |
| **Calidad, Infra & CI/CD** | Docker / Docker Compose · GitHub Actions · pytest · Ruff · Linux · Git |
| **Analytics, ML & Cloud** | scikit-learn · PyTorch · Power BI (DAX) · AWS *(en preparación CLF-C02)* |

---

### Proyectos

| Proyecto | Arquitectura & Evidencia Técnica | Stack |
| :--- | :--- | :--- |
| **[Pipeline-riesgo-bancario](https://github.com/Christian-Ore/Pipeline-riesgo-bancario)**<br>[![CI](https://github.com/Christian-Ore/Pipeline-riesgo-bancario/actions/workflows/ci.yml/badge.svg)](https://github.com/Christian-Ore/Pipeline-riesgo-bancario/actions/workflows/ci.yml) | **Batch ETL end-to-end** con fuentes regulatorias oficiales (108 Excels SBS + API BCRP, `0` nulos). Almacén histórico versionado, **Data Warehouse** (*Star Schema*, `1,404` hechos en PostgreSQL 16), **DAG de 7 tareas en Airflow**, CI de 3 jobs (`454+` tests) y validación *out-of-time* (**ROC-AUC `0.84`** en test 2025). | Python · PostgreSQL · Apache Airflow · Docker · GitHub Actions · scikit-learn |
| **[deep-learning-abarrotes-](https://github.com/Christian-Ore/deep-learning-abarrotes-)**<br><sub>Data Quality · Parquet · BI</sub> | **Pipeline reproducible de datos y CV** (`4,947` imágenes, `25` categorías): *data quality gates* (`Q1–Q9`), partición estratificada por **SHA-256 sin *data leakage***, contrato inmutable en **Parquet**, carga idempotente a **PostgreSQL 16** (*Star Schema*), **ResNet18** (**Macro F1 `0.70`**, `+0.36` vs. CNN propia) y exportaciones validadas para **Power BI**. | Python · PyTorch · Parquet · PostgreSQL · Docker Compose · Power BI |

---

<div align="center">

**Buscando prácticas pre profesionales en Data Engineering / Datos · Lima, Perú**  
<sub>Certificaciones y trayectoria completa en [LinkedIn](https://www.linkedin.com/in/christian-ore-444105358/)</sub>

</div>
