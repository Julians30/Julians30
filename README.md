<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Julián Coronel Reyes — Trustworthy AI for agricultural and food systems" width="100%">
</picture>

<br>

**Trustworthy AI for Agricultural & Food Systems**  
*Reliable models · Robust experimental validation · Reproducible science · Evidence-based decisions*

[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--7883--5388-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0000-0002-7883-5388)
[![Email](https://img.shields.io/badge/Contact-UTMACH-1F3A5F?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jcoronel1@utmachala.edu.ec)
[![Institution](https://img.shields.io/badge/Universidad-T%C3%A9cnica%20de%20Machala-2F855A?style=for-the-badge)](https://www.utmachala.edu.ec)

**[Research program](#research-program) · [Articles & journals](#research-publications-and-editorial-status) · [Reproducibility](#research-standards) · [Español](#resumen-en-español)**

</div>

---

## Research profile

I am an **agricultural economist and university lecturer-researcher** in the Agricultural Sciences program at the **Universidad Técnica de Machala (UTMACH), Ecuador**. My work connects **artificial intelligence, computer vision, near-infrared and hyperspectral sensing, statistics, and applied economics** to questions in agricultural production, animal monitoring, food quality, and decision-making.

My research focuses on an often overlooked question:

> **How reliable is a model when the biological unit, acquisition session, experimental domain, cultivar, or operating conditions change?**

Instead of judging a model by a single high accuracy score, I study **data leakage, generalization, calibration, uncertainty, robustness, reproducibility, and practical consequences of errors**. I distinguish what an experiment demonstrates from what remains untested.

## Research program

**Unifying line:** *Trustworthy artificial intelligence, rigorous experimental validation and advanced analytics for agricultural and agri-food systems.*

| Research stream | Scientific focus | Representative projects |
|:--|:--|:--|
| **Computer vision & visual generalization** | Domain and source shift; image classification; instance segmentation; detection, counting, and model selection | [Rice plant-health / Paddy Doctor](https://github.com/Julians30/paddydoctor-cultivar-phenology-shift) · [Maize](https://github.com/Julians30/maize-class-source-domain-shift) · [Pig segmentation](https://github.com/Julians30/pig-instance-segmentation-reliability) |
| **NIR, hyperspectral sensing & chemometrics** | Group-disjoint regression; temporal/session effects; predictive transfer; sensor reliability | [Shell eggs](https://github.com/Julians30/Leakage-Safe-Shell-Egg-Storage-Time-Estimation-from-Portable-NIR-Spectra) · [Banana](https://github.com/Julians30/banana-ripeness-experiment-shift) · [Persimmon](https://github.com/Julians30/persimmon-hsi-longitudinal-tracking) · [Barley](https://github.com/Julians30/barley-nir-stage-benchmark) |
| **Morphometrics & tabular AI** | Representation sufficiency; redundant descriptors; nested validation; calibrated and selective classification | [INIAP rice](https://github.com/Julians30/iniap-rice-ml-classification) · [INIAP dry beans](https://github.com/Julians30/INIAP-Dry-Bean-Morphometric-Classification) · [Geometric invariance](https://github.com/Julians30/geometric-invariance-bean-rice) |
| **Economics, analytics & decision support** | Socioeconomic segmentation; applied statistics; BI dashboards; economic interpretation of predictive systems | [ENEMDU 2025](https://github.com/Julians30/enemdu-2025-economic-protection-older-adults) · [Distribution centers](https://github.com/Julians30/Ecuador-distribution-centers) · [Sales BI](https://github.com/Julians30/favorita-sales-bi-dashboard) |

### From data to trustworthy decisions

~~~mermaid
flowchart LR
    A["Data provenance<br/>and biological unit"] --> B["Leakage-aware<br/>experimental design"]
    B --> C["Model fitting<br/>and selection"]
    C --> D["Shift, uncertainty<br/>and robustness tests"]
    D --> E["Reproducible evidence<br/>and limitations"]
    E --> F["Agricultural<br/>decision support"]
~~~

*This is the methodological logic connecting the projects, not a claim that every study has completed external field validation.*

## Research publications and editorial status

**2026 research portfolio:** **3 journal articles published** · **4 manuscripts accepted (publication metadata pending)** · **4 manuscripts submitted and in editorial processing**. A **2018 published journal article** is listed separately as an earlier contribution. These are **11 distinct 2026 works**, not 11 published papers.

The journal or publishing series is stated for every work. Statuses are **dated evidence snapshots**, not live editorial tracking. **Accepted ≠ Published; Reviewers Assigned ≠ Under Review completed; a Zenodo software DOI ≠ an article DOI.**

### Published journal articles

| Article / research contribution | Journal and year | Article DOI and research materials |
|:--|:--|:--|
| **Class–Source Confounding and Task-Dependent Architecture Rankings in a Multi-Source Benchmark for Maize Disease and Pest Image Classification** | **AgriEngineering** (2026), **8**(12), 515 · Published **27 Nov 2026** | [Article DOI](https://doi.org/10.3390/agriengineering8120515) · [Code & evidence](https://github.com/Julians30/maize-class-source-domain-shift) |
| **Comparative Evaluation of Machine Learning Algorithms for the Identification and Morphological Classification of Rice Grains** | **AgriEngineering** (2026), **8**(3), 100 | [Article DOI](https://doi.org/10.3390/agriengineering8030100) · [Code](https://github.com/Julians30/iniap-rice-ml-classification) |
| **Heterogeneidad socioeconómica y protección económica de los adultos mayores en Ecuador: segmentación y clasificación mediante aprendizaje automático a partir de la ENEMDU 2025** | **Multidisciplinary Latin American Journal (MLAJ)** (2026), **4**(3), 398–433 · Published **13 Nov 2026** | [Article DOI](https://doi.org/10.62131/MLAJ-V4-N3-028) · [Code & evidence](https://github.com/Julians30/enemdu-2025-economic-protection-older-adults) |

**Earlier published contribution**

| Article | Journal and year | Article DOI |
|:--|:--|:--|
| **Determination of egg storage time at room temperature using a low-cost NIR spectrometer and machine learning techniques** | **Computers and Electronics in Agriculture** (2018), **145**, 1–10 | [Article DOI](https://doi.org/10.1016/j.compag.2017.12.030) |

[Downloadable selected published references (BibTeX)](PUBLICATIONS.bib). The published works above have journal article DOIs; the archived research-code DOIs, where available, are separate.

### Accepted manuscripts — not yet listed as published

| Manuscript / research contribution | Journal or publishing series | Last documented status · evidence |
|:--|:--|:--|
| **Reliable Morphometric Classification of INIAP Dry Bean Cultivars Using Artificial Intelligence: TabPFN, Calibration, Selective Prediction, and Redundancy Ablation** | **AgriEngineering** (MDPI) | **Accepted 18 Nov 2026** · Manuscript **agriengineering-4634256** · [Repository](https://github.com/Julians30/INIAP-Dry-Bean-Morphometric-Classification) |
| **Leakage-Safe Estimation of Shell-Egg Storage Time from Portable NIR Spectra** | **AgriEngineering** (MDPI) | **Accepted**, as recorded **24 Oct 2026** · Manuscript **agriengineering-4569691** · [Repository](https://github.com/Julians30/Leakage-Safe-Shell-Egg-Storage-Time-Estimation-from-Portable-NIR-Spectra) |
| **Geometric Invariance and Representation Sufficiency in Morphometric Bean and Rice Classification** | **AgriEngineering** (MDPI) | **Accepted**, as reported **30 Oct 2026** · [Repository](https://github.com/Julians30/geometric-invariance-bean-rice) |
| **Grouped Validation of Machine Learning for Moisture Exposure Stage Estimation in Barley Using NIR Spectra** | **Communications in Computer and Information Science (CCIS), Springer** — a proceedings/book series, **not a journal** | **Accepted**, as recorded **24 Oct 2026** · [Repository](https://github.com/Julians30/barley-nir-stage-benchmark) |

**Publication record pending:** No final journal/article DOI is asserted for these four works. The associated repositories contain the most recent documented acceptance records; update the bibliographic entries when the final versions of record are available.

### Submitted manuscripts — editorial decisions pending

| Manuscript / research contribution | Journal | Submitted · last confirmed status |
|:--|:--|:--|
| **Reliability of deep vision models under cultivar-associated domain shift in rice plant-health classification with exact age matching** | **SN Computer Science** (Springer Nature) | **24 Nov 2026** · **SNCS-D-26-10844** · **Reviewers Assigned** (status date **29 Nov 2026**) · [Repository](https://github.com/Julians30/paddydoctor-cultivar-phenology-shift) |
| **Experiment Shift in Low-Cost Multisensor Banana Ripeness Classification: Leakage-Safe Diagnosis and a Prospective Per-Band Gain Correction** | **SN Computer Science** (Springer Nature) | **13 Nov 2026** · **SNCS-D-26-10441** · **Reviewers Assigned** (status date **29 Nov 2026**) · [Repository](https://github.com/Julians30/banana-ripeness-experiment-shift) |
| **Selecting pig instance segmentation models for farm monitoring: compute-matched and date-disjoint evidence from YOLO11, YOLO26 and Mask R-CNN** | **Machine Vision and Applications** (Springer Nature) | **With Editor** (last author-reported snapshot **20 Nov 2026**; exact initial submission date not independently recorded here) · [Repository](https://github.com/Julians30/pig-instance-segmentation-reliability) |
| **Fruit-Disjoint and Matched-Null Validation of Baseline-Referenced Hyperspectral Models for Tracking Persimmon Storage Time** | **Journal of Food Measurement and Characterization** (Springer Nature) | **5 Dec 2026** · **SEIN-D-26-05814** · **Submitted** (status date **5 Dec 2026**) · [Repository & Zenodo](https://github.com/Julians30/persimmon-hsi-longitudinal-tracking) |

**Editorial-title note:** The banana title above is the title shown in the *SN Computer Science* author dashboard. The reproducibility repository retains a longer historical project title. The persimmon study was **not submitted to Foods**; the confirmed editorial destination is *Journal of Food Measurement and Characterization*.

**Reporting note:** All statuses represent the latest confirmed information available **as of 5 December 2026**. No journal acceptance is inferred merely from reviewer assignment or an editor handling the manuscript. Applications, teaching materials, books and works still in preparation are shown separately below.

### Reproducible projects and prototypes

| Project | What can be explored |
|:--|:--|
| **Bovine milk — cow-disjoint NIR validation** | Prediction of milk components, with explicit animal-level grouping; **private repository, not accessible to general visitors** |
| [Real-time rice grain counter](https://github.com/Julians30/contador-arroz-tiempo-real) | Browser-based counting prototype; not yet a validated metrology instrument |
| [AgroVisión](https://github.com/Julians30/AgroVision) | Research and teaching materials for oil-palm classification and broiler monitoring; associated book under editorial review |
| [Distribution centers in Ecuador](https://github.com/Julians30/Ecuador-distribution-centers) | Illustrative geographic facility-location optimization |
| [Corporación Favorita sales BI](https://github.com/Julians30/favorita-sales-bi-dashboard) | Data-driven sales and promotions dashboard |

## Research standards

My repositories prioritize transparent reporting over headline performance numbers.

| Principle | Research practice |
|:--|:--|
| **Experimental-unit integrity** | Split by egg, fruit, cow, date, session, group or matched pair when supported by the available identifiers |
| **Leakage control** | Keep target/test information outside fitting, tuning, calibration and threshold selection |
| **Beyond accuracy** | Evaluate uncertainty, macro-F1, calibration, interval estimates, selective risk and operational metrics as appropriate |
| **Transfer stress testing** | Examine experiment shift, source shift, cultivar-associated shift and sensitivity to acquisition conditions |
| **Reproducibility** | Preserve frozen splits, configuration records, machine-readable results, executable code and integrity checks where available |
| **Claims matched to evidence** | Distinguish internal evaluation from genuinely independent external-field validation, and published papers from submitted manuscripts |

The precise data-access rights, reproducibility boundaries, statistical assumptions and limitations belong to **each individual project**. A public repository, Zenodo record, CI badge or multiple training seeds does not by itself establish independent biological validation.

## Books, teaching and knowledge transfer

- [**Análisis y Modelación de Datos: Aplicaciones para la Clasificación de Granos Oryza sativa L. con Inteligencia Artificial**](https://www.editorial-sciela.org/index.php/sciela/article/view/24) — published book (2025); [DOI](https://doi.org/10.62131/978-9942-7264-6-9).
- [**AgroVisión: del píxel a la decisión**](https://github.com/Julians30/AgroVision) — companion code and documentation for a book reported under editorial review; **not presented as published**.

Teaching and applied work include **statistics, advanced programming, data analysis and modeling, digital image processing, and agricultural technologies**. Code, figures and annotated methods are developed to support both reproducible scholarship and university teaching.

## Academic background

| Qualification | Institution |
|:--|:--|
| Agricultural Economics | Universidad Técnica de Machala, Ecuador |
| M.Sc. in Information Systems — Business Intelligence and Big Data Analytics | Universidad Estatal de Milagro, Ecuador |
| M.Sc. in Economics — Applied Artificial Intelligence | Universidad Estatal de Milagro, Ecuador |
| Doctoral studies in Systems Engineering (in progress) | Universidad Nacional del Callao, Peru |

## Contact and research collaboration

I welcome research collaboration on **trustworthy agricultural AI, rigorous experimental evaluation, spectral sensing, computer vision, model reliability, reproducibility, and the economic assessment of agri-food technologies**.

**Institution:** Universidad Técnica de Machala, Ecuador · **Email:** [jcoronel1@utmachala.edu.ec](mailto:jcoronel1@utmachala.edu.ec) · **ORCID:** [0000-0002-7883-5388](https://orcid.org/0000-0002-7883-5388)

---

## Resumen en español

**Julián Coronel-Reyes** · Economista agropecuario y docente investigador de la **Universidad Técnica de Machala (UTMACH), Ecuador**.

### Línea integradora

**Inteligencia artificial fiable, validación experimental rigurosa y analítica avanzada para sistemas agropecuarios y agroalimentarios.**

La producción científica documentada aquí combina cuatro sublíneas: **(1)** visión artificial y generalización entre dominios; **(2)** espectroscopía NIR/hiperespectral y quimiometría; **(3)** morfometría e inteligencia artificial tabular; y **(4)** economía, analítica y apoyo a la decisión.

El objetivo no es únicamente desarrollar modelos con métricas elevadas, sino determinar **cuándo son fiables, por qué pueden fallar, cómo evaluar su incertidumbre y qué implicaciones tienen sus resultados para la producción agropecuaria**.

Los estudios abarcan arroz, frijol, maíz, banano, huevos, cebada, kaki, leche bovina y segmentación de cerdos. Cada repositorio distingue los resultados registrados de las verificaciones reproducidas, así como el alcance experimental de sus conclusiones.

### Publicaciones y revistas — cierre de 2026

El portafolio registra **3 artículos publicados en 2026, 4 aceptados pendientes de publicación y 4 enviados a revistas en evaluación editorial**. También incluye un artículo publicado en 2018, como antecedente científico.

| Investigación | Revista / editorial | Situación al 5 de diciembre de 2026 |
|:--|:--|:--|
| **Maíz: confusión clase–fuente y cambio de dominio** | **AgriEngineering** | **Publicado** (27/11/2026) · [DOI](https://doi.org/10.3390/agriengineering8120515) |
| **Arroz INIAP: clasificación morfométrica** | **AgriEngineering** | **Publicado** (2026) · [DOI](https://doi.org/10.3390/agriengineering8030100) |
| **Adultos mayores: segmentación socioeconómica ENEMDU** | **Multidisciplinary Latin American Journal** | **Publicado** (13/11/2026) · [DOI](https://doi.org/10.62131/MLAJ-V4-N3-028) |
| **Frijol INIAP: TabPFN y calibración** | **AgriEngineering** | **Aceptado** (18/11/2026) |
| **Huevos: estimación del tiempo de almacenamiento por NIR** | **AgriEngineering** | **Aceptado** |
| **Frijol y arroz: invariancia geométrica** | **AgriEngineering** | **Aceptado** |
| **Cebada: validación agrupada con NIR** | **Springer CCIS** (serie editorial, no revista) | **Aceptado** |
| **Arroz Paddy Doctor: cambio de dominio** | **SN Computer Science** | **Reviewers Assigned** · SNCS-D-26-10844 |
| **Banano: clasificación multisensor** | **SN Computer Science** | **Reviewers Assigned** · SNCS-D-26-10441 |
| **Cerdos: segmentación de instancias** | **Machine Vision and Applications** | **With Editor** (último dato informado) |
| **Caqui: modelos hiperespectrales** | **Journal of Food Measurement and Characterization** | **Submitted** (05/12/2026) · SEIN-D-26-05814 |

**Antecedente publicado (2018):** *Determination of egg storage time at room temperature using a low-cost NIR spectrometer and machine learning techniques*, **Computers and Electronics in Agriculture**, [DOI 10.1016/j.compag.2017.12.030](https://doi.org/10.1016/j.compag.2017.12.030).

Los títulos completos, fechas editoriales confirmadas, DOI y enlaces a los repositorios aparecen en las [tablas académicas anteriores](#research-publications-and-editorial-status). La aceptación de un manuscrito **no equivale** a su publicación definitiva.

**Colaboración:** [Correo institucional](mailto:jcoronel1@utmachala.edu.ec) · [ORCID](https://orcid.org/0000-0002-7883-5388) · [Repositorio de publicaciones](PUBLICATIONS.bib).

<div align="center">
  <sub>Research profile updated 5 December 2026 · Editorial statuses are dated snapshots from the author dashboard, not live tracking.</sub>
</div>
