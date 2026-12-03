<p align="right"><b>English</b> · <a href="README.pt-BR.md">Português</a></p>

# Prioritizing Humanitarian Aid by Country Profiles

**Data mining** project for the Data Mining course · Data Science & AI · PUC-SP (Sep–Oct 2026).

We grouped the **167 countries** in the dataset into **four need profiles** based on four indicators: child mortality, income per capita, inflation and extreme poverty. The recommendation is to focus the fund on **Profile 1**. Within it, a need index ranks the countries.

![Project documentation](imagens/mineracao-documentacao.png)

## Results

| Profile | Countries | Child mortality | Income (US$) | Inflation (%) | Extreme poverty (%) |
|---|---:|---:|---:|---:|---:|
| 1 – Critical priority | 48 | 88.75 | 1,860 | 9.09 | 55.45 |
| 2 – Moderate vulnerability | 48 | 20.5 | 9,410 | 4.34 | 32.35 |
| 3 – Upper-middle income with instability | 25 | 16.6 | 18,000 | 15.6 | 25 |
| 4 – Low need | 46 | 4.5 | 33,200 | 1.1 | 8.15 |

*Medians by profile.*

![Countries by profile: child mortality and inflation versus income](imagens/perfis-paises.png)

*Each dot is a country, colored by profile. Profile 1 (red) combines low income with high child mortality.*

**Top 10 in Profile 1 by need index:** Congo, Nigeria, Sierra Leone, Burundi, Angola, Guinea, Haiti, Mauritania, Malawi and Timor-Leste.

## Data and quality

- Dataset with 167 countries and 17 numeric variables.
- 11 cells with sentinel codes (99999 or 100000) and 9 with impossible values were converted to missing (35 empty cells in total).
- Plausible extreme values were kept, since they reflect real situations.

## Why these indicators

They cover distinct dimensions of need: health, economic capacity, price stability and material deprivation. Child mortality represents the social block, income summarizes the economic one, and inflation is the least redundant variable, which helps identify middle-income countries in a price crisis.

**Limitation:** mortality, income and poverty are highly correlated (0.87 to 0.94 in absolute value). In robustness tests, swapping the fourth indicator, the cluster structure held.

## Structure

```
dados/       dataset used
notebooks/   analysis and clustering
docs/        full documentation
imagens/     README images
```

## Tools

Python · Pandas · Data analysis

## Team

João Pedro Coelho, Kaique Munhoz and Théo Seraphim · Advisor: Giovani Vieira
