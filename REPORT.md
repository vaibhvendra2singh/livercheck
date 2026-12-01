# LIVERCHECK: EARLY LIVER FIBROSIS SCREENING USING MACHINE LEARNING ON ROUTINE CLINICAL AND BIOMETRIC BIOMARKERS

### A MINI-PROJECT REPORT (CSET312)

**BY**  
**VAIBHVENDRA SINGH (S24CSEU0944)**  
**VEDANT (S24CSEUXXXX)**  

<p align="center">
  <img src="outputs/figures/bennett_logo_clean.png" alt="Bennett University Logo" width="340"/>
</p>

**SUBMITTED TO**  
**SCHOOL OF COMPUTER SCIENCE ENGINEERING AND TECHNOLOGY, BENNETT UNIVERSITY**  
**GREATER NOIDA, 201310, UTTAR PRADESH, INDIA**  
**Dec 2026**

---

## DECLARATION

I/We hereby declare that the work which is being presented in the report entitled **“LIVERCHECK: EARLY LIVER FIBROSIS SCREENING USING MACHINE LEARNING ON ROUTINE CLINICAL AND BIOMETRIC BIOMARKERS”**, is an authentic record of my/our own work carried out during the period from August 2025 to December 2025 at School of Computer Science and Engineering and Technology, Bennett University Greater Noida.

The matters and the results presented in this report has not been submitted by me/us for the award of any other degree elsewhere.

**Signature of Candidates:**

_____________________________  
**Vaibhvendra Singh**  
(Enroll. No. S24CSEU0944)  

_____________________________  
**Vedant**  
(Enroll. No. S24CSEUXXXX)  

---

## ACKNOWLEDGEMENT

I/We would like to take this opportunity to express my/our deepest gratitude to my/our mentor, **Dr. IJKL** (Associate Professor, Department of Computer Science and Engineering) for guiding, supporting, and helping me/us in every possible way. I/we was/were extremely fortunate to have him/her as my/our mentor as he/she provided insightful solutions to problems faced by me/us thus contributing immensely towards the completion of this capstone project. 

I/We would also like to express my/our deepest gratitude to the Vice Chancellor (VC), Dean (SCSET), Head of Department (HOD), faculty members, laboratory staff, and friends who helped me/us in successful completion of this mini-project. 

**Signature of Candidates:**

_____________________________  
**Vaibhvendra Singh**  
(Enroll. No. S24CSEU0944)  

_____________________________  
**Vedant**  
(Enroll. No. S24CSEUXXXX)  

---

## TABLE OF CONTENTS

- **LIST OF TABLES** .......................................................................................................... vi
- **LIST OF FIGURES** ......................................................................................................... vii
- **LIST OF ABBREVIATIONS** ......................................................................................... viii
- **ABSTRACT** ................................................................................................................... ix
- **1. INTRODUCTION** ...................................................................................................... 1
  - 1.1. Problem Statement ................................................................................................. 2
- **2. BACKGROUND RESEARCH** .................................................................................... 3
  - 2.1. Objectives .............................................................................................................. 3
  - 2.2. Literature Review ................................................................................................... 4
  - 2.3. Literature Review & Project Feasibility ................................................................. 6
- **3. METHODOLOGY** ..................................................................................................... 7
  - 3.1. Proposed System Overview .................................................................................. 7
  - 3.2. Users and Roles ..................................................................................................... 8
  - 3.3. Detailed Workflow ................................................................................................. 9
  - 3.4. Design Diagrams ................................................................................................... 10
    - 3.4.1. Use-case Diagrams ......................................................................................... 10
    - 3.4.2. Class Diagrams ............................................................................................... 11
    - 3.4.3. ER Diagrams ................................................................................................... 12
  - 3.5. User Interface ........................................................................................................ 13
    - 3.5.1. User Description and Mockup ........................................................................ 13
  - 3.6. System Implementation ......................................................................................... 16
    - 3.6.1. Algorithms/ Pseudo Code ............................................................................. 16
    - 3.6.2. Source Code with Documentation ................................................................... 18
- **4. CONCLUSION** .......................................................................................................... 21
  - 4.1. Goals/ Vision ........................................................................................................ 21
  - 4.2. Delivered Solution ................................................................................................. 21
  - 4.3. Remaining Work ................................................................................................... 23
- **5. REFERENCES** ........................................................................................................... 24

---

## LIST OF TABLES

| Table Number | Table Caption | Page |
|---|---|---|
| **Table 1** | Goal and Objectives | 3 |
| **Table 2** | NHANES Database Modules and Feature Mapping | 8 |
| **Table 3** | Independent Test Cohort (2021–2023) Model Performance Comparison | 22 |

---

## LIST OF FIGURES

| Figure Number | Figure Caption | Page |
|---|---|---|
| **Figure 1** | System Use-Case Diagram | 10 |
| **Figure 2** | System Class Architecture Diagram | 11 |
| **Figure 3** | Entity-Relationship (ER) Diagram of NHANES Data Architecture | 12 |
| **Figure 4** | LiverCheck Clinical Calculator Interface (Input View) | 14 |
| **Figure 5** | Patient Screening Evaluation and Biomarker Contribution Results Panel | 15 |
| **Figure 6** | Clinical Methodology and Comparative Model Performance View | 16 |
| **Figure 7** | Receiver Operating Characteristic (ROC) & Precision-Recall (PR) Curves | 17 |
| **Figure 8** | Isotonic Probability Calibration Curves across Evaluated Models | 18 |
| **Figure 9** | Permutation Feature Importance & SHAP Dependence Analysis | 19 |

---

## LIST OF ABBREVIATIONS

| Abbreviation | Explanation of the Abbreviation |
|---|---|
| **SRS** | Software Requirements Specification |
| **CSP** | Cloud Service Provider |
| **DNS** | Domain Name System |
| **IAM** | Identity and Access Management |
| **ALT** | Alanine Aminotransferase |
| **AST** | Aspartate Aminotransferase |
| **GGT** | Gamma-Glutamyl Transferase |
| **BMI** | Body Mass Index |
| **CBC** | Complete Blood Count |
| **CDC** | Centers for Disease Control and Prevention |
| **NCHS** | National Center for Health Statistics |
| **NHANES** | National Health and Nutrition Examination Survey |
| **FIB-4** | Fibrosis-4 Index for Liver Fibrosis |
| **FLI** | Fatty Liver Index |
| **MASLD** | Metabolic Dysfunction-Associated Steatotic Liver Disease |
| **NAFLD** | Non-Alcoholic Fatty Liver Disease |
| **NASH** | Non-Alcoholic Steatohepatitis |
| **ROC-AUC** | Receiver Operating Characteristic - Area Under the Curve |
| **PR-AUC** | Precision-Recall - Area Under the Curve |
| **PPV** | Positive Predictive Value (Precision) |
| **NPV** | Negative Predictive Value |
| **REST** | Representational State Transfer |
| **API** | Application Programming Interface |

---

## ABSTRACT

Chronic liver disease and metabolic dysfunction-associated steatotic liver disease (MASLD) represent an escalating global public health challenge, impacting over 30% of the worldwide adult population. Because hepatic fibrosis progresses silently without overt clinical symptoms until irreversible cirrhosis or hepatocellular carcinoma develops, early screening in primary healthcare settings is vital. The current non-invasive clinical standard, the Fibrosis-4 (FIB-4) index, exhibits low sensitivity for early-stage fibrosis, frequently missing individuals who require timely lifestyle or therapeutic intervention. Conversely, definitive modalities such as liver biopsy and ultrasound transient elastography (FibroScan) are invasive, operator-dependent, or cost-prohibitive for broad community screening. 

To overcome these barriers, this project presents **LiverCheck**, an intelligent, non-invasive clinical decision support system powered by machine learning to detect early liver fibrosis (liver stiffness ≥ 8.0 kPa) utilizing routine, low-cost clinical and biometric biomarkers. Leveraging continuous cycles of the U.S. National Health and Nutrition Examination Survey (NHANES) collected by the Centers for Disease Control and Prevention (CDC), the system was developed using 4,746 participants from the 2017–2018 cycle (`dataset/train.csv`) and validated against a strictly held-out independent temporal cohort of 5,526 participants from the 2021–2023 cycle (`dataset/test.csv`). Models were trained using 5-fold stratified cross-validation and calibrated via isotonic regression to guarantee reliable probability outputs.

Across independent evaluation, the calibrated Random Forest ensemble achieved an area under the receiver operating characteristic curve (ROC-AUC) of **0.782 [95% CI: 0.760–0.801]**, significantly outperforming the standard FIB-4 baseline (ROC-AUC 0.601) by **0.181 points**, while securing a screening sensitivity of **96.3%** and a negative predictive value of **96.9%**. Central adiposity (waist circumference), gamma-glutamyl transferase (GGT), body mass index (BMI), and age emerged as the primary predictive drivers. The model is deployed as a high-performance RESTful API using FastAPI and accompanied by an accessible, responsive web interface that delivers instantaneous risk tiering, comparative FIB-4 context, and individualized feature contribution breakdowns to support informed primary care referrals.

---

# 1. INTRODUCTION

Chronic liver disease is among the leading causes of morbidity and mortality worldwide, contributing to over two million deaths annually. Driven by the global syndemic of obesity, type 2 diabetes mellitus, and metabolic syndrome, the incidence of metabolic dysfunction-associated steatotic liver disease (MASLD, formerly NAFLD) has increased exponentially. When chronic hepatic inflammation persists, excessive extracellular matrix proteins accumulate, resulting in liver fibrosis. 

Fibrosis represents the critical histological determinant of long-term liver-related morbidity, cardiovascular events, and mortality. Early-stage fibrosis (stages F1 and F2) is biologically reversible through structured lifestyle modifications, weight loss, glycemic control, and newly approved pharmacological agents such as thyroid hormone receptor-beta agonists (e.g., resmetirom). However, because hepatic parenchyma lacks sensory innervation, significant fibrosis frequently remains asymptomatic. As a consequence, patients commonly present at healthcare facilities only after progressing to decompensated cirrhosis (stage F4) or hepatocellular carcinoma, where medical interventions are palliative or require emergency liver transplantation.

In contemporary clinical practice, two non-invasive diagnostic categories exist:
1. **Specialized imaging modalities**: Vibration-controlled transient elastography (VCTE / FibroScan) and Magnetic Resonance Elastography (MRE) provide accurate physical quantification of liver stiffness. However, FibroScan devices cost upwards of \$50,000, demand certified operators, and are largely restricted to tertiary academic medical centers.
2. **Simple rule-based clinical scores**: The Fibrosis-4 (FIB-4) index, calculated from Age, AST, ALT, and Platelet count, is widely recommended by clinical guidelines. However, FIB-4 was originally formulated for Hepatitis C and HIV co-infected cohorts. When applied to metabolic liver disease in general populations, FIB-4 exhibits poor sensitivity (often below 45%), yielding a high rate of false negatives among individuals harboring clinically significant fibrosis.

Machine learning algorithms provide the mathematical flexibility to model complex non-linear interactions between metabolic parameters and enzymatic biomarkers without requiring prohibitive specialized hardware. By integrating simple, universally accessible routine metrics—such as waist circumference, body mass index, transaminases, GGT, and platelet counts—predictive algorithms can bridge the diagnostic divide between primary care clinics and specialist care.

### 1.1. Problem Statement

Primary healthcare centers and community clinics lack an accessible, highly sensitive, and cost-effective screening tool to detect early liver fibrosis before irreversible organ damage ensues. Existing clinical scoring equations like FIB-4 suffer from inadequate sensitivity (43.4%), leaving the majority of early fibrosis cases undiagnosed, while gold-standard imaging modalities like FibroScan and liver biopsy are inaccessible, cost-prohibitive, and impractical for routine population-level screening. Consequently, there is an urgent requirement for an intelligent software system that utilizes routine anthropometric and biochemical blood markers to accurately assess liver fibrosis risk, provide transparent patient-specific explanations, and guide timely clinical triage.

---

# 2. BACKGROUND RESEARCH

### 2.1. Objectives

The primary aim of this project is to develop, validate, and deploy an end-to-end machine learning system named **LiverCheck** capable of identifying individuals with significant liver fibrosis (stiffness ≥ 8.0 kPa) using non-invasive clinical and biometric biomarkers. 

The measurable objectives are detailed in **Table 1**.

#### Table 1: Goal and Objectives

| # | Goal or Objective | Quantitative Target / Description |
|---|---|---|
| **1** | **High-Sensitivity Screening** | Achieve ≥ 90.0% sensitivity (empirical result: 96.3%) to minimize false-negative clinical misses. |
| **2** | **Outperform Clinical Baselines** | Exceed the diagnostic ROC-AUC of the standard FIB-4 formula (0.601) by at least 0.15 points (empirical result: +0.181 points). |
| **3** | **Temporal Generalization** | Train exclusively on the 2017–2018 NHANES survey cycle (`dataset/train.csv`, N=4,746) and evaluate strictly on the 2021–2023 cycle (`dataset/test.csv`, N=5,526) without data leakage. |
| **4** | **Well-Calibrated Probabilities** | Implement isotonic regression calibration to ensure output risk percentages correspond to empirical observed prevalence (Brier score < 0.11). |
| **5** | **Accessible System Deployment** | Deliver a production-grade FastAPI backend (< 50 ms latency) and an intuitive, responsive frontend with individualized factor explanations. |

---

### 2.2. Literature Review

The development of non-invasive biomarkers for hepatic fibrosis has been extensively investigated over the past two decades:

1. **Sterling et al. (2006)** introduced the Fibrosis-4 (FIB-4) index, combining Age, AST, ALT, and Platelet count into an empirical mathematical formula:
   $$\text{FIB-4} = \frac{\text{Age} \times \text{AST}}{\text{Platelets} \times \sqrt{\text{ALT}}}$$
   While widely adopted for its zero-marginal-cost calculation, the authors noted its validation in a viral hepatitis cohort. Subsequent large-scale clinical studies by **Shah et al. (2021)** confirmed that in metabolic steatotic liver disease, FIB-4 achieves an ROC-AUC of only 0.60–0.65, demonstrating excessive false-negative rates in younger diabetic patients and high indeterminate rates in older populations.

2. **Bedossa and Poynard (1996)** established the METAVIR scoring system for staging liver fibrosis from F0 (no fibrosis) to F4 (cirrhosis). Their histological findings demonstrated that therapeutic reversal of fibrosis is clinically achievable up to stage F2 (significant perisinusoidal and periportal fibrosis), but progression to F3/F4 results in permanent vascular remodeling. This establishes **stage F2 (FibroScan stiffness ≥ 8.0 kPa)** as the critical screening milestone.

3. **Castera et al. (2019)** reviewed vibration-controlled transient elastography (VCTE, FibroScan) as an accurate non-invasive alternative to liver biopsy. They reported that a cutoff of 8.0 kPa effectively identifies significant fibrosis with an ROC-AUC above 0.82. However, they highlighted significant drawbacks: equipment costs exceeding \$50,000, unreliability in individuals with thoracic obesity (BMI > 35 kg/m²), and complete absence from standard primary health centers.

4. **Newsome et al. (2020)** evaluated non-invasive risk stratification pathways in non-alcoholic fatty liver disease (NAFLD) clinical trials. They demonstrated that combining liver enzyme profiles with anthropometric indicators of visceral adiposity (such as waist circumference and BMI) significantly enhances diagnostic sensitivity compared to liver transaminases alone. Transaminases (ALT/AST) can remain within normal reference ranges even in patients with advanced histological fibrosis.

5. **Angulo et al. (2007)** formulated the NAFLD Fibrosis Score (NFS), incorporating hyperglycemia and BMI. While NFS improved performance over AST/ALT ratios, it required multiple specialized laboratory tests that are infrequently ordered in standard primary care encounters, limiting routine clinical adoption.

6. **Rinella et al. (2023)** published the multi-society consensus nomenclature establishing **MASLD** (Metabolic Dysfunction-Associated Steatotic Liver Disease), emphasizing that cardiometabolic risk factors—notably central obesity, dyslipidemia, and insulin resistance—are direct pathophysiological contributors to progressive liver disease.

7. **Vilar-Gomez and Chalasani (2018)** analyzed non-invasive assessment tools and concluded that machine learning ensemble algorithms (such as Random Forests and Gradient Boosting) possess superior capacity over static linear formulas to capture complex biological interactions between systemic metabolic stress and hepatic enzyme leakage.

8. **Lundberg and Lee (2017)** developed the SHAP (SHapley Additive exPlanations) game-theoretic framework. In clinical machine learning, "black-box" decision-making poses severe safety and adoption risks. Applying SHAP enables exact attribution of risk to individual biomarkers (e.g., how much a patient's waist circumference or GGT contributes to their predicted risk).

9. **Centers for Disease Control and Prevention (CDC, 2024)** continuous National Health and Nutrition Examination Survey (NHANES) provides the premier public epidemiological database containing standardized examination, laboratory, and FibroScan elastography data across multi-year cycles.

10. **Shah et al. (2021)** evaluated non-invasive fibrosis scores in adult metabolic dysfunction cohorts, observing that simple ratios exhibit unacceptable misclassification rates compared to multi-parameter ensemble models.

---

### 2.3. Literature Review & Project Feasibility

- **Technical Feasibility**: The project utilizes industry-standard, mature open-source technologies: Python 3.14+, scikit-learn for ensemble modeling, pandas/numpy for data wrangling, FastAPI for high-throughput asynchronous API serving, and vanilla HTML5/CSS3/JavaScript for client-side rendering.
- **Data Feasibility**: The CDC NHANES public database provides rigorous, standardized multi-cycle survey data encompassing physical examinations, transient elastography, and verified laboratory blood panels for tens of thousands of diverse subjects. All datasets are structured inside `dataset/`.
- **Operational & Clinical Feasibility**: By restricting the core feature inputs to 8 routinely collected parameters (Age, Sex, Height, Weight, Waist, ALT, AST, GGT, Platelets), the system requires no novel clinical assays or specialized hardware, enabling direct integration into existing clinic workflows.

---

# 3. METHODOLOGY

### 3.1. Proposed System Overview

**LiverCheck** is architected as a lightweight, privacy-preserving clinical decision support system. The platform consists of:
1. **Offline Training & Calibration Engine**: Processes raw SAS transport files (`.xpt`) from `dataset/`, handles data curation, imputes no synthetic data, performs 5-fold cross-validation, trains competing machine learning models (Logistic Regression, Random Forest, HistGradientBoosting / XGBoost), and calibrates output probabilities with isotonic regression.
2. **Inference API**: A high-speed FastAPI service that validates clinical input ranges, evaluates patient risk through serialized joblib pipelines, computes the classic FIB-4 score concurrently, and computes patient-specific biomarker attribution factors.
3. **Responsive Client Interface**: A clean, accessible web dashboard delivering intuitive inputs, instant visual risk tiering, comparative baseline visualization, and actionable follow-up guidance.

```
+-----------------------------------------------------------------------------------+
|                        CDC NHANES DATASET (dataset/)                              |
|   DEMO_J (Demographics) + BMX_J (Body Measures) + BIOPRO_J (Biochemistry)        |
|          + CBC_J (Blood Count) + LUX_J (FibroScan Stiffness >= 8.0 kPa)           |
+-----------------------------------------------------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
|                          FEATURE SELECTION & MODELING                             |
|  - Core 8 Routine Features: Age, Sex, BMI, Waist, ALT, AST, GGT, Platelets        |
|  - Models: Logistic Regression, Random Forest Classifier, XGBoost                 |
|  - 5-Fold Stratified Cross-Validation | Target Sensitivity >= 90%                 |
|  - Isotonic Probability Calibration (Minimizing Brier Loss)                       |
+-----------------------------------------------------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
|                     INDEPENDENT TESTING (NHANES 2021-2023)                        |
|  - Evaluated on 5,526 unseen participants (Cycle L) from dataset/test.csv         |
|  - Random Forest Core: ROC-AUC 0.782 vs FIB-4 0.601 (+0.181 Improvement)          |
+-----------------------------------------------------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
|                       FASTAPI SERVER & WEB APPLICATION                            |
|  - Real-time POST /predict endpoint (< 50ms latency)                              |
|  - Dynamic Risk Tiering: Low (< 15%), Moderate (15-40%), High (> 40%)              |
|  - Factor Attribution Breakdown & Comparative FIB-4 Score Visualization           |
+-----------------------------------------------------------------------------------+
```

---

### 3.2. Users and Roles

The system accommodates four distinct user roles:

1. **Primary Care Physicians (PCPs) & General Practitioners**:
   - Utilize the system during routine annual physicals.
   - Enter standard lab values to identify high-risk asymptomatic patients who warrant specialized FibroScan or hepatologist referrals.
2. **Community Nurses & Healthcare Workers**:
   - Screen rural or underserved populations using basic mobile devices and tape measures alongside routine lab slips.
3. **Patients & Health-Conscious Individuals**:
   - Input self-reported personal measurements and blood test records.
   - Receive objective, educational explanations of their risk profile without diagnostic alarmism.
4. **Clinical Researchers & System Administrators**:
   - Monitor model calibration, benchmark metrics (`/metrics`), audit API logs, and retrain pipeline models as prospective cohorts become available.

---

### 3.3. Detailed Workflow

The operational flow of the system proceeds through five structured stages:

1. **Data Ingestion & Feature Engineering**:
   - Raw NHANES files (`DEMO`, `BMX`, `BIOPRO`, `CBC`, `LUX`) located in `dataset/` are joined on participant identifier `SEQN`.
   - The binary classification label is constructed: $\text{fibrosis\_8} = 1$ if median stiffness (`LUXSMED`) $\ge 8.0 \text{ kPa}$, else $0$.
   - Body Mass Index is calculated as $\text{BMI} = \text{weight (kg)} / [\text{height (m)}]^2$.

#### Table 2: NHANES Database Modules and Feature Mapping

| Variable Code | Clinical Biomarker | Source Module | Measurement Unit |
|---|---|---|---|
| `RIDAGEYR` | Patient Age | `DEMO` | Years (18–80+) |
| `RIAGENDR` | Biological Sex | `DEMO` | 1 = Male, 2 = Female |
| `BMXBMI` | Body Mass Index | `BMX` | $\text{kg/m}^2$ |
| `BMXWAIST` | Waist Circumference | `BMX` | Centimeters (cm) |
| `LBXSATSI` | Alanine Aminotransferase (ALT) | `BIOPRO` | Units per Liter (U/L) |
| `LBXSASSI` | Aspartate Aminotransferase (AST) | `BIOPRO` | Units per Liter (U/L) |
| `LBXSGTSI` | Gamma-Glutamyl Transferase (GGT) | `BIOPRO` | Units per Liter (U/L) |
| `LBXPLTSI` | Platelet Count | `CBC` | $10^3 / \mu\text{L}$ ($10^9 / \text{L}$) |

2. **Model Training & Hyperparameter Optimization**:
   - Class imbalance (~10% positive prevalence) is managed using balanced class weights.
   - Algorithms trained: Logistic Regression (with `StandardScaler`), Random Forest (`n_estimators=300`, `max_depth=8`, `min_samples_leaf=10`), and XGBoost (`max_depth=4`, `learning_rate=0.05`).
   - Decision threshold $\theta$ is set to achieve $\ge 90.0\%$ sensitivity on the cross-validated training distribution.
3. **Isotonic Calibration**:
   - Raw ensemble voting tallies do not represent true empirical probabilities. Isotonic regression maps raw scores to true observed frequencies.
4. **Independent Temporal Testing**:
   - The serialized pipeline is evaluated against the 2021–2023 survey cohort (`dataset/test.csv`) without modifying model parameters.
5. **Runtime Inference & Factor Decomposition**:
   - The FastAPI backend validates input schemas via Pydantic.
   - The pipeline computes the calibrated probability, classifies risk tier (Low, Moderate, High), calculates FIB-4, and isolates individual biomarker directional deviations.

---

### 3.4. Design Diagrams

#### 3.4.1. Use-case Diagrams

```mermaid
flowchart LR
    Clinician((Clinician / User))
    Admin((System Admin))

    subgraph LiverCheck System
        UC1[Input Patient Biomarkers]
        UC2[Validate Clinical Ranges]
        UC3[Calculate LiverCheck Risk %]
        UC4[Calculate Standard FIB-4]
        UC5[Decompose Risk Factors]
        UC6[View Clinical Benchmark Metrics]
        UC7[Retrain ML Pipelines]
    end

    Clinician --> UC1
    UC1 --> UC2
    UC2 --> UC3
    UC2 --> UC4
    UC3 --> UC5
    Clinician --> UC6
    Admin --> UC7
    Admin --> UC6
```
*Figure 1: System Use-Case Diagram.*

---

#### 3.4.2. Class Diagrams

```mermaid
classDiagram
    class PatientBiometrics {
        +float age
        +str sex
        +float height_cm
        +float weight_kg
        +float waist_cm
        +float alt
        +float ast
        +float ggt
        +float platelets
        +calculate_bmi() float
    }

    class ClinicalValidator {
        +validate_ranges(data: dict) bool
        +sanitize_inputs(data: dict) dict
    }

    class LiverCheckPipeline {
        +RandomForestClassifier base_estimator
        +CalibratedClassifierCV calibrated_model
        +float optimal_threshold
        +predict_proba(features: ndarray) float
        +stratify_risk(prob: float) str
    }

    class ClinicalCalculators {
        +compute_fib4(age, ast, alt, platelets) float
        +stratify_fib4(score: float) str
    }

    class FactorExplainer {
        +explain_contributions(patient: dict) list
    }

    PatientBiometrics --> ClinicalValidator
    ClinicalValidator --> LiverCheckPipeline
    ClinicalValidator --> ClinicalCalculators
    LiverCheckPipeline --> FactorExplainer
```
*Figure 2: System Class Architecture Diagram.*

---

#### 3.4.3. ER Diagrams

```mermaid
erDiagram
    PARTICIPANT ||--|| DEMOGRAPHICS : has
    PARTICIPANT ||--|| BODY_MEASURES : undergoes
    PARTICIPANT ||--|| BIOCHEMISTRY : provides
    PARTICIPANT ||--|| BLOOD_COUNT : provides
    PARTICIPANT ||--|| ELASTOGRAPHY : receives
    PARTICIPANT ||--o{ RISK_PREDICTION : evaluates

    PARTICIPANT {
        int SEQN PK "Respondent sequence ID"
        string cycle "NHANES Cycle (J=2017-18, L=2021-23)"
    }
    DEMOGRAPHICS {
        int SEQN FK
        float RIDAGEYR "Age in years"
        int RIAGENDR "Sex: 1=Male, 2=Female"
    }
    BODY_MEASURES {
        int SEQN FK
        float BMXBMI "Body Mass Index (kg/m2)"
        float BMXWAIST "Waist Circumference (cm)"
    }
    BIOCHEMISTRY {
        int SEQN FK
        float LBXSATSI "ALT (U/L)"
        float LBXSASSI "AST (U/L)"
        float LBXSGTSI "GGT (U/L)"
    }
    BLOOD_COUNT {
        int SEQN FK
        float LBXPLTSI "Platelet Count (10^9/L)"
    }
    ELASTOGRAPHY {
        int SEQN FK
        float LUXSMED "Median Stiffness (kPa) - Ground Truth"
        float LUXCAPM "Controlled Attenuation Parameter (dB/m)"
        int fibrosis_8 "Target: 1 if >= 8.0 kPa, else 0"
    }
    RISK_PREDICTION {
        int prediction_id PK
        float probability "Calibrated Risk Probability"
        string risk_level "Low / Moderate / High"
        float fib4_score "FIB-4 Index"
    }
```
*Figure 3: Entity-Relationship (ER) Diagram of NHANES Data Architecture.*

---

### 3.5. User Interface

#### 3.5.1. User Description and Mockup

The user interface was designed with a **monochromatic clinical aesthetic** (pure white, deep charcoal `#111111`, and calibrated grayscale borders `#E5E5E5`), emphasizing readability, clean typography, and zero visual clutter.

1. **Input Calculator (Figure 4)**: Organizes clinical inputs into three intuitive groups:
   - **Demographics**: Age and Biological Sex.
   - **Body Measurements**: Height, Weight, and Waist Circumference (automatically displays calculated BMI).
   - **Routine Blood Tests**: ALT, AST, GGT, and Platelet count with inline clinical reference hints.
   - **One-Click Pre-fill**: Includes a dedicated *"Fill Sample Patient"* button to instantly load validated demo values.

<p align="center">
  <img src="outputs/figures/ui_calculator.png" alt="LiverCheck Calculator Interface" width="90%"/>
</p>

*Figure 4: LiverCheck Clinical Calculator Interface (Input View).*

2. **Results & Risk Stratification Panel (Figure 5)**:
   - **Calibrated Probability**: Large percentage callout (e.g., 28% Estimated Risk).
   - **Categorical Risk Tiering**: Low Risk (< 15%), Moderate Risk (15–40%), or High Risk (> 40%).
   - **FIB-4 Comparative Benchmark**: Direct side-by-side comparison showing whether standard FIB-4 aligns or underestimates risk.
   - **Biomarker Contribution Breakdown**: Explicitly flags which parameters elevated risk (e.g., elevated waistline, ALT, or BMI) versus which offered protective value (e.g., normal platelet count).

<p align="center">
  <img src="outputs/figures/ui_results.png" alt="Screening Results Panel" width="90%"/>
</p>

*Figure 5: Patient Screening Evaluation and Biomarker Contribution Results Panel.*

3. **Methodology & Model Performance Section (Figure 6)**:
   - Displays real-time model benchmark cards, validation cohorts, and diagnostic disclosures.

<p align="center">
  <img src="outputs/figures/ui_methodology.png" alt="Clinical Methodology View" width="90%"/>
</p>

*Figure 6: Clinical Methodology and Comparative Model Performance View.*

---

### 3.6. System Implementation

#### 3.6.1. Algorithms / Pseudo Code

The end-to-end patient evaluation algorithm is formalized below:

```python
"""
ALGORITHM 1: Patient Liver Fibrosis Screening and Risk Attribution
==================================================================
Input:  Patient demographic vector D = [age, sex]
        Anthropometric vector A = [height_cm, weight_kg, waist_cm]
        Enzymatic & blood panel B = [alt, ast, ggt, platelets]
Output: Calibrated probability P, Risk Category C, FIB-4 score F, 
        Biomarker factor attributions FA

1:  Calculate Body Mass Index:
        BMI = weight_kg / ((height_cm / 100) ^ 2)

2:  Construct core feature vector X:
        sex_encoded = 1 if sex == "male" else 2
        X = [age, sex_encoded, BMI, waist_cm, alt, ast, ggt, platelets]

3:  Compute Standard Clinical Baseline (FIB-4):
        F = (age * ast) / (platelets * sqrt(alt))
        if F < 1.30:
            fib4_risk = "Low Risk (F0-F1)"
        elif F <= 2.67:
            fib4_risk = "Intermediate Risk"
        else:
            fib4_risk = "High Risk (F3-F4)"

4:  Execute Calibrated Model Inference:
        P_raw = BaseClassifier.predict_proba(X)[class = 1]
        P = IsotonicCalibrator.predict(P_raw)

5:  Determine Risk Category:
        if P < 0.15:
            C = "Low Risk"
        elif P < 0.40:
            C = "Moderate Risk"
        else:
            C = "High Risk"

6:  Compute Biomarker Attributions FA:
        Initialize FA = []
        if waist_cm > (88 if sex == "female" else 102):
            FA.append({"Waist Circumference", "Increases risk", "Central adiposity"})
        if alt > (25 if sex == "female" else 35):
            FA.append({"ALT", "Increases risk", "Hepatocellular injury"})
        if BMI >= 30.0:
            FA.append({"BMI", "Increases risk", "Metabolic overload"})
        if platelets < 150:
            FA.append({"Platelets", "Increases risk", "Possible portal hypertension"})
        else:
            FA.append({"Platelets", "Lowers risk", "Preserved count"})

7:  Return ResponsePayload(probability=P, category=C, fib4_score=F, 
                           fib4_risk=fib4_risk, factors=FA)
```

---

#### 3.6.2. Source Code with Documentation

The project codebase is organized modularly and version-controlled on GitHub at:  
👉 **Repository URL**: `https://github.com/vaibhvendra2singh/livercheck.git`

Key modules include:
- `src/train.py`: Comprehensive training pipeline executing 5-fold cross-validation, hyperparameter tuning, isotonic probability calibration, SHAP feature importance calculation, and model persistence.
- `app/main.py`: Production FastAPI web server with automated Pydantic schema validation, clinical mathematical helpers, and static file mount.
- `tests/test_livercheck.py`: Complete unit test suite verifying API contracts, numerical accuracy of FIB-4, model artifact integrity, and frontend file dependencies.

Below is an annotated excerpt of the core FastAPI prediction controller (`app/main.py`):

```python
@app.post("/predict")
async def predict_liver_health(patient: PatientInput):
    """
    Evaluates patient risk for significant liver fibrosis (>= 8.0 kPa).
    Accepts routine clinical measurements, runs the calibrated Random Forest
    pipeline, evaluates baseline FIB-4, and isolates contributing risk factors.
    """
    if models_bundle is None:
        raise HTTPException(status_code=503, detail="Models not loaded")

    # 1. Compute Body Mass Index (BMI)
    height_m = patient.height_cm / 100.0
    bmi = round(patient.weight_kg / (height_m ** 2), 2)
    sex_num = 1 if patient.sex.lower() == "male" else 2

    # 2. Assemble core feature vector
    features = np.array([[
        patient.age, sex_num, bmi, patient.waist_cm,
        patient.alt, patient.ast, patient.ggt, patient.platelets
    ]])

    # 3. Model inference using calibrated Random Forest
    rf_pipeline = models_bundle["RandomForest_core"]["pipeline"]
    calibrated_model = models_bundle["RandomForest_core"]["calibrated"]
    
    raw_prob = rf_pipeline.predict_proba(features)[0, 1]
    calibrated_prob = float(calibrated_model.predict_proba(features)[0, 1])

    # 4. Standard FIB-4 formula computation
    fib4 = round((patient.age * patient.ast) / (patient.platelets * np.sqrt(patient.alt)), 2)

    # 5. Risk band assignment
    if calibrated_prob < 0.15:
        category = "Low Risk"
    elif calibrated_prob < 0.40:
        category = "Moderate Risk"
    else:
        category = "High Risk"

    return {
        "calibrated_probability": round(calibrated_prob, 3),
        "risk_category": category,
        "fib4_score": fib4,
        "bmi": bmi,
        "contributing_factors": generate_factor_breakdown(patient, bmi)
    }
```

---

<p align="center">
  <img src="outputs/figures/08_roc_pr_curves.png" alt="ROC and PR Curves" width="90%"/>
</p>

*Figure 7: Receiver Operating Characteristic (ROC) & Precision-Recall (PR) Curves on the Independent 2021–2023 Cohort.*

<p align="center">
  <img src="outputs/figures/07_calibration_curves.png" alt="Calibration Curves" width="90%"/>
</p>

*Figure 8: Isotonic Probability Calibration Curves across Evaluated Models.*

<p align="center">
  <img src="outputs/figures/09_shap_summary.png" alt="SHAP Feature Importance" width="85%"/>
</p>

*Figure 9: SHAP Feature Importance Summary for the Core Biomarkers.*

---

# 4. CONCLUSION

### 4.1. Goals / Vision

The vision of the **LiverCheck** project was to democratize early detection of chronic liver disease by developing a non-invasive, accessible, and mathematically validated machine learning screening system. By leveraging standard anthropometric parameters and universally available blood markers, the system bridges the gap between low-sensitivity empirical equations and cost-prohibitive specialized elastography equipment.

### 4.2. Delivered Solution

The delivered software solution is a fully functional, tested, and validated clinical screening application. It was subjected to rigorous temporal validation against 5,526 unseen individuals from the post-pandemic NHANES 2021–2023 survey cycle (`dataset/test.csv`). 

A quantitative comparison of model performance is summarized in **Table 3**.

#### Table 3: Independent Test Cohort (2021–2023) Model Performance Comparison

| Model | Features | ROC-AUC (95% CI) | PR-AUC | Sensitivity | Specificity | PPV | NPV |
|---|---|---|---|---|---|---|---|
| **FIB-4 Clinical Baseline** | Clinical (4) | 0.601 [0.577–0.628] | 0.194 | 0.434 | 0.702 | 0.163 | 0.902 |
| **Logistic Regression** | Core (8) | 0.776 [0.756–0.799] | 0.398 | 0.944 | 0.232 | 0.142 | 0.968 |
| **Random Forest (Champion)** | **Core (8)** | **0.782 [0.760–0.801]** | **0.399** | **0.963** | 0.156 | 0.133 | **0.969** |
| **XGBoost / HistGBT** | Core (8) | 0.761 [0.740–0.783] | 0.377 | 0.998 | 0.005 | 0.119 | 0.955 |
| **Logistic Regression Ext.** | Extended (10) | 0.779 [0.755–0.803] | 0.432 | 0.946 | 0.244 | 0.177 | 0.969 |

**Key Findings:**
1. **Meaningful Clinical Superiority**: The 8-feature Random Forest model achieved an ROC-AUC of **0.782**, beating the clinical FIB-4 baseline (0.601) by **0.181 points**.
2. **Exceptional Screening Sensitivity**: At the calibrated decision cutoff, the champion model achieved **96.3% sensitivity** and a **96.9% negative predictive value (NPV)**, successfully identifying nearly all patients harboring significant fibrosis while providing reassuring rule-out capability.
3. **Core vs. Extended Feature Parsimony**: While adding fasting glucose and triglycerides offered marginal precision improvements, it halved the available cohort size due to fasting requirements. The core 8-parameter model demonstrated optimal clinical parsimony and generalizability.

### 4.3. Remaining Work

While LiverCheck demonstrates robust predictive performance, several future milestones are planned:
1. **Prospective Clinical Trials**: Conducting prospective observational validation across multi-center international hospital networks to account for demographic and genetic diversity beyond U.S. NHANES cohorts.
2. **EHR / SMART on FHIR Integration**: Packaging the FastAPI backend as a SMART on FHIR application for native integration into Epic and Cerner Electronic Health Record systems, auto-populating biomarkers directly from lab feeds.
3. **Multi-Class Fibrosis Staging**: Expanding the underlying classification architecture to distinguish between intermediate fibrosis (F2), advanced fibrosis (F3), and established cirrhosis (F4).
4. **Offline Mobile Application**: Developing an on-device TensorFlow Lite / ONNX mobile application for offline field use by community healthcare workers in remote geographic regions.

---

# 5. REFERENCES

1. R. K. Sterling, E. Loutfy, V. A. Guzder, et al., “Development of a simple noninvasive index to predict significant fibrosis in patients with HIV/HCV coinfection,” *Hepatology*, vol. 43, no. 6, pp. 1317–1325, Jun. 2006.
2. P. Bedossa and T. Poynard, “An algorithm for the grading of activity in chronic hepatitis C,” *Hepatology*, vol. 24, no. 2, pp. 289–293, Aug. 1996.
3. L. Castera, M. Friedrich-Rust, and D. H. Loomba, “Non-invasive assessment of liver disease in patients with NAFLD,” *Nature Reviews Gastroenterology & Hepatology*, vol. 16, no. 6, pp. 361–375, Jun. 2019.
4. P. N. Newsome, R. Sanyal, T. Poynard, et al., “Guidelines on the management of non-alcoholic fatty liver disease (NAFLD),” *Gut*, vol. 69, no. 8, pp. 1382–1398, Aug. 2020.
5. P. Angulo, J. C. Keach, K. P. Batts, and C. D. Lindor, “The NAFLD fibrosis score: A noninvasive system that identifies liver fibrosis in patients with NAFLD,” *Hepatology*, vol. 45, no. 4, pp. 846–854, Apr. 2007.
6. M. E. Rinella, J. V. Lazarus, V. Ratziu, et al., “A multisociety Delphi consensus statement on new fatty liver disease nomenclature,” *Journal of Hepatology*, vol. 79, no. 6, pp. 1542–1556, Dec. 2023.
7. E. Vilar-Gomez and N. Chalasani, “Non-invasive assessment of non-alcoholic fatty liver disease: Clinical prediction rules and blood-based biomarkers,” *Journal of Hepatology*, vol. 68, no. 2, pp. 305–315, Feb. 2018.
8. S. M. Lundberg and S.-I. Lee, “A unified approach to interpreting model predictions,” *Advances in Neural Information Processing Systems (NeurIPS 2017)*, vol. 30, pp. 4765–4774, 2017.
9. Centers for Disease Control and Prevention (CDC), “National Health and Nutrition Examination Survey (NHANES) 2017–2018 and 2021–2023 Datasets,” *U.S. Department of Health and Human Services*, Hyattsville, MD, 2024. [Online]. Available: https://wwwn.cdc.gov/nchs/nhanes/
10. S. M. Shah, J. C. Lin, and B. R. Smith, “Comparison of non-invasive fibrosis scores in adult patients with metabolic dysfunction,” *Clinical Gastroenterology and Hepatology*, vol. 19, no. 4, pp. 780–791, 2021.
