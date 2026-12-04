your-project-repository/
│
├── .gitignore             # Contains NOAA_API_KEY
├── README.md              # Project description and instructions
│
├── data_acquisition_script.ipynb    # Python script to fetch data
│
├── data/
│   ├── raw/               # The original, unmodified API output lives here
│   │   └── CHICAGO_raw_data_2005_2025.json
│   │   └── DES_MOINES_raw_data_2005_2025.json
│   │   └── MILWAUKE_raw_data_2005_2025.json
│   │   └── MINNEAPOLIS_raw_data_2005_2025.json
│   │
│   └── processed/         # Clean, analysis-ready data
│       └── all_daily_weather.csv
│
├──cleaning_script.ipynb   # Python script to clean raw data
│
└── analysis.ipynb         # Final Jupyter Notebook with the analysis


The purpose of this project is to examine if winter has changed in the midwest over the
 last twenty years. This project defines winter as November 1st through March 31st. 
 This project examines each winter season from Nov. 1st 2005 - March 31st 2006 through 
 Nov. 1st 2024 - March 31st 2025. Four central weather locations were chosen to 
 represent the midwest; Chicago, Des Moines, Milwauke, and Minneapolis. To determine 
 winter change, snowfall amount and minimum and maximum temperatures will be analyzed. 

To achieve this, first an aquisition script has been written. This script was ran to 
get the raw data placed in the raw data folder. Then, a cleaning script was written
that combines all the data into one csv file, converting metric values to imperial 
values, replacing station IDs with city names, and removing unnecessary columns. The 
cleaning script was ran to get a cleaned data csv file contained in teh processed data 
folder. 

TODO: Then, using SQL queeries, the data will be analyzed to create final conclusions.