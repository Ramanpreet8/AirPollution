# NYC Air Pollution & Respiratory Health

> **Does air pollution drive asthma ER visits in NYC? A borough-level analysis combining two public health datasets.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Lab%20%2F%20Notebook-orange.svg)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458.svg)](https://pandas.pydata.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## The Question

Neither environmental monitoring nor clinical hospital records alone can explain New York City's localized respiratory health disparities. Outdoor air quality datasets track particulate matter over time but lack patient demographic outcomes, while health department emergency room datasets record asthma encounters but lack continuous ambient pollution tracking. 

By linking NYC Open Data's ambient air quality monitoring with the NYC Environment & Health Data Portal's clinical asthma emergency department records, this project investigates whether areas with higher fine particulate matter ($\text{PM}_{2.5}$) experience greater emergency asthma burdens, which demographic groups suffer the highest impact, and how strong the empirical correlation is across boroughs and neighborhoods.

---

## Key Findings

* **Air Pollution Rankings:** Manhattan recorded the highest historical ambient $\text{PM}_{2.5}$ concentration ($12.63\,\mu\text{g/m}^3$ in 2009; $9.33\,\mu\text{g/m}^3$ multi-year mean), closely followed by the Bronx ($11.05\,\mu\text{g/m}^3$ in 2009; $8.20\,\mu\text{g/m}^3$ mean). Staten Island consistently maintained the cleanest air ($9.81\,\mu\text{g/m}^3$ in 2009; $7.28\,\mu\text{g/m}^3$ mean).
* **Significant Citywide Air Quality Improvement:** Between 2009 and 2024, ambient $\text{PM}_{2.5}$ concentrations decreased by approximately **$40\%$** across all five boroughs (Manhattan dropped from $12.63$ to $7.71\,\mu\text{g/m}^3$; the Bronx dropped from $11.05$ to $6.39\,\mu\text{g/m}^3$), consistent with trends documented in the [NYC DOHMH New York Community Air Survey (NYCCAS) Reports](https://www.nyc.gov/site/doh/data/data-publications/air-quality-nyc-community-air-survey.page).
* **The Bronx Respiratory Crisis:** Despite Manhattan having slightly higher outdoor ambient $\text{PM}_{2.5}$, the Bronx bears by far the largest clinical asthma burden in NYC:
  * **$2,015$ annual emergency visits attributable to $\text{PM}_{2.5}$** ($832$ pediatric + $1,183$ adult visits), representing **$33.6\%$** of all borough emergency encounters.
  * An emergency rate of **$212.5$ visits per 100,000 children** (nearly $4\times$ higher than Staten Island's $55.3$) and **$122.3$ visits per 100,000 adults** (more than double any other borough).
* **Volume vs. Vulnerability:** Adults account for **$59.6\%$** ($3,581$ of $\approx 6,005$ total visits) of all asthma emergency encounters across NYC due to larger adult population share. However, children face dramatically higher per-capita emergency visit rates across every borough (e.g., $212.5$ vs. $122.3$ per 100k in the Bronx; $179.4$ vs. $59.9$ per 100k in Manhattan).
* **Statistical Correlation:**
  * **Borough Level ($n = 5$):** Shows a positive association between baseline $\text{PM}_{2.5}$ and asthma emergency rates ($r = 0.78$ for children, $r = 0.44$ for adults), but **neither is statistically significant** ($p = 0.12$ and $p = 0.46$) because $n = 5$ is heavily underpowered.
  * **Neighborhood Level (UHF42, $n = 42$ per period):** Time-matched correlations within individual 3-year periods are weak ($r = 0.06$ to $0.18$ for children; $r = -0.01$ to $0.11$ for adults) and **not statistically significant** ($p > 0.20$ across all windows).
  * **Pooled Neighborhood Analysis ($N = 168$):** When pooling across 2009–2019, a statistically significant weak-to-moderate positive correlation emerges ($r = 0.28, p < 0.001$ for children; $r = 0.20, p = 0.008$ for adults), largely reflecting citywide concurrent declines in both pollution and asthma rates.
* **Longitudinal Health Declines (2005–2019):** Attributable asthma emergency rates dropped by approximately $50\%$ across all boroughs. In the Bronx, child rates fell from $212.5$ to $108.0$ ($-49.2\%$), and adult rates fell from $122.3$ to $52.0$ ($-57.5\%$).

---

## Visuals

### 1. Longitudinal $\text{PM}_{2.5}$ Trends Across Boroughs (2009–2024)
![PM2.5 Trends by Borough](images/pm25_trends_by_borough.png)
*Figure 1: Fine particulate matter ($\text{PM}_{2.5}$) annual mean concentrations by borough from 2009 to 2024, illustrating consistent citywide declines of ~40%.*

---

### 2. Share of Asthma Emergency Department Visits by Borough
![Asthma ED Visits Share by Borough](images/asthma_ed_visits_pie.png)
*Figure 2: Distribution of estimated annual asthma ED visits attributable to $\text{PM}_{2.5}$ (2005–2007). The Bronx ($33.6\%$, $2,015$ visits) and Brooklyn ($27.9\%$, $1,674$ visits) account for over $61\%$ of all emergency visits.*

---

### 3. Pediatric vs. Adult Emergency Visits by Borough
![Asthma ED Visits by Borough and Age Group](images/asthma_ed_visits_by_borough_age.png)
*Figure 3: Comparison of estimated annual asthma emergency visits between children (<18) and adults (18+). Adults account for ~59.6% ($3,581$ visits) of total volume due to population size.*

---

### 4. Borough-Level Association: $\text{PM}_{2.5}$ vs. Asthma Emergency Rates
![PM2.5 vs Asthma ED Rate Correlation](images/pm25_asthma_correlation.png)
*Figure 4: Scatter plots with regression lines for the 5 boroughs. While positive slopes exist ($r = 0.78$ children, $r = 0.44$ adults), neither is statistically significant ($p = 0.12$ and $p = 0.46$) with $n = 5$.*

---

### 5. Neighborhood-Level (UHF42) Time-Matched Correlation
![UHF42 Correlation](images/pm25_asthma_uhf42_correlation.png)
*Figure 5: Time-matched scatter plot across 42 neighborhoods pooling 2009–2019 ($N = 168$). Shows weak-to-moderate positive correlation ($r = 0.28, p < 0.001$ for children; $r = 0.20, p = 0.008$ for adults) and pronounced borough clustering.*

---

### 6. Decadal Decline in Asthma Rates by Borough (2005–2019)
![Asthma Rate Trends](images/asthma_rate_trends_by_borough.png)
*Figure 6: Longitudinal trends showing asthma-due-to-$\text{PM}_{2.5}$ rates cutting roughly in half across all five boroughs from 2005–2007 to 2017–2019.*

---

## Data Sources

1. **[NYC Open Data: Air Quality and Health Impacts](https://data.cityofnewyork.us/Environment/Air-Quality-and-Health-Impacts/c3uy-2p5r/about_data)**
   * *Description:* Government monitoring data from NYCAS tracking ambient pollutants ($\text{PM}_{2.5}$, $\text{NO}_2$, Ozone) and attributable health metrics across neighborhoods and boroughs (2005–2024, $19,827$ records).
2. **[NYC Environment & Health Data Portal: Asthma ED Visits due to PM2.5](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/health-impacts-of-air-pollution/?id=2117#display=summary)**
   * *Description:* Epidemiological estimates from the NYC Health Department quantifying annual asthma emergency visits attributable to $\text{PM}_{2.5}$ across age brackets for baseline period 2005–2007 ($48$ records across Citywide, Borough, and UHF 42 levels).

---

## Data Pipeline Architecture

```mermaid
flowchart LR
    A["Raw Data<br/>air_quality_health_impacts.csv (19,827 rows)<br/>asthma_ed_visits_pm25.csv (48 rows)"] --> B["Cleaning<br/>Filter Measure == 'Annual mean'<br/>Map UHF Geo Join ID to Borough<br/>Drop 100%-null 'Message' col"]
    B --> C["Validation<br/>Null & dtype checks (0 nulls in active cols)<br/>Separate Citywide / Borough / UHF42<br/>Assert Borough sum == Citywide (~6,005)"]
    C --> D["Analysis<br/>Borough trends (2009–2024)<br/>Pearson r & two-tailed p (scipy)<br/>Time-matched UHF42 pooling (N=168)"]
    D --> E["Visualization<br/>Matplotlib / Seaborn / Plotly<br/>Units (mcg/m3, per 100k),<br/>r/p/n legends, 300 DPI PNGs"]
    E --> F["Findings<br/>~40% PM2.5 decline (2009–2024)<br/>Bronx 3.8x child rate vs. Staten Island<br/>Attributable vs. causal caveats"]
```

---

## Research Methodology & Limitations

### 1. Data Validation & Missing-Value Audit
* **Air Quality Dataset (`data/air_quality_health_impacts.csv`):** Verified **19,827 records × 12 columns**. Programmatic null checks confirm **0 missing values** across all 11 analytical columns (`Unique ID` through `Data Value`); only the auxiliary `Message` column is 100% null (19,827/19,827) and is excluded from analysis.
* **Asthma ED Visits Dataset (`data/asthma_ed_visits_pm25.csv`):** Verified **48 records × 12 columns** with **0 missing values** (`1` Citywide + `5` Borough + `42` UHF42 neighborhood rows). *(Note: Using `48` rather than `47` reflects the true pandas DataFrame row count; `wc -l` reports 48 lines due to a missing trailing newline, which previously caused confusion when subtracting 1 for a header.)*
* **Geographic Filtering & Double-Counting Guard:** Filtered Dataset 2 strictly to `GeoTypeDesc == "Borough"` for borough-level totals and asserted that the summed borough counts match the `Citywide` row ($\approx 6,005$ annual visits), preventing accidental double-counting of nested UHF42 rows.
* **UHF-to-Borough Mapping & Metric Filtering:** Mapped the leading digit of `Geo Join ID` (`1`: Bronx, `2`: Brooklyn, `3`: Manhattan, `4`: Queens, `5`: Staten Island) and filtered $\text{PM}_{2.5}$ strictly to `Measure == "Annual mean"` so seasonal summer/winter means are never mixed with annual averages.

### 2. Statistical Methods
* **Time-Matched Neighborhood Aggregation:** Averaged 3-year $\text{PM}_{2.5}$ annual means per UHF42 neighborhood (`2009–2011`, `2012–2014`, `2015–2017`, `2017–2019`) and joined on `Geo Join ID` with matching asthma ED rate periods.
* **Correlation & Hypothesis Testing:** Computed Pearson product-moment correlation coefficients ($r$) and exact two-tailed $p$-values via `scipy.stats.pearsonr` at three granularities:
  * **Borough level ($n = 5$):** Underpowered ($r = 0.78, p = 0.12$ for children; $r = 0.44, p = 0.46$ for adults).
  * **Per-period UHF42 ($n = 42$):** Weak, non-significant cross-sectional associations ($p > 0.20$).
  * **Pooled UHF42 ($N = 168$):** Statistically significant weak-to-moderate positive correlation ($r = 0.28, p < 0.001$ children; $r = 0.20, p = 0.008$ adults), driven largely by concurrent citywide longitudinal declines.

### 3. Observed Health Outcomes vs. Modeled Attributable Estimates
* The asthma ED figures analyzed here are **modeled $\text{PM}_{2.5}$-attributable estimates** published by the NYC Department of Health and Mental Hygiene—not raw, unmodeled hospital encounter counts.
* Because attributable burden models incorporate local $\text{PM}_{2.5}$ concentrations alongside baseline asthma rates, part of the statistical association between $\text{PM}_{2.5}$ and "visits due to $\text{PM}_{2.5}$" is structurally built into the estimator (circularity).

### 4. Correlation vs. Causation & Sources of Bias
* Ecological correlations across boroughs or UHF42 neighborhoods cannot establish individual-level causation.
* Key unmeasured confounders and potential biases include:
  * **Socioeconomic Status & Healthcare Access:** Lower access to preventive primary care increases reliance on emergency departments for acute asthma exacerbations.
  * **Indoor Environmental Triggers:** Older housing stock (mold, pests/allergens, poor ventilation, gas stoves) is omitted from ambient outdoor monitoring.
  * **Spatial Aggregation Bias:** Borough- and UHF-level averages smooth over hyper-local diesel freight corridors (e.g., South Bronx expressways and distribution hubs).
* **Future Work:** Re-run the pipeline using **total observed** (unmodeled) asthma ED encounter rates and fit a multivariable spatial regression controlling for median household income, housing age, and truck-route proximity.

---

## Tools & Libraries

* **Language:** Python 3.10+
* **Data Manipulation & Statistics:** `pandas`, `numpy`, `scipy`
* **Data Visualization:** `matplotlib`, `seaborn`, `plotly`
* **Notebook Environment:** `jupyterlab`, `nbformat`, `nbclient`
* **Static Image Engine:** `kaleido`

---

## Project Structure

```text
AirPollution/
├── data/
│   ├── air_quality_health_impacts.csv          # NYC Open Data Air Quality dataset (19,827 rows)
│   └── asthma_ed_visits_pm25.csv               # NYC EH Data Portal Asthma ED visits dataset (48 rows)
├── notebooks/
│   ├── 01_air_quality_eda.ipynb                # EDA on PM2.5 and pollutant trends (2009-2024)
│   ├── 02_asthma_ed_visits_eda.ipynb           # Corrected EDA on asthma ED visits by borough and age
│   └── 03_combined_analysis.ipynb              # Unified synthesis, p-values, UHF42 analysis, and trends
├── images/
│   ├── pm25_trends_by_borough.png              # Line chart: PM2.5 multi-year borough trends
│   ├── asthma_ed_visits_pie.png                # Donut chart: Borough share of asthma ED visits
│   ├── asthma_ed_visits_by_borough_age.png     # Grouped bar chart: Pediatric vs. adult visit volume
│   ├── pm25_asthma_correlation.png             # 5-Borough regression scatter plot with p-values
│   ├── pm25_asthma_uhf42_correlation.png       # UHF42 neighborhood time-matched scatter plot
│   └── asthma_rate_trends_by_borough.png       # Decadal asthma rate decline by borough (2005-2019)
├── requirements.txt                            # Minimum version dependency requirements
├── LICENSE                                     # MIT License
├── .gitignore                                  # Git ignore rules for checkpoints, envs, and OS caches
└── README.md                                   # Comprehensive portfolio report and documentation
```

---

## How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ramanpreet8/AirPollution.git
   cd AirPollution
   ```

2. **Set up a virtual environment and install dependencies:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Lab:**
   ```bash
   jupyter lab
   ```

4. **Run the notebooks in numbered order:**
   * `notebooks/01_air_quality_eda.ipynb`
   * `notebooks/02_asthma_ed_visits_eda.ipynb`
   * `notebooks/03_combined_analysis.ipynb`

All notebooks are pre-executed with outputs and visualizations saved for immediate review directly on GitHub.

---

## Limitations & Next Steps

* **Circularity of Attributable Risk:** "Asthma ED visits due to $\text{PM}_{2.5}$" are modeled estimates of visits attributable to $\text{PM}_{2.5}$, calculated using local $\text{PM}_{2.5}$ levels together with baseline asthma rates. As a result, part of any correlation with $\text{PM}_{2.5}$ is built into how the data was produced.
* **Correlation $\neq$ Causation:** Outdoor air pollution explains only part of asthma emergency burdens. Key unmeasured drivers include:
  * **Socioeconomic Status & Healthcare Access:** Lack of routine preventive primary care forces lower-income families to rely on emergency departments for acute attacks.
  * **Indoor Environmental Quality:** Older housing stock with indoor triggers (mold, cockroach and rodent allergens, poor ventilation, and gas stoves).
  * **Localized Freight Corridors:** Neighborhoods in the South Bronx border major truck routes (Cross Bronx Expressway, Hunts Point Market), where hyper-local diesel particulate spikes far exceed borough-wide outdoor averages.
* **Statistical Power Limits:** With only $n = 5$ boroughs, city-level comparisons are underpowered and non-significant. At the neighborhood level ($n = 42$), cross-sectional correlations are weak and non-significant within individual 3-year periods.
* **Future Work:**
  * Repeat this analysis using **total observed** asthma emergency department visit rates (also published by the NYC Health Department), which are direct hospital encounter counts independent of $\text{PM}_{2.5}$ modeling.
  * Conduct multivariable spatial regression incorporating truck traffic density, housing age, tree canopy, and median household income.

---

## AI Disclosure

Generative AI (Google/ChatGPT) was utilized during initial data preprocessing to assist with writing Python code. Specifically, the AI provided a script to map NYC United Hospital Fund (UHF) geographic codes (`Geo Join ID`) to their respective NYC boroughs based on their leading digit. All AI-generated code was reviewed, debugged, and verified by the author before integration.

An AI coding assistant (Google Antigravity) was subsequently used to help reorganize the repository structure into modular directories, clean up notebook documentation and visual styling, and draft documentation. All analytical logic, calculations, and final findings were thoroughly reviewed and verified by the author. AI assistance was also used to identify and fix a double-counting error and to extend the statistical analysis; all results were re-verified by the author.

---

## Author

**Ramanpreet Singh**  
* GitHub: [@Ramanpreet8](https://github.com/Ramanpreet8)  
* LinkedIn: [linkedin.com/in/ramanpreet-singh-524448386](https://www.linkedin.com/in/ramanpreet-singh-524448386/)  
* Email: [r.preet01@outlook.it](mailto:r.preet01@outlook.it)
