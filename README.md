# 🚗 Vehicle Price Prediction using Machine Learning

## Project Overview

The **Vehicle Price Prediction System** is a Machine Learning project that predicts the price of a vehicle based on its specifications such as make, model, year, engine details, mileage, transmission type, and other features.

The goal of this project is to build a regression model that can estimate vehicle prices accurately using historical vehicle data.

---

##  Objective

To develop a machine learning model that can **predict the price of a vehicle** using various vehicle attributes.

This project demonstrates:

* Data preprocessing
* Feature engineering
* Regression modeling
* Model evaluation

---

##  Dataset

The dataset contains information about different vehicles and their specifications.

### Key Features in Dataset

| Column         | Description                                |
| -------------- | ------------------------------------------ |
| name           | Full vehicle name including make and model |
| description    | Short description of the vehicle           |
| make           | Manufacturer of the vehicle                |
| model          | Model name of the vehicle                  |
| year           | Manufacturing year                         |
| price          | Vehicle price (Target Variable)            |
| engine         | Engine specifications                      |
| cylinders      | Number of engine cylinders                 |
| fuel           | Fuel type                                  |
| mileage        | Vehicle mileage                            |
| transmission   | Transmission type                          |
| trim           | Trim level of vehicle                      |
| body           | Body type (SUV, Sedan, etc.)               |
| doors          | Number of doors                            |
| exterior_color | Exterior color                             |
| interior_color | Interior color                             |
| drivetrain     | Drivetrain type                            |

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

---

##  Machine Learning Workflow

### 1. Data Collection

Vehicle dataset containing specifications and prices.

### 2. Data Preprocessing

* Handling missing values
* Removing unnecessary columns
* Encoding categorical features

### 3. Feature Engineering

Converted categorical variables using **One-Hot Encoding**.

### 4. Model Training

Used **Random Forest Regressor** to train the model.

### 5. Model Evaluation

Performance evaluated using:

* **R² Score**
* Prediction analysis

---

##  Model Performance

The Random Forest model achieved a good prediction accuracy with a strong **R² Score**, indicating the model can effectively estimate vehicle prices.

---

##  Project Structure

```
Vehicle-Price-Prediction
│
├── vehicle_price_prediction.ipynb
├── vehicle_dataset.csv
├── vehicle_price_model.pkl
└── README.md
```

---

##  How to Run the Project

### Step 1

Clone the repository

```
git clone https://github.com/yourusername/Vehicle-Price-Prediction.git
```

### Step 2

Open the notebook in **Google Colab** or **Jupyter Notebook**

### Step 3

Install required libraries

```
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Step 4

Run all cells in the notebook to train the model.

---

##  Future Improvements

* Add Deep Learning models
* Improve feature engineering
* Build a **web app using Streamlit**
* Deploy model using **Flask or FastAPI**

---

##  Author

**Sunny Shirsath**

Machine Learning Enthusiast | Data Science Learner

---

##  Support

If you found this project helpful, please consider **starring the repository** ⭐
