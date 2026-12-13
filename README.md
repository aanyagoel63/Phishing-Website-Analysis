# Phishing Website Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA) on 11,055 website records to investigate potential phishing indicators and understand the relationship between website characteristics and phishing activity.

The project combines data analytics and cybersecurity to identify suspicious patterns through statistical analysis and data visualization.

## Project Objectives

- Understand phishing website characteristics.
- Perform data preprocessing and quality checks.
- Compare legitimate and phishing website records.
- Investigate potential phishing indicators.
- Identify strongly associated features using correlation analysis.
- Evaluate the impact of repeated records through sensitivity analysis.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab
- GitHub

## Dataset Information

Source: [UCI Phishing Websites Dataset](https://archive.ics.uci.edu/dataset/327/phishing+websites)

| Attribute | Value |
|---|---:|
| Total Records | 11,055 |
| Input Features | 30 |
| Target Variable | Result |
| Legitimate Records | 6,157 |
| Phishing Records | 4,898 |
| Missing Values | 0 |
| Repeated Rows | 5,206 |

Target variable:
- 1: Legitimate website
- -1: Phishing website

## Project Methodology

1. Dataset collection and extraction
2. Data understanding
3. Data preprocessing
4. Data quality assessment
5. Exploratory data analysis
6. Data visualization
7. Correlation analysis
8. Sensitivity analysis
9. Findings and conclusions

## Data Visualizations

### 1. Website Classification Distribution

![Website Distribution](visualizations/website_distribution.png)

### 2. URL Length Analysis

![URL Length](visualizations/url_length_analysis.png)

### 3. SSL Status Analysis

![SSL Status](visualizations/ssl_status_analysis.png)

### 4. IP Address Usage Analysis

![IP Address](visualizations/ip_address_analysis.png)

### 5. Domain Age Analysis

![Domain Age](visualizations/domain_age_analysis.png)

### 6. Feature Correlation Heatmap

![Correlation Heatmap](visualizations/correlation_heatmap.png)

### 7. Top 10 Associated Features

![Top Features](visualizations/top_10_features.png)

## Key Findings

- 55.69% of records are legitimate and 44.31% are phishing.
- SSL status and anchor URL characteristics show strong associations with website classification.
- URL length alone is insufficient to identify phishing websites.
- IP address usage and domain age provide additional analytical indicators.
- Sensitivity analysis confirms that SSL status and anchor URL characteristics retain strong correlations after removing repeated rows.

## Sensitivity Analysis

| Feature | Original | Without Repeated Rows |
|---|---:|---:|
| SSLfinal_State | 0.7147 | 0.6932 |
| URL_of_Anchor | 0.6929 | 0.6791 |
| Prefix_Suffix | 0.3486 | 0.3811 |
| web_traffic | 0.3461 | 0.2817 |
| having_Sub_Domain | 0.2983 | 0.2962 |

Repeated rows were retained in the primary analysis because identical encoded characteristics do not necessarily represent identical websites.

## Cybersecurity Applications

- Phishing indicator analysis
- Website risk assessment research
- Cyber threat awareness
- Security data analytics
- Exploratory analysis for future phishing detection systems

## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Statistical Analysis
- Data Visualization
- Correlation Analysis
- Sensitivity Analysis
- Cybersecurity Research
- Analytical Problem-Solving

## How to Run

1. Download the dataset from the UCI repository.
2. Open Phishing_Website_Analysis.ipynb in Google Colab.
3. Run the notebook cells in sequence.
4. Upload the original dataset ZIP file when prompted.
5. Explore the generated visualizations and findings.

## Limitations

This project is an exploratory analysis, not a real-time phishing detection system. Correlation does not establish causation, and the dataset may not represent current phishing techniques or overall internet activity.

## Future Scope

- Machine learning-based phishing classification
- Model performance evaluation
- Real-time URL analysis
- Interactive cybersecurity dashboard
- Integration with threat intelligence sources

## Author

**Aanya Goel**

Computer Science Undergraduate | Cybersecurity and Data Analytics Enthusiast

[GitHub](https://github.com/aanyagoel63)

## Acknowledgement

UCI Machine Learning Repository for providing the Phishing Websites dataset.

## Dataset Attribution and License

- **Original Dataset:** Phishing Websites
- **Authors:** Rami Mohammad and Lee McCluskey
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/327/phishing+websites)
- **DOI:** https://doi.org/10.24432/C51W2X
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The original dataset was processed and converted into CSV format for exploratory data analysis, statistical analysis, and visualization.

Full credit for the original dataset belongs to its respective creators.
