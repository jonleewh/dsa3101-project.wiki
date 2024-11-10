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
1. Weather plays an important role in guest experience which aligns with our initial analysis.
![chart-1](https://github.com/user-attachments/assets/751d10df-1c12-4385-a617-ba1d0138921a)


#  Data quality assessment
#  Understanding






Zhi Yong, from the attendance.ipynb i finish the code to generate a csv file containing how many visitors will be spawned at each time increment. but now i see that there are some entries with negative number. because we just want the number of new visitors spawning and not consider them leaving the theme park because each of them will have an itinerary, im gonna ignore the negative number and take it as no new visitors at that time.