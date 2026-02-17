# predictive-maintenance-rul
physics informed feature engineering + ml models to estimate remaining useful life using NASA CMAPSS turbofan sensor data

goals: 
1. analyze degradation patterns in multivariate sensor time-series data
2. engineer features that reflect physical degradation mechanisms
3. compare baseline statistical models w/ more expressive ml approaches
4. evaluate model performance beyond accuracy, incl. early-warning behavior + stability
5. interpret model predictions to identify sensors most indicative of failure

dataset: 
this project uses the nasa cmapss turbofan engine degradation dataset

methodology:
1. explanatory data analysis
  - sensor behavior over engine lifetime
  - identification of monotonic and non-monotonic degradation signals

2. feature engineering
  - rolling statistics (mean, variance)
  - trend-based features (slopes, change indicators)
  - optional frequency-domain features

3. modeling
  - baseline regression models
  - tree-based ensemble methods
  - optional sequence models

4. evaluation
  - error metrics (rmse, mae)
  - prediction consistency over time
  - practical early-warning performance

5. interpretability
   - feature importance analysis
   - sensor contribution to failure prediction
