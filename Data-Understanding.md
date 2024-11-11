#  Data sources and collection methods
To gain a comprehensive understanding of the guest journey and factors impacting satisfaction, we gathered data from multiple sources.

1. **Guest Experience Survey:** We conducted a survey to collect detailed insights into guests' experiences, preferences, expectations, and satisfaction levels across various aspects of the theme park journey. This survey data helps us understand firsthand guest feedback and sentiments on specific attractions, amenities, and services.
2. **External Data Sources:** To gather more relevant insights in our analysis and fill any data gaps, we integrated additional data from publicly available sources and third-party platforms 
* Weather data
* Universal Studio Singapore wait times
* 
#  Data dictionary
To maintain consistency and understanding across the team, we created a data dictionary that outlines key variables, their definitions, data types, and relevant details.
#  Initial data exploration findings
In our initial exploration of the collected datasets, we observed some key trends:
1. Weather plays an important role in guest experience which aligns with our initial analysis. Universal Studio Singapore is a theme park that includes both indoor and outdoor attractions. As such weather plays an important role in the overall guest experience because rides and attractions may be unavailable on bad weathers, causing visitors to potentially miss out on key attractions in the park and may leave them feeling unsatisfied. 
![chart-1](https://github.com/user-attachments/assets/751d10df-1c12-4385-a617-ba1d0138921a)
2. 

#  Data quality assessment
The Data Quality Assessment process involves several steps that help identify and address issues like missing data, outliers, inconsistent responses, and other factors that could compromise data integrity. To minimise the occurrence of these issues during the collection of data, we crafted our google survey to include data verification features such as compulsory questions to eliminate the problem of missing values, multiple choice questions whenever applicable and feasible to remove ambiguity and improve consistency. Survey is also crafted with careful logical checks to avoid inconsistent responses, for example when respondents answered "NO" to the question "Did you buy any food or drinks within USS?", he will then be opt out of future questions regarding dining experience in the theme park.

Data Quality Assessment is also performed post data collection by examining and analysing survey responses. The process follows a defined metrics as follows: 
* **Completeness**: Ensuring responses are not missing critical information.
* **Consistency**: Checking for logical coherence between answers to related questions.
* **Accuracy**: Ensuring responses reflect the intended meaning of questions.

The key steps are outlined as follow:
1. **Examine response completeness**
- Look for missing or incomplete responses. If there are any, then determine the appropriate method to address the issues. Options such as imputation, filling with default values or removal of the responses can be used depending primarily on the context of the question.
2. **Check for duplicate responses**
- Duplicate survey response may occur due to multiple submission from the same respondents either accidentally due to system errors or intentionally. We detect duplicate responses by checking for identical entries across questions especially open-ended question which raise the suspicion level. Duplicates when detected are removed to prevent the skewing of results.
3. **Assess logical consistency**
- Logical checks are mostly implemented through the design of the survey, therefore it involves checking for extreme values or illogical open-ended responses.
4. **Analyse open-ended responses**
- Open-ended responses are analysed through checking for nonsensical responses or answers that are not relevant to the question itself. 
5. **Review response distribution and patterns**
- Assess the distribution of responses for each question. Unexpected skewness, such as all respondents giving the same satisfaction rating, might indicate bias or survey design issues.

#  Understanding

