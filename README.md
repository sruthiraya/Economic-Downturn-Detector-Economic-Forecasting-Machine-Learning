# Economic Downturn Detector

## Overview

The Economic Downturn Detector investigates whether macroeconomic
indicators can help identify periods of economic contraction. The
project brings together historical economic data and recession
classifications to explore patterns associated with downturns and
evaluate the potential for data-driven recession detection.

The work was developed across two project milestones, progressing from
data collection and exploration toward feature development and
predictive analysis.

## Project Objectives

-   Assemble a dataset of historical macroeconomic indicators.
-   Explore how economic conditions change around periods of
    contraction.
-   Examine the relationship between individual indicators and recession
    periods.
-   Develop a data-driven approach to identifying potential economic
    downturn signals.

## Data

The project draws on macroeconomic time series from the Federal Reserve
Economic Data (FRED) database and recession classifications from the
National Bureau of Economic Research (NBER).

Indicators explored include:

-   Gross domestic product (GDP)
-   Unemployment
-   Consumer Price Index (CPI) and inflation
-   Federal funds rate
-   Yield curve measures
-   Initial unemployment claims
-   Industrial production
-   Retail sales
-   Housing starts
-   Consumer sentiment

A COVID-era indicator was also incorporated to represent the period from
March 2020 through December 2022.

## Milestones & Methodology

The project was completed in two milestones:

-   **Milestone I --- Data exploration and preparation:** Gather and
    examine historical macroeconomic indicators, assess their behavior
    over time, and establish the data foundation for downturn analysis.
-   **Milestone II --- Feature development and predictive analysis:**
    Build on the initial dataset to investigate economic signals and
    develop the downturn-detection modeling workflow.

The project uses historical recession periods as a reference for
examining whether changes in macroeconomic conditions provide useful
signals of economic contraction.

## Tools & Technologies

-   Python
-   Pandas and NumPy
-   Scikit-learn
-   FRED data
-   NBER recession classifications
-   Exploratory data analysis
-   Time-series data processing
-   Feature engineering
-   Machine learning

## Repository Contents

The repository contains the notebooks and supporting materials
associated with the two milestones. Refer to the individual milestone
files for the corresponding analysis and implementation.

## Motivation

Economic downturns affect businesses, financial markets, and households.
This project explores how combining multiple economic indicators can
provide a structured, data-driven way to study changing economic
conditions.

## Notes

Macroeconomic indicators are subject to publication delays, revisions,
and differences in reporting frequency. The project is an academic
modeling exercise and should not be interpreted as a real-time recession
forecast or investment signal.
