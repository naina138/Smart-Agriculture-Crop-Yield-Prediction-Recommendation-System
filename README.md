# Smart Agriculture: Crop Yield Prediction & Recommendation System

This project provides a comprehensive data science approach to modern agriculture. By leveraging Machine Learning, it aims to help farmers and stakeholders make informed decisions regarding crop selection and yield estimation.

## 🌾 Project Overview
The project is divided into two primary modules:
1.  **Crop Production Prediction:** Estimating the yield of crops based on historical data, area, and seasonal factors.
2.  **Crop Recommendation:** Identifying the most suitable crop to grow based on soil nutrients (N, P, K) and environmental conditions (temperature, rainfall, etc.).

## 🚀 Key Features
- **Exploratory Data Analysis (EDA):** Deep dive into agricultural datasets to uncover trends and patterns.
- **High-Accuracy Models:** Comparison of various regression models, with **Random Forest** and **Decision Trees** achieving significantly high accuracy (~95%).
- **Data Visualization:** Intuitive plots using Seaborn and Matplotlib to visualize crop production per district and state.
- **Modular Workflow:** Step-by-step notebooks from data cleaning to model deployment.

## 📂 Project Structure
The project follows a numbered sequence for easy navigation:
1.  `01_Data_Analysis_Visualization.ipynb`: Initial exploration and visualization of the crop yield dataset.
2.  `02_Crop_Prediction_Model.ipynb`: Implementation of Regression models (Linear, Random Forest, Decision Tree) for production prediction.
3.  `03_Crop_Production_ML_Future_1.ipynb`: Advanced iterations for production estimation.
4.  `04_Crop_Production_ML_Future_2.ipynb`: Continued model refinement.
5.  `05_Crop_Recommendation_Model.ipynb`: Building the recommendation engine based on environmental parameters.
6.  `06_Crop_Recommendation_Iteration_3.ipynb`: Improving recommendation logic and accuracy.
7.  `07_Crop_Recommendation_Final_Testing.ipynb`: Final validation and testing of the crop recommendation system.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** 
  - Data Handling: `Pandas`, `NumPy`
  - Visualization: `Matplotlib`, `Seaborn`
  - Machine Learning: `Scikit-learn`
- **Environment:** Jupyter Notebook

## 📊 Results

### Crop Yield Prediction
The Random Forest Regressor outperformed other models with high reliability for production estimation.

![Crop Yield Prediction Data](accuracy.png)

### Crop Recommendation
Successfully recommends crops based on soil ph, nitrogen, phosphorus, potassium, and weather conditions.

![Model Performance and Recommendation](<accuracy score and prediciton.png>)

### Future Prediction Example
![Future Prediction Result](prediction.png)

## 🔧 How to Use
1. Clone this repository.
2. Ensure you have the datasets (`crop_production.csv` and `Crop_recommendation.csv`) in the root folder.
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
4. Run the notebooks in sequential order (01 to 07).

## 📈 Future Scope
- Integration with real-time weather APIs.
- Developing a user-friendly Web Interface using Streamlit or Flask.
- Adding more datasets for a broader geographical reach.

---
*Created by Naina | Guided by: Rohit kumar*
*Project: Crop Yield Prediction & Recommendation System*
