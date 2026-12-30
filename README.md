# Marketing Campaign Performance Analysis

## Project Overview
This project analyses marketing campaign data to compare performance across
channels, campaign themes and campaign durations.

## Objective
To find which channels and themes perform well and whether longer campaigns
deliver better results.

## Dataset
Campaign-level data with campaign ID, name, start and end dates, channel,
impressions, clicks, spend, conversions and active status.

## Tools Used
Python, Pandas, Matplotlib, Jupyter Notebook

## Data Cleaning
- Standardised date, spend and status formats
- Removed duplicate columns
- Corrected invalid campaign tags
- Extracted the campaign theme from the campaign name
- Handled missing values and spend outliers

## Analysis
- CTR, conversion rate and CPA by channel and theme
- Monthly trend of spend and conversions
- Top 10 campaigns by conversions
- Comparison by campaign duration

## Key Findings
- Facebook had the highest CTR among channels (3.11%).
- Launch had the highest CTR among campaign themes (3.11%).
- Campaign duration made little difference: conversion rates ranged
  only from 12.48% to 12.78%.

## Limitations
Some values were missing, extreme spend values were capped, and the findings
show associations rather than causes.

## How to Run
1. Install the libraries: `pip install -r requirements.txt`
2. Open the notebook in Jupyter and run all cells.
