# Proposal

## Title
Life Expectancy Prediction with Enriched Country-Level Development Data

## Project idea
In this project I study how economic and structural country characteristics relate to life expectancy. My base dataset is the public Gapminder country-year dataset, which contains life expectancy, GDP per capita, and population for many countries across time. Since the course guidelines expect publicly available datasets to be enriched with an additional dataset, I combine Gapminder with a second public dataset containing UN country classifications.

## Data sources and collection
The first dataset is Gapminder, accessed in Python through Plotly's built-in sample data interface. It contains 1704 observations for 142 countries measured every five years between 1952 and 2007. The second dataset is `country_classifiers.csv` from the UN-OSAA nexus-pipeline repository. This enrichment dataset adds country-level metadata such as region, sub-region, income group, OECD membership, landlocked status, small-island status, and oil-exporter status.

## Planned analysis
I will first clean and merge the datasets using ISO country codes. Then I will perform exploratory data analysis and hypothesis tests to examine whether life expectancy differs across country groups. After that, I will build machine learning models to predict life expectancy using both economic variables and enrichment features. The final outcome will be a report, reproducible Python code, and visualizations.
