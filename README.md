# Video Game Sales Analysis

![Python](https://img.shields.io/badge/Python-EDA-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple)
![Statistics](https://img.shields.io/badge/Statistics-Hypothesis%20Testing-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project explores historical video game sales data for Ice, an online store that sells games worldwide. The objective is to identify patterns associated with commercial success and use the findings to support platform-selection and advertising decisions for a campaign planned for 2017.

The analysis considers game releases, platform life cycles, regional sales, genres, critic and user scores, and ESRB ratings. The dataset contains historical records through 2016, with a focus on the **2013–2016** period for the campaign-planning scenario.

## Business Problem

The business needs to understand which platforms and genres show stronger sales performance, how consumer preferences differ by region, and whether review scores are associated with sales.

The analysis uses historical data to identify market patterns that could inform commercial planning. The results describe the available dataset and do not guarantee future sales performance.

## Key Business Questions

- How have video game sales and platform popularity changed over time?
- Which platforms were commercially relevant in the 2013–2016 period?
- Which genres show stronger sales performance?
- Are critic and user scores associated with game sales?
- Do sales and genre preferences differ across North America, Europe, and Japan?
- Are average user ratings statistically different between selected platform and genre groups?

## Tools & Technologies

- **Programming:** Python
- **Data manipulation:** Pandas
- **Visualization:** Matplotlib, Seaborn
- **Statistical analysis:** SciPy
- **Environment:** Jupyter Notebook

## Dataset

The project uses data/games.csv, which is included in the repository. The dataset contains historical video game information, including:

| Field | Description |
|---|---|
| name | Video game title |
| platform | Platform the game was released on |
| year_of_release | Release year |
| genre | Game genre |
| na_sales | Sales in North America |
| eu_sales | Sales in Europe |
| jp_sales | Sales in Japan |
| other_sales | Sales in other regions |
| critic_score | Critics' score |
| user_score | Users' score |
| rating | ESRB age rating |

Sales figures are expressed in millions, as represented in the source dataset. The notebook also calculates total sales across the available regions.

## Methodology

1. **Data preparation**
   - Standardise column names.
   - Convert release year and user scores to appropriate numeric types.
   - Treat TBD values in user scores as missing.
   - Review missing values and use an Undefined category for missing ESRB ratings in the analysis.
   - Calculate total sales across regions for each game.

2. **Exploratory data analysis**
   - Examine game releases over time.
   - Compare platform sales and platform life cycles.
   - Focus on the 2013–2016 period for the 2017 campaign scenario.
   - Compare platform sales distributions using box plots.
   - Explore relationships between critic/user scores and sales.
   - Examine sales distributions by genre.

3. **Regional user profiles**
   - Compare platform, genre, and ESRB rating patterns across North America, Europe, and Japan.

4. **Statistical hypothesis testing**
   - Use two-sample Welch's t-tests with a significance level of 0.05.
   - Compare average Xbox One and PC user ratings.
   - Compare average Action and Sports user ratings.

Welch's t-test was selected because the groups may have different sample sizes and variances.

## Key Findings

- **Platform life cycles:** several older platforms, including PS2, Wii, DS, Xbox 360, and PS3, experienced substantial sales declines by 2016.
- **Relevant period:** focusing on 2013–2016 provides a more relevant view for the campaign-planning scenario than using the full historical period without adjustment.
- **Potential platforms:** PS4, Xbox One, and Nintendo 3DS were identified in the analysis as platforms worth considering.
- **Genre performance:** Shooter and Sports games showed stronger typical sales performance in the analysis. Action games had a wide spread of outcomes, including high-selling outliers.
- **Regional preferences:** North America and Europe showed similar preferences for Action and Shooter games, while Role-Playing games and handheld consoles were particularly prominent in Japan.
- **Platform ratings:** the test did not find sufficient evidence of a difference between average user ratings for Xbox One and PC games (p approximately 0.15).
- **Genre ratings:** the test found a statistically significant difference between average user ratings for Action and Sports games.

These results describe the historical dataset and the tests performed in the notebook. They should not be interpreted as guarantees of future sales or as evidence that review scores cause commercial success.

## Business Implications

- Use recent platform sales patterns, rather than historical lifetime totals alone, when assessing platform opportunities.
- Consider regional preferences when planning product positioning and advertising.
- Treat genre-level sales distributions carefully; averages can hide substantial variation between individual games.
- Use review scores as one analytical input, not as a standalone predictor of sales.

## Repository Structure

- data/games.csv — source dataset used in the analysis
- notebooks/EDA.ipynb — exploratory data analysis and statistical tests
- .gitignore
- README.md

## How to Run

1. Clone the repository.
2. Install pandas, matplotlib, seaborn, scipy, and jupyter.
3. Open notebooks/EDA.ipynb in Jupyter Notebook or JupyterLab.
4. Run the notebook cells from top to bottom. The notebook reads the dataset from ../data/games.csv relative to the notebook location.

## Limitations

- The dataset is historical and ends in 2016; the analysis is framed around a campaign planned for 2017.
- The dataset's 2016 figures may be incomplete, as noted in the notebook.
- Missing and non-numeric review values require careful handling.
- Regional comparisons reflect the available dataset and categories.
- Statistical differences in average ratings do not establish differences in commercial performance or causality.

## Author

**Thais Cristina da Costa**

[LinkedIn](https://www.linkedin.com/in/th%C3%A1is-cristina-6a3a4b212/) · [GitHub](https://github.com/thaisCrtn)
