# End-to-End Machine Learning Comparative Analysis

## Project Overview

This project presents a comparative analysis of three machine learning approaches using the Adult Income Dataset.

The objective is to compare two supervised learning algorithms and one unsupervised learning algorithm, evaluate their performance, and identify the best-performing supervised model.

## Dataset Information

- **Dataset:** Adult Income Dataset
- **Records after cleaning:** 48,790
- **Features:** 14
- **Target variable:** `income`
- **Classification classes:** `<=50K` and `>50K`

## Machine Learning Algorithms

### 1. Supervised Learning

**Logistic Regression**
- Used for binary income classification.
- Evaluated using Accuracy, Precision, Recall, F1 Score, and ROC-AUC.

**Random Forest Classifier**
- Uses multiple decision trees for classification.
- Evaluated using the same metrics as Logistic Regression.

### 2. Unsupervised Learning

**K-Means Clustering**
- Groups individuals into two clusters.
- Does not use the income target during clustering.
- Evaluated using the Silhouette Score.
- Cluster distributions were compared with actual income categories after clustering.

## Data Preprocessing

- Handled missing values represented by `?`.
- Removed duplicate records.
- Separated features and target variable.
- Used median imputation for numerical features.
- Used most-frequent imputation for categorical features.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Used an 80:20 train-test split for supervised models.

## Model Evaluation

The supervised models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix

K-Means was evaluated using the Silhouette Score.

Actual model results are available in `outputs/supervised_model_comparison.csv` and `outputs/kmeans_evaluation_summary.csv`.

## Project Structure

```text
Task_5_ML_Comparative_Analysis/
│
├── Dataset/
│   └── adult.csv
│
├── Notebooks/
│   └── ML_Comparative_Analysis.ipynb
│
├── outputs/
│   ├── confusion_matrix_logistic.png
│   ├── confusion_matrix_random_forest.png
│   ├── kmeans_cluster_distribution.png
│   ├── kmeans_income_comparison.png
│   ├── supervised_model_comparison.png
│   ├── supervised_model_comparison.csv
│   ├── kmeans_evaluation_summary.csv
│   └── project_conclusion.txt
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run the Project

1. Clone this repository.
2. Open the project folder in VS Code.
3. Create and activate a virtual environment.
4. Install the required libraries:

```bash
pip install -r requirements.txt
```

5. Open `Notebooks/ML_Comparative_Analysis.ipynb`.
6. Select the project's Python environment as the notebook kernel.
7. Run all notebook cells in order.

## Final Conclusion

This project demonstrates the implementation and evaluation of two supervised learning algorithms and one unsupervised learning algorithm on the Adult Income Dataset.

The supervised models are compared using multiple evaluation metrics. The model with the highest F1 Score is selected as the best-performing supervised model. K-Means provides an additional perspective by identifying groups of similar individuals without using the target variable.

## Author

**Aniket Ganesh Nimbalkar**

GitHub: https://github.com/aniketnimbalkar-2004