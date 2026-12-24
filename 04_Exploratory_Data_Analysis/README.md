# Exploratory data analysis

Ahmed Saleh Abdelzaher's exploration of the Wide World Importers data, the figures used in our presentation, and a test of revenue forecasts.

**Start with the [picking showcase](EDA/notebooks/WWI_Python_Defense_Showcase.ipynb).** It reads the CSV exports in this repository and keeps its results on the page.

## The question behind each notebook

| Notebook | Question |
|---|---|
| [01 Demand and seasonality](EDA/notebooks/01_demand_and_seasonality.ipynb) | When does demand arrive, and how much of it is still open when the data ends? |
| [02 Service level](EDA/notebooks/02_service_level.ipynb) | Do customers get what they ordered, when it was promised? |
| [03 Stock position](EDA/notebooks/03_stock_position.ipynb) | What is in the warehouse on the last day, and can the reorder limits be trusted? |
| [04 Movement and coverage](EDA/notebooks/04_movement_and_coverage.ipynb) | How fast does stock move, and how long will the current stock last? |
| [05 Replenishment and suppliers](EDA/notebooks/05_replenishment_and_suppliers.ipynb) | Who supplies the business, and do late or missing supplies explain the unpicked units? |
| [06 Customers and concentration](EDA/notebooks/06_customers_and_concentration.ipynb) | Who pays the bills, and do a few accounts carry the revenue? |
| [07 Relationships and findings](EDA/notebooks/07_relationships_and_findings.ipynb) | Are the keys good enough to join these tables, and what do they say together? |

These seven notebooks are kept for reference. Their saved results were cleared, and they need a test database that is not part of this repository, so they cannot run as they are.

## Folders

| Folder | What it holds |
|---|---|
| [EDA](EDA/) | The notebooks, and `eda_common.py` with the definitions they share |
| [Presentation_Evidence](Presentation_Evidence/) | Ahmed's figures from the presentation, and three of the tables behind them |
| [Forecast_Backtest](Forecast_Backtest/) | The revenue forecast test from the Meridian web app, with its input data |

[Back to the project](../README.md)
