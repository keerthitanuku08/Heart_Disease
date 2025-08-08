 ❤️ Heart Disease Prediction Web App

A machine learning-powered web application that predicts the likelihood of heart disease based on user inputs. Built with Flask, scikit-learn, and a clean, user-friendly interface.

## 🚀 Features

- Predicts heart disease risk using logistic regression
- Interactive web form for user input
- Real-time prediction and result display
- Clean and responsive UI with HTML/CSS
- Organized folder structure for easy deployment

## 🧠 Model Details

- **Algorithm**: Logistic Regression
- **Dataset**: UCI Heart Disease Dataset
- **Preprocessing**: Feature scaling, missing value handling
- **Metrics**: Accuracy, confusion matrix

## 🗂️ Project Structure

```
Heart_disease_prediction-main/
│
├── heart_disease_prediction/
│   ├── templates/
│   │   └── index.html         # Frontend UI
│   ├── static/
│   │   └── style.css          # Styling
│   ├── model.pkl              # Trained ML model
│   ├── app.py                 # Flask backend
│   └── requirements.txt       # Dependencies
└── README.md                  # Project documentation
```

## 🛠️ Installation

```bash
git clone https://github.com/teju234-UI/Heart_disease.git
cd Heart_disease_prediction-main/heart_disease_prediction
pip install -r requirements.txt
python app.py
```

Then open `http://127.0.0.1:5000` in your browser.

