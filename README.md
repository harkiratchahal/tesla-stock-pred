# Tesla Stock Price Prediction

This project predicts Tesla's stock price movement using machine learning models. It includes data preprocessing, feature engineering, exploratory data analysis, and model training/evaluation.

## Project Structure

- `stock_prediction.ipynb`: Jupyter notebook containing all code for data analysis, feature engineering, model training, and evaluation.
- `Tesla.csv`: Historical Tesla stock price data (Date, Open, High, Low, Close, Volume, Adj Close).

## Features & Workflow

1. **Data Loading & Exploration**
   - Loads Tesla stock data from CSV.
   - Explores data shape, summary statistics, and missing values.
   - Visualizes closing prices and feature distributions.
2. **Feature Engineering**
   - Extracts date features (day, month, year, quarter-end).
   - Creates new features: `open-close`, `low-high`, and a binary `target` for next-day price movement.
3. **Data Preprocessing**
   - Drops unnecessary columns (e.g., `Adj Close`).
   - Scales features using `StandardScaler`.
4. **Model Training & Evaluation**
   - Splits data into training and test sets.
   - Trains Logistic Regression, SVM, and XGBoost classifiers.
   - Evaluates models using ROC AUC score and confusion matrix.

## Requirements

- Python 3.x
- Jupyter Notebook
- pandas, numpy, matplotlib, seaborn
- scikit-learn
- xgboost

Install requirements with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

## Usage

1. Open `stock_prediction.ipynb` in Jupyter Notebook.
2. Run all cells to reproduce the analysis and results.

## Results

- The notebook outputs training and validation accuracy for each model.
- Visualizations include price trends, feature distributions, and confusion matrices.

## License

This project is for educational purposes only.
