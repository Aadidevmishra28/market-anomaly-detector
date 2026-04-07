# 🏡 California Market Anomaly Detector

## The Project
A machine learning pipeline designed to find undervalued real estate "flip" opportunities in the California housing market. 

## The Tech Stack
**Python, Pandas, Scikit-Learn**
**Algorithm:** Regularized Ridge Regression (`alpha=10`)
**Feature Engineering:** 2nd-Degree Polynomial Expansion

## How It Works
Instead of using standard linear regression, which overfits and justifies crazy outlier prices,this model uses Ridge Regularization to learn the *true* mathematical value of a house based on its age, neighborhood income, and geographic coordinates. 

By calculating the **Residual** (Actual Asking Price vs. Model's Predicted True Value), 
the algorithm successfully filters through 20,000+ properties to expose the most extreme negative anomalies—houses that are listed for drastically less than they are actually worth.
