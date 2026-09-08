# Automation Model Training

A low-code platform designed to automate the machine learning lifecycle. It streamlines data cleaning, feature engineering, model selection, and model training for tabular, text, and image datasets.

The system is built with Python and Streamlit and provides both a manual tuning interface and an automated recommendation engine.

## 🚀 Live Project

👉 **[Open Automation Model Training](https://automationmodeltraining-kartiksaini.streamlit.app/)**

## ✨ Features

- **Automated Data Diagnostics:** Scans CSV files to identify task types (Classification/Regression), detect null values, and evaluate class distribution.
- **Intelligent Data Cleaning:** Provides strategies for handling missing data, including row removal and statistical imputation (Mean, Median, Mode).
- **Class Imbalance Correction:** Implements SMOTE (Synthetic Minority Over-sampling Technique) for classification tasks.
- **Multi-Modal Support:** Supports Tabular data, Natural Language Processing (TF-IDF/BOW), and Computer Vision (CNN/Transfer Learning).
- **Model Benchmarking:** Compares algorithms including Logistic Regression, Random Forest, SVC, and XGBoost using cross-validation.
- **Hyperparameter Tuning:** Provides manual control over model parameters such as learning rate, tree depth, and regularization strength.
- **Model Serialization:** Allows trained models to be saved and used for deployment.

## 🔄 How It Works

The platform operates through a structured machine learning pipeline:

1. **Data Ingestion:** Upload a dataset and inspect its structure.
2. **Data Analysis:** Analyze columns, missing values, data types, and target variables.
3. **Preprocessing:** Handle missing values and transform categorical variables.
4. **Training Mode:**
   - **Manual Mode:** Select a model and tune its parameters.
   - **Recommended Mode:** Automatically compares multiple models and recommends the best-performing model.
5. **Evaluation:** Models are evaluated using appropriate performance metrics.
6. **Serialization:** The trained model can be exported as a `.sav` file.

## 📁 Project Structure

```text
Automation_Model_Training/
│
├── app_main.py              # Streamlit frontend and UI
├── MachineTraining.py       # Core machine learning logic
├── best_model.sav           # Serialized trained model
├── modified_dataset.csv     # Preprocessed dataset
├── requirements.txt         # Project dependencies
├── .gitignore               # Git ignored files
└── README.md                # Project documentation
