# Biodiversity in National Parks

## Overview
Data analysis and machine learning project exploring endangered species
across US National Parks. Completed as part of the Codecademy Data Science
Foundations course.

## Datasets
- `species_info.csv` — species names, categories, conservation status
- `observations.csv` — observation counts by park

## Tools & Libraries
- Python 3
- Pandas, NumPy
- Matplotlib, Seaborn
- SciPy (statistical testing)
- Scikit-learn (machine learning)

## Analysis Performed
- Exploratory Data Analysis (EDA)
- Conservation status distribution
- Protected vs non-protected species by category
- Chi-square statistical test
- Observations by park

## Machine Learning
| Model | Purpose |
|---|---|
| Random Forest | Predict if a species is protected |
| Logistic Regression | Baseline classification comparison |
| K-Means Clustering | Group species by behaviour patterns |

## Key Findings
- Species category is the strongest predictor of protection status
- Random Forest achieved higher accuracy than Logistic Regression
- Yellowstone has the highest total species observations
- Mammals and Birds have the highest protection rates

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
jupyter notebook biodiversity.ipynb