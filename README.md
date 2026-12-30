<div align="center">

# Indian Kids Screen Time Analysis

**Exploratory Data Analysis (EDA) on screen time habits, urban-rural divides, device usage, and health impacts among Indian children.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](#tech-stack)
[![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](#tech-stack)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy&logoColor=white)](#tech-stack)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)](#tech-stack)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Plots-11557C)](#tech-stack)

[Overview](#-overview) • [Dataset](#-dataset) • [EDA Workflow](#-eda-workflow) • [Key Findings](#-key-findings)

</div>

---

## Overview

This project examines screen time patterns among children in India using **Exploratory Data Analysis (EDA)** in Python. It compares urban and rural lifestyles, primary devices, demographic splits, and reported health impacts to surface actionable behavioral trends.

## Tech Stack

| Layer | Tools |
| :--- | :--- |
| **Language** | Python |
| **Data Wrangling** | `pandas`, `numpy` |
| **Visualization** | `matplotlib`, `seaborn` |

## Dataset

- **Source File**: `Indian_Kids_Screen_Time.csv`

| Column | Description |
| :--- | :--- |
| `Age` | Age of the child |
| `Gender` | Gender (`Male` / `Female`) |
| `Urban_or_Rural` | Living environment classification |
| `Primary_Device` | Most frequently used device |
| `Avg_Daily_Screen_Time_hr` | Average daily screen time (in hours) |
| `Health_Impacts` | Reported health issues (e.g., eye strain, sleep disturbance) |

## EDA Workflow

1. **Data Loading & Inspection** — Schema checks, shape, summary statistics, and dtype audit.
2. **Data Cleaning** — Handling missing values, deduplication, and outlier checks.
3. **Univariate Analysis** — Distributions of screen time, primary devices, and demographics.
4. **Bivariate Analysis** — Cross-cuts such as urban vs. rural usage and gender vs. device preference.
5. **Visualization** — Multi-panel charts built with `matplotlib` and `seaborn`.
6. **Insights & Reporting** — Synthesis of findings and risk patterns.

## Key Findings

- **Urban vs. Rural Gap**: Children in urban areas generally record higher daily screen time than those in rural areas.
- **Device Dominance**: Mobile phones are the most widely used primary devices.
- **Health Correlation**: Elevated screen time aligns with reported eye strain and sleep disturbances.
