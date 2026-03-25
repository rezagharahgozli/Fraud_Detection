# Fraud Detection Prediction App

An end-to-end machine learning project for detecting potentially fraudulent financial transactions using Python, Scikit-learn, and Streamlit.

This project covers the full workflow of a practical machine learning application, including data preparation, preprocessing, model training, pipeline serialization, and deployment through an interactive Streamlit web app. The application allows users to enter transaction details and receive a prediction indicating whether the transaction is likely fraudulent or legitimate. The deployed app loads a saved pipeline and predicts from transaction features such as transaction type, amount, and sender/receiver balances. :contentReference[oaicite:1]{index=1}

## Project Overview

Fraud detection is one of the most important applications of machine learning in finance and digital payments. In this project, a classification model is trained to identify suspicious transactions based on transaction behavior and balance changes.

The final result is an interactive Streamlit app where users can manually enter transaction details and get an instant prediction.

## Features

- End-to-end fraud detection workflow
- Data preprocessing using Scikit-learn pipeline
- Categorical feature handling for transaction type
- Numerical feature scaling
- Trained model saved with `joblib`
- Interactive Streamlit user interface
- Real-time fraud prediction
- Clean and simple deployment-ready structure

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Joblib
- Matplotlib
- Seaborn

## Project Structure

```bash
Fraud_Detection/
│
├── data/
│   └── sample_dataset.csv
│
├── models/
│   └── fraud_detection_pipeline.pkl
│
├── fraud_detection.ipynb
├── fraud_detection.py
├── main.py
├── README.md
├── requirements.txt
├── pyproject.toml
├── uv.lock
└── .gitignore
Dataset

The dataset contains transaction-level financial information used to classify transactions as fraudulent or non-fraudulent.

Typical columns include:

type
amount
oldbalanceOrg
newbalanceOrig
oldbalanceDest
newbalanceDest
isFraud

The target variable is:

isFraud
1 = Fraudulent transaction
0 = Legitimate transaction
Problem Statement

The objective of this project is to build a machine learning model that can predict whether a transaction is fraudulent based on transaction metadata and account balance information.

This type of system can help financial institutions detect suspicious activities early and reduce financial losses.

Input Features Used in the App

The Streamlit application uses the following features as input for prediction: type, amount, oldbalanceOrg, newbalanceOrig, oldbalanceDest, and newbalanceDest. The app presents a dropdown for transaction type and numeric inputs for balances and amount, then passes them as a pandas DataFrame to the saved model for prediction.

Input Description
type: Type of transaction
amount: Transaction amount
oldbalanceOrg: Sender's balance before transaction
newbalanceOrig: Sender's balance after transaction
oldbalanceDest: Receiver's balance before transaction
newbalanceDest: Receiver's balance after transaction
Application Workflow

The Streamlit app follows a simple prediction flow:

The saved pipeline is loaded from the models folder.
The user enters transaction details.
The app creates a one-row DataFrame from the user input.
The model predicts whether the transaction is fraudulent.
The result is displayed as either:
legitimate transaction
potentially fraudulent transaction

The current app loads models/fraud_detection_pipeline.pkl, displays the title Fraud Detection Prediction App, and shows a fraud warning when prediction is 1, otherwise a success message for legitimate transactions.

Machine Learning Pipeline

The project is designed around a saved machine learning pipeline, which helps keep preprocessing and model prediction consistent between training and deployment.

A typical pipeline in this project may include:

missing value handling
feature preprocessing
categorical encoding
numerical scaling
model training
final prediction

Using a pipeline makes the project cleaner, safer, and easier to deploy.

Streamlit App

The Streamlit app provides a simple interface for testing transactions manually.

Included UI Elements
app title
short user instructions
transaction type selection
amount input
sender balance input
receiver balance input
predict button
fraud / non-fraud result message

The app currently supports the transaction types PAYMENT, TRANSFER, CASH_OUT, and DEPOSIT.

How to Run the Project
1. Clone the repository
git clone https://github.com/your-username/Fraud_Detection.git
cd Fraud_Detection
2. Create a virtual environment
python -m venv .venv
3. Activate the virtual environment
Windows
.venv\Scripts\activate
macOS / Linux
source .venv/bin/activate
4. Install dependencies
pip install -r requirements.txt
5. Run the Streamlit app
streamlit run fraud_detection.py
Example Usage

Enter a transaction such as:

Transaction Type: TRANSFER
Amount: 5000
Old Balance (Sender): 10000
New Balance (Sender): 5000
Old Balance (Receiver): 0
New Balance (Receiver): 5000

Then click Predict to receive the model output.

Expected Output

The app returns a prediction:

0 → Legitimate transaction
1 → Potentially fraudulent transaction

A fraud result triggers an alert message, while a non-fraud result shows a success confirmation.

Why This Project Matters

Fraud detection projects are highly relevant in real-world finance, e-commerce, and payment systems. This project demonstrates practical skills in:

machine learning workflow design
model deployment
preprocessing pipelines
Python application development
real-world problem solving
Strengths of the Project
Real-world use case
Clear separation of dataset, model, and app
Interactive deployment with Streamlit
Reusable saved model pipeline
Easy to test and extend
Future Improvements

Possible future upgrades for this project include:

adding more models such as Random Forest, XGBoost, or LightGBM
comparing multiple classification algorithms
handling class imbalance more explicitly
displaying prediction probability with predict_proba
adding confusion matrix and classification report
improving feature engineering
deploying the app online with Streamlit Community Cloud or Render
adding model performance charts to the app
creating a cleaner folder structure with src/, app/, and notebooks/
Notes About Large Files

If the full dataset is very large, it should not be uploaded directly to GitHub. A sample dataset can be included in the repository, and the full dataset can be shared using cloud storage such as Google Drive, Kaggle, or Dropbox.

Example note:

Due to file size limitations, the full dataset is not included in this repository.
A sample dataset is provided for demonstration, and the full dataset can be shared separately if needed.

Recommended .gitignore
.venv/
__pycache__/
*.pyc
*.pkl
.env
.DS_Store

If you want to keep the trained model in the repository, remove *.pkl from .gitignore.

Author

Mohammadreza Gharahgozlee
GitHub:https://github.com/rezagharahgozli
Python Developer | Data Analyst | Machine Learning Enthusiast

License

This project is open for learning, portfolio, and educational purposes