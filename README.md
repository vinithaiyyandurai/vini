n this project, the goal was to build an advanced forecasting system capable of predicting complex time-series patterns—especially those that show trend changes, multiple seasonal effects, and noisy behavior. Instead of relying on one model, we combined the strengths of two different approaches to create a more powerful hybrid forecasting method.

To start, we generated a synthetic dataset that behaves very much like real-world time series: it includes weekly and yearly seasonality, a long-term upward trend, and even a sudden structural break to simulate unexpected real-life changes. This gave us a challenging dataset that allowed the models to be properly tested.

We first used Prophet, a model designed by Meta (Facebook), to capture the main seasonal patterns and overall trend. Prophet handles year-to-year and week-to-week fluctuations extremely well, but it often struggles with more complicated, non-linear behaviors in the data. After fitting Prophet, we calculated the residuals—the part of the data that Prophet could not explain.

Those residuals were then passed into a deep learning model (LSTM). LSTMs are excellent at learning subtle, hidden patterns in time series data. By teaching the LSTM to understand the parts that Prophet missed, we essentially gave our forecasting system a second brain—one specialized in complex patterns and short-term dependencies.

Finally, we combined the forecasts from both models. Prophet contributed the “big picture” patterns, while the LSTM added the fine-grained adjustments. The result was a hybrid forecast that outperformed either model used alone.

We evaluated this hybrid approach using common metrics like RMSE and MAE, confirming that the combined model was more accurate. The project demonstrates how blending classical statistical models with modern deep learning techniques can create robust forecasting systems capable of handling real-world complexities.
