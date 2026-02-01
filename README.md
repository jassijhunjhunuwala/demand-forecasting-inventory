# Demand-forecasting-Inventory
Managing spare-parts inventory in service centers can be challenging. Stockouts or overstocking often occur because demand is unpredictable, even when significant investments are made in inventory. This project tackles that problem by using historical service-center data to predict weekly demand for spare parts, helping centers plan and manage inventory more effectively.

The dataset includes details like invoice dates, job card dates, vehicle models, spare part names, vehicle numbers, and kilometer readings. I cleaned the data by correcting spare part names, removing service-related entries, and converting dates into a proper datetime format. Then, the data was resampled weekly to create a time series showing how many spare parts were used each week.

Exploratory analysis revealed the most demanded spare parts, top vehicle models, and overall usage patterns. I used rolling averages, cumulative means, and seasonal decomposition to better understand trends and seasonal patterns in demand. Stationarity was checked using the Augmented Dickey-Fuller test, and first-order differencing was applied to make the series ready for forecasting.

Several time-series models were tested, including Auto Regression (AR), Moving Average (MA), Exponential Weighted Moving Average (EWMA), Holt-Winters Triple Exponential Smoothing, and SARIMA/SARIMAX. Model performance was evaluated using Mean Absolute Error (MAE) and Mean Squared Error (MSE), and SARIMA emerged as the most accurate model, effectively capturing trends and seasonality.

Finally, the model was used to forecast spare-parts demand for the next 15 weeks, providing actionable insights for inventory planning. With this approach, service centers can reduce stockouts, avoid excess inventory, and improve operational efficiency and customer satisfaction.
