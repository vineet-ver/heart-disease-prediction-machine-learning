# ❤️ Heart Disease Prediction using RandomForestClassifier

This project predicts whether a person has **heart disease** based on medical attributes using a **RandomForestClassifier**.  
It uses the [Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset).

---

## 📌 Project Workflow
1. Import libraries  
2. Load dataset  
3. Split dataset into features & target  
4. Train RandomForest model  
5. Evaluate performance  
6. Predict on new user input  

---

## 📌 1. Import Libraries
```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score
