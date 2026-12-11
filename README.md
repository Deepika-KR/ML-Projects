# 🏠 House Price Prediction: Machine Learning Regression

A beginner-friendly machine learning project that predicts **house prices** from four features: **area**, **number of bedrooms**, **number of bathrooms**, and **house age**. It uses **Linear Regression** from scikit-learn and includes an interactive **Streamlit** web app for instant price predictions.

> 📝 Area = 2000 sq ft, 3 bedrooms, 2 bathrooms, 5 years old → 🏷️ **Predicted price: about ₹1.1 crore**

---

## ✨ Features

- 🧹 **Data cleaning**: checks for missing values and removes duplicate rows
- 📊 **Data visualization**: an area vs. price scatter plot and a regression plot with Seaborn
- ✂️ **80/20 train/test split**
- 📈 **Linear Regression** model
- 💾 **Saved model** (`house_price_model.pkl`), so you can run the app right away
- 🌐 **Streamlit web app** with simple input fields and an instant price prediction

---

## 🏗️ ML Workflow

```
Dataset.csv
    │
    ▼
🧹 Clean data ──► Check missing values · Remove duplicates
    │
    ▼
📊 Visualize ──► Area vs. price
    │
    ▼
✂️ Split (80% train / 20% test)
    │
    ▼
📈 Train Linear Regression
    │
    ▼
🔮 Predict ──► 💾 house_price_model.pkl ──► 🌐 Streamlit app (app.py)
```

---

## 📊 Dataset

`Dataset.csv` contains house records with these columns:

| Column | Description | Range in data |
|--------|-------------|---------------|
| `area` | Size of the house in square feet | 1,000 – 3,500 |
| `bedrooms` | Number of bedrooms | 2 – 5 |
| `bathrooms` | Number of bathrooms | 2 – 5 |
| `age` | Age of the house in years | 1 – 10 |
| `price` | **Target**: house price in ₹ | ₹50 lakh – ₹2 crore |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Python](https://www.python.org/) | Programming language |
| [pandas](https://pandas.pydata.org/) & [NumPy](https://numpy.org/) | Data handling |
| [Matplotlib](https://matplotlib.org/) & [Seaborn](https://seaborn.pydata.org/) | Data visualization |
| [scikit-learn](https://scikit-learn.org/) | Linear Regression and train/test split |
| [Streamlit](https://streamlit.io/) | Web interface |

---

## 📁 Project Structure

```
House-Price-Prediction/
├── main.py                 # Data cleaning, visualization, training, and saving the model
├── app.py                  # Streamlit prediction app
├── Dataset.csv             # House price dataset
├── house_price_model.pkl   # Trained model (created by main.py)
└── requirements.txt        # Python dependencies
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/House-Price-Prediction.git
cd House-Price-Prediction
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the app

A trained model is already included, so you can start predicting right away:

```bash
streamlit run app.py
```

The app opens at **http://localhost:8501**.

---

## 🏋️ Training the Model

To retrain the model (for example, after adding more rows to `Dataset.csv`):

```bash
python main.py
```

This will:

1. Load and inspect the dataset
2. Check for missing values and remove duplicates
3. Show the area vs. price chart (close the chart window to continue)
4. Split the data 80/20 and train the Linear Regression model
5. Print the actual vs. predicted prices for the test set
6. Predict the price of a sample house
7. Save the model as `house_price_model.pkl`

---

## 💡 Example Predictions

| Area (sq ft) | Bedrooms | Bathrooms | Age (years) | Predicted Price |
|--------------|----------|-----------|-------------|-----------------|
| 1,500 | 3 | 2 | 7 | ≈ ₹74 lakh |
| 2,000 | 3 | 2 | 5 | ≈ ₹1.10 crore |
| 3,000 | 5 | 4 | 1 | ≈ ₹1.60 crore |

> Predictions work best for houses **within the range of the dataset** (1,000–3,500 sq ft).

---

## ⚠️ Limitations

- The dataset is **very small** (10 unique houses), so the model is meant for learning, not real price estimates.
- The features are **closely related** (bigger houses also have more bedrooms and bathrooms and are newer), so the individual coefficients can look odd. For example, the model gives a slightly *negative* weight to bedrooms. Area does most of the work.
- Predictions for houses far outside the dataset's range (for example, 10,000 sq ft) are unreliable.

---

## 🔮 Ideas for Improvement

- Use a larger, real-world housing dataset
- Add **evaluation metrics** (MAE, RMSE, R²) in `main.py`
- Add more features (location, floor, parking, furnishing)
- Compare with other models (Decision Tree, Random Forest)
- Show a predicted vs. actual chart in the app

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repo and open a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If this project helped you learn machine learning, give it a star!
