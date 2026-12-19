# Kenyan Honey Authentication & Origin (Eastern Mau Forest)

> **Quantitative melissopalynological profiling (13,500 pollen grains across 27 batches), Maurizio density validation, 8 authenticated unifloral honeys, and multivariate PCA & Ward cluster modeling for East African honey traceability.**

![Scree Plot of Components Against Eigenvalues](./images/Scree_Plot_of_Components_Against_Eigenvalues.png)

---

## Overview
This repository presents a complete botanical and geographical authentication framework for **aboriginal Ogiek forest honey** harvested across **Mariashoni, Nessuit, and Kapkembu** in the **Eastern Mau Forest Block, Kenya**. By analyzing **500 pollen grains per 10 g sample across 27 stratified batches (13,500 total grains)** under **International Commission of Bee Botany (ICBB)**, **Codex Alimentarius (2001)**, **EU Council Directive 2001/110/EC**, and **COMESA/FDHS 002:2004** protocols, this study establishes baseline pollen spectra, unifloral grading thresholds, and multivariate classification models.

---

## Repository Reference Documents (PDF)
* 📄 **[Frequency of Occurrence of Pollen Types from Various Taxa (PDF)](./pdfs/Frequency_of_Occurrence_of_Pollen_Types_from_Various_Taxa.pdf)** — Botanical family representation across all 39 families and 76 pollen morphotypes.
* 📄 **[Frequency Classes and Range of Pollen Types in Honey Samples Studied (PDF)](./pdfs/Frequency_Classes_and_Range_of_Pollen_Types_in_Honey_Samples_Studied.pdf)** — Spectrum classification across rare, infrequent, frequent, and very frequent classes.
* 📄 **[Pollen Types, Shannon-Weaver Diversity Index, and Pollen Density of Eastern Mau Honey Samples (PDF)](./pdfs/Pollen_Types_Shannon_Weaver_Diversity_and_Pollen_Density_Eastern_Mau.pdf)** — Sample-level pollen richness, diversity indices (`H'`), and Log Pollen Density across all 27 batches.
* 📄 **[Pollen Type Frequency Classes in Honey Samples Collected in Eastern Mau (PDF)](./pdfs/Pollen_Type_Frequency_Classes_in_Honey_Samples_Collected_in_Eastern_Mau.pdf)** — Complete botanical origin breakdown across predominant, secondary, important minor, and minor pollen categories.
* 📄 **[Principal Component Analysis Summary Tables (PDF)](./pdfs/Principal_Component_Analysis_Summary_Tables.pdf)** — PCA communalities, total variance explained, and component matrix loadings.

---

## Key Empirical Findings

### Geographical Origin & Pollen Spectrum (`76 Pollen Types` across `39 Families`)
* **Dominant Families:** *Fabaceae* pollen occurred in **100.0%** of all honey batches (**19.7%** of all recorded morphotypes), followed by *Asteraceae* (**88.9%**), *Boraginaceae* (**59.3%**), *Myrtaceae* (**59.3%**), *Acanthaceae* (**55.6%**), and *Euphorbiaceae* (**51.9%**).
* **Very Frequent Geographic Markers (`>50%` occurrence):** *Acacia* spp. (**85.2%**), *Cordia abyssinica* (**59.3%**), and *Vernonia auriculifera* (**55.6%**).
* **Pollen Richness & Niche Breadth:** Samples contained **8 to 15 pollen types** (overall mean **11.7 ± 2.02**), peaking in **April** (mean **12.8**) and dropping in **December** (mean **9.7**). Overall **Shannon-Weaver Diversity Index (`H'`)** averaged **2.32 ± 0.49** (`1.215 – 3.332`).

### Pollen Density & Purity Validation
* **Undiluted Purity:** Absolute pollen density ranged from **Log 4.680** (`~47,863 grains/10g` in Kapkembu, December) to **Log 5.205** (`~160,325 grains/10g` in Mariashoni, April), falling within **Maurizio Groups II and III** and confirming genuine, un-ultrafiltered honey.
* **Correlations:** Pollen richness correlated positively with pollen density (`r = 0.679, p < 0.001`) and honey type (`ρ = 0.407, p = 0.037`), and negatively with harvest season progression (`ρ = -0.657, p < 0.001`).

---

## Authenticated Unifloral Honeys of Eastern Mau

Out of the 27 analyzed batches, **8 batches (29.63%)** qualified as commercial **unifloral (monofloral) honeys** (`>45%` predominant pollen) and **1 batch (`MA-S1-DE`)** was **bifloral** (*Croton* spp. `47.5%` + *Vernonia auriculifera* `46.0%`):

| Sample ID | Mesoregion | Harvest Season | Authenticated Botanical Origin | Predominant Pollen (%) | Secondary Pollen (`16–45%`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MA-S1-AP** | Mariashoni | April | *Acacia* Honey | *Acacia* spp. (**65.0%**) | None |
| **MA-S2-AP** | Mariashoni | April | *Acacia* Honey | *Acacia* spp. (**55.8%**) | *Tithonia diversifolia* (`17.8%`) |
| **MA-S3-AP** | Mariashoni | April | *Eucalyptus* Honey | *Eucalyptus* spp. (**56.5%**) | *Aspilia mossambicensis* (`16.8%`) |
| **NE-S1-AP** | Nessuit | April | *Croton* Honey | *Croton* spp. (**60.0%**) | None |
| **KA-S1-AU** | Kapkembu | August | *Albizia* Honey | *Albizia coriaria* (**47.1%**) | *Terminalia brownii* (`23.0%`), *Mangifera indica* (`17.4%`), *Croton* spp. (`16.3%`) |
| **KA-S2-AU** | Kapkembu | August | *Cordia* Honey | *Cordia abyssinica* (**56.0%**) | *Acacia* spp. (`18.6%`) |
| **MA-S1-AU** | Mariashoni | August | *Croton* Honey | *Croton* spp. (**50.2%**) | None |
| **KA-S1-DE** | Kapkembu | December | *Croton* Honey | *Croton* spp. (**66.4%**) | *Acacia* spp. (`28.8%`), *Leucas deflexa* (`19.0%`) |

---

## Multivariate Authentication Models

### Principal Component Analysis
![Saturation of Variables in Axes of First Two Principal Components](./images/Saturation_of_Variables_in_Axes_of_First_Two_Principal_Components.png)

* **Component 1 (`44.07%` variance, Eigenvalue `2.64`):** Driven by **Log Pollen Density** (`0.88`), **Season** (`-0.87`), **Pollen Types** (`0.86`), and **Honey Type** (`0.59`).
* **Component 2 (`23.60%` variance, Eigenvalue `1.42`):** Driven by **Sites / Mesoregion** (`-0.78`) and **Shannon-Weaver Diversity Index** (`0.73`).

### Ward Hierarchical Cluster Analysis
![Dendrogram from Cluster Analysis of 27 Honey Samples from Eastern Mau Forest](./images/Dendrogram_from_Cluster_Analysis_of_27_Honey_Samples_from_Eastern_Mau_Forest.png)

* Ward linkage clustering grouped all **April unifloral samples from Mariashoni (`MA-S1-AP`, `MA-S2-AP`, `MA-S3-AP`)** into an isolated cluster and separated dry-season **December batches (`KA-S2-DE`, `KA-S3-DE`, `NE-S1-DE`, `NE-S2-DE`)**.

---

## Author
**Dr. Philip Omondi Onyango, PhD**  
Department of Botany & Herbarium, Maseno University  
Melissopalynologist | Honey Authentication Expert | Forensic Palynology Consultant  
[← Back to Main Portfolio Hub](https://github.com)
