Automation Model Training
This repository provides a Streamlit application for training text classification models from CSV datasets. The current interface exposes only the text workflow and supports TF-IDF and Bag-of-Words vectorization.

Features
Text classification: Select a text column and label column from an uploaded CSV.
Text vectorization: Choose TF-IDF or Bag-of-Words.
Model benchmarking: Compares Logistic Regression, Random Forest, SVC, and XGBoost.
Model download: Download the trained classifier after training.

How It Works
Upload a CSV with a text column and a label column, select both columns and a vectorizer, then train and download the resulting model.

Project Structure
Plaintext
├── app_main.py         # Text-only Streamlit frontend
├── MachineTraining.py  # Text training logic and retained training helpers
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
venv\Scripts\python.exe -m streamlit run app_main.py
Workflow
Text data: Upload CSV -> Select text and label columns -> Analysis Dataset(Recommended or Manual) -> Predicative System

Technologies Used
Python: Primary development language.
Streamlit: Web interface for the no-code experience.
Scikit-learn / XGBoost: Text classification and evaluation.


Author: Kartik Saini AI & ML BTech Student
GitHub: Kartik-0001-Saini
