# CISC7204 Data Science — Complete Coursework Repository

**Student:** Fei YuXin (MC663216) · **Class F** · **University of Macau**
**Course:** CISC7204 Data Science (2026)

This repository is the complete record of my CISC7204 coursework — 117 files in 13 folders: weekly suggested exercises, in-class activities, bonus assignments, two mid-term exam papers, three final-exam papers and the Team 1 group project. Every deliverable is an executed Jupyter notebook (Python 3), so the code, the printed output and the charts stay together.

---

## Repository map

| Folder | Contents | Files |
|---|---|---|
| `suggeex 02/` | Python foundations: 14 short quiz notebooks (Hello World, strings, lists, tuples, sets, dictionaries, conditions, loops, functions, objects, pandas, NumPy 1-D/2-D) plus the 14 `PY0101EN` lab notebooks that follow the same topics | 29 |
| `Suggex 03/` | NumPy fundamentals — loading CSV files with `genfromtxt`, array shape and indexing, slicing, `mean` and basic statistics on 1-D and 2-D arrays (Activity 1.01, Exercises 1.01–1.03) | 5 |
| `Suggex 04/` | pandas basics — reading CSV files, `iloc`, column selection, boolean filtering, sorting and aggregating the *world population* dataset (Activity 1.02, Exercises 1.04–1.07) | 5 |
| `Suggex 05/` | Exploratory data analysis — profiling weather and COVID-19 datasets: shape, `count`, missing values, descriptive statistics and first plots (EDA 01–05) | 6 |
| `Suggex 06/` | Matplotlib visualisation — line, bar, stacked area (smartphone sales), scatter, pie and a hand-built radar chart; styling titles, labels and colours (Activities 6.01–6.07, Exercises 6.01–6.04) | 12 |
| `Suggex 07/` | Seaborn statistical graphics — distribution plots, box and violin plots over IQ-score groups, `melt` reshaping, treemaps with `squarify` and water-usage comparison (Activities 7.01–7.06, Exercises 7.01–7.03) | 10 |
| `Suggex 08/` | Geospatial data handling — reading GeoJSON (`us_states.json`), inspecting features and properties, and turning geographic records into tidy tables and maps | 7 |
| `Suggex 09/` | Interactive visualisation with Bokeh — stock-price line and candlestick style charts rendered in the notebook (Activities 9.01–9.02, Exercises 9.01–9.04) | 7 |
| `Suggex 10/` | Statistics and modelling — descriptive statistics and initial data assessment, the central limit theorem and confidence intervals, probability simulations, and a simple regression example (Topics 01–05) | 6 |
| `Bonuse 03/` | Bonus pandas module (5 topics, 2 exercises each): Series, DataFrame construction, missing values, grouping/aggregation and concatenating/merging tables | 11 |
| `Midterm/` | Mid-term exam papers 02 and 03 — PMFs and CDFs with `empiricaldist` on the General Social Survey (`gss.hdf5`), including installation evidence, setup, questions and written answers | 3 |
| `final/` | Final exam papers — Paper 03 Question 01 (statistical graphics with Matplotlib and Seaborn on the `tips` dataset) and Question 02 (weighted statistics over NYC PUMA ranges), plus Paper 02 | 4 |
| `Team 1/` | Group project: Hong Kong temperature–ozone analysis 2020–2024 — HKO temperature CSVs, EPD air-quality CSV, the full notebook and its README | 8 |

The two `README.md` / `README` files inside utility folders are the course scaffolding; this file is the master README for the whole repository.

---

## What the coursework covers

| Week / block | Skills practised |
|---|---|
| 02 | Python syntax, strings, containers, branching, loops, functions, classes, file I/O, first NumPy steps |
| 03 | NumPy arrays: creation, shape, indexing, slicing, vectorised arithmetic, descriptive statistics |
| 04 | pandas Series and DataFrame: loading CSVs, selecting, filtering, sorting, summarising |
| 05 | EDA workflow: structure checks, missing-value audit, distributions, first diagnostic plots |
| 06 | Matplotlib: figure anatomy, chart selection, stacked area, radar chart, colour and label control |
| 07 | Seaborn: distribution, categorical and relational plots; reshaping with `melt`; treemaps |
| 08 | JSON / GeoJSON, feature properties, map-ready tables |
| 09 | Bokeh: interactive charts, hover and zoom, notebook output |
| 10 | Descriptive statistics, sampling, CLT, confidence intervals, probability, regression |
| Bonus | Deeper pandas: missing-value strategies, grouping, concatenation and joins |
| Exams | Timed, self-contained analyses with written interpretation, not just code |

---

## Team 1 — Hong Kong temperature and ozone (2020–2024)

**Folder:** `Team 1/`
**Notebook:** `cisc7204-class-f-team-01-code.ipynb`
**Data:** `CLMMAXT_HKO_2020.csv` … `CLMMAXT_HKO_2024.csv` (Hong Kong Observatory daily maximum temperature) and `air_daily.csv` (EPD Air Quality Monitoring Network daily pollutant concentrations at 18 stations)
**Group repository:** https://github.com/cheng-zhaoyi/cisc7204-Class_F--Team_01

**Question:** how does daily maximum temperature relate to ground-level ozone in Hong Kong, and where, when and why does the relationship break down?

**Structure:** three acts — *Challenge the intuition* (Folium spatial heatmap of average O₃, monthly temperature–O₃ trend, correlation heatmap, heatwave vs normal-day violin plot with a Mann–Whitney U test), *Uncover the pattern* (seasonal boxplot, seasonal scatter, temperature-lag correlations, seasonal share of exceedance days), and *Reveal the mechanism* (GAM fit locating the peak temperature, monthly temperature/O₃/NO₂ lines for the NOx titration effect, and a 30-day moving-average area chart).

**Headline results:** the temperature–O₃ relationship is non-linear, with ozone peaking near 25 °C; Tap Mun records the highest ozone levels; autumn contributes the largest share of exceedance days; and the Mann–Whitney U test confirms a significant difference between heatwave and normal-day ozone.

**To run:** `pip install pandas numpy matplotlib seaborn scipy pygam folium`, point `base_path` at the folder holding the six CSVs, then run the notebook top to bottom. It writes `01_Folium_Map_O3.html` plus the ten static figures `02_Line_Temp_O3.png` … `11_Area_Smoothed_O3.png`.

---

## Exams

- **Midterm Paper 02 — PMFs and CDFs (EDA in Python).** Installs `empiricaldist`, loads the GSS 1972–2016 extract (`gss.hdf5`), and answers every question with a PMF/CDF computation followed by an interpretation paragraph.
- **Midterm Paper 03.** A second timed paper following the same evidence-first format.
- **Final Paper 03, Q1 — statistical graphics.** Loads the Seaborn `tips` dataset and builds the required Matplotlib/Seaborn charts, with a short reading of each figure.
- **Final Paper 03, Q2 — weighted statistics.** Works over NYC PUMA ranges (Bronx, Manhattan, Staten Island, Brooklyn, Queens) with custom weighted-frequency and weighted-median functions instead of library shortcuts.
- **Final Paper 02.** A third full paper kept for completeness.

Each exam notebook is self-contained: setup and screenshots, the question restated, the code, the printed output and a written answer.

---

## How to open and run

```bash
# 1. clone
git clone https://github.com/fyx522/data-science-project.git
cd data-science-project

# 2. install the libraries used across the notebooks
pip install numpy pandas matplotlib seaborn scipy bokeh squarify empiricaldist pygam folium

# 3. start Jupyter and open any notebook
jupyter lab
```

Run the cells from top to bottom (`Run All`). Notebooks that read a local CSV expect the file to exist at the path written in their first cell (for example `world_population.csv`, `Weather Data.csv`, `Covid_19_data.csv`, `smartphone_sales.csv`, `iq_scores.csv`, `water_usage.csv`, `stock_prices.csv`, `gss.hdf5`); edit that path to point at your own copy before re-running.

---

## Tools and skills demonstrated

- **Language:** Python 3
- **Data handling:** NumPy, pandas (selection, filtering, grouping, reshaping, missing values, joins)
- **Visualisation:** Matplotlib, Seaborn, squarify, Bokeh, Folium
- **Statistics and modelling:** descriptive statistics, PMF/CDF, sampling and confidence intervals, Mann–Whitney U, GAM, linear regression
- **Other:** GeoJSON handling, Jupyter Notebook workflows, written interpretation of results

---

## Notes

- All notebooks are submitted in executed form; outputs were produced on my own machine, so file paths in the loading cells are absolute Windows paths.
- Course-supplied templates (`PY0101EN-*`, quiz notebooks, bonus module notebooks) are included with my completed answers so the learning trail is visible end to end.
- Contact: Fei YuXin (MC663216) — University of Macau.
