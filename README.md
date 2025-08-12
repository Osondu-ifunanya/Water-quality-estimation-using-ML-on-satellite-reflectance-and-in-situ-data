
# Water Quality Estimation using ML on Satellite Reflectance (Synthetic Data)

## 📌 Project Overview

This project demonstrates how to estimate **water quality parameters** such as turbidity, chlorophyll-a, and suspended solids using **machine learning models** trained on **synthetic satellite reflectance data**.
By simulating reflectance data from various spectral bands, the project provides a foundation for building predictive water quality models that can be adapted to **Sentinel-2, Landsat-8/9, or MODIS** datasets.

---

## 🚀 Features

* Generates **synthetic satellite reflectance data** for different water conditions.
* Simulates **water quality parameters** based on spectral characteristics.
* Uses **Random Forest Regression** for prediction.
* Includes model training, evaluation, and visualization.
* Easily adaptable to **real-world remote sensing datasets**.

---

## 📂 Project Structure

```
├── water_quality_ml.py       # Main Python script
├── synthetic_data.csv        # Generated dataset (synthetic)
├── README.md                 # Project documentation
└── requirements.txt          # Required Python packages
```

---

## 📊 Workflow

1. **Synthetic Data Generation** – Create random reflectance values for key spectral bands.
2. **Water Quality Parameter Simulation** – Generate corresponding turbidity, chlorophyll, and suspended solids values.
3. **Model Training** – Fit a Random Forest model to predict parameters from reflectance data.
4. **Model Evaluation** – Calculate R² and RMSE scores.
5. **Visualization** – Plot actual vs predicted values.

---

## 📦 Requirements

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib
```

---

## ▶️ How to Run

```bash
python water_quality_ml.py
```

---

## 📈 Example Output

* **R² Score** – Model accuracy on test data.
* **RMSE** – Root Mean Square Error for prediction.
* **Scatter Plots** – Visualization of prediction performance.

---

## 🔮 Future Improvements

* Integrate **Sentinel-2 or Landsat** actual reflectance data.
* Include **deep learning models** for improved prediction.
* Add **spatial mapping** of predicted water quality.

---

## 📜 License

This project is for **educational and research purposes only**.


