# Project 03 – Final Project

## Overview

This project was completed as the final project for the **Data Visualization and Reproducible Research** course. The objective was to apply the concepts learned throughout the semester by creating effective, reproducible, and informative visualizations using real-world datasets. The project demonstrates the complete data analysis workflow, including data exploration, data preparation, visualization design, accessibility improvements, and interpretation of results.

Two datasets were analyzed during this project:

* **Tampa International Airport Weather (2022)** dataset
* **Concrete Compressive Strength** dataset from the UCI Machine Learning Repository

The project emphasizes the importance of selecting appropriate visualization techniques to communicate information clearly while following data visualization best practices.

---

## Objectives

The primary objectives of this project were to:

* Explore real-world datasets through exploratory data analysis.
* Apply different visualization techniques to communicate meaningful insights.
* Improve visualization accessibility by including descriptive figure text.
* Redesign a poorly designed visualization using visualization principles learned during the course.
* Produce a fully reproducible report using R Markdown.

---

## Datasets

### Tampa International Airport Weather (2022)

This dataset contains daily weather observations recorded at Tampa International Airport during 2022. Variables include:

* Maximum temperature
* Minimum temperature
* Average temperature
* Precipitation
* Date information (year, month, day)

The dataset was used to investigate seasonal weather patterns and compare temperature distributions across different months.

### Concrete Compressive Strength Dataset

This dataset contains **1,030 observations** describing concrete mixtures and their compressive strength. Variables include:

* Cement
* Blast Furnace Slag
* Fly Ash
* Water
* Superplasticizer
* Coarse Aggregate
* Fine Aggregate
* Age (days)
* Concrete Compressive Strength (MPa)

The analysis focuses on understanding how curing age and ingredient composition influence concrete strength.

---

## Data Preparation

Before creating visualizations, both datasets were inspected for structure, variable types, and missing values. Data preparation included:

* Importing data using the **tidyverse**.
* Checking variable names and data types.
* Creating new categorical variables where appropriate.
* Computing summary statistics.
* Preparing data for visualization using **dplyr** functions such as `filter()`, `mutate()`, `group_by()`, and `summarise()`.

---

## Visualizations

Several visualization techniques were created throughout the project, including:

* Histograms
* Density plots
* Faceted density plots
* Ridgeline plots
* Scatterplots
* Interactive visualization
* Accessibility improvements using descriptive figure captions
* Redesign of a poorly designed chart following visualization design principles

Each visualization is accompanied by an interpretation explaining the observed patterns and insights.

---

## Key Findings

Some of the main observations from the analysis include:

* Monthly weather distributions show clear seasonal temperature differences throughout the year.
* Ridgeline plots effectively compare temperature distributions across months.
* Density plots provide a clearer understanding of temperature variation than simple histograms.
* Concrete compressive strength generally increases as curing age increases.
* Higher cement content is associated with stronger concrete mixtures, although variability exists due to the interaction of multiple ingredients.

---

## Software and Packages

The project was developed using:

* R
* R Markdown
* tidyverse
* ggplot2
* plotly
* ggridges
* viridis
* gridExtra
* readr
* dplyr

---

## Project Structure

```text
project-03/
│
├── Sunkara_project_03.Rmd
├── Sunkara_project_03.html
├── Sunkara_project_03.md
└── Sunkara_project_03_files/
```

---

## Reproducibility

The complete analysis is fully reproducible. Running the R Markdown document will regenerate all tables, visualizations, and interpretations included in the report, provided that the required datasets are available in the `data/` directory.

---

## Conclusion

This project demonstrates the application of visualization principles, exploratory data analysis, and reproducible research using R. Through the analysis of weather and concrete strength datasets, multiple visualization techniques were used to communicate patterns effectively while emphasizing clarity, accessibility, and good visualization design. The project strengthened practical skills in data analysis, statistical graphics, and reproducible reporting that can be applied to future data science and analytics projects.
