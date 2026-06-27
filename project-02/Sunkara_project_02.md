# Data Visualization

> **Vyshnavi Jesu Krishna Saarupya Sunkara**

# Mini-Project 2

# FIFA 18 Player Performance Analysis

## Project Overview

This project was completed as part of a Data Visualization mini-project using R, tidyverse, plotly, maps, and broom packages. The purpose of the project was to explore player performance characteristics in the FIFA 18 dataset while demonstrating multiple visualization techniques, including interactive, spatial, and model-based visualizations.

The project follows a complete data analysis workflow, including data exploration, cleaning, summarization, visualization, and interpretation. The analysis focuses on understanding the relationship between player age and performance, identifying important predictors of player ratings, and visualizing the geographic distribution of elite FIFA players around the world.

---

## Motivation

I selected the FIFA 18 dataset because it contains detailed information about professional soccer players and provides an opportunity to explore how different player attributes contribute to overall performance ratings. Soccer is one of the most widely followed sports globally, making the dataset both interesting and relevant for analysis.

To satisfy the spatial visualization requirement, I created a world map showing the geographic distribution of elite FIFA players based on their nationalities. This visualization demonstrates how spatial analysis can be applied directly to the FIFA dataset without requiring an additional geographic dataset.

The project provided an opportunity to practice interactive visualization, spatial analysis, statistical modeling, and data storytelling using real-world sports data.

---

## Description of the Data

### FIFA 18 Dataset

**Dataset Source**

https://github.com/aalhamadani/datasets/blob/main/fifa18.csv

The FIFA 18 dataset contains information about professional soccer players featured in the FIFA 18 video game. Variables include player name, nationality, club, age, overall rating, potential rating, and numerous technical skill measurements such as dribbling, finishing, passing, positioning, and shooting.

The dataset contains **17,706 observations** and **40 variables**.

---

## Project Objectives

The primary objectives of this project were:

1. Explore player characteristics in the FIFA 18 dataset.
2. Perform data quality assessment and preparation.
3. Create an interactive visualization to examine player performance patterns.
4. Create a spatial visualization showing the global distribution of elite FIFA players.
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
* Aggregating elite players by nationality for the spatial visualization.

Several R packages were used throughout the project, including:

* `tidyverse`
* `ggplot2`
* `plotly`
* `maps`
* `broom`

These packages supported data cleaning, visualization, interactive graphics, geographic mapping, and model interpretation.

---

## Research Questions

The project focused on answering the following research questions.

### 1. Is there a relationship between player age and overall rating?

This question was investigated using an interactive scatter plot displaying player age and overall rating.

### 2. Which countries produce the largest number of elite FIFA players?

This question was examined using a world map displaying the geographic distribution of elite players based on player nationality.

### 3. Which player attributes are most strongly associated with overall player ratings?

This question was explored using a linear regression model and coefficient visualization.

---

## Visualizations and Findings

### Visualization 1: Interactive Age vs Overall Rating Plot

An interactive scatter plot was created using Plotly to examine the relationship between player age and overall rating.

**Key findings**

* Player ratings generally increase during the late teenage years and twenties.
* Many of the highest-rated players are concentrated between their mid-twenties and early thirties.
* Some highly rated players continue to perform at elite levels beyond age thirty.
* The interactive visualization allows users to zoom, pan, and hover over individual observations for more detailed exploration.

### Visualization 2: Global Distribution of Elite FIFA Players

A world map was created showing the distribution of elite FIFA players by nationality.

**Key findings**

* European countries such as Spain, Germany, France, England, and Italy contain many elite players.
* Brazil and Argentina also contribute a significant number of highly rated players.
* The spatial visualization clearly illustrates how elite football talent is distributed across different regions of the world.

### Visualization 3: Regression Coefficients for Overall Rating Model

A linear regression model was developed using age, potential, dribbling, and finishing as predictors of overall rating.

**Key findings**

* Potential rating is one of the strongest predictors of overall player rating.
* Age contributes substantially to player evaluation.
* Technical skills such as dribbling and finishing have positive relationships with overall performance.

---

## Story Told by the Visualizations

The visualizations collectively tell the story of player development and performance within the FIFA 18 dataset.

The interactive visualization highlights how player ratings change across different ages and allows users to explore individual players in greater detail. The spatial visualization demonstrates where elite players are concentrated around the world, while the regression model identifies the player attributes most strongly associated with overall ratings.

Together, these visualizations illustrate how interactive, spatial, and statistical graphics complement one another to communicate meaningful insights from sports data.

---

## Visualization Design Principles

Several visualization design principles were applied throughout this project.

* **Chart Selection:** Scatter plots were used for relationships, maps for geographic patterns, and coefficient plots for model interpretation.
* **Clarity:** Clear titles, axis labels, legends, and annotations improve interpretation.
* **Accessibility:** Colorblind-friendly palettes and clean themes improve readability.
* **Interactivity:** Plotly functionality enables users to hover, zoom, and pan to explore individual observations.

---

## Tools and Technologies

The following tools and technologies were used throughout this project.

* R Programming Language
* RStudio
* tidyverse
* ggplot2
* plotly
* maps
* broom
* R Markdown

---

## Project Files

* `Sunkara_project_02.Rmd` – R Markdown source file.
* `Sunkara_project_02.html` – Generated HTML report.
* `Sunkara_project_02.md` – GitHub Markdown report.
* `fifa18_interactive_plot.html` – Standalone interactive Plotly visualization.
* `fifa18.csv` – FIFA 18 player dataset.

---

## Conclusion

This project demonstrates how interactive, spatial, and statistical visualizations can be combined to explore complex sports datasets and communicate meaningful insights. Through the analysis of FIFA 18 player data, relationships between player characteristics, overall ratings, and geographic distribution were successfully identified.

The project highlights the importance of exploratory data analysis, visualization design, interactivity, and statistical modeling in transforming raw data into meaningful information. Future work could investigate additional player attributes, advanced predictive models, and comparisons across multiple FIFA editions.
