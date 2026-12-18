# Heart Disease Prediction using KNN

A machine learning project that predicts the risk of heart disease from clinical data. Five classification models are compared, and the best one (**K-Nearest Neighbors**) is used in an interactive **Streamlit** web app.

## Results

Evaluated on a stratified 80/20 train/test split (`random_state=42`):

| Model | Accuracy | F1 Score |
| --- | --- | --- |
| **KNN** | **0.8859** | **0.8986** |
| Logistic Regression | 0.8750 | 0.8878 |
| Naive Bayes | 0.8696 | 0.8788 |
| SVM (RBF kernel) | 0.8641 | 0.8804 |
| Decision Tree | 0.7446 | 0.7513 |

KNN performed best and was saved for the app.

## Dataset

918 patient records with 11 clinical features and a binary `HeartDisease` target: age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, maximum heart rate, exercise-induced angina, oldpeak (ST depression) and ST slope. The data has no duplicate rows.

## Method

1. **Cleaning**: replaced invalid zero values (such as zero cholesterol or blood pressure) with sensible values.
2. **Encoding**: one-hot encoded the categorical features.
3. **Scaling**: standardised features with `StandardScaler`.
4. **Modelling**: trained and compared Logistic Regression, KNN, Naive Bayes, Decision Tree and SVM.
5. **Saving**: stored the KNN model, scaler and column order with `joblib`.

## Web app

`app.py` is a Streamlit app. Enter a patient's details and click **Predict** to see a **High Risk** or **Low Risk** result.

## Project structure

```
HeartdiseaseFinal.ipynb   data cleaning, model comparison, evaluation
app.py                    Streamlit web app
knn_heart_model.pkl       trained KNN model
heart_scaler.pkl          fitted scaler
heart_columns.pkl         expected feature columns
```

## How to run

```bash
git clone https://github.com/Harshit-Mishra-24/heart-disease-prediction-using-knn.git
cd heart-disease-prediction-using-knn
pip install streamlit pandas scikit-learn joblib
streamlit run app.py
```

To rerun the notebook, add the dataset as `heart.csv` in the same folder.

## Tech stack

Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Streamlit, joblib

## Disclaimer

This is an educational project. It is **not** a medical tool and must not be used for diagnosis or treatment decisions.
