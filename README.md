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