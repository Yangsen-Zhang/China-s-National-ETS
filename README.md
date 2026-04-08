# Environmental Data Exploration - Spring 2026
ENV 872 - Environmental Data Exploration - Spring 2026  
Yangsen Zhang，Yiting He & He Gao
Nicholas School of the Environment  
Duke University   Time Series Analysis of Carbon Prices and Trading Activity in China’s National Emissions Trading System (2021–2026)

## Project Overview
This project analyzes daily trading data from China’s national carbon market from 2021 to 2026. The goal is to examine temporal trends in carbon prices, changes in trading activity, and the relationship between price movements and market activity. The project is designed as a reproducible environmental data analytics workflow in R, with emphasis on data cleaning, exploratory analysis, hypothesis testing, and clear reporting.

## Research Questions
This project addresses the following questions:

1. How have carbon prices in China’s national emissions trading system changed from 2021 to 2026?
2. How has trading activity changed over time?
3. Is trading volume associated with carbon price levels or price volatility?

## Environmental Relevance
China’s national emissions trading system (ETS) is an important environmental policy instrument for climate governance and emissions reduction. Carbon prices reflect the operation of this regulatory market and may provide insight into market development, compliance behavior, and broader environmental policy implementation. Therefore, the dataset is environmentally relevant even though it takes the form of market transaction data.

## Data Source
The dataset used in this project is daily trading data for China’s national carbon market from 2021 to 2026.

- **Source**: Shanghai Environment and Energy Exchange
- **Dataset description**: Daily transaction data for the national carbon market
- **Format**: Excel file
- **Temporal coverage**: 2021–2026
- **Access method**: Downloaded from publicly available market data published by the Shanghai Environment and Energy Exchange

The raw dataset is stored in the `data` directory.

## Analytical Approach
The project uses data cleaning, summary statistics, visualization, and simple trend analysis in R to examine carbon prices and trading activity over time.

## Reproducing the Analysis
Place the raw Excel file in the `data` folder and run the R script.