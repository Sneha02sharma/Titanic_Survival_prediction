# Titanic Survival Prediction 🚢

A machine learning project that predicts whether a passenger survived the Titanic disaster, based on features like class, sex, fare, and family size. Built as part of the CodSoft Data Science Internship.

## Overview

This project walks through a complete, beginner-friendly ML workflow:
- Cleaning and exploring the Titanic dataset
- Handling missing values
- Feature engineering and encoding
- Exploratory data analysis (EDA) with visualizations
- Training a Logistic Regression model to predict survival
- Evaluating the model's performance

## Dataset

The dataset (`Titanic-Dataset.csv`) contains 891 passenger records with 12 columns, including `PassengerId`, `Survived`, `Pclass`, `Name`, `Sex`, `Age`, `SibSp`, `Parch`, `Ticket`, `Fare`, `Cabin`, and `Embarked`.

## Approach

**1. Data Cleaning**
- Missing values in `Age` were filled using the median.
- Missing values in `Cabin` and `Embarked` were filled using the mode.
- Checked for and confirmed no duplicate rows.

**2. Feature Engineering & Encoding**
- Encoded `Sex` and `Embarked` into numeric categories.
- Combined `SibSp` (siblings/spouses) and `Parch` (parents/children) into a single `Family` feature, based on their correlation with each other.
- Dropped columns with little to no impact on survival (`PassengerId`, `Name`, `Ticket`, `Cabin`, original `Sex`, `Age`, `SibSp`, `Parch`, `Embarked`), keeping the encoded/engineered versions.
- Used a correlation heatmap to guide these decisions.

**3. Exploratory Data Analysis**
- Visualized survival counts, gender distribution, passenger class distribution, and more using bar plots and count plots.
- Found that survival was strongly linked to `Pclass` (1st class passengers survived more) and `Sex` (more females survived than males).

**4. Model Building**
- Split the data into training (70%) and testing (30%) sets.
- Applied `StandardScaler` for feature scaling.
- Trained a **Logistic Regression** model to predict survival.

**5. Evaluation**
- Assessed the model using accuracy, precision, recall, a confusion matrix, and a classification report.
- Precision came out to ~73%, meaning most passengers predicted as survivors actually survived.

## Tech Stack

- Python
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## How to Run

1. Clone this repository
   ```bash
   git clone https://github.com/Sneha02sharma/Titanic_Survival_prediction.git
   cd Titanic_Survival_prediction
   ```
2. Install dependencies
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```
3. Open and run the notebook
   ```bash
   jupyter notebook Titanic_Survival_prediction.ipynb
   ```

> Note: This notebook currently loads the dataset from a local path (C:\Users\Dell\Downloads\Titanic-Dataset.csv). To run it yourself, download Titanic-Dataset.csv from this repo and update that path in the notebook to match where you've saved it on your machine.
## Acknowledgements

Dataset sourced from the classic [Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic) competition on Kaggle.

---
*This project was completed as part of the CodSoft Data Science Internship.*
