# Crime in the Windy City

Amanda Song

## Description

Crime in Chicago is said to have generally decreased over the years, placing it outside of the top 10 major US cities for crime rates per capita. However, it often leads the rankings of the total (raw) number of annual homicides. Part of this is due to its large population, yet, when compared to New York City (NYC), it has consistently recorded significantly higher numbers of homicides and shootings despite NYC having a population that is around three times larger. 

Through this project, I seek to provide a better understanding of how long-term crime trends have changed in Chicago and how their distribution have differed across crime types and neighborhoods over the years.

You may access the live page [here](https://amandasongyl.github.io/crime-in-the-windy-city/).

<img src="milestones/final-screenshots/final-ss-1.png" width="800">
<img src="milestones/final-screenshots/final-ss-2.png" width="800">
<img src="milestones/final-screenshots/final-ss-3.png" width="800">
<img src="milestones/final-screenshots/final-ss-4.png" width="800">


## Instructions to Obtain Data Files
The following files are not included in this GitHub repository due to file size limits:
1. raw-data/chicago_crimes_2001_20261106.csv
2. clean-data/clean_chicago_crimes_data.csv
3. clean-data/joined_crimes_nbhd.csv

To obtain the raw Crimes dataset, refer to the following steps:
1. Access the [Crimes - 2001 to Present](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2/about_data) page on Chicago Data Portal.
2. Query the data on the page based on the following filters to reduce the size of the dataset for download:
    - Filter for "Arrest" = True, and non-null "Latitude" and "Longitude"
    - Drop the following columns: Case Number, Block, Primary Type, Description, Location Description, X Coordinate, Y Coordinate, Year, Updated On, Location
3. Download the queried data as a CSV file. 
4. Save the downloaded CSV file as `chicago_crimes_2001_20261106` in the `raw-data` folder.

To regenerate the clean data files, run the following commands in order from the root directory:
1. Process raw data files: `uv run python src/process_data.py`
2. Perform spatial join: `uv run python src/spatial_join.py`
3. Generate summary data files: `uv run python src/summarize_data.py`

## Data Sources

### Data Source 1: City of Chicago Crimes Dataset 
https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2/about_data

### Data Source 2: Chicago Crime Categories
https://www.chicagopolice.org/statistics-data/data-requests/ 

### Data Source 3: Chicago Police Department Illinois Uniform Crime Reporting (IUCR) Codes
https://data.cityofchicago.org/Public-Safety/Chicago-Police-Department-Illinois-Uniform-Crime-R/c7ck-438e/about_data

### Data Source 4: Chicago Neighborhoods Boundaries
https://data.cityofchicago.org/Facilities-Geographic-Boundaries/Boundaries-Neighborhoods/bbvz-uum9

### Data Source 5: Chicago CLEARmap Application
https://www.chicagopolice.org/clearmap-application/