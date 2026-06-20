Automation Model Training
This repository provides a low-code platform designed to automate the machine learning lifecycle. It streamlines the processes of data cleaning, feature engineering, and model selection for tabular, text, and image datasets. The system is built with Python and Streamlit, offering both a manual tuning interface and an automated recommendation engine.

Features
Automated Data Diagnostics: Scans CSV files to identify task types (Classification/Regression), detect null values, and evaluate class distribution.
Intelligent Data Cleaning: Offers multiple strategies for handling missing data, including row removal or statistical imputation (Mean, Median, Mode).
Class Imbalance Correction: Implements SMOTE (Synthetic Minority Over-sampling Technique) to balance target variables for classification tasks.
Multi-Modal Support: Dedicated pipelines for Tabular data, Natural Language Processing (TF-IDF/BOW), and Computer Vision (CNN/Transfer Learning).
Model Benchmarking: Automatically compares algorithms including Logistic Regression, Random Forest, SVC, and XGBoost using 5-Fold Cross-Validation.
Hyperparameter Tuning: Provides manual control over model parameters such as learning rate, tree depth, and regularization strength.

How It Works
The platform operates through a structured decision-making pipeline:
Data Ingestion: The user uploads a dataset or specifies a directory. The system performs an initial "Check" to map out the data architecture.
Preprocessing: Categorical variables are transformed via Label Encoding, and missing values are addressed based on user preference or automated defaults.
Manual Mode: The user selects a specific model and fine-tunes hyperparameters via a sidebar interface.
Recommended Mode: The system iterates through multiple models, scores them using cross-validation, and selects the highest-performing version.
Serialization: The final trained model is exported as a .sav file (Pickle) alongside a modified version of the dataset for deployment readiness.

Project Structure
Plaintext
├── app.py              # Streamlit frontend and UI components
├── MachineTraining.py  # Core logic for NLP, Image, and Tabular processing
├── best_model.sav      # Serialized output of the highest-performing model
├── modified_dataset.csv # Preprocessed and encoded version of the input data
├── requirements.txt    # List of project dependencies
└── README.md           # Project documentation
Installation
1. Clone the Repository
Bash
git clone https:[//github.com/Kartik-0001-Saini/Automation-Model-Training.git](https://github.com/Kartik-0001-Saini/Automation_Model_Training)
cd Automation-Model-Training
2. Set Up a Virtual Environment
Bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
3. Install Dependencies
Bash
pip install pandas scikit-learn xgboost imbalanced-learn tensorflow streamlit opencv-python pillow split-folders
Usage
To start the application, run the following command in your terminal:

Bash
streamlit run app.py
Workflow
Tabular Data: Upload CSV -> Select Target -> Choose Manual/Recommended training -> Download Model.
NLP: Enter Dataset Name -> Select Tokenizer (TF-IDF/BOW) -> Train -> Download Model.
Image: Provide Image Path -> Select Model (CNN/ResNet50/MobileNet) -> Execute Training.

Technologies Used
Python: Primary development language.
Streamlit: Web interface for the no-code experience.
Scikit-learn / XGBoost: Traditional machine learning and evaluation.
TensorFlow / Keras: Deep learning for image classification.
Imbalanced-learn: Handling skewed datasets.
OpenCV / PIL: Image processing and transformations.


Author: Kartik Saini AI & ML BTech Student
GitHub: Kartik-0001-Saini
