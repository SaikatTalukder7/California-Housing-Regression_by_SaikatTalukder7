# California Housing Price Prediction 🏠

A machine learning regression project that compares multiple algorithms to predict median house values using the California Housing dataset from Scikit-learn.

## 📌 Project Overview

The objective of this project is to predict the median house value of California districts using housing, demographic, and geographical features.

The project follows a complete machine learning workflow, including data exploration, visualization, preprocessing, model training, evaluation, cross-validation, residual analysis, and sample prediction.

## 🏡 California Housing Gallery

The following real photographs illustrate residential properties and suburban neighborhoods in California.

### California Residential Houses

![California Suburban House](https://commons.wikimedia.org/wiki/Special:FilePath/Suburban_tract_house.JPG?width=900)

*Suburban residential house in California.*

### California Residential Neighborhood

![California Residential Neighborhood](https://commons.wikimedia.org/wiki/Special:FilePath/Salinas_Houses.jpg?width=900)

*Suburban houses in Salinas, California.*

*These photographs are included for project presentation only. They are not part of the California Housing dataset and are not used for model training or prediction.*

### Photo Credits

- Suburban tract house: [Brendel](https://commons.wikimedia.org/wiki/File:Suburban_tract_house.JPG), CC BY-SA.
- Salinas houses: [Brendel](https://commons.wikimedia.org/wiki/File:Salinas_Houses.jpg), CC BY-SA 2.5.

## 📊 Dataset Information

- **Dataset:** California Housing Dataset
- **Source:** Scikit-learn built-in dataset
- **Total Records:** 20,640
- **Input Features:** 8
- **Target:** Median House Value

The dataset is loaded using `fetch_california_housing(as_frame=True)`.

### Input Features

| Feature | Description |
|---|---|
| `MedInc` | Median income in the block group |
| `HouseAge` | Median house age |
| `AveRooms` | Average number of rooms |
| `AveBedrms` | Average number of bedrooms |
| `Population` | Block group population |
| `AveOccup` | Average household occupancy |
| `Latitude` | Geographic latitude |
| `Longitude` | Geographic longitude |

**Target Unit:** The target values are expressed in units of $100,000. For example, a value of `2.0` represents approximately $200,000.

## 🤖 Machine Learning Models

Six regression algorithms are evaluated using different parameter configurations.

| Model | Parameters Tested |
|---|---|
| Linear Regression | Default |
| Ridge Regression | alpha = 0.1, 1, 10 |
| Decision Tree Regressor | max_depth = 5, 10, 20 |
| Random Forest Regressor | n_estimators = 50, 100, 200 |
| Gradient Boosting Regressor | n_estimators = 50, 100, 200 |
| KNN Regressor | n_neighbors = 3, 5, 7 |

**Total Models:** 6 algorithms  
**Total Configurations:** 16

Feature scaling is applied to Ridge Regression and KNN Regressor using pipelines. The scaler is fitted on training data only to help prevent data leakage.

## 🔄 Project Workflow

1. Load the California Housing dataset.
2. Explore dataset information and feature descriptions.
3. Perform Exploratory Data Analysis (EDA).
4. Check missing values and duplicate records.
5. Visualize target distribution and feature relationships.
6. Analyze feature correlations using a heatmap.
7. Explore geographical patterns using latitude and longitude.
8. Split the dataset into training and testing sets (80/20).
9. Train multiple regression models.
10. Evaluate and compare model configurations.
11. Perform 5-fold cross-validation.
12. Analyze actual versus predicted values.
13. Perform residual analysis.
14. Examine prediction errors for high-value houses.
15. Predict the value of a sample house.

The train-test split uses `random_state=42`. Cross-validation is performed on the training set, keeping the test set separate.

## 📈 Evaluation Metrics

The regression models are evaluated using four metrics:

- **MAE (Mean Absolute Error):** Measures the average absolute prediction error. Lower is better.
- **MSE (Mean Squared Error):** Measures the average squared prediction error. Lower is better.
- **RMSE (Root Mean Squared Error):** Measures prediction error in the target's original unit. Lower is better.
- **R² Score:** Measures how much variation in the target is explained by the model. Higher is better.

Five-fold cross-validation uses RMSE to compare model stability.

## 📊 Data Visualization

The notebook includes several visualizations:

- Median house value distribution.
- Feature histograms.
- Feature boxplots.
- Feature correlation heatmap.
- Median income versus median house value.
- Geographical distribution of housing values.
- Actual versus predicted values.
- Residual analysis.

Residential photographs included in the notebook, if any, are for presentation purposes only and are not used as model input data.

## 🏆 Results

The notebook generates:

- A final comparison table of all 16 configurations.
- MAE, MSE, RMSE, and R² scores.
- Best-performing configuration based on test-set RMSE.
- 5-fold cross-validation results.
- Actual versus predicted visualization.
- Residual analysis.

The best-performing model and its metric values are generated when the notebook is executed. Refer to the notebook's final comparison and conclusion sections for the actual results.

## 🛠️ Technologies Used

- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 🚀 How to Run

### Google Colab

1. Open the notebook from this repository.
2. Upload it to [Google Colab](https://colab.research.google.com/) if needed.
3. Run all cells from top to bottom.

An internet connection may be required the first time Scikit-learn fetches the dataset.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/California-Housing-Regression.git
cd California-Housing-Regression
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `California_Housing_Regression.ipynb` and run the cells.

## 📁 Repository Structure

```text
California-Housing-Regression/
│
├── California_Housing_Regression.ipynb
└── README.md
```

## 🎯 Learning Outcomes

- Understanding regression problems.
- Working with real-world housing data.
- Performing exploratory data analysis.
- Visualizing geographical and statistical patterns.
- Training and comparing multiple regression algorithms.
- Applying feature scaling through pipelines.
- Evaluating regression models using multiple metrics.
- Using cross-validation to assess model stability.
- Analyzing prediction errors and residuals.

## 👨‍💻 Author

**Saikat Talukder**  
CSE Student | Metropolitan University, Bangladesh

- GitHub: [SaikatTalukder7](https://github.com/SaikatTalukder7)
- Portfolio: [saikattalukder7.vercel.app](https://saikattalukder7.vercel.app/)

---

*This project was completed as part of an academic Artificial Intelligence Lab assignment.*
