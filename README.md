# ml_mini
💰 Personalized Financial Advisor (Inflation-Aware)
A machine learning-powered tool to help users estimate their ideal monthly savings based on personal income, expenses, and lifestyle factors. The model is inflation-aware and can suggest realistic savings goals tailored to individual financial profiles.

📌 Features
Predicts Desired Savings using a trained RandomForestRegressor model.

Accepts detailed personal financial inputs through a user-friendly Streamlit interface.

Adjusts savings predictions based on current inflation rate.

Encodes categorical fields and scales numerical ones using saved preprocessing assets.

🧠 Model Workflow
1. Data Preprocessing:

Loaded CSV from Google Drive.

Label-encoded Occupation and City_Tier.

Standardized numerical features.

2. Model Training:

Used RandomForestRegressor from scikit-learn.

Achieved strong performance (R² ≈ 0.94).

3. Artifacts Saved:

financial_model.pkl – Trained ML model

scaler.pkl – Feature scaler

label_encoders.pkl – Encoders for categorical inputs

4. Deployment:

Interactive prediction app using Streamlit

Accepts live user input and predicts inflation-adjusted savings

📁 Project Structure

.
├── financial_model.pkl
├── scaler.pkl
├── label_encoders.pkl
├── app.py                 # Streamlit web app
├── model_training.ipynb   # Jupyter/Colab script for training
├── data.csv               # Dataset (assumed stored in Google Drive)
└── README.md

🚀 How to Run the App

🔧 Setup

pip install streamlit pandas scikit-learn

▶️ Run the Streamlit App

streamlit run app.py

🧪 Sample Model Metrics
Mean Absolute Error (MAE): ~128.70

Root Mean Squared Error (RMSE): ~2138.98

R² Score: 0.94

🏷️ Input Features
Category            Features
Demographics	      Income, Age, Dependents, Occupation, City_Tier
Expenses           	Rent, Loan, Insurance, Groceries, Transport, Eating Out, Entertainment, Utilities, Healthcare, Education, Misc
Others	            Disposable Income, Potential Savings in 9 categories
Inflation	          Adjustable via slider

📦 Output
Predicted monthly Desired Savings, adjusted to match current inflation rate in India (CPI-based).
