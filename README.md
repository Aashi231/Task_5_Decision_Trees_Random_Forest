Task 5: Decision Trees and Random Forests

1)Objective
The objective of this task is to understand and implement tree-based machine learning models for classification using:

-Decision Tree Classifier
-Random Forest Classifier

We also analyze overfitting, apply cross-validation, and interpret feature importance.

2)Tools & Libraries Used

a)Python
b)Pandas
c)NumPy
d)Matplotlib
e)Scikit-learn
f)Graphviz (for tree visualization)

3)Dataset

The dataset used in this project is the Heart Disease Dataset.
The target variable is:

-HeartDisease (0 = No Disease, 1 = Disease)
All categorical variables were encoded and the dataset was cleaned before modeling.

4)Steps Performed

A)Data Preparation

Loaded cleaned dataset

Defined features (X) and target (y)

Performed train-test split (80/20)

B)Decision Tree Classifier

Trained a Decision Tree model

Evaluated using train and test accuracy

Observed overfitting:

Train Accuracy = 1.0

Test Accuracy ≈ 0.83

Controlled overfitting using max_depth

C)Random Forest Classifier

Trained Random Forest model

Compared performance with Decision Tree

Results:

Random Forest Test Accuracy ≈ 0.875

Train Accuracy = 1.0

Random Forest performed better due to ensemble learning.

D)Cross-Validation

Performed 5-fold cross-validation.
Cross Validation Scores:

[0.8587, 0.8315, 0.8370, 0.8142, 0.7432]

Mean CV Accuracy: ≈ 0.817

Cross-validation provides a more reliable estimate of model performance.

E)Feature Importance
rf_model.feature_importances_

Key important features included:

-ST_Slope_Up
-MaxHR
-Oldpeak
-Cholesterol
These features contribute most significantly to heart disease prediction.

Key Observations

-Decision Trees tend to overfit easily.
-Limiting tree depth reduces overfitting.
-Random Forest improves generalization.
-Cross-validation gives realistic performance estimates.
-Feature importance helps interpret model decisions.

Learning Outcomes

-Understood how Decision Trees work
-Identified overfitting in tree-based models
-Controlled model complexity using max_depth
-Learned how Random Forest reduces variance
-Applied cross-validation for reliable evaluation
-Interpreted feature importance for model explainability

Conclusion

Random Forest achieved the best performance with approximately 87.5% test accuracy and 81.7% cross-validation accuracy.
Ensemble learning improved prediction stability and reduced variance compared to a single Decision Tree model.
