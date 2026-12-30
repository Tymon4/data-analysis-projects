# Real wages in Argentina

This project focuses on the exploration of a statistical indicator called the real wage index, which is calculated from two different measurements: the nominal wage index and the consumer price index. The real wage measures the actual purchasing power that workers have from their earnings.

For a given period, a real wage index can be constructed by dividing the nominal wage index by the consumer price index and multiplying by 100:

$$
\text{real wage index} = \left(\frac{\text{nominal wage index}}{\text{consumer price index}}\right) \times 100
$$

Both indexes must use the same base period (here: December 2016 = 100).

## Consumer price index

The consumer price index is a metric that tracks the total price of a ‘shopping basket’ of goods and services commonly purchased by households, such as food, beverages, utilities, rent, healthcare, education, and financial services. An increase in the CPI represents an increase in the overall prices in the economy.

Dataset - indec_cpi_raw

## The nominal wage 

The nominal wage⁠ can be defined as the actual amount of money per unit of time such as per hour or per year, in a given currency, received in payment for work.

Dataset - indec_wages_raw

## Inflation and wages

What is the real-life use of the real wage?

When we look at wage growth or inflation alone, the picture can easily be skewed. For example, a government may announce that wages grew by 200%, but if inflation over the same period was 250%, wages did not keep up with prices. In reality, workers lost about 14% of their purchasing power:

$$
\frac{1 + 2.00}{1 + 2.50} - 1 \approx -14\%
$$

That's why real wages help us understand the true purchasing power of the average worker – whether it got better, worse, or stayed the same.

 ## Data

Both datasets come from INDEC (*Instituto Nacional de Estadística y Censos*), Argentina's national statistics institute.

| Dataset | File | Period | Original base |
|---------|------|--------|---------------|
| Consumer Price Index (*Índice de precios al consumidor*) | `indec_cpi_raw.csv` | Dec 2016 – Aug 2026 | Dec 2016 = 100 |
| Wage Index (*Índice de salarios*) | `indec_wages_raw.csv` | Oct 2015 – Jul 2026 | Oct 2016 = 100 |

- **CPI:** only the general index (*Nivel general*) for the national region (*Nacional*) is used.
- **Wages:** the main series is `[IS_total_registrado / IS_indice_total]`.
- **Analysis period:** December 2016 – July 2026, the period covered by both datasets.

The analysis starts in December 2016 because this is when INDEC's current national CPI series begins. Official inflation figures from roughly 2007–2015 are widely considered unreliable and were formally censured by the IMF in 2013, so earlier years are not included.

## Methodology

1. Loaded both raw files (semicolon separator, decimal comma, latin-1 encoding).
2. Filtered the CPI data to the national general index.
3. Converted the period column (e.g. `201612`) to dates and merged both datasets by month.
4. Rebased both indices to a common base period (December 2016 = 100).
5. Calculated the real wage index:
   `real wage index = (nominal wage index / CPI) × 100`
6. Visualized the real wage index over time and marked key economic events.

## Limitations

- The analysis covers only December 2016 onwards, so it does not show long-term trends or earlier crises (e.g. 2001–2002).
- The wage index tracks wage rates, not total income. It excludes changes in hours worked, bonuses and employment levels, so it does not capture job losses or changes in working time.
- Data for the informal (unregistered) sector is published with a delay, so the most recent months may be missing or provisional.
- The national CPI is an average for the whole country and may not reflect price changes experienced by specific regions or households.
- The most recent data points may be revised by INDEC in later releases.

## Tools
Python (pandas, numpy, matplotlib), Jupyter Notebook

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

## Sources

**Definitions**
- [CORE Econ – The Economy: Prices and wages](https://books.core-econ.org/the-economy/macroeconomics/01-supply-side-macroeconomy-04-prices-wages.html)

**Datasets** (downloaded October 2026)
- [INDEC – Consumer Price Index (Índice de precios al consumidor)](https://www.indec.gob.ar/indec/web/Nivel4-Tema-3-5-31) – `indec_cpi_raw.csv`
- [INDEC – Wage Index (Índice de salarios)](https://www.indec.gob.ar/indec/web/Nivel4-Tema-4-31-61) – `indec_wages_raw.csv`

