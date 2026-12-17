# Data-201---Final-Project
DATA 201 | Final Project: Neural Networks in Practice | Predicting vehicle CO2 emissions (g/mi)

DATA SOURCE: https://www.epa.gov/compliance-and-fuel-economy-data/data-cars-used-testing-fuel-economy

OVERVIEW: In this project, I used neural networks to predict the carbon emissions from vehicles in 2016 via their different characteristics and attributes.

MAIN FINDING: A neural network with a hidden unit size of 50 and a learning rate of 0.01 had a slightly worse RMSE on test data compared to a forest regression model. However, the neural network had a smaller gap between training RMSE and test RMSE and the difference in the test RMSE between the two models is not really significant when put into real world practice.

## Final Results
| Model | Key Configuration | Training RMSE (g/mi) | Test RMSE (g/mi) |
| :--- | :--- | :---: | :---: |
| Random Forest Regressor (Baseline) | Baseline forest model | 9.814 | 19.593 |
| Tuned MLPRegressor (Neural Network) | `hidden_layer_sizes=(50,)`, `learning_rate_init=0.01` | 16.107 | 21.429 |
