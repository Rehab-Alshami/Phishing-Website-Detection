# Phishing-Website-Detection
CS 432 AI Project - Detecting phishing websites using Decision Tree and Random Forest
# Phishing Website Detection

CS 432 - Artificial Intelligence Project

## About the Project
Phishing websites copy trusted websites to steal passwords and personal information. In this project, we used machine learning to classify websites as phishing or legitimate.

## Dataset
Phishing Websites Dataset from the UCI Machine Learning Repository.
- 11,055 websites and 30 features (values -1, 0, 1)
- After removing duplicates and conflicting records: 5,721 websites

## Models
- Decision Tree
- Random Forest

## Results (Testing Set)

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Decision Tree | 93.95% | 94.55% | 93.69% | 94.12% |
| Random Forest | 96.74% | 97.27% | 96.40% | 96.83% |

Random Forest gave the best results.

## Files
- ALProject.ipynb: the full project code in Jupyter Notebook

## How to Run
1. Open ALProject.ipynb in Jupyter Notebook
2. Run all cells (the dataset is downloaded automatically)

## Team
- Reem Salem Alharbi
- Leen
- Nada Lafi Alharbi
- Deem Alsalamah
- Dana Alsuhaibani
- Rehab Alshami
