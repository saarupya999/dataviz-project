# Data Visualization

> Vyshnavi Jesu Krishna Saarupya Sunkara

## Mini-Project 2

## FIFA 18 Player Performance and Florida Lakes Visualization Project

## Project Overview

This project was completed as part of a Data Visualization mini-project using R, tidyverse, plotly, and sf packages. The purpose of the project was to explore player performance characteristics in the FIFA 18 dataset while demonstrating multiple visualization techniques, including interactive, spatial, and model-based visualizations.

The project follows a complete data analysis workflow, including data exploration, cleaning, summarization, visualization, and interpretation. The analysis focuses on understanding the relationship between player age and performance, identifying important predictors of player ratings, and exploring geographic data through spatial mapping.

---

## Motivation

I selected the FIFA 18 dataset because it contains detailed information about professional soccer players and provides an opportunity to explore how different player attributes contribute to overall performance ratings. Soccer is one of the most widely followed sports globally, making the dataset both interesting and relevant for analysis.

To satisfy the spatial visualization requirement, I also used the Florida Lakes shapefile dataset. This allowed me to apply geographic visualization techniques and gain experience working with spatial data in R.

The project provided an opportunity to practice interactive visualization, spatial analysis, statistical modeling, and data storytelling using real-world datasets.

---

## Description of the Data

### FIFA 18 Dataset

Dataset Source:

https://github.com/aalhamadani/datasets/blob/main/fifa18.csv

The FIFA 18 dataset contains information about professional soccer players featured in the FIFA 18 video game. Variables include player name, nationality, club, age, overall rating, potential rating, and numerous technical skill measurements such as dribbling, finishing, passing, positioning, and shooting.

The dataset contains 17,706 observations and 40 variables.

### Florida Lakes Dataset

Dataset Source:

https://github.com/aalhamadani/datasets

The Florida Lakes dataset consists of shapefiles representing lakes located throughout the state of Florida. The dataset contains geographic coordinates and polygon features that can be visualized using spatial mapping techniques.

---

## Project Objectives

The primary objectives of this project were:

1. Explore player characteristics in the FIFA 18 dataset.
2. Perform data quality assessment and preparation.
3. Create an interactive visualization to examine player performance patterns.
4. Create a spatial visualization using geographic shapefile data.
5. Develop and visualize a statistical model explaining player ratings.
6. Interpret patterns and relationships discovered through the analysis.
7. Apply effective visualization design principles.

---

## Data Preparation and Cleaning

Before creating visualizations, the FIFA dataset was inspected to understand its structure and verify data quality.

The preparation process included:

* Loading the dataset into R and examining variable types.
* Reviewing dataset dimensions and variable descriptions.
* Performing a missing value assessment using `colSums(is.na())`.
* Verifying that no missing observations were present.
* Preparing variables used in visualizations and modeling.
* Importing Florida Lakes shapefiles using the sf package for spatial analysis.

Several R packages were used throughout the project, including:

* `tidyverse`
* `ggplot2`
* `plotly`
* `sf`
* `broom`

These packages supported data cleaning, visualization, interactive graphics, spatial analysis, and model interpretation.

---

## Research Questions

The project focused on answering the following research questions:

### 1. Is there a relationship between player age and overall rating?

This question was investigated using an interactive scatter plot displaying player age and overall rating.

### 2. How are lakes geographically distributed throughout Florida?

This question was examined using a spatial map created from the Florida Lakes shapefile dataset.

### 3. Which player attributes are most strongly associated with overall player ratings?

This question was explored using a linear regression model and coefficient visualization.

---

## Visualizations and Findings

### Visualization 1: Interactive Age vs Overall Rating Plot

An interactive scatter plot was created using Plotly to examine the relationship between player age and overall rating.

Key findings:

* Player ratings generally increase during the late teenage years and twenties.
* Many of the highest-rated players are concentrated between their mid-twenties and early thirties.
* Some highly rated players continue to perform at elite levels beyond age thirty.

### Visualization 2: Florida Lakes Spatial Distribution

A spatial map was created using the Florida Lakes shapefile dataset.

Key findings:

* Lakes are distributed throughout the state of Florida.
* Central Florida contains a particularly high concentration of lakes.
* Geographic visualizations provide insights that are difficult to observe through traditional charts.

### Visualization 3: Regression Coefficients for Overall Rating Model

A linear regression model was developed using age, potential, dribbling, and finishing as predictors of overall rating.

Key findings:

* Potential rating appears to be one of the strongest predictors of overall player rating.
* Age also contributes substantially to player evaluation.
* Technical skills such as dribbling and finishing have positive relationships with overall performance.

---

## Story Told by the Visualizations

The visualizations collectively tell the story of player development and performance within the FIFA 18 dataset.

The interactive visualization highlights how player ratings change across different ages and allows individual players to be examined in greater detail. The regression model provides insight into which attributes contribute most strongly to overall player ratings. The spatial visualization demonstrates how geographic data can be represented visually and interpreted through mapping techniques.

Together, these visualizations illustrate how different forms of data visualization can be used to explore patterns, explain relationships, and communicate findings effectively.

---

## Visualization Design Principles

Several visualization design principles were applied throughout this project.

* **Chart Type Selection:** Interactive scatter plots were used to explore relationships between variables, spatial maps were used to represent geographic information, and coefficient plots were used to communicate model results.
* **Clarity and Readability:** Clear titles, labels, and descriptive annotations were included to improve interpretation.
* **Aesthetics:** Consistent color choices and minimal visual clutter were used throughout the report.
* **Interactivity:** Plotly functionality was incorporated to allow users to explore individual observations.

---

## Tools and Technologies

The following tools and technologies were used in this project:

* R Programming Language
* RStudio
* tidyverse
* ggplot2
* plotly
* R Markdown

---

## Project Files

* `aal_analysis_data_viz.Rmd` – R Markdown source file containing all code, analysis, and visualizations.
* `aal_analysis_data_viz.html` – Generated HTML report.
* `fifa18.csv` – FIFA player dataset.
* `Florida_Lakes` shapefiles – Geographic dataset used for spatial visualization.

---

## Conclusion

This project demonstrates how interactive, spatial, and statistical visualizations can be combined to explore complex datasets and communicate meaningful insights. Through the analysis of FIFA 18 player data and Florida Lakes geographic data, relationships between player characteristics and performance were identified while also demonstrating the value of spatial visualization techniques.

The project highlights the importance of data exploration, visualization design, and statistical modeling in transforming raw data into useful information. Future work could explore additional player attributes, more advanced predictive models, and expanded geographic analyses.
