# Southeastern U.S. Fungi Report (2020-2025)

A comprehensive data analysis of Lion's Mane fungi (*Hericium erinaceus*) observations across the Southeastern United States from 2020 to 2025.

## Overview

This project analyzes the distribution and temporal trends of Lion's Mane fungi observations across six southeastern U.S. states and regions. Using citizen science data, we examine seasonal patterns, geographic distribution, and observation growth over a five-year period.

## Geographic Coverage

The analysis covers the following states and regions:
- **Alabama**
- **Florida**
- **Georgia**
- **Mississippi**
- **Tennessee**
- **The Carolinas** (North Carolina and South Carolina)

## Analysis Features

This repository contains a Jupyter notebook that performs the following analyses:

### 1. Data Integration
- Aggregates observation data from multiple state-level CSV files
- Standardizes date formats and state identifiers
- Merges datasets for comprehensive regional analysis

### 2. Temporal Analysis
- **Yearly Trends**: Tracks observation growth from 2020 to 2025 by state
- **Monthly Patterns**: Identifies seasonal variations in fungi sightings
- **Growth Metrics**: Quantifies changes in observation frequency over time

### 3. Visualizations

The notebook generates three key visualizations:

1. **Bar Chart**: Annual observation counts by state, showing growth trends over the 5-year period
2. **Line Graph**: Monthly observation patterns across all states, revealing seasonal dynamics
3. **Heatmap**: Seasonal trends matrix displaying observation intensity by state and time period

## Prerequisites

To run this analysis, you need:

- Python 3.7 or higher
- Jupyter Notebook or JupyterLab

### Required Python Libraries

```
pandas
matplotlib
seaborn
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/EcologicalDataAlliance/Southeastern-US-Fungi-Report-2020-2025.git
cd Southeastern-US-Fungi-Report-2020-2025
```

2. Install required dependencies:
```bash
pip install pandas matplotlib seaborn jupyter
```

3. Ensure your data files are organized in the `data/` directory with the following structure:
```
data/
├── Alabama 2020-2025 lions mane.csv
├── Florida 2020-2025 lions mane.csv
├── Georgia 2020-2025 lions mane.csv
├── Mississippi 2020-2025 lions mane.csv
├── Tennessee 2020-2025 lions mane.csv
└── The Carolinas 2020-2025 lions mane.csv
```

## Usage

1. Launch Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `2020-2025 Southern States Fungi Report.ipynb`

3. Run all cells to generate the analysis and visualizations

## Data Sources

The analysis uses observation data from citizen science platforms. Each state's dataset should include:
- `observed_on`: Date of observation
- Additional observation metadata

## Project Structure

```
.
├── 2020-2025 Southern States Fungi Report.ipynb  # Main analysis notebook
├── README.md                                      # This file
└── data/                                         # Directory for CSV data files (not included)
```

## Key Findings

The analysis reveals:
- Temporal patterns in Lion's Mane fungi observations across the Southeast
- State-by-state variation in observation frequency
- Seasonal trends that may correlate with environmental conditions
- Growth in citizen science participation over the study period

## Author

**Darling Ngoh**  
Email: darlingngoh@gmail.com

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit a pull request.

## About Lion's Mane Fungi

Lion's Mane (*Hericium erinaceus*) is a distinctive edible and medicinal mushroom characterized by its cascading spine-like structures. It typically grows on hardwood trees, particularly oak and beech, and is found throughout North America. The species has gained attention for its potential health benefits and culinary applications.

## Data Privacy

This project uses aggregated observation data. Please ensure all data handling complies with relevant privacy policies and citizen science platform terms of service.

## License

Please contact the author for licensing information.

---

*This project is part of the Ecological Data Alliance initiative to better understand fungal biodiversity in the Southeastern United States.*
