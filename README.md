# CCE Emails: Text Length Analysis

## Project Overview

This project analyzes 384 emails sent to event participants by the AUCA Center for Civic Engagement (CCE) between 2022 and 2026.

The goal is to explore how email characteristics — such as text length, subject length, language, and links — vary across different years and communication types, and whether these characteristics are associated with event participation.

This repository contains the text-length analysis component of a larger group Data Science project.

## Dataset

- **384 emails** collected between 2022 and 2026.
- Email features include subject text, body text, language, date, and other communication-related attributes.
- Event participation data was used to explore potential relationships between email characteristics and attendance.

*Note: The dataset files are required to run the notebook. Make sure you have permission to distribute them before publishing.*

## My Contribution

I was responsible for the text-length analysis component of the group project.

My work included:

- Feature engineering: created features measuring email body and subject length in words and characters.
- Exploratory Data Analysis (EDA): investigated text-length distributions and trends across years, languages, and reminder emails.
- Statistical testing: used the Mann–Whitney U test to compare selected groups.
- Clustering: applied K-Means to group emails based on text length and link-related features.
- Cluster evaluation: used the Elbow Method and Silhouette Score to select and assess the clustering configuration.
- Statistical analysis: explored relationships between email characteristics and event participation using Pearson and Spearman correlations and simple linear regression.
- Visualization: created plots to communicate the main findings.

## Methods and Technologies

**Programming Language**
- Python

**Libraries**
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels

**Methods**
- Exploratory Data Analysis
- Feature Engineering
- Data Visualization
- K-Means Clustering
- Data Standardization
- Statistical Hypothesis Testing
- Correlation Analysis
- Linear Regression

## Project Structure

```text
CCE-Emails-Text-Length-Analysis/
│
├── cce_text_length_analysis.ipynb
├── README.md
├── requirements.txt
├── LICENSE
│
└── figures/
    ├── length_histograms.png
    ├── yearly_trends.png
    ├── reminder_language.png
    ├── kmeans_elbow.png
    ├── kmeans_clusters.png
    └── ...
```

## Key Findings

- Email text length varied across years and communication types.
- Reminder and non-reminder emails showed differences in their text-length characteristics.
- K-Means clustering identified four groups of emails with different text-length and link-related patterns.
- The relationship between email length and event participation was not sufficiently supported by the limited number of events analyzed.
## Visualizations

### Email Length Distribution
![Email Length Distribution](fig1_length_histograms.png)

### K-Means Clustering
![K-Means Clustering](fig5_kmeans_clusters.png)
## How to Run

1. Clone the repository:

```bash
git clone https://github.com/en14007-ui/CCE-Emails-Text-Length-Analysis.git
cd CCE-Emails-Text-Length-Analysis
```

2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Place the required CSV files in the appropriate directory.

4. Open the notebook:

```bash
jupyter notebook cce_text_length_analysis.ipynb
```

## License

This project is licensed under the MIT License.

