# Global vs National Redistribution: Who Would Gain?

This project asks a simple hypothetical question: if all income or wealth were shared equally, would the typical person in each country gain or lose? It compares two scenarios: equal sharing within each country, and equal sharing across the whole world.

If everything were divided equally, each person would receive the **mean**. The typical person currently has the **median**. Dividing one by the other shows how much the typical person's position would change:

$$
\text{national ratio} = \frac{\text{national mean}}{\text{national median}}
\qquad
\text{global ratio} = \frac{\text{global mean}}{\text{national median}}
$$

- **Ratio above 1:** the typical person would gain (e.g. 2 = they would have twice as much).
- **Ratio below 1:** the typical person would lose.

## Mean and median

The mean is the total divided by the number of people, so it is pulled up by the richest. The median is the middle value: half of people have less and half have more. The larger the gap between them, the more unequal the distribution.

## Income and wealth

- **Income** is what a person receives (or consumes) over a year.
- **Wealth** is everything a person owns minus their debts, at a given moment.

## Data

| Dataset | Source | Coverage | Unit |
|---------|--------|----------|------|
| Mean and median wealth | UBS Global Wealth Databook 2023, via Wikipedia | 164 countries, 2022 | US dollars per adult |
| Mean and median income or consumption | World Bank, via Our World in Data | Latest available year per country | International dollars (2021 prices, PPP) per person per year |

Both datasets are downloaded directly in the notebook, so no data files are stored in this folder.

## Methodology

1. Loaded the wealth table from Wikipedia and the income data from Our World in Data.
2. Added ISO3 country codes to the wealth data.
3. Kept the most recent available year for each country in the income data.
4. Calculated the global mean, weighted by population (adults for wealth, total population for income).
5. Calculated the national and global ratios for each country.
6. Visualized the results on world maps.

## How to read the maps

The number on each country is the ratio: above 1 the typical person would gain, below 1 they would lose. The colour shows the country's current median (darker = richer). Countries without a number have no data.

## Key findings (wealth)

- **Global sharing:** the typical adult would gain in 141 of 164 countries. The global mean is about $87,700 per adult.
- **Biggest gain:** Haiti, where the global mean is about 424 times the median.
- **Biggest loss:** Iceland, where the typical adult would keep only about 21% of their current wealth.
- **National sharing:** the typical adult would gain in every country, from about 1.2 times in Iceland to 6.7 times in the Bahamas.

**Sharing across the whole world**

![Global Mean Wealth Relative to Each Country's Median](images/wealth_global.png)

**Sharing within each country**

![National Wealth Inequality: Mean-to-Median Ratio by Country](images/wealth_national.png)

## Key findings (income)

- **Global sharing:** the typical person would gain in 124 of 171 countries. The global mean is about $7,480 per person per year.
- **Biggest gain:** the Democratic Republic of Congo, where the global mean is about 15.6 times the median.
- **Biggest loss:** Luxembourg, where the typical person would keep only about 23% of their current income.
- **National sharing:** the typical person would gain in every country, from about 1.04 times in Slovakia to 2.05 times in Haiti.

**Sharing across the whole world**

![Global Mean Income Relative to Each Country's Median](images/income_global.png)

**Sharing within each country**

![National Income Inequality: Mean-to-Median Ratio by Country](images/income_national.png)

Wealth is distributed much more unequally than income, so the potential gains from sharing it are larger.

## Limitations

- This is a purely arithmetic exercise. It ignores how redistribution would affect work, investment, prices and growth.
- Income data comes from different years, so countries are not perfectly comparable.
- Some countries measure income and others consumption, which is usually more equally distributed.
- Population data is missing for 2024 onwards, so the latest known population of each country is used as the weight in the global mean income.
- Wealth is converted at market exchange rates and income at PPP, so the two should not be compared directly.
- Wealth data is partly estimated, especially for poorer countries.

## Tools
Python (pandas, requests, plotly, country_converter), Jupyter Notebook

## How to Run
```bash
pip install pandas requests lxml plotly country_converter nbformat notebook
jupyter notebook analysis.ipynb
```

## Sources

- [Wikipedia – List of countries by wealth per adult](https://en.wikipedia.org/wiki/List_of_countries_by_wealth_per_adult) (UBS Global Wealth Databook 2023)
- [Our World in Data – Incomes across the distribution](https://ourworldindata.org/grapher/incomes-across-distribution-wb) (World Bank Poverty and Inequality Platform)
