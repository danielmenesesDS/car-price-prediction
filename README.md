# Used Car Price Prediction

A Machine Learning project focused on predicting the market prices of used vehicles through regression algorithms, feature selection techniques, and an interactive prediction simulator.

## 1. Project Overview

Estimating the market value of a used vehicle is a challenging task because its price depends on multiple factors, including brand, model, manufacturing year, mileage, engine specifications, transmission, fuel type, vehicle condition, and geographic location.

This project aims to develop a predictive model capable of estimating used car prices based on historical vehicle listings and their characteristics.

The solution follows an end-to-end Machine Learning workflow, covering data exploration, preprocessing, feature selection, model training, hyperparameter optimization, performance evaluation, and interactive price prediction.

## 2. Business Problem

In the used car market, determining an appropriate selling price is essential for both buyers and sellers.

Overpricing may reduce the likelihood of selling a vehicle, while underpricing can result in financial losses. Traditional price estimation methods may also be subjective and inconsistent.

This project addresses this problem by applying Machine Learning regression techniques to identify patterns in historical vehicle data and generate data-driven price estimates.

## 3. Dataset Description

The dataset contains **60,000 records and 33 variables**, representing used vehicle listings from Malaysia.

The main variables include:

| Category | Variables |
|---|---|
| Vehicle identification | Brand, model, body type |
| Technical specifications | Engine displacement, power, fuel type, gearbox |
| Vehicle condition | Mileage, vehicle age, repair damage status |
| Listing information | Seller type, offer type, registration date |
| Geographic information | State, region code |
| Target variable | `price` |

The target variable is `price`, which represents the vehicle's listed selling price.

## 4. Project Methodology

The project follows a structured Machine Learning pipeline:

1. **Data Loading and Initial Inspection:** Dataset structure, variable types, missing values, and duplicates are examined.
2. **Exploratory Data Analysis (EDA):** Price distributions and relationships between vehicle characteristics and selling prices are analyzed.
3. **Data Preprocessing:** Numerical and categorical variables are prepared using appropriate transformation techniques.
4. **Data Splitting:** Training, validation, and test datasets are created to evaluate model performance and generalization.
5. **Feature Selection:** Three approaches are implemented and compared:
   - **Filter:** Statistical criteria are used to identify relevant features.
   - **Wrapper:** Different feature subsets are evaluated according to model performance.
   - **Embedded:** Feature selection is incorporated into the model training process using LASSO.
6. **Model Training:** Multiple regression algorithms are trained and compared.
7. **Hyperparameter Optimization:** Randomized Search and cross-validation are applied to improve model performance.
8. **Model Evaluation:** The final model is evaluated using MAE, RMSE, R², and MAPE.
9. **Interactive Simulation:** A user-friendly interface is developed to estimate vehicle prices from user-provided characteristics.

## 5. Machine Learning Models

The project explores and compares the following regression algorithms:

- Linear Regression
- Ridge Regression
- LASSO Regression
- Random Forest Regressor
- K-Nearest Neighbors (KNN)
- Support Vector Regression (SVR)
- HistGradientBoosting Regressor

The models are evaluated under different feature-selection strategies to identify the most effective configuration.

## 6. Model Performance and Results

The best-performing configuration was **HistGradientBoosting with Embedded Feature Selection**.

The following results were obtained on the held-out test dataset:

| Evaluation Metric | Test Result |
|---|---:|
| Mean Absolute Error (MAE) | 2,516.54 |
| Root Mean Squared Error (RMSE) | 4,372.73 |
| R² Score | 0.9756 |
| Mean Absolute Percentage Error (MAPE) | 9.42% |

### Feature Selection Comparison

The following table presents the validation performance of the optimized HistGradientBoosting model under the three feature-selection approaches:

| Feature Selection Method | MAE | RMSE | R² | MAPE |
|---|---:|---:|---:|---:|
| Filter | 3,309.01 | 5,866.19 | 0.9566 | 11.24% |
| Wrapper | 4,064.28 | 6,674.59 | 0.9439 | 13.78% |
| Embedded | 2,491.63 | 4,278.32 | 0.9769 | 9.34% |

Embedded feature selection achieved the best validation results among the three approaches.

### Results Interpretation

The final model achieved an R² score of **0.9756**, indicating that it explains approximately 97.56% of the variance in vehicle prices within the test dataset.

The MAE of 2,516.54 indicates the average absolute difference between predicted and actual prices, while the RMSE of 4,372.73 gives greater weight to larger prediction errors.

The validation and test results are relatively close, suggesting consistent predictive performance on unseen observations.

## 7. Interactive Price Prediction Simulator

An interactive prediction simulator was developed using **ipywidgets**, allowing users to estimate the price of a used vehicle by entering its characteristics.

The interface includes inputs such as:

- Vehicle brand and model.
- Geographic location.
- Body type.
- Fuel type and transmission.
- Engine displacement and power.
- Mileage and vehicle age.
- Seller and listing information.
- Vehicle repair damage status.

Once the information is submitted, the application processes the inputs through the fitted preprocessing pipeline and applies the selected feature set and optimized HistGradientBoosting model.

The simulator then displays the estimated selling price.

### Simulator Preview

![Interactive Used Car Price Prediction Simulator](docs/images/simulation.png)

## 8. Technologies and Libraries

The project was developed using the following technologies:

- **Python:** Main programming language.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib and Seaborn:** Data visualization and exploratory analysis.
- **Scikit-learn:** Machine Learning algorithms, preprocessing, feature selection, and model evaluation.
- **SciPy:** Scientific computing and optimization support.
- **Jupyter Notebook / Google Colab:** Development and experimentation environment.
- **ipywidgets:** Interactive prediction interface.

## 9. Repository Structure

```text
car-price-prediction/
│
├── data/
│   ├── raw/
│   │   └── used_car.csv
│   └── processed/
│
├── docs/
│   ├── images/
│   │   └── simulation.png
│   └── Project_Overview.pptx
│
├── notebooks/
│   └── Car_Price_Prediction.ipynb
│
├── reports/
│   └── figures/
│
├── src/
│
├── .gitignore
├── README.md
└── requirements.txt
```

## 10. Installation and Execution

Clone the repository:

```bash
git clone https://github.com/danielmenesesDS/car-price-prediction.git
```

Navigate to the project directory:

```bash
cd car-price-prediction
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook notebooks/Car_Price_Prediction.ipynb
```

Alternatively, upload the notebook to Google Colab and configure the dataset path before executing the cells.

**Note:** The interactive simulator requires a Jupyter environment with widget support.

## 11. Conclusions

This project demonstrates how Machine Learning techniques can be applied to the used vehicle market to support price estimation and decision-making.

The experimental results show that combining HistGradientBoosting with Embedded feature selection provides the strongest predictive performance among the evaluated configurations.

The interactive simulator extends the model beyond experimentation, allowing users to generate price estimates from individual vehicle specifications.

## 12. Author

**Daniel Meneses**

GitHub: [@danielmenesesDS](https://github.com/danielmenesesDS)
