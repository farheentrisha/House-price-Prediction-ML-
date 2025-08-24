# 🏠 House Price Prediction - Data Preprocessing

This project prepares a dataset for predicting house prices using **data preprocessing techniques** in Python. The main focus is on **handling categorical variables** using `OneHotEncoder` and creating a clean numeric dataset ready for machine learning models.


## 📌 Project Overview
The notebook demonstrates:
- Loading and exploring the dataset
- Identifying numerical and categorical columns
- Handling missing values
- Encoding categorical columns using **One-Hot Encoding**
- Combining encoded columns with the original dataset to create a final numeric DataFrame

---

## 📂 Dataset Details
- **Shape:** `2919 rows × 13 columns`
- Contains:
  - **Numerical features** (e.g., LotArea, YearBuilt)
  - **Categorical features** (e.g., Neighborhood, HouseStyle)

---

## 🔑 Key Steps in the Notebook
1. **Import Required Libraries**
   - `pandas`, `numpy`, `scikit-learn`
2. **Load the Dataset**
   ```python
   dataset = pd.read_csv('your_dataset.csv')
   print(dataset.shape)
## How to Run
1.Clone this repository:

 git clone https://github.com/yourusername/house-price-preprocessing.git

2. Navigate to the folder:

 cd house-price-preprocessing
 
3. Install dependencies:

pip install -r requirements.txt

4. Open Jupyter Notebook:

jupyter notebook house_price_prediction.ipynb
