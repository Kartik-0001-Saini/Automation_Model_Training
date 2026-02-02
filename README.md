Automation Model Training
This repository contains a low-code machine learning platform designed to automate the process of data cleaning, preprocessing, and model selection. The system supports Tabular Data, NLP, and Computer Vision tasks, providing both manual control and fully automated recommendation paths.

Project Capabilities
Tabular Data Processing
The system performs automated diagnostic checks on CSV files to determine whether the task is Regression or Classification. It identifies null values and data types to prepare the pipeline.

Data Cleaning: Users can choose between dropping rows with missing values or applying statistical imputation (mean for integers, median for floats, and mode for objects).

Class Balancing: Includes SMOTE (Synthetic Minority Over-sampling Technique) to handle datasets with significant class imbalance.

Encoding: Automatically handles categorical data through LabelEncoder.

Model Selection: Runs a comparison across Logistic Regression, SVC, Random Forest, and XGBoost using 5-Fold Cross-Validation to identify the most accurate algorithm.

Natural Language Processing (NLP)
A dedicated module for text classification that manages the text pipeline from raw strings to trained models.

Tokenization: Supports both TF-IDF and Bag of Words (BOW) vectorization.

Optimization: Compares multiple classifiers to find the best fit for the specific text features provided.

Computer Vision (Image Classification)
The image module automates the folder restructuring and model training process for deep learning.

Preprocessing: Automates dataset splitting into train, test, and validation sets with a 70/20/10 ratio.

Models: Supports custom Sequential CNN architectures and Transfer Learning via ResNet50 and MobileNet.

Augmentation: Implements real-time image transformation (rotation, shear, zoom, and horizontal flips) to improve model generalization.

Technical Architecture
The application is built using a modular structure:

Core Engine (MachineTraining.py): Contains the logic for data checking, imputation, SMOTE implementation, and the training loops for sklearn and Keras models.

Interface (app.py): A Streamlit-based dashboard that allows users to upload files, visualize data statistics, and download the final serialized model.

Dependencies
Python 3.x

Pandas & NumPy

Scikit-learn

XGBoost

TensorFlow / Keras

Streamlit

OpenCV

Imbalanced-learn

Usage Instructions
Clone the repository: git clone https://github.com/Kartik-0001-Saini/Automation-Model-Training.git

Install requirements: Install the necessary libraries via pip (pandas, sklearn, xgboost, tensorflow, streamlit, opencv-python).

Launch the platform: Run 'streamlit run app.py' from your terminal.

Workflow:

Upload a CSV or point to an image directory.

Run the "Information" and "Analysis" modules to understand data health.

Select "Manual" for hyperparameter control or "Recommended" for the auto-selection of the best model.

Download the 'best_model.sav' file for deployment.

Author
Kartik Saini AI & ML BTech Student GitHub: Kartik-0001-Saini
