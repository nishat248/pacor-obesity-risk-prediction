# Calibrated Obesity Risk Prediction with Cross-Population Validation and Explainable AI Across Local and Global Populations

### PACOR: Population-Aware Calibration-Assessed Obesity Risk Framework

---

## Abstract

Obesity is a growing public health concern influenced by demographic, anthropometric, dietary, and lifestyle-related factors. Conventional obesity classification methods provide limited insight into population differences, probability reliability, and individual risk interpretation.

This thesis presents PACOR (Population-Aware Calibration-Assessed Obesity Risk), an integrated machine learning-based obesity risk intelligence framework developed using a Dhaka-based obesity dataset and the UCI Global obesity dataset.

The research combines dataset harmonization, multiclass obesity prediction, cross-population evaluation, probability calibration assessment, severity-weighted Obesity Risk Score (ORS), exploratory hidden-risk detection, explainable AI, lifestyle intervention simulation, recommendation support, fairness analysis, statistical validation, and feature ablation.

Five machine learning models were evaluated across seven experimental settings. TabPFN v2 achieved the strongest overall performance, including 99.19% accuracy and 0.9918 Macro F1-score in the combined-population experiment.

The findings highlight the importance of population-aware evaluation, reliable probability estimation, and explainability in obesity-related machine learning research.

## 1. Research Overview

The main objective of this thesis is to develop a population-aware, calibration-assessed, explainable, and actionable obesity risk intelligence framework.

The research investigates how machine learning models perform across local and global populations and how their predictions can be extended beyond conventional obesity class classification.

### Research Objectives

1. Preprocess and harmonize local and global obesity datasets.
2. Evaluate multiple machine learning models across seven experimental settings.
3. Assess probability reliability through calibration metrics.
4. Develop obesity risk probability estimation and severity-weighted ORS.
5. Identify exploratory hidden-risk and upward-risk signals.
6. Interpret model predictions using SHAP and EBM.
7. Perform hypothetical lifestyle intervention simulations and generate personalized recommendations.
8. Conduct fairness analysis, statistical testing, and feature ablation.

## 2. Research Team

This thesis research was conducted collaboratively by three students from the Department of Computer Science and Engineering, University of Asia Pacific.

**Team Members:**

1. Nishat Anjum
2. Sharmin Sultana Annie
3. Alif Mahmud Talha

**Institution:** University of Asia Pacific (UAP)

**Department:** Computer Science and Engineering (CSE)

## 3. Datasets

Two obesity-related datasets were used.

| Dataset | Population Context | Samples |
|---|---|---:|
| Dhaka Obesity Dataset | Dhaka, Bangladesh | 2,182 |
| UCI Global Obesity Dataset | International | 2,111 |
| Combined Dataset | Local and Global | 4,293 |

### Dataset Sources

**Dhaka Obesity Dataset**

Mendeley Data:

https://data.mendeley.com/datasets/vhnks4n4h7/2

**UCI Global Obesity Dataset**

UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition

### Data Harmonization

The datasets were cleaned, standardized, and harmonized into a common feature representation.

The final dataset contains 16 input features and one target variable with six obesity classes:

- Insufficient Weight
- Normal Weight
- Overweight
- Obesity Type I
- Obesity Type II
- Obesity Type III

BMI was excluded from the input features to avoid direct target leakage.

## 4. Research Methodology

The research follows six sequential stages.

### 4.1 Data Preprocessing

- Data cleaning and validation.
- Column standardization.
- Categorical value normalization.
- Feature alignment.
- Encoding and target harmonization.
- Dataset preparation for model training.

### 4.2 Model Training and Evaluation

Five machine learning models were evaluated:

| Model | Role |
|---|---|
| Logistic Regression | Baseline |
| Random Forest | Ensemble model |
| CatBoost | Gradient boosting |
| Explainable Boosting Machine | Interpretable model |
| TabPFN v2 | Primary predictive model |

### 4.3 Seven Experimental Settings

| Experiment | Training | Testing |
|---|---|---|
| E1 | Dhaka | Dhaka |
| E2 | Global | Global |
| E3 | Combined | Combined |
| E4 | Dhaka | Global |
| E5 | Global | Dhaka |
| E6 | Combined | Dhaka |
| E7 | Combined | Global |

These experiments evaluate within-population performance, direct cross-population transfer, and combined-population generalization.

### 4.4 Calibration and Risk Intelligence

Probability reliability was assessed using:

- Expected Calibration Error (ECE)
- Maximum Calibration Error (MCE)
- Brier Score
- Log Loss
- Reliability Curves

The study also developed:

- Obesity Risk Probability
- Severity-weighted Obesity Risk Score (ORS)
- Low, Medium, and High risk categories
- Exploratory hidden-risk detection
- Normal-to-overweight upward-risk signals

The ORS uses the following severity weights:

| Obesity Class | Weight |
|---|---:|
| Insufficient Weight | 0.00 |
| Normal Weight | 0.00 |
| Overweight | 0.25 |
| Obesity Type I | 0.50 |
| Obesity Type II | 0.75 |
| Obesity Type III | 1.00 |

**Calibration Note:** This research performs calibration assessment rather than post-hoc probability recalibration. The original model probability outputs were retained for subsequent risk analysis based on the observed calibration performance.

### 4.5 Explainability and Actionability

Explainability was conducted using:

- CatBoost with SHAP.
- Explainable Boosting Machine (EBM).
- Global feature importance.
- Lifestyle feature importance.
- Population-wise feature comparison.
- Local explanations.

Hypothetical lifestyle intervention simulations and personalized recommendation examples were also generated.

### 4.6 Fairness and Statistical Validation

The research includes:

- Subgroup and fairness analysis.
- McNemar's test.
- Wilcoxon signed-rank test.
- Prediction validation.
- Model ranking.
- Cross-population generalization analysis.

### 4.7 Feature Ablation

Three feature configurations were evaluated:

1. Full Features (16 features).
2. Without Height and Weight (14 features).
3. Lifestyle-Only Features.

This analysis investigates the contribution of anthropometric and lifestyle-related features to obesity prediction.

## 5. Experimental Results

### 5.1 Model Performance

TabPFN v2 achieved the strongest performance across all seven experimental settings.

| Experiment | Accuracy | Macro F1 |
|---|---:|---:|
| E1: Dhaka → Dhaka | 99.77% | 99.82% |
| E2: Global → Global | 98.35% | 98.17% |
| E3: Combined → Combined | 99.19% | 99.18% |
| E4: Dhaka → Global | 90.54% | 88.96% |
| E5: Global → Dhaka | 80.55% | 75.79% |
| E6: Combined → Dhaka | 99.31% | 99.37% |
| E7: Combined → Global | 99.05% | 98.89% |

### 5.2 Cross-Population Generalization

Direct cross-population evaluation showed performance degradation, particularly when models trained on Global data were evaluated on Dhaka samples.

Combined-population training substantially reduced the generalization gap.

For TabPFN v2:

| Comparison | Macro F1 Drop |
|---|---:|
| Dhaka internal → Dhaka-to-Global | 0.1086 |
| Global internal → Global-to-Dhaka | 0.2238 |
| Dhaka internal → Combined-to-Dhaka | 0.0046 |
| Global internal → Combined-to-Global | -0.0072 |

These findings highlight the importance of population-aware training and local validation.

### 5.3 Calibration Results

For TabPFN v2 in E3 Combined-to-Combined:

| Metric | Result |
|---|---:|
| Multiclass ECE | 0.0073 |
| Multiclass Brier Score | 0.0138 |
| Binary Obesity Risk ECE | 0.0040 |
| Binary Obesity Risk Brier Score | 0.0018 |

The mean obesity risk probability was 0.6590, compared with an observed overweight/obesity event rate of 0.6581.

These results indicate close agreement between estimated probabilities and observed event frequencies in the evaluated setting.

### 5.4 Risk Scoring

For E3 Combined-to-Combined, the ORS-based risk distribution was:

| Risk Category | Samples |
|---|---:|
| Low Risk | 494 |
| Medium Risk | 137 |
| High Risk | 229 |
| **Total** | **860** |

The framework also identified a small number of true normal-weight samples with elevated model-estimated obesity risk probabilities.

These are exploratory signals, not predictions of future clinical outcomes.

### 5.5 Explainability Findings

SHAP and EBM analyses identified weight and height as the most influential features.

Other relevant features included:

- Gender
- Between-meal food consumption frequency
- Age
- Alcohol intake
- Daily main meals frequency
- Vegetable consumption frequency
- Physical exercise
- High-calorie food consumption

### 5.6 Feature Ablation Results

| Feature Configuration | Macro F1 |
|---|---:|
| Full Features (16) | 0.9918 |
| Without Height and Weight (14) | 0.7953 |
| Lifestyle-Only Features | 0.6799 |

The findings demonstrate the strong contribution of anthropometric features while showing that lifestyle-related variables also retain predictive information.

## 6. PACOR Framework

PACOR stands for **Population-Aware Calibration-Assessed Obesity Risk**.

It is an integrated research framework rather than a new standalone machine learning classifier.

The framework combines:

1. Multiclass obesity prediction.
2. Probability calibration assessment.
3. Obesity risk probability estimation.
4. Severity-weighted ORS.
5. Risk category assignment.
6. Exploratory hidden-risk detection.
7. Upward-risk signal estimation.
8. SHAP and EBM explainability.
9. Hypothetical lifestyle intervention simulation.
10. Personalized recommendation generation.

The framework aims to extend conventional obesity classification toward population-aware and explainable obesity risk intelligence.

## 7. Repository Structure

```text
pacor-obesity-risk-prediction/
│
├── README.md
│
└── notebooks/
    ├── 01_obesity_preprocessing.ipynb
    ├── 02_Model_Training_and_Cross_Population.ipynb
    ├── 03_Calibration_Risk_and_Hidden_Risk_Detection.ipynb
    ├── 04_Explainability_Intervention_Recommendation.ipynb
    ├── 05_Fairness_Statistical_Testing_Final_Outputs.ipynb
    └── 06_Ablation_and_PACOR_Validation.ipynb
```

## 8. Jupyter Notebook Descriptions

| Notebook | Research Stage |
|---|---|
| 01 | Data Preprocessing and Harmonization |
| 02 | Model Training and Cross-Population Evaluation |
| 03 | Calibration, Risk Scoring, and Hidden-Risk Detection |
| 04 | Explainability, Intervention Simulation, and Personalized Recommendation |
| 05 | Fairness Analysis, Statistical Testing, and Final Outputs |
| 06 | Feature Ablation and PACOR Validation |

Each notebook represents a sequential stage of the thesis research methodology.

## 9. Technologies and Tools

The research implementation uses:

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- CatBoost
- TabPFN v2
- InterpretML (EBM)
- SHAP
- Matplotlib
- Seaborn
- SciPy

### Tested Environment and Dependencies

The research notebooks were developed and executed using Python in Google Colab.

The following environment was used for the TabPFN implementation:

| Component | Version |
|---|---|
| Python | 3.13.16 |
| TabPFN Package | 7.1.1 |
| TabPFN Model Checkpoint | V2_6 |
| PyTorch | 2.14.1+cu130 |
| NumPy | 2.4.6 |
| Scikit-learn | 1.6.1 |
| CUDA | 13.0 |

**Reproducibility Settings:**

- Random State: 42
- TabPFN Checkpoint: V2_6

### Installation

Install the TabPFN package using:

```bash
pip install tabpfn==7.1.1
```

Additional dependencies are installed through the relevant notebook installation cells.

## 10. Execution Guide

The notebooks were developed using Google Colab and Google Drive.

### Execution Order

1. `01_obesity_preprocessing.ipynb`
2. `02_Model_Training_and_Cross_Population.ipynb`
3. `03_Calibration_Risk_and_Hidden_Risk_Detection.ipynb`
4. `04_Explainability_Intervention_Recommendation.ipynb`
5. `05_Fairness_Statistical_Testing_Final_Outputs.ipynb`
6. `06_Ablation_and_PACOR_Validation.ipynb`

### Running the Notebooks

1. Download the required datasets from the original sources.
2. Open the notebooks using Google Colab.
3. Mount Google Drive when requested.
4. Prepare the required dataset and intermediate output files.
5. Execute the notebooks in the specified order.

**Important:** Later notebooks depend on intermediate datasets, predictions, saved models, and outputs generated by earlier notebooks. Running a notebook independently without its required inputs may not reproduce the corresponding results.

Intermediate files are generated and used throughout the research workflow. These files must be available in the required Google Drive locations when executing the dependent notebooks.

The raw datasets and intermediate experiment outputs are not included in this repository.

### TabPFN Authentication

This research uses TabPFN v2 as the primary predictive model. Running the TabPFN component requires a personal API token from Prior Labs, along with acceptance of the applicable model license.

To configure authentication:

1. Create or sign in to a Prior Labs account.
2. Accept the applicable TabPFN model license.
3. Obtain a personal API token from the official Prior Labs account or API dashboard.
4. Run the authentication cell in Notebook 02.
5. Enter the token when prompted through the hidden input field.

The token is stored temporarily in the current runtime environment and is not hard-coded into the notebook or included in the repository.

After a Google Colab runtime reset, the token may need to be entered again.

**Security Note:** Never share or upload personal API tokens, passwords, or authentication credentials to GitHub or other public platforms. Each user should obtain and use their own credentials.

If no token is provided, TabPFN will be skipped when authentication is required, while the other supported models can still run.

**Official Resources:**

- Prior Labs: https://ux.priorlabs.ai
- TabPFN GitHub: https://github.com/PriorLabs/TabPFN

## 11. Limitations and Ethical Considerations

- The datasets may not fully represent all demographic and geographical populations.
- The study uses cross-sectional data and does not establish long-term obesity progression.
- Hidden-risk detection and lifestyle intervention simulations are exploratory and require further validation.
- The framework is designed for academic research purposes and is not a clinically validated diagnostic tool or a replacement for professional medical assessment.

**PACOR is an academic research framework, not a clinically validated diagnostic tool or a replacement for professional medical assessment.**

## 12. Research Contributions

The major contributions of this thesis include:

- A unified local-global obesity dataset harmonization approach.
- Systematic within-population and cross-population model evaluation.
- Probability calibration assessment for obesity-related risk interpretation.
- Severity-weighted obesity risk scoring.
- Exploratory hidden-risk analysis.
- Population-wise explainability using SHAP and EBM.
- Hypothetical lifestyle intervention simulation.
- Statistical validation, fairness analysis, and feature ablation.

The research highlights the importance of population-aware validation and the integration of predictive performance, probability reliability, explainability, and actionable lifestyle information.

## 13. References and Data Sources

1. UCI Machine Learning Repository. *Estimation of Obesity Levels Based on Eating Habits and Physical Condition.*

   https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition

2. Mendeley Data. *Dhaka Obesity Dataset.*

   https://data.mendeley.com/datasets/vhnks4n4h7/2

For the complete literature review, research background, methodology, and detailed discussion, refer to the final thesis report.

## 14. Citation

For academic use or reference, please cite the thesis using its official bibliographic information once published.

**Research Framework:** PACOR  
**Repository:** pacor-obesity-risk-prediction

---

**Developed as an academic thesis research study.**
