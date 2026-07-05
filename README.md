# Brain Tumor Classification using Machine Learning

This project focuses on the classification of brain tumors as **Malignant** or **Benign** using Machine Learning techniques. Three different classification models were trained and evaluated to determine the most accurate approach for tumor prediction.

## Features

* Binary classification of brain tumors
* Comparison of three Machine Learning models
* Data preprocessing and feature engineering
* Model training and evaluation
* Performance comparison using test accuracy

## Models Used

* XGBoost (XGB Classifier)
* Random Forest Classifier
* Logistic Regression

## Dataset

The dataset was divided into:

* **70% Training Data**
* **30% Testing Data**

The models were trained using the training dataset and evaluated on the unseen testing dataset.

## Results

| Model                    | Test Accuracy |
| ------------------------ | ------------: |
| XGBoost Classifier       |    **98.84%** |
| Random Forest Classifier |    **98.58%** |
| Logistic Regression      |    **97.16%** |

Among the three models, **XGBoost Classifier** achieved the highest prediction accuracy on the testing dataset.

## Tech Stack

* Python
* Jupyter Notebook
* Scikit-learn
* XGBoost
* Pandas
* NumPy
* Matplotlib

## Workflow

1. Load and preprocess the dataset.
2. Split the data into training (70%) and testing (30%) sets.
3. Train Logistic Regression, Random Forest, and XGBoost models.
4. Evaluate model performance on the testing dataset.
5. Compare classification accuracy and identify the best-performing model.

## Future Improvements

* Hyperparameter optimization
* Cross-validation
* Deep Learning (CNN-based) approach
* Model deployment as a web application
* Explainable AI using SHAP or LIME

## License

This project is intended for educational and research purposes.
