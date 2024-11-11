# Modeling
### **Subgroup B**
Modelling was introduced in our project as a solution to identifying the most prominent factor affecting guest satisfactions. It is an important decision to make as it helps us to make an informed business decision in optimizing resource allocation in the theme park and minimising waiting time of guests, which can improve guest satisfaction. After determining the importance of each proposed factor, we require another type of machine learning model that could assist us in predicting the satisfaction scores of guests to simulate a dynamic theme park environment. 
## Modeling Techniques Considered
- **Random Forest Regressor** - Random forest regressor is a machine learning model based on an ensemble of decision trees. Feature importance in this case is particularly useful for the application of measuring how much each feature contributes to the model's predictive accuracy. 
- **Linear Regression** - Linear regression is a simple statistical tool that models the relationship between a dependent variable which in this case is the satisfaction score and one or more independent variables such as crowd level, cleanliness and affordability. The output of linear regression provides a predicted satisfaction score and indicates the relative influence of each factor
- [Technique 3] - Brief description

## Model Selection Criteria
- [Criterion 1] - Brief explanation of how it was used to select the model
- [Criterion 2] - Brief explanation of how it was used to select the model
- [Criterion 3] - Brief explanation of how it was used to select the model

## Detailed Description of the Chosen Model(s)
- **Random Forest Regressor** 
  - Hyperparameter used: n_estimators
  - RFR is chosen in the application of feature importance because it is able to handle non-linear relationships. Guest satisfaction score in a theme park is influenced by complex relationships such as the cleanliness of the environment, crowd level at the attraction and affordability of certain goods and services. Using RFR we are able to obtain a reliable and interpretable importance score which translates directly to how important each features are 
 in impacting guest satisfaction score. This can assist in business decision making theme by help focusing efforts on key factors. If crowd level and waiting times appear as top features, for example, more resources can be allocated to managing these to improve guest journey experience. 
- **Linear Regression**
  - Hyperparameter used: 
  - Linear regression is chosen to predict the guest satisfaction scores after the adjusted weight values of the features are calculated. This is particularly useful when simulating a theme park environment to test the effectiveness of our proposed business solutions.

## Model Performance Metrics and Interpretation
- [Metric 1] - Value and interpretation
- [Metric 2] - Value and interpretation
- [Metric 3] - Value and interpretation
