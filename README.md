# 🌸 Iris Flower Classification using Machine Learning

## 📖 Project Overview

The project classifies flowers into three species:

* **Setosa**
* **Versicolor**
* **Virginica**

## 📂 Project Folder Structure

```text
CodeAlpha_IrisFlowerClassification/
│
├── iris_classification.ipynb    # Main Jupyter Notebook containing the code and ML pipeline
├── README.md                    # Project documentation 
├── requirements.txt             # Required Python libraries to run the project
└── images/                      # Directory for saving plots and images (if any exported)
```

## 🛠️ Built With / Technologies Used

* **Python 3**
* **Pandas** & **NumPy** for Data Manipulation
* **Matplotlib** & **Seaborn** for Data Visualization
* **Scikit-Learn** for Machine Learning Models
* **Jupyter Notebook**

## 🚀 Machine Learning Models Implemented

In this project, three foundational classification algorithms are developed and compared:

1. **Logistic Regression**
2. **K-Nearest Neighbors (KNN)**
3. **Decision Tree**

### 🌟 Bonus Features Included

* 5-Fold Cross Validation
* Hyperparameter Tuning using `GridSearchCV`
* Feature Importance Extraction & Visualization

## 💻 How to Run This Project

1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   ```
2. **Navigate into the project directory:**
   ```bash
   cd CodeAlpha_IrisFlowerClassification
   ```
3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Open Jupyter Notebook:**
   ```bash
   jupyter notebook iris_classification.ipynb
   ```

   *Run the cells sequentially to see the workflow and outputs.*

## 📈 Results & Insights

All implemented models achieved an accuracy of around `96-100%`. Exploratory Data Analysis (EDA) and Decision Tree Feature Importance analysis revealed that **Petal Length** and **Petal Width** are the most significant features for reliable classification of the Iris flower species.
