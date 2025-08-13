
# 💧 Water Potability Prediction

This project predicts **water potability** (drinkable or not) using different machine learning models:

- **Logistic Regression** (`leanPy.py`)
- **Decision Tree** (`main.py`)
- **Random Forest** (`random_forest.py`)
- **Support Vector Machine (SVM)** (`SVM.py`) — *SVM model implementation and tuning done by me 

It uses **data preprocessing, feature scaling, and SMOTEN oversampling** to handle class imbalance.

---

## 📂 Project Structure

```
├── leanPy.py              # Logistic Regression model
├── main.py                # Decision Tree model with GridSearchCV
├── random_forest.py       # Random Forest model with GridSearchCV
├── SVM.py                 # SVM model with hyperparameter tuning (implemented by [Your Name])
├── processed_data.xlsx    # Cleaned dataset (ready to use)
├── water_prediction.ipynb # Notebook version for experiments
```

---

## ⚙️ Requirements

Install dependencies:

```bash
pip install pandas numpy seaborn matplotlib scikit-learn imbalanced-learn openpyxl
```

---

## 📊 Dataset

The dataset contains **water quality parameters** and a binary target `Potability` (1 = drinkable, 0 = not drinkable).

**Features include:**
- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic_carbon
- Trihalomethanes
- Turbidity

---

## 🚀 How to Run

1️⃣ **Place `processed_data.xlsx` in the same folder as the scripts**

2️⃣ **Run one of the models**:

```bash
# Logistic Regression
python leanPy.py

# Decision Tree with Grid Search
python main.py

# Random Forest with Grid Search
python random_forest.py

# Support Vector Machine (SVM) - implemented by [Your Name]
python SVM.py
```

---

## 🔍 Model Workflow

1. **Load processed dataset** (`processed_data.xlsx`)
2. **Feature Scaling** (`StandardScaler`)
3. **SMOTEN Oversampling** – balance classes
4. **Train/Test Split**
5. **Model Training**
6. **Hyperparameter Tuning** (`GridSearchCV`)
7. **Evaluation** – Accuracy, Confusion Matrix, Classification Report

---

## 📈 Example Output

```
Best Parameters: {'max_depth': 20, 'criterion': 'gini', ...}
Best Score: 0.87
Accuracy: 0.85
Confusion Matrix:
[[120  15]
 [ 18 105]]
```
