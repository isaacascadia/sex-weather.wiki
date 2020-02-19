Welcome to the sex-weather wiki!
This is an R project using big data to investigate the question:

**Is there a correlation between the frequency of Google searches related to sexual enhancement and temperature?**


**Context**

For reasons that are outside the scope of this paper, we decided to investigate whether or not there is a relationship between temperature and Google searches within the category of sexual enhancement. We used the “rnoaa” package to access meteorological data from the US National Oceanic and Atmospheric Administration, and the “gtrendsR” package to access the Google Trends database of search frequencies over time and space. We chose to limit the scope of our investigation to major cities in the US, which we defined as having a population greater than 50,000. We restricted the temporal scope of our investigation to one year, for which we arbitrarily selected 2017. We did this restriction to limit the volume of data downloaded. Our methodology could be easily adapted to combine multiple years, but this would substantially increase the download times of the data. While this investigation does not have strong support by the literature, we felt that it was a useful avenue to explore these immense datasets. 



**Workflow**

We began by creating a GitHub repository. Our workflow consisted of two phases: data collection and data analysis. Collecting Google Trends data required determining the city-specific sub-code to enter into a query using the gtrends() function. Once we had a list of cities with their codes, we created a loop to query the Google Trends database and create a file with search frequency over time for every city in our list. We wanted data on a daily interval, but a query spanning any longer than 9 months returned data by week, so we had to split the data acquisition for each city into two queries, one for the first and second half of the year. The hundreds of queries we ran over the course of developing this code caused the Google Trends server to restrict our access. While this shouldn’t be an issue for a first-time user of the code, it provided a significant obstacle to our development. Collecting the weather data was also challenging. We found a data set that had coordinates for cities, and appended this information to our master list of cities. We used this to identify NOAA weather stations within each city. However, not all of these stations were available, and so we created a function that cycled through the stations in each city until it found one with available data. We then looped this function for every city on the list. Our Google Trends (“gtrendsR” data was in an interval of one day, but the weather data was in an interval of several minutes, so we created daily temperature averages to create compatibility between our two datasets. Once the two datasets were on the same temporal scale and extent, we created a loop that would combine the weather and Google search “hits” for each day of the year into a single .csv. We looped this process for every city, and then created plots of “hits” by temperature for each city, with a least-squares regression line to describe any trend. We also calculated r-squared values for the relationship between “hits” and temperature in each city.



**“rnoaa” workflow**

* Reduce cities data (our compound CSV that Keegan made) to only the largest cities (with populations above 50,000)
* Extract city latitude and longitude from cities data to use in searches for weather stations
* Use latitude and longitude to find the weather station in each city and add them to the big.cities.csv
* Paste wban (Weather-Bureau-Army-Navy) and usaf (US Air Force) codes to collect weather data for each weather station and place information in big.cities.csv
* Create for loop function to extract temperature data for each station of interest in our time frame of interest
* Store all weather data in one CSV per city


**“gtrendsR” workflow**

* Use cities data to find sub_codes for the largest cities (with populations above 50,000) and place them into big.cities.csv
* Create a for loop function that extracts search hits in the “sexual enhancement” category in our decided timeframe for each of our cities using the sub_codes.
* Create CSV files containing “gtrendsR” data for each city

**Analysis workflow**

* Transform data to match city names between data packages (this is our cities CSV)
* Combine data from both packages for each city into a single .csv (this is our big.cities CSV)
* Create a for loop function that pulls the weather data and the search data for a given city and runs a correlation test on it
* Produce scatterplots with LSR lines and store them in our figures folder
* Produce a list of r-squared values
* Produce a list of p-values for our r-squared values


 



**Results**

Most of our cities (138/175) showed no statistically significant correlation between temperature and Google searches related to sexual enhancement. There are 37 cities that show a correlation with p-values of less than 0.05. However, only four cities had an r-squared value greater than 0.05, and all were smaller than 0.1. Thus, despite “significant” correlations, we can’t make any strong statements about a relationship between our two variables of interest.


