# Final Report

## Title
**Life Expectancy Prediction with Enriched Gapminder Data**

## 1. Motivation
Life expectancy is one of the clearest summary indicators of development and quality of life. It reflects not only health conditions, but also income, stability, geography, and institutional capacity. For this reason, I wanted to study which country-level variables are most strongly associated with life expectancy and whether a machine learning model can accurately predict it.

This project also fits the course goal of following the full data science pipeline: selecting a problem, collecting data, enriching it with additional information, exploring patterns, testing hypotheses, building predictive models, and interpreting the limitations.

## 2. Data Source
### 2.1 Main dataset
The base dataset is the **Gapminder** country-year dataset loaded through `plotly.express.data.gapminder()` in Python. It contains country-level observations for:
- country
- continent
- year
- life expectancy
- population
- GDP per capita
- ISO country codes

The dataset includes **1704 observations** covering **142 countries** at **12 time points** from **1952 to 2007**.

### 2.2 Enrichment dataset
To satisfy the requirement of enriching a public dataset with another data source, I added **UN country classification metadata** from `country_classifiers.csv` in the UN-OSAA `nexus-pipeline` repository.

This second dataset provides additional country descriptors such as:
- region and sub-region
- income-group flags
- OECD membership
- landlocked status
- small-island status
- oil-exporter status
- fragile-state / HIPC indicators

### 2.3 Merge process
The two datasets were merged through ISO-3 country codes. The merge match rate was **98.6%**, with only a very small number of observations left unmatched.

## 3. Data Preparation
The following preparation steps were applied:

1. Selected the relevant columns from the enrichment dataset.
2. Renamed columns into simpler Python-friendly names.
3. Merged the datasets using ISO country codes.
4. Converted classification flags into binary indicators.
5. Constructed a derived `income_group` variable.
6. Created additional features:
   - `log_gdp_per_capita`
   - `log_population`
   - 5-year life expectancy change
   - 5-year GDP-per-capita growth rate
   - 5-year population growth rate

The processed dataset was exported as `data/processed/gapminder_enriched.csv`.

## 4. Exploratory Data Analysis
### 4.1 General patterns
The data show a clear upward trend in life expectancy across time for most continents. Europe and Oceania remain at the top of the distribution for most years, while Africa has the lowest average life expectancy.

The relationship between GDP per capita and life expectancy is strongly positive, but not perfectly linear. Gains in life expectancy become smaller at very high income levels, which is why a log transformation of GDP per capita is more appropriate.

### 4.2 Group comparisons
The enriched metadata makes it possible to compare meaningful country groups. Some broad descriptive findings are:
- OECD countries have substantially higher life expectancy than non-OECD countries.
- Landlocked countries tend to have lower life expectancy.
- High-income countries perform much better than low-income countries.
- Continental averages differ significantly.

These patterns motivated the formal hypothesis tests.

## 5. Hypothesis Tests
### Hypothesis 1
**H1:** OECD countries have higher life expectancy than non-OECD countries.

I used a Welch two-sample t-test.

- OECD mean life expectancy: **71.859**
- Non-OECD mean life expectancy: **55.423**
- Difference: **16.436 years**
- t-statistic: **36.204**
- p-value: **2.60e-201**

This hypothesis is strongly supported.

### Hypothesis 2
**H2:** Landlocked countries have lower life expectancy than non-landlocked countries.

Again I used a Welch two-sample t-test.

- Landlocked mean life expectancy: **47.949**
- Non-landlocked mean life expectancy: **61.364**
- Difference: **-13.414 years**
- t-statistic: **-20.873**
- p-value: **3.30e-67**

This hypothesis is also strongly supported.

### Hypothesis 3
**H3:** Average life expectancy differs across continents.

I used a one-way ANOVA test.

- F-statistic: **408.728**
- p-value: **8.32e-247**

The result shows extremely strong evidence that continental averages are not equal.

### Correlation test
I also tested the linear relationship between log GDP per capita and life expectancy using Pearson correlation.

- Pearson r: **0.808**
- p-value: **0.0**

This indicates a strong positive association between income level and life expectancy.

## 6. Machine Learning Methods
The prediction target was **life expectancy**.

### 6.1 Features used
The models used the following predictors:
- year
- GDP per capita
- population
- continent
- region and sub-region
- income group
- OECD membership
- landlocked status
- SIDS indicator
- Arab states indicator
- fragile-state indicator
- HIPC indicator
- small-state indicator
- oil-exporter indicator

### 6.2 Models
I trained two regression models:
1. **Linear Regression**
2. **Random Forest Regressor**

The data were split into training and test sets using an 80/20 split.

### 6.3 Preprocessing
- Numerical variables were median-imputed and standardized.
- Categorical variables were imputed with the most frequent value and one-hot encoded.

## 7. Results
### 7.1 Model performance
#### Linear Regression
- MAE: **3.657**
- RMSE: **4.697**
- R²: **0.856**

#### Random Forest
- MAE: **2.471**
- RMSE: **3.324**
- R²: **0.928**

The Random Forest model clearly outperformed Linear Regression, suggesting that the relationship between life expectancy and the predictors is not purely linear.

### 7.2 Interpretation
The results show that life expectancy can be predicted quite accurately from a combination of economic, temporal, and structural country characteristics. GDP per capita remains one of the strongest predictors, but the enrichment features clearly add useful context. Variables like OECD membership, income group, and landlocked status help capture differences that are not explained by GDP alone.

## 8. Key Findings
The most important findings of this project are:

1. **Economic development matters strongly.** Life expectancy is highly correlated with log GDP per capita.
2. **Country group structure also matters.** OECD membership and income classification strongly separate high- and low-life-expectancy countries.
3. **Geography is relevant.** Landlocked countries have substantially lower life expectancy on average.
4. **Patterns are not fully linear.** The Random Forest model performs much better than Linear Regression, indicating nonlinear effects and interactions.
5. **Enrichment improved the analysis.** Without the UN metadata, the group comparisons and richer predictive modeling would have been weaker.

## 9. Limitations
This project has several limitations:

- The Gapminder data are relatively small by modern ML standards.
- Observations are spaced every five years, so short-term shocks are not captured.
- The target variable is country-level average life expectancy, which hides inequality within countries.
- The analysis is mainly associational; it does not prove causality.
- Some potentially important variables, such as public health spending, education, conflict intensity, or environmental quality, are not included here.
- A very small number of observations could not be matched to the enrichment dataset.

## 10. Future Work
There are several natural extensions:

- add more recent country-year health and development indicators
- include public-health, education, and governance measures
- use panel-data methods for better temporal analysis
- compare more advanced models such as gradient boosting
- build an interactive dashboard for country-level exploration

## 11. Conclusion
This project shows that life expectancy can be modeled effectively with a combination of economic and structural indicators. Public data enrichment significantly improved the quality of the analysis by making country groups more interpretable. The final Random Forest model achieved strong predictive performance, while the statistical tests revealed large and meaningful differences across country categories.

Overall, the project demonstrates a full and reproducible data science workflow: data collection, enrichment, cleaning, exploratory analysis, hypothesis testing, machine learning, interpretation, and documentation.
