# AI Data Platform

## Overview
AI Data Platform is a machine learning and data analysis platform that allows users to upload datasets, clean and analyze data, train ML models, generate predictions, create visualizations, and optionally produce reports.

The project is designed as a practical AutoML-style data platform. It combines data preprocessing, exploratory data analysis, predictive modeling, forecasting, SHAP explainability, and dashboard interaction.

## AI Focus
This project has a clear AI and data-science focus. The codebase includes:

- Automated preprocessing.
- Dataset validation.
- Classification and regression model training.
- XGBoost support.
- Scikit-learn pipelines.
- SHAP model explainability.
- Time-series forecasting support.
- NLP-based date parsing.
- Text analysis tools.
- Visualization generation.
- Report generation.
- Model history persistence.

## Problem
Many users have datasets but do not know how to clean, analyze, and model them properly. Manual ML workflows are repetitive and error-prone.

AI Data Platform solves this by providing a structured environment where uploaded data can be processed, analyzed, modeled, and explained through one platform.

## Main Features
- Upload CSV / Excel datasets.
- Validate uploaded files.
- Clean and preprocess data.
- Convert string/date columns into usable model features.
- Generate EDA summaries.
- Create visualizations.
- Train machine learning models.
- Run prediction tasks.
- Support classification and regression workflows.
- Use SHAP for explainability.
- Generate PDF reports.
- Store history in a database.
- Streamlit-style interactive interface in `main.py`.

## AI / ML Components
### Data Preprocessing
The preprocessing service handles:

- Missing values.
- Numeric and categorical features.
- Datetime feature extraction.
- String conversion.
- Pipeline-based transformations.

### Model Training
The prediction service includes a `ModelTrainer` class for training ML models and handling model evaluation.

Supported model families include:

- Scikit-learn models
- XGBoost
- CatBoost listed in requirements

### Explainability
SHAP is included to explain model behavior and feature impact.

### Forecasting
The project includes a forecasting service for time-series prediction workflows.

### NLP Utilities
The platform includes date parsing and text-oriented libraries such as TextBlob, NLTK, and WordCloud support.

## AI Results / Model Performance
This project is a reusable ML platform, not one fixed trained model. Therefore, there is no single global Accuracy/F1/Precision/Recall value to report. Metrics are generated dynamically depending on the uploaded dataset, selected target column, and model type.

### Available Result Information
| Item | Value |
|---|---|
| Fixed dataset included for final benchmark | Not specified |
| Fixed trained model artifact for benchmark | Not specified |
| Accuracy / F1 / Precision / Recall | Generated per uploaded classification dataset, not saved globally |
| Regression metrics | Generated per uploaded regression dataset, not saved globally |
| Forecasting metrics | Supported by forecasting service, no fixed benchmark result included |
| SHAP explanations | Supported when compatible with trained model |
| Train/test split | Depends on platform workflow/user-selected dataset |
| Epochs | Not applicable for most included scikit-learn style models |
| Baseline comparison | Not saved as a fixed project benchmark |

The correct way to present this project is as an AutoML-style platform that can train and evaluate models on user datasets. Do not claim one fixed model performance number unless a specific dataset run is exported and saved.

## Technology Stack
- Python
- Flask / Streamlit-style app structure
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- CatBoost
- SHAP
- Prophet
- Plotly
- Matplotlib
- Seaborn
- SQLAlchemy
- SQLite
- ReportLab
- OpenPyXL / xlrd
- Joblib

## Project Structure
```text
AI_Data_Platform/
├── backend/
│   ├── database_models.py
│   └── services/
│       ├── analysis.py
│       ├── forecasting.py
│       ├── nlp_date_parser.py
│       ├── prediction.py
│       ├── preprocessing.py
│       ├── report.py
│       └── visualization.py
├── data/
├── database/
├── models/
├── main.py
├── config.py
├── requirements.txt
└── README.md
```

## Typical Workflow
1. User uploads a dataset.
2. Platform validates the file.
3. Data is loaded into a DataFrame.
4. Preprocessing pipeline prepares the data.
5. EDA and visualizations are generated.
6. User selects target column.
7. System trains ML models.
8. Metrics are displayed.
9. SHAP explanations may be generated.
10. Results can be saved or exported as report.

## Running the Project
Install dependencies:

```bash
pip install -r requirements.txt
```

Run:

```bash
python main.py
```

## Strengths
- Strong AI/data-science identity.
- Covers the full ML workflow from data upload to prediction.
- Includes explainability using SHAP.
- Supports forecasting, not only classification.
- Has modular backend services.
- Useful for demos, portfolio, and applied ML scenarios.

## Limitations
- The README inside the uploaded project is not cleanly formatted.
- Some dependencies are heavy and should be pinned carefully.
- Production deployment would require stronger authentication, file isolation, and API security.
- Model selection logic should be documented with exact supported models.

## Future Improvements
- Add automatic model recommendation.
- Add LLM-based dataset questions.
- Add feature-engineering suggestions.
- Add MLflow experiment tracking.
- Add model registry.
- Add user-based project workspaces.
- Add REST API layer for external integrations.

## Summary
AI Data Platform is a strong AI portfolio project because it demonstrates practical machine learning engineering, data preprocessing, explainability, forecasting, visualization, and reporting in one system.
