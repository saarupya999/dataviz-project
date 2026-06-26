
# Data Visualization 

> Vyshnavi Jesu Krishna Saarupya Sunkara  

## Mini-Project 1

## FIFA World Cup Data Visualization Project

## Project Overview

This project was completed as part of a Data Visualization mini-project using R and the tidyverse package. The purpose of the project was to explore historical FIFA World Cup match data and create visualizations that help explain important trends in the tournament's history.

The project follows a typical data analysis workflow, including data exploration, cleaning, summarization, and visualization. The analysis focuses on scoring trends, match attendance, and team performance to better understand how the FIFA World Cup has changed over time.

---

## Motivation

The FIFA World Cup is one of the most popular sporting events in the world and has a long history. I chose this dataset because it contains interesting information about matches played across different tournaments and provides an opportunity to apply the data visualization techniques learned in class.

The project allowed me to practice data cleaning, data wrangling, and visualization while answering questions about scoring patterns, spectator attendance, and the most successful goal-scoring nations in World Cup history.

---

## Description of the Data

The dataset used in this project is the FIFA World Cup Matches dataset.

Dataset Source:

https://github.com/aalhamadani/datasets/blob/main/WorldCupMatches.csv

The dataset contains historical information about FIFA World Cup matches played across multiple tournaments. Variables in the dataset include tournament year, team names, goals scored, attendance, tournament stage, and match location.

The dataset contains 4,572 observations and 20 variables. Some cleaning was required because the dataset included rows with missing values and unused records.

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
- Loading the dataset into R and evaluating its true dimensions.
- Filtering out empty trailing rows to isolate the actual match records.
- **Applying context-specific missing-value handling:** Rather than discarding entire match rows with missing attendance data upfront—which would compromise historical goal records—missing variables were filtered locally within their respective visualization pipelines.
- Standardizing historical team names (e.g., consolidation of "Germany FR" and "Germany") to ensure precise cumulative statistics.

Several tidyverse functions were used throughout the project, including:
- `filter()`
- `group_by()`
- `summarize()`
- `mutate()`
- `bind_rows()`

These functions helped transform raw match-level data into clean summaries perfectly tailored for each visualization.

---

## Research Questions

The project focused on answering the following research questions:

### 1. How has the average number of goals scored per match changed across FIFA World Cup tournaments?
This question was investigated using a line chart showing average goals per match by tournament year across all documented historical matches.

### 2. How has spectator attendance changed throughout FIFA World Cup history?
This question was examined using a vertical column chart showing average attendance by tournament year, isolating valid historical attendance data.

### 3. Which countries have scored the most goals in FIFA World Cup history?
This question was explored using a horizontal bar chart ranking the top 10 goal-scoring nations, utilizing a unified pool of home and away goals.

---

## Visualizations and Findings

### Visualization 1: Average Goals per Match by Year
A line chart was created to show how scoring trends have changed across different World Cup tournaments.

Key findings:
- Goal-scoring rates fluctuate across tournaments, with a noticeable historical peak in the mid-20th century.
- Evolving defensive/offensive tactical play styles and competition formats over the decades heavily influenced overall tournament goal averages.

### Visualization 2: Average Attendance by Year
A column chart was used to display average match attendance for each tournament year.

Key findings:
- Attendance has generally expanded as the World Cup established its global footprint.
- Spikes in attendance highlight specific tournaments hosted by countries with massive stadium infrastructures and heightened international draws.

### Visualization 3: Top Goal-Scoring Nations
A horizontal bar chart was created to identify the countries that have scored the most goals in World Cup history.

Key findings:
- A small cluster of traditional powerhouse nations consistently dominate cumulative goal-scoring statistics.
- Standardizing historical entities ensures that countries with long-standing tournament appearances are accurately represented at their true historical totals.

---

## Story Told by the Visualizations

The visualizations collectively tell the story of how the FIFA World Cup has evolved over time.

The goals-per-match visualization illustrates changing scoring patterns throughout different eras of the tournament. The attendance visualization demonstrates the increasing popularity and global reach of the World Cup. The goal-scoring nations visualization highlights countries that have achieved sustained success over many decades.

Together, the visualizations show the growth of the FIFA World Cup from a sporting competition into a major global event followed by millions of fans worldwide.

---

## Visualization Design Principles

Several visualization design principles were applied throughout this project.

- **Chart Type Choice:** Line charts were used to display chronological trends over time, standard bar/column charts were used to contrast discrete tournament years, and horizontal bar charts were leveraged for team rankings to keep long country labels clean and readable.
- **Clarity and Labels:** Descriptive titles, formatted axes, and clear axis intervals were maintained to prevent crowding (such as adjusting angled text labels for tournament years).
- **Aesthetics:** Visual clutter was minimized, and distinct fill colors were chosen consistently across different analyses to enhance insight delivery without distracting the reader.

---

## Tools and Technologies

The following tools and technologies were used in this project:

- R Programming Language
- RStudio
- tidyverse
  - dplyr
  - ggplot2
  - readr
  - tidyr
- R Markdown

---

## Project Files

- `aal_analysis_data_viz.Rmd` – R Markdown source file containing all code, analysis, and visualizations.
- `aal_analysis_data_viz.html` – Generated HTML report.
- `WorldCupMatches.csv` – Dataset used for the analysis.

---

## Conclusion

This project demonstrates how data visualization can transform raw sports data into meaningful insights. By applying data cleaning, data wrangling, and visualization techniques, important patterns related to scoring trends, attendance, and team performance were identified.

The analysis highlights the value of visual storytelling and shows how graphical representations can make complex information easier to understand and communicate. Future work could explore additional aspects of World Cup history, including player performance, tournament stages, regional trends, and match outcomes.