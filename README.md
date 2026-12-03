# 🏡 House Price Prediction Using Machine Learning

## 📌 Project Overview

House Price Prediction is a Machine Learning-based web application that predicts the estimated price of a house based on various property features.

The application is developed using **Python, Flask, Pandas, and Machine Learning**. Users can enter house details through a simple web interface and receive an estimated house price.

## ✨ Features

- Predict house prices using a trained Machine Learning model.
- User-friendly web interface.
- Input details for 14 house attributes.
- Supports multiple cities.
- Displays the predicted house price in USD.
- Built using Flask for web application development.
- Includes error handling for invalid inputs.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Flask** – Web framework
- **Pandas** – Data handling
- **Scikit-learn** – Machine Learning
- **HTML** – Frontend structure
- **CSS** – Frontend styling
- **Pickle** – Loading the trained ML model

## 📂 Project Structure

```text
House-Price-Prediction/
│
├── app.py
├── House_price_prediction (2).pkl
├── requirements.txt
├── Procfile
│
└── templates/
    └── index.html
```

## 📋 Input Features

The application accepts the following 14 inputs:

1. Bedrooms
2. Bathrooms
3. Living Area (Sqft)
4. Lot Area (Sqft)
5. Floors
6. Waterfront
7. View
8. Condition
9. Sqft Above Ground
10. Sqft Basement
11. Year Built
12. Year Renovated
13. City
14. Country

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/House-Price-Prediction.git
```

### Step 2: Navigate to the Project Folder

```bash
cd House-Price-Prediction
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python app.py
```

### Step 5: Open in Browser

Visit:

```text
http://127.0.0.1:5000/
```

## 🚀 How It Works

1. Open the House Price Prediction web application.
2. Enter the required house details.
3. Select the city.
4. Click the **Predict House Price** button.
5. The application processes the input features.
6. The trained Machine Learning model predicts the estimated house price.
7. The predicted price is displayed on the screen.

## 🧠 Machine Learning Model

The application uses a pre-trained Machine Learning model stored in a Pickle file.

The Flask backend:
- Loads the trained model.
- Processes the user-provided inputs.
- Encodes the city using a predefined city mapping.
- Creates a Pandas DataFrame containing the 14 input features.
- Generates the predicted house price using the trained model.

## 🌐 Deployment

The project includes a `Procfile` for deployment using Gunicorn-compatible hosting platforms.

Procfile command:

```text
web: gunicorn app:app
```

Make sure Gunicorn is included in your project dependencies before deployment.

## 🎯 Project Objective

The main objective of this project is to develop a simple and interactive Machine Learning application that estimates house prices based on property characteristics.

## 👩‍💻 Author

**Your Name**

GitHub: https://github.com/your-username

---

⭐ If you find this project useful, don't forget to give the repository a star!

