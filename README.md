
# Medical Data Visualizer

freeCodeCamp **Data Analysis with Python** certification project performing medical examination data cleaning, categorical plotting, and correlation heatmaps.

## Overview

- Adds an `overweight` indicator from BMI (`weight / (height / 100) ** 2 > 25`) and normalizes `cholesterol` and `gluc` values.
- Generates `catplot.png` (categorical health feature counts split by `cardio`) and `heatmap.png` (cleaned correlation matrix).

## Project Structure

- `medical_data_visualizer.py` — Data cleaning and plotting functions (`draw_cat_plot`, `draw_heat_map`)
- `medical_examination.csv` — Medical examination dataset
- `catplot.png` — Generated categorical plot
- `heatmap.png` — Generated correlation heatmap
- `main.py` — Entry point and test runner
- `test_module.py` — Unit tests

## Setup & Usage

```bash
python -m pip install pandas numpy matplotlib seaborn
python main.py
