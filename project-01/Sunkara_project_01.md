# Data Visualization

> **Vyshnavi Jesu Krishna Saarupya Sunkara**

# Mini-Project 1

# FIFA World Cup Match Analysis

## Project Overview

This project was completed as part of a Data Visualization mini-project using R and the tidyverse package. The purpose of the project was to explore historical FIFA World Cup match data and create visualizations that reveal important trends in the tournament's history.

The project follows a complete data analysis workflow, including data exploration, cleaning, summarization, visualization, and interpretation. The analysis focuses on scoring trends, tournament attendance, and national team performance to better understand how the FIFA World Cup has evolved over time.

---

## Motivation

The FIFA World Cup is one of the world's most prestigious sporting events and has a rich competitive history. I selected this dataset because it provides detailed information about matches played across multiple tournaments and offers an excellent opportunity to apply the data visualization techniques learned throughout the course.

The project provided an opportunity to practice data cleaning, exploratory data analysis, visualization design, and reproducible research while answering questions about scoring patterns, tournament attendance, and the most successful goal-scoring nations in FIFA World Cup history.

---

## Description of the Data

### FIFA World Cup Matches Dataset

**Dataset Source**

https://github.com/aalhamadani/datasets/blob/main/WorldCupMatches.csv

The FIFA World Cup Matches dataset contains historical information about FIFA World Cup matches played across multiple tournaments. Variables include tournament year, competing teams, goals scored, attendance, tournament stage, and match location.

The dataset contains **4,572 observations** and **20 variables**. Data preparation was required to remove unused records and appropriately handle missing attendance values before visualization.

---

## Project Objectives

The primary objectives of this project were:

1. Explore historical FIFA World Cup match data.
2. Perform data cleaning and preparation.
3. Apply data wrangling techniques using tidyverse functions.
4. Create meaningful visualizations to answer specific research questions.
5. Interpret trends and patterns discovered through the analysis.
6. Apply effective visualization design principles.

---

## Data Preparation and Cleaning

Before creating visualizations, the dataset was inspected and cleaned to ensure the analysis was based on reliable information.

The preparation process included:

* Loading the dataset into R and evaluating its structure.
* Filtering out empty trailing rows to isolate valid match records.
* Applying context-specific missing-value handling by filtering missing attendance values only where necessary rather than removing complete observations.
* Standardizing historical team names (such as combining "Germany FR" and "Germany") to ensure accurate historical summaries.

Several tidyverse functions were used throughout the project, including:

* `filter()`
* `group_by()`
* `summarize()`
* `mutate()`
* `bind_rows()`

These functions transformed raw match-level data into clean summaries suitable for visualization and interpretation.

---

## Research Questions

The project focused on answering the following research questions.

### 1. How has the average number of goals scored per match changed across FIFA World Cup tournaments?

This question was investigated using a line chart displaying average goals per match by tournament year.

### 2. How has spectator attendance changed throughout FIFA World Cup history?

This question was explored using a column chart showing average attendance by tournament year.

### 3. Which countries have scored the most goals in FIFA World Cup history?

This question was examined using a horizontal bar chart ranking the top goal-scoring nations.

---

## Visualizations and Findings

### Visualization 1: Average Goals per Match by Tournament Year

A line chart was created to illustrate how scoring trends have changed throughout FIFA World Cup history.

**Key findings**

* Goal-scoring rates fluctuate across tournaments, with noticeable differences between historical eras.
* Changes in tactics, competition format, and playing styles have influenced average goals scored over time.

### Visualization 2: Average Attendance by Tournament Year

A column chart was created to visualize changes in spectator attendance across tournaments.

**Key findings**

* Average attendance generally increased as the FIFA World Cup became one of the world's most popular sporting events.
* Some tournaments attracted exceptionally large crowds due to host country infrastructure, stadium capacity, and global interest.

### Visualization 3: Top Goal-Scoring Nations

A horizontal bar chart was created to identify the countries that have scored the most goals in FIFA World Cup history.

**Key findings**

* A small group of traditional football powerhouse nations consistently dominate cumulative goal-scoring statistics.
* Standardizing historical country names ensures that long-term performance is represented accurately.

---

## Story Told by the Visualizations

The visualizations collectively tell the story of how the FIFA World Cup has evolved over time.

The goals-per-match visualization illustrates changing scoring patterns throughout different tournament eras. The attendance visualization demonstrates the increasing popularity and global reach of the World Cup, while the goal-scoring nations visualization highlights countries that have maintained long-term success on the international stage.

Together, these visualizations demonstrate how the FIFA World Cup has evolved in terms of scoring, attendance, and national team performance, highlighting the value of exploratory data visualization for communicating historical sports data.

---

## Visualization Design Principles

Several visualization design principles were applied throughout this project.

* **Chart Selection:** Line charts were used to display chronological trends, column charts were used to compare tournament attendance, and horizontal bar charts were selected for ranking countries with long labels.
* **Clarity:** Descriptive titles, readable axis labels, and appropriate formatting improve interpretation.
* **Accessibility:** Simple color choices, readable fonts, and clear labels enhance readability.
* **Aesthetics:** Visual clutter was minimized while maintaining consistent styling throughout the report.

---

## Tools and Technologies

The following tools and technologies were used throughout this project.

* R Programming Language
* RStudio
* tidyverse
* ggplot2
* dplyr
* readr
* tidyr
* R Markdown

---

## Project Files

* `Sunkara_project_01.Rmd` – R Markdown source file containing the complete analysis.
* `Sunkara_project_01.html` – Rendered HTML report.
* `Sunkara_project_01.md` – GitHub-compatible Markdown report.
* `WorldCupMatches.csv` – Dataset used for the analysis.

---

## Conclusion

This project demonstrates how exploratory data visualization can transform historical sports data into meaningful insights. By combining data cleaning, summary statistics, and customized visualizations, important trends in scoring, tournament attendance, and national team performance were identified.

The project highlights the importance of reproducible research and effective visualization design for communicating complex information clearly. Future work could explore player-level statistics, regional performance trends, predictive models, and additional historical comparisons across FIFA World Cup tournaments.
