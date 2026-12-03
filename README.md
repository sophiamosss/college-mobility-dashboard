# College Mobility Dashboard

An interactive dashboard exploring how students' family income relates to their future income and economic mobility across US colleges.

**View the dashboard:** https://sophiamosss.github.io/college-mobility-dashboard/

## Pages

- **Overview of Data:** the dataset and what each variable means
- **Income and Mobility Across US Colleges:** low-income access vs. upward mobility (hexbin plot)
- **Access and Success Across the US:** state-by-state averages (map and table)
- **Access and Mobility Across College Types:** drill-down treemap by college type and level
- **Income Distribution Across Colleges:** mobility by selectivity tier, plus the top 10 colleges

## Data

Mobility Report Cards: *Income Segregation and Intergenerational Mobility Across Colleges in the United States* (Chetty, Friedman, Saez, Turner, Yagan), from Opportunity Insights: `mrc_table1.csv` and `mrc_table2.csv`.

## Rebuilding

The dashboard is built with [Quarto](https://quarto.org) and Python (pandas, numpy, plotly):

```bash
quarto render project.qmd
cp project.html index.html
```
