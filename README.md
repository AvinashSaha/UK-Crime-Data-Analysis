# UK Crime Data Analysis (2010 to 2021)

Big data analysis of **65 million+ police-recorded crimes** across England and Wales with **Apache Spark (PySpark)**. The project tests claims about violent crime trends, weapons offences and the link between drug and weapons crime, joining street-level crime records to 2011 Census population data.

MSc Advanced Computer Science, Northumbria University. Module KF7032 Big Data and Cloud Computing. **Mark: 81/100.**

![Yearly trend in violent crime](images/violent_crime_trend.png)

## Key findings

| Finding | Result |
|---|---|
| Records processed | **65,078,250** crime records (Dec 2010 to 2021) |
| Violent and sexual offences | Rose from **729,387** in 2011 to **1,883,801** in 2019, about **2.6 times** higher |
| Drug crime vs weapons crime (by neighbourhood) | **Pearson r = 0.69**, **Spearman ρ = 0.79**: areas with more drug offences also record more weapons offences |
| Weapons possession with a prison outcome, per head | Highest in Birmingham 138A, Nottingham 039B and 039E, Cardiff 032F and Darlington 008F |

Note: 2010 holds only one month of data and 2021 is a part year, so their totals are lower.

## Data pipeline

```
Police crime records (.csv.gz, 65M rows)      2011 Census LSOA population (.csv)
                 │                                         │
                 └──────────── PySpark DataFrames ─────────┘
                                     │
              clean and parse dates (Month → date, Year)
                                     │
        filter by crime type (violence, drugs, weapons, outcomes)
                                     │
          aggregate by year, month and LSOA neighbourhood
                                     │
       join to population on LSOA code → incidents per head
                                     │
     Spark MLlib: VectorAssembler + Pearson / Spearman correlation
                                     │
                 Pandas + Matplotlib charts and conclusions
```

## What the notebook covers

1. **Introduction:** the crime analysis problem and aims
2. **Component selection and pipeline:** SparkSession, loading the compressed crime file and the population file, schema inspection
3. **Data extraction and filtering:** date parsing, violent crime filter, yearly aggregation, weapons offences with a prison outcome
4. **Visualisation design:** yearly trend line, top areas by weapons incidents per head, Liverpool vs rest of UK, monthly time series
5. **Statistical analysis:** joining drug and weapons counts by LSOA, Pearson and Spearman correlation with Spark MLlib
6. **Critical analysis:** strengths and limits of the approach
7. **Evaluation and conclusion**

## Charts

| Drug vs weapons crime by neighbourhood | Top 10 areas: weapons incidents per head |
|---|---|
| ![Correlation](images/drug_vs_weapons_correlation.png) | ![Top areas](images/weapons_per_head_top_areas.png) |

![Monthly weapons incidents per head, Liverpool vs all regions](images/weapons_time_series.png)

## Tech stack

- **Apache Spark / PySpark:** DataFrames, Spark SQL functions, joins and aggregations at scale
- **Spark MLlib:** `VectorAssembler`, `Correlation` (Pearson and Spearman)
- **Pandas** and **Matplotlib** for charts
- **Jupyter Notebook**

## Run it yourself

1. Install Python 3.9+ and Java 8, 11 or 17 (needed by Spark).
2. Install the packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Download the data (not included in this repository because of its size) and put both files next to the notebook:
   - `all_crimes21_hdr.txt.gz`: street-level crime records for England and Wales from [data.police.uk](https://data.police.uk/data/), combined into one file with a header row
   - `LSOA_pop_v2.csv`: 2011 Census usual resident population by LSOA, from the [ONS / Nomis](https://www.nomisweb.co.uk/)
4. Open the notebook:
   ```bash
   jupyter notebook uk_crime_analysis.ipynb
   ```

Spark needs plenty of memory for 65M rows. On a laptop, give the driver at least 8 GB (for example `.config("spark.driver.memory", "8g")` on the SparkSession).

## Limitations and next steps

- The Liverpool vs rest of UK comparison adds up per-area rates, so the "rest of UK" bar is a sum over many more areas and is not a like-for-like comparison. The marker also noted this claim should be tested at city level. A fairer version would compare total incidents divided by total population for each city.
- The "firearm" charts use the police category **Possession of weapons**, which includes knives and other weapons, not only firearms.
- Correlation shows that drug and weapons crime rise together in the same areas; it does not prove that one causes the other.
- Next steps: city-level rates, maps of hotspots, and running the pipeline on a cloud Spark cluster.

## Author

**Avinash Saha** · [Portfolio](https://avinash-saha.vercel.app) · [LinkedIn](https://www.linkedin.com/in/avinash-saha-b28aa794) · [GitHub](https://github.com/AvinashSaha)
