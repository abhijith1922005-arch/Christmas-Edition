# Heart Failure Prediction: ML Challenge

Binary classification of heart disease from 11 clinical features (`Dataset/heart.csv`, 918 rows).

## Folders
- `Dataset/`: heart.csv
- `Notebooks/`: Heart_Failure_ML_Challenge.ipynb (investigation, EDA, preprocessing, models, PCA, SMOTE, tuning)
- `Reports/`: final report (PDF) and experiment log (Excel)
- `Visualizations/`: EDA and model comparison plots
- `Screenshots/`: key results (confusion matrix and ROC curve)

## How to run
    pip install -r requirements.txt
    jupyter notebook Notebooks/Heart_Failure_ML_Challenge.ipynb

In Google Colab, upload the notebook and `heart.csv`, then choose Run all.

## Result
Final model: SVM (chosen by CV F1). Test F1 0.886, recall 0.912, ROC-AUC 0.942.
