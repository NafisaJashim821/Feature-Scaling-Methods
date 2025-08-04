





# 📊 Feature Scaling Methods

This project demonstrates several popular **feature scaling techniques** using a dataset with numerical features: `Age` and `Salary`. Feature scaling is a vital preprocessing step that brings all features to the same scale to enhance model performance.



## 📁 Dataset

The dataset is loaded using:

```python
data_set = pd.read_csv('feature scaling.csv')
```

It contains the following columns:

* `Age`
* `Salary`

These numerical columns are used to apply and visualize different scaling techniques.



## 🔍 Feature Scaling Techniques

### ✅ 1. **Min-Max Scaling** (Normalization)

* Scales features to a range \[0, 1].
* Formula:


  x' = {x - x_{min}}{x_{max} - x_{min}}

* Applied manually and using `MinMaxScaler` from `scikit-learn`.

---

### ✅ 2. **Standardization** (Z-score Normalization)

* Transforms features to have zero mean and unit variance.
* Formula:

  
  x' = {x - \mu}{\sigma}




### ✅ 3. **Max Absolute Scaling**

* Scales features by dividing by the maximum absolute value.
* Formula:

  
  x' = {x}{|x_{max}|}
  


## 📈 Visualizations

Each method includes distribution plots using Seaborn to compare feature distributions:

* Before scaling
* After each type of scaling



## 🛠️ Tools & Libraries Used

* Python
* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `scikit-learn`





