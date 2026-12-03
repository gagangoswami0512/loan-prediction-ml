# Loan Prediction ML

## Introduction

This is a Machine Learning project where I built a loan prediction system to predict whether a loan application will be approved or rejected based on applicant details.

Through this project, I explored classification models and learned how to connect an ML model with a backend API and frontend.

## Technologies Used

- Python
- Pandas, NumPy
- Scikit-learn (SVC)
- FastAPI
- Streamlit
- Joblib
- Docker

## Project Structure

```text
loan-prediction-ml/
├── backend/
├── frontend/
├── loan_dataset.csv
├── train_loan.py
├── requirements.txt
├── Dockerfile.backend
├── Dockerfile.frontend
├── docker-compose.yaml
└── README.md
```

## Workflow

1. Loaded and explored the loan dataset.
2. Handled missing values and preprocessed the data.
3. Converted categorical features into numerical values.
4. Split the dataset into training and testing sets.
5. Trained a Support Vector Classifier (SVC).
6. Saved the trained model using Joblib.
7. Integrated the model with FastAPI and Streamlit.

## Running the Project

```bash
git clone https://github.com/gagangoswami0512/loan-prediction-ml.git
cd loan-prediction-ml
docker compose up --build
```

## What I Learned

- Data preprocessing and classification
- Training and saving ML models
- Building APIs using FastAPI
- Connecting frontend and backend
- Using Docker and Docker Compose

## Author

**Gagan Goswami**

[GitHub](https://github.com/gagangoswami0512)
