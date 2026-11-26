# NYC Air Pollution & Respiratory Health

> **Does air pollution drive asthma ER visits in NYC? A borough-level analysis combining two public health datasets.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Lab%20%2F%20Notebook-orange.svg)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458.svg)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## The Question

Neither environmental monitoring nor clinical hospital records alone can explain New York City's localized respiratory health disparities. Outdoor air quality datasets track particulate matter over time but lack patient demographic outcomes, while health department emergency room datasets record asthma encounters but lack continuous ambient pollution tracking. 

By linking NYC Open Data's ambient air quality monitoring with the NYC Environment & Health Data Portal's clinical asthma emergency department records, this project investigates whether boroughs with higher fine particulate matter ($\text{PM}_{2.5}$) experience greater emergency asthma burdens, which demographic groups suffer the highest impact, and how strong the empirical correlation is across the city.

---

## Key Findings

* **Air Pollution Rankings:** Manhattan recorded the highest historical ambient $\text{PM}_{2.5}$ concentration ($12.63\,\mu\text{g/m}^3$ baseline in 2009; $9.33\,\mu\text{g/m}^3$ multi-year mean), closely followed by the Bronx ($11.05\,\mu\text{g/m}^3$ in 2009; $8.20\,\mu\text{g/m}^3$ mean). Staten Island consistently maintained the cleanest air ($9.81\,\mu\text{g/m}^3$ in 2009; $7.28\,\mu\text{g/m}^3$ mean).
* **Significant Citywide Air Quality Improvement:** Between 2009 and 2024, ambient $\text{PM}_{2.5}$ concentrations decreased by approximately **$40\%$** across all five boroughs (Manhattan dropped from $12.63$ to $7.71\,\mu\text{g/m}^3$; the Bronx dropped from $11.05$ to $6.39\,\mu\text{g/m}^3$), reflecting the success of municipal clean heat regulations and vehicle emission standards.
* **The Bronx Respiratory Crisis:** Despite Manhattan having slightly higher outdoor ambient $\text{PM}_{2.5}$, the Bronx bears by far the largest clinical asthma burden in NYC:
  * **$4,025$ annual emergency visits** ($1,662$ pediatric + $2,363$ adult visits), representing **$33.6\%$** of all borough-assigned emergency encounters.
  * An emergency rate of **$212.5$ visits per 100,000 children** (nearly $4\times$ higher than Staten Island's $55.3$) and **$122.3$ visits per 100,000 adults** (more than double any other borough).
* **Volume vs. Vulnerability:** Adults account for **$59.6\%$** ($7,140$ of $11,970$ total visits) of all asthma emergency encounters across NYC due to larger adult population share. However, children face dramatically higher per-capita emergency visit rates across every borough (e.g., $212.5$ vs. $122.3$ per 100k in the Bronx; $179.4$ vs. $59.9$ per 100k in Manhattan).
* **Statistical Correlation:** Baseline $\text{PM}_{2.5}$ levels and pediatric asthma emergency rates exhibit a **strong positive correlation ($r = 0.78$, $R^2 = 0.61$)** across boroughs, while adult emergency rates show a **moderate positive correlation ($r = 0.45$, $R^2 = 0.20$)**.

---

## Visuals

### 1. Longitudinal $\text{PM}_{2.5}$ Pollution Trends Across Boroughs (2009–2024)
![PM2.5 Trends by Borough](images/pm25_trends_by_borough.png)
*Figure 1: Fine particulate matter ($\text{PM}_{2.5}$) annual mean concentrations by borough from 2009 to 2024, illustrating consistent citywide declines of ~40%.*

---

### 2. Share of Asthma Emergency Department Visits by Borough
![Asthma ED Visits Share by Borough](images/asthma_ed_visits_pie.png)
*Figure 2: Distribution of estimated annual asthma ED visits attributable to $\text{PM}_{2.5}$ (2005–2007). The Bronx ($33.6\%$) and Brooklyn ($27.9\%$) together account for over $61\%$ of all emergency visits.*

---

### 3. Pediatric vs. Adult Emergency Visits by Borough
![Asthma ED Visits by Borough and Age Group](images/asthma_ed_visits_by_borough_age.png)
*Figure 3: Comparison of estimated annual asthma emergency visits between children (<18) and adults (18+). Adults account for the majority of absolute volume across every borough.*

---

### 4. Borough-Level Correlation: Ambient $\text{PM}_{2.5}$ vs. Asthma Emergency Rates
![PM2.5 vs Asthma ED Rate Correlation](images/pm25_asthma_correlation.png)
*Figure 4: Linear regression scatter plots demonstrating a strong positive correlation between baseline $\text{PM}_{2.5}$ and pediatric asthma ED rates ($r = 0.78$), and a moderate positive correlation for adults ($r = 0.45$).*

---

## Data Sources

1. **[NYC Open Data: Air Quality and Health Impacts](https://data.cityofnewyork.us/Environment/Air-Quality-and-Health-Impacts/c3uy-2p5r/about_data)**
   * *Description:* Government monitoring data from the New York Community Air Survey (NYCAS) tracking ambient air pollutants ($\text{PM}_{2.5}$, $\text{NO}_2$, Ozone) and associated population health metrics across neighborhoods and boroughs.
   * *Time Period Covered:* 2005–2024 ($19,827$ records).
2. **[NYC Environment & Health Data Portal: Asthma ED Visits due to PM2.5](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/health-impacts-of-air-pollution/?id=2117#display=summary)**
   * *Description:* Epidemiological estimates from the NYC Department of Health quantifying annual asthma emergency department visits attributable to $\text{PM}_{2.5}$ exposure across age brackets (children $<18$ and adults $18+$).
   * *Time Period Covered:* Multi-year baseline period 2005–2007 ($48$ records across Citywide, Borough, and UHF 42 levels).

---

## Methodology

1. **Geographic Filtering & UHF $\rightarrow$ Borough Mapping:**
   * In the Air Quality dataset, geographic records exist across Community Districts, United Hospital Fund codes (UHF34, UHF42), Boroughs, and Citywide.
   * Records were filtered to single-borough-mappable types (`Geo Type Name` $\in$ `['UHF34', 'UHF42', 'Borough']`).
   * For UHF neighborhood codes (`Geo Join ID`), the leading digit directly identifies the borough:
     * `1` $\rightarrow$ **Bronx**
     * `2` $\rightarrow$ **Brooklyn**
     * `3` $\rightarrow$ **Manhattan**
     * `4` $\rightarrow$ **Queens**
     * `5` $\rightarrow$ **Staten Island**
2. **Data Cleaning & Type Standardization:**
   * String commas removed from numerical visit fields (e.g., `'2,423.9'` $\rightarrow$ `2423`), and cast to integers.
   * Timestamps converted to Python `datetime` objects; multi-year intervals parsed to compute durations in days and decimal years.
3. **Cross-Dataset Integration:**
   * Both datasets were integrated at the borough level.
   * Because Dataset 2 captures health baselines from 2005–2007 and Dataset 1 annual $\text{PM}_{2.5}$ monitoring begins in 2009, the 2009 baseline (and multi-year averages) was used as the closest environmental comparison point.
4. **Statistical Analysis:**
   * Evaluated both absolute hospital counts and population-standardized rates per 100,000 residents.
   * Calculated Pearson correlation coefficients ($r$) and ordinary least squares linear regressions with scatter plots and trendlines for pediatric and adult cohorts.

---

## Tools & Libraries

* **Language:** Python 3.10+
* **Data Manipulation:** `pandas`, `numpy`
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
│   ├── 02_asthma_ed_visits_eda.ipynb           # EDA on PM2.5-attributable asthma ED visits by age
│   └── 03_combined_analysis.ipynb              # Unified synthesis, correlation analysis, and conclusions
├── images/
│   ├── pm25_trends_by_borough.png              # Line chart: PM2.5 multi-year borough trends
│   ├── asthma_ed_visits_pie.png                # Donut chart: Borough share of asthma ED visits
│   ├── asthma_ed_visits_by_borough_age.png     # Grouped bar chart: Pediatric vs. adult visit volume
│   └── pm25_asthma_correlation.png             # Regression scatter plot: PM2.5 vs. asthma ED rates
├── requirements.txt                            # Pinned dependency requirements
├── .gitignore                                  # Git ignore rules for checkpoints, envs, and OS caches
└── README.md                                   # Comprehensive project report and documentation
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

* **Correlation $\neq$ Causation:** While ambient $\text{PM}_{2.5}$ strongly correlates with pediatric asthma emergency rates ($r = 0.78$), outdoor air pollution is an observational associate rather than the sole driver. Key uncontrolled confounders include:
  * **Socioeconomic Status & Healthcare Access:** Disparities in health insurance coverage and access to routine primary care force lower-income families to rely on emergency departments for acute asthma management.
  * **Indoor Environmental Quality:** Older residential housing stock with indoor triggers (mold, cockroach and rodent allergens, poor ventilation, and gas stoves) plays a major role in triggering acute attacks.
  * **Localized Diesel Corridors:** Neighborhoods in the South Bronx border major freight hubs (Cross Bronx Expressway, Major Deegan Expressway, Hunts Point Market), where hyper-local diesel particulate spikes far exceed borough-wide outdoor averages.
* **Temporal Misalignment:** The health dataset measures asthma encounters during 2005–2007, whereas regular annual $\text{PM}_{2.5}$ monitoring begins in 2009. While 2009 provides the nearest empirical baseline, future studies would benefit from contemporary 2018–2024 clinical outcome data.
* **Ecological Fallacy & Spatial Aggregation:** Borough-level aggregation aggregates diverse micro-environments, blending high-pollution industrial corridors with greener, affluent neighborhoods (e.g., South Bronx vs. Riverdale).
* **Future Work:**
  * Integrate updated longitudinal hospital records to test whether the $40\%$ reduction in $\text{PM}_{2.5}$ between 2009 and 2024 yielded measurable reductions in emergency room visits.
  * Conduct multivariable spatial regression at the census tract level incorporating truck traffic density, tree canopy cover, and household income.

---

## AI Disclosure

Generative AI (Google/ChatGPT) was utilized during initial data preprocessing to assist with writing Python code. Specifically, the AI provided a script to map NYC United Hospital Fund (UHF) geographic codes (`Geo Join ID`) to their respective NYC boroughs based on their leading digit. All AI-generated code was reviewed, debugged, and verified by the author before integration.

An AI coding assistant (Google Antigravity) was subsequently used to help reorganize the repository structure into modular directories, clean up notebook documentation and visual styling, and draft documentation. All analytical logic, calculations, and final findings were thoroughly reviewed and verified by the author.

---

## Author

**Ramanpreet**  
* GitHub: [@Ramanpreet8](https://github.com/Ramanpreet8)  
* LinkedIn: [LinkedIn](LINK_HERE)  
* Email: [Email](LINK_HERE)
