# Genius Stock Market Prediction Project Report

## Project Details

**Project Title:** Genius Stock Market Prediction Project  
**Project Domain:** Machine Learning and Web Application  
**Problem Statement:**  
Investors and learners often find it difficult to estimate near-term stock movement using raw market data alone. There is a need for a simple, transparent, and interactive system that can collect historical market data, generate next-day predictions, and present results in an understandable format.

**Objectives:**
1. Build a stock prediction system using historical market data.
2. Provide an interactive interface for selecting ticker, period, and model parameters.
3. Predict next-day closing price using a linear regression model.
4. Display key evaluation metrics and prediction visualizations.
5. Present additional business health indicators for selected companies.

**Technology Stack:**
1. Python
2. Streamlit
3. yfinance
4. pandas
5. numpy
6. scikit-learn
7. matplotlib

**System Architecture Overview:**  
The system follows a modular pipeline: user input -> data fetching -> preprocessing and feature engineering -> model training -> evaluation -> visualization -> business health dashboard.

**Modules Developed:**
1. User input module (ticker, date range, model settings)
2. Data acquisition module (market and currency data)
3. Feature engineering module (lag values, moving average, volatility)
4. Model training and prediction module
5. Performance evaluation module
6. Visualization module
7. Business health dashboard module (growth, revenue, profit margin)

**Testing Performed:**
1. Unit testing of core functions
2. Integration testing of full workflow
3. Functional UI testing with multiple ticker and date inputs

**Deployment Environment:**  
Local machine execution through Streamlit (`streamlit run app.py`) with internet connectivity for live financial data.

**Known Limitations:**
1. Model is linear and may not capture complex market behavior.
2. Prediction quality depends on external data availability.
3. Real-time events and sentiment are not included.
4. Financial statements may be unavailable for some tickers.

**Future Enhancements Considered:**
1. Advanced models such as LSTM and ensemble methods
2. Sentiment analysis from financial news
3. Portfolio-level prediction and risk analytics
4. Cloud deployment and user authentication

## 1. Implementation Approaches

The project was implemented using a practical and modular approach. Historical stock data is fetched using Yahoo Finance APIs through the `yfinance` library. The preprocessing stage handles missing values and prepares stable input features. Feature engineering includes lag-based close prices, moving average, and rolling volatility to capture short-term trends and fluctuations.

A time-ordered split strategy is used to separate training and testing data, reducing leakage from future observations. A linear regression model is trained for next-day close prediction. Performance is assessed using Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-squared (R2). The final results are displayed in an interactive Streamlit interface with prediction charts and KPI cards. Currency conversion from USD to INR is included to improve user interpretability.

## 2. System Architecture

The system architecture is divided into five logical layers:

1. **Presentation Layer**  
   Streamlit UI collects user inputs and displays metrics, charts, and tabular data.

2. **Data Layer**  
   `yfinance` fetches historical stock OHLCV data, USD/INR exchange rate, and company financial information.

3. **Processing Layer**  
   Preprocessing fills missing values and transforms raw data into model-ready format.

4. **Model Layer**  
   Linear regression model trains on engineered features and predicts next-day close.

5. **Evaluation and Reporting Layer**  
   Computes error metrics, generates comparison plots, and displays business health indicators.

This layered design improves maintainability and allows future replacement of the model without changing the user interface.

## 3. Testing Approach

Testing was conducted in three stages:

1. **Unit-level validation** for individual functions such as data fetch, feature generation, split logic, and metric computation.
2. **Integration testing** for complete pipeline execution from input selection to final dashboard output.
3. **Functional testing** for user-facing behavior including invalid inputs, short date ranges, and custom ticker handling.

The testing strategy focused on correctness, robustness, and clear user feedback during failure conditions.

## 4. Unit Testing

Unit testing concentrated on core computational and data-handling components:

1. **`fetch_data()`**  
   Verified that valid tickers return non-empty DataFrames and invalid/unsupported tickers return empty output safely.

2. **`build_features()`**  
   Confirmed creation of lag features, moving average, volatility, and target column with correct row alignment after null removal.

3. **`train_test_split_time()`**  
   Ensured chronological train-test partitioning without random shuffling.

4. **`evaluate_model()`**  
   Validated computation of MSE, RMSE, and R2 using test predictions.

5. **`predict_next_day()`**  
   Checked that the output is a numeric scalar using the latest feature row.

6. **Currency conversion logic**  
   Verified INR conversion for KPIs and metrics using latest exchange rate.

## 5. Integration Testing

Integration testing validated end-to-end workflow under realistic usage:

1. User selects ticker, date range, and model parameters in sidebar.
2. System fetches stock history and exchange rate.
3. Features are generated and model is trained.
4. Predictions are produced and evaluated.
5. Dashboard presents KPIs, charts, and recent data preview.
6. Business health panel displays long-term growth and financial indicators.

The complete flow was verified for both predefined tickers and custom ticker input. Error states were checked to ensure the system provides clear guidance when data is insufficient.

## 6. Test Cases

| ID | Description | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|---|
| TC-01 | Load default ticker and run prediction | Ticker: AAPL, default date range, default parameters | Dashboard renders with metrics and chart | Dashboard rendered successfully with KPI and prediction plot | Pass |
| TC-02 | Validate custom ticker input | Custom ticker: MSFT | System fetches data and executes full pipeline | Data loaded and prediction generated | Pass |
| TC-03 | Handle invalid ticker | Custom ticker: INVALID123 | User receives error message about data availability | Error displayed: not enough data returned | Pass |
| TC-04 | Short date range validation | Range less than required feature window | System blocks prediction and prompts for wider range | Error message displayed for insufficient data | Pass |
| TC-05 | Feature generation correctness | Lag days: 5, MA window: 10 | Engineered columns created with aligned target | Feature matrix generated without misalignment | Pass |
| TC-06 | Time-based split correctness | Train split: 0.8 | Oldest data in train set, latest in test set | Chronological split observed | Pass |
| TC-07 | Model evaluation output | Valid train/test sets | MSE, RMSE, and R2 displayed as numeric values | All metrics displayed correctly | Pass |
| TC-08 | Next-day prediction generation | Latest feature row from dataset | Numeric next-day close prediction shown in KPI card | Predicted value displayed in INR | Pass |
| TC-09 | Exchange rate fallback | Simulated FX fetch failure | Default conversion rate applied safely | Fallback conversion used without crash | Pass |
| TC-10 | Business dashboard rendering | Valid ticker with financial data | Growth, revenue, margin, and charts displayed | Business health section rendered correctly | Pass |

## 7. Test Reports

Testing outcomes indicate stable system behavior for normal and boundary scenarios. A total of 10 core test cases were designed and validated, with successful completion across data loading, feature engineering, model execution, and user interface rendering. Error handling was effective for invalid tickers and inadequate date ranges. No blocking defects were identified during functional validation.

Minor observations include dependence on external API availability and variability in prediction performance during highly volatile market periods.

## 8. User Documentation

1. Install dependencies from `requirements.txt`.
2. Start the application using `streamlit run app.py`.
3. Open the local Streamlit URL in a browser.
4. Choose a stock ticker from the sidebar or enter a custom ticker.
5. Select start and end dates.
6. Adjust parameters: train split, lag days, moving average window.
7. Click **Run prediction**.
8. Review output cards: last close, predicted next close, and predicted move.
9. Check model performance metrics (MSE, RMSE, R2).
10. Analyze the prediction chart and recent data table.
11. Review the 5-year business health dashboard for long-term context.

## 9. Results and Discussion

The developed system successfully demonstrates short-term stock closing price prediction in an interactive format. The linear regression model provided interpretable outputs and acceptable baseline performance for educational and exploratory usage. The inclusion of lag and trend features improved prediction consistency compared to raw input-only modeling.

The interface design supports usability by combining metric cards, charts, and historical previews. The business health dashboard complements short-term prediction with longer-term company indicators, enabling broader analytical interpretation. However, performance varied across tickers and market conditions, indicating the need for more advanced nonlinear models in future work.

## 10. Conclusion

The Genius Stock Market Prediction Project achieved its primary objectives by integrating data acquisition, machine learning, and visualization into a single web-based platform. The system is practical for demonstration, academic learning, and basic market trend exploration. It provides a clear foundation for further research and model improvement.

## 11. Significance of the System

1. Demonstrates application of machine learning in financial forecasting.
2. Provides a user-friendly tool for students and beginner analysts.
3. Bridges theory and practice through real-world market data usage.
4. Supports transparent decision support with interpretable model output.
5. Establishes a reusable baseline architecture for future financial analytics projects.

## 12. Limitations

1. Linear regression cannot fully model complex nonlinear market patterns.
2. External factors such as news, policy changes, and sentiment are excluded.
3. Dependence on third-party API uptime and response quality.
4. Single-step next-day prediction only; no long-horizon forecasting module.
5. Limited risk modeling and no portfolio optimization component.

## 13. Future Scope

1. Integrate advanced predictive models (LSTM, XGBoost, ensemble methods).
2. Add sentiment and macroeconomic indicators for richer features.
3. Implement multi-day and probabilistic forecasting.
4. Introduce portfolio analytics, drawdown estimation, and alert mechanisms.
5. Deploy as a cloud-hosted application with role-based user access.
6. Add model monitoring and periodic retraining for sustained accuracy.
