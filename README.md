# Concrete Strength Prediction

Streamlit app predicting concrete compressive strength (MPa) from mix proportions and age.

## Model
Linear regression (scikit-learn), 80/20 split: **R² 0.63**, RMSE ≈ 9.8 MPa.

## Run
```bash
pip install -r requirements.txt
streamlit run concrete.py
```
