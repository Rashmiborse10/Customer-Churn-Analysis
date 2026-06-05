# Customer-Churn-Analysis
# Customer Churn Prediction System

## Overview

Customer churn is one of the biggest challenges faced by subscription-based businesses. This project is a Machine Learning-powered web application that predicts whether a customer is likely to churn (leave the service) based on customer demographics, account information, and service usage details.

The application uses a trained Random Forest Classifier and provides both the churn prediction result and the confidence score through an interactive Flask web interface.

---

## Features

* Predicts customer churn likelihood.
* Interactive web interface built using Flask.
* Uses a pre-trained Random Forest Machine Learning model.
* Displays prediction confidence percentage.
* Handles missing and invalid input values.
* Performs automated preprocessing and feature engineering.
* One-hot encoding of categorical variables.
* User-friendly prediction results.

---

## Technologies Used

* Python
* Flask
* Pandas
* Scikit-learn
* NumPy
* Pickle
* HTML/CSS

---

## Dataset

The project uses the Telco Customer Churn dataset containing customer information such as:

* Gender
* Senior Citizen Status
* Partner
* Dependents
* Phone Service
* Internet Service
* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming Services
* Contract Type
* Billing Information
* Payment Method
* Tenure
* Monthly Charges
* Total Charges

---

## Machine Learning Model

The churn prediction model is trained using:

* Random Forest Classifier

### Preprocessing Steps

1. Data Cleaning
2. Missing Value Handling
3. Feature Engineering
4. Tenure Group Creation
5. One-Hot Encoding
6. Feature Alignment with Trained Model

---

## Project Structure

```text
Customer-Churn-Analysis/
│
├── app.py
├── model.sav
├── first_telc.csv
├── README.md
│
├── templates/
│   ├── home.html
│   └── base.html
│
└── static/
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Customer-Churn-Analysis.git
cd Customer-Churn-Analysis
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

Start the Flask server:

```bash
python app.py
```

The application will run at:

```text
http://127.0.0.1:5000
```

---

## Prediction Workflow

1. User enters customer information.
2. Flask collects form inputs.
3. Data is converted into a Pandas DataFrame.
4. Data preprocessing and feature engineering are applied.
5. Features are aligned with the trained model.
6. Random Forest model generates prediction.
7. Result and confidence score are displayed.

---

## Example Output

### Churn Prediction

```text
This Customer is likely to Churn!
Confidence: 87.42%
```

### Non-Churn Prediction

```text
This Customer is likely to Stay with Us
Confidence: 91.65%
```

---

## Future Improvements

* Deploy on Render or Vercel.
* Add interactive visualizations.
* Support batch predictions through CSV uploads.
* Integrate customer retention recommendations.
* Add SHAP explainability for model predictions.
* Build REST APIs for external integration.

---

## Author

Rashmi Borse

Data Science & Machine Learning Enthusiast

GitHub: https://github.com/your-username
LinkedIn: https://linkedin.com/in/your-profile

```
```
