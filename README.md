![Isometric warehouse dispatching a shipment. Wide World Importers, January 2013 to May 2016.](docs/showcase/warehouse.gif)

# Wide World Importers supply chain analytics

**Four mask sizes cause 85.65% of recorded line losses. Every sale of them lost $1 a unit.**

Our DEPI graduation project follows Microsoft's Wide World Importers sample from its source tables, through a SQL Server warehouse, to an eight-page Power BI report. Then it checks the report's numbers against the same source files.

**[Watch the report walkthrough](https://omarrez2.github.io/projects/meridian-supply-chain-intelligence/#power-bi)** · [Open the Power BI report](08_Power_BI/Supply%20Chain.pbix) · [Case study](https://omarrez2.github.io/projects/meridian-supply-chain-intelligence/) · [Presentation](09_Final_Presentation_and_Reports/Presentation/Wide%20World%20Importers%20-%20Supply%20Chain%20Analytics.pptx) · [Meridian web app](https://omarrez2.github.io/meridian-intelligence/)

![Executive Overview from the submitted Power BI report, with unit fill rate, stock value, and sales and fulfilment trends.](docs/dashboard/executive-overview.png)

## What the data shows

Across 41 months, Wide World Importers billed **$172.26M**, recorded **$85.73M** in line profit and picked **96.13%** of ordered units. The totals look healthy. The exceptions show where to act.

| Finding | What we suggest |
|---|---|
| Four mask sizes account for **$274,500 of $320,493.55** in gross line losses, or 85.65%. | Check the cost, discount and pack size of those four items before considering a price change across the catalogue. |
| **360,276 of 9,310,904** ordered units went unpicked. Ranking products by missing units and by missing value gives two different lists. | Give the warehouse a queue ranked by volume, and the commercial team a follow-up list ranked by value. |
| Two of seven suppliers, Fabrikam and Litware, hold **99.98%** of expected purchase value. | Review lead times and alternative sources for the items they supply. |

These are suggestions on sample data and have not been tested in a business. Purchasing figures measure expected order value. [SQL results](07_Testing_and_Validation/SQL_Defense_Evidence.md) · [Picking analysis](04_Exploratory_Data_Analysis/EDA/notebooks/WWI_Python_Defense_Showcase.ipynb)

## The project in numbers

| Part | What is there |
|---|---|
| Source | 16 exported tables covering 1 January 2013 to 31 May 2016 |
| Warehouse | 48 Bronze tables, 31 Silver tables and 18 Gold views in SQL Server |
| Semantic model | 6 fact tables, 9 dimensions and 1 bridge table, with 32 relationships |
| DAX | 71 measures: 57 for analysis and 14 for the interface |
| Report | 8 pages: main page, executive overview, services and access, on-time delivery, sourcing and suppliers, inventory and capital, margin and pricing, money and collection |
| Checks | 213 of 213 measure comparisons matched the release baseline, and 7 measures were recalculated separately from the source files |

[Power BI documentation](08_Power_BI/README.md) · [All DAX definitions](08_Power_BI/MEASURES.md) · [Test plan and results](07_Testing_and_Validation/TEST_PLAN_AND_RESULTS.md)

## How one invoice line reaches the report

![Warehouse lineage through Bronze, Silver and Gold to Power BI. CSV exports support independent Python checks, Meridian forecasts and decision scenarios.](docs/showcase/lineage.gif)

1. **Source data and SQL.** Order lines record demand, invoice lines record billing, and stock movements record inventory events. The team profiled the keys and joined each fact at its own grain. A Silver-to-Gold check reconciled all **228,265 invoice lines**, their billed value and their profit. [Data dictionary](00_Source_Data/CSV_Exports/Data_Dictionary.md) · [Read the SQL](02_Data_Understanding/sql/read_only/WWI_SQL_Defense_Showcase.sql)
2. **Python cleaning and EDA.** The 16 source CSVs give an independent comparison. Cleaning kept the lines that lost money and the missing operational values. Holdings differ from the movement-based balance for **227 items**, so opening balances need tracing before anyone changes a reorder quantity. [Cleaning notebook](03_Data_Cleaning/01_Full_Data_Cleaning.ipynb) · [EDA figures and tables](04_Exploratory_Data_Analysis/Presentation_Evidence/)
3. **ETL and warehouse.** In a separate test database, 14 candidate cleaning components reproduced all 31 Silver outputs. The submitted report uses Ahmed's restored warehouse. [Warehouse SQL](06_ETL_and_Data_Warehouse/sql/) · [ETL evidence](03_Data_Cleaning/candidate/README.md)
4. **Model, DAX and report.** A product can belong to several stock groups, so the model reaches items through a bridge table. All 42 Mugs items also belong to Novelty Items. Selecting both groups returns **91 distinct items** and **$34.88M billed**, the same as Novelty Items alone, so nothing is counted twice. [Power BI folder](08_Power_BI/)

<details>
<summary><strong>See the data model and the supplier page</strong></summary>

![Power BI Desktop model view captured in the approved final presentation.](docs/showcase/semantic-model.png)

![Sourcing and Suppliers report page showing purchasing value and supplier comparisons.](docs/dashboard/sourcing-and-suppliers.png)

</details>

## Who did what

This was a collaborative project, and I led it. I contributed the Python cleaning workflow and integrated the SQL Server warehouse with the Power BI report supplied by Ahmed Saleh Abdelzaher. I also brought the validation evidence and documentation together.

| Contributor | Contribution |
|---|---|
| **Omar Mahmoud Sobhy Rezk** | Team leader. Planning and handoffs, the Python cleaning workflow, integration of SQL, Python, warehouse and Power BI, validation evidence and documentation. |
| **Ahmed Saleh Abdelzaher** | Data engineering, ETL and data warehousing. Supplied the adopted warehouse and the Power BI report, and produced the original EDA figures. |
| **Sara Mostafa Abdelhafiz** | Power BI and DAX. Original assignment: profiling, quality rules, anomalies and reconciliation evidence. |
| **Abdelrahman Mohammed Fathy** | Data profiling and data quality. Original assignment: source mapping, fact grain, keys and SQL validation. |
| **Samir Magdy Yacoub** | Original assignment: KPI design, model measures and report interactions. |
| **Ola Abdelkader Mahmoud Mohamed** | Business analysis and documentation. Original assignment: stakeholder requirements, technical writing and business recommendations. |

"Original assignment" is what the [project plan](01_Project_Planning_and_Documentation/03_Team_Roles.pdf) gave each person, not a record of what was delivered. The team's shared repository is [nhahub/NHA-5-272](https://github.com/nhahub/NHA-5-272).

## Meridian is a separate application

[Meridian](https://omarrez2.github.io/meridian-intelligence/) is a website I designed and built on totals from the same CSV exports. It is not the Power BI report, and the team has not reviewed its own analysis. Its code is in [meridian-intelligence](https://github.com/OmarRez2/meridian-intelligence).

[![Meridian Observatory filtered to 2015 with monthly revenue and gross profit beside the segment breakdown.](docs/meridian/observatory.png)](https://omarrez2.github.io/meridian-intelligence/#/observatory)

<details>
<summary><strong>Forecasting: which simple baseline should a planner use?</strong></summary>

The Analytics Lab compares four revenue baselines on past months, after a 24-month warm-up. Across 17 one-month-ahead forecasts, the three-month moving average had the lowest average error, about **$277K**. Three months ahead, repeating the last value did best. [Open the Lab](https://omarrez2.github.io/meridian-intelligence/#/lab) · [Backtest results and code](04_Exploratory_Data_Analysis/Forecast_Backtest/README.md)

![Meridian Analytics Lab comparing historical revenue, the moving-average forecast and the competing baselines.](docs/meridian/lab.png)

</details>

<details>
<summary><strong>Simulation: what would a 5% price rise imply?</strong></summary>

If sales volume stayed the same, a 5% rise on every price would give **$94.34M** in gross profit. The simulator also shows how much volume could be lost before the rise stops paying. This is arithmetic, not a forecast. [Open the simulator](https://omarrez2.github.io/meridian-intelligence/#/simulator)

![Meridian Decision Simulator with a five-percent price lift selected and the scenario gross profit visible.](docs/meridian/simulator.png)

</details>

## Limits

- This is Microsoft sample data, not a real company.
- 2016 is a partial year, and stock is a single snapshot.
- A clean rebuild of the warehouse from the operational source has not been verified.
- Every report page was opened in a recorded review, but not every navigation button has a recorded test.
- Formal team approval of the findings is still pending.

## Explore the files

| Start here | What you can do |
|---|---|
| [Power BI report](08_Power_BI/Supply%20Chain.pbix) · [User manual](09_Final_Presentation_and_Reports/User_Manual/WWI_Power_BI_User_Manual.md) | Open the report offline in Power BI Desktop. The data is saved in the file. |
| [Development project (PBIP)](08_Power_BI/Supply%20Chain.pbip) · [Technical documentation](docs/TECHNICAL_DOCUMENTATION.md) | Read the report and model as text. Refreshing needs read access to the warehouse. |
| [SQL profiling](02_Data_Understanding/) · [Python cleaning](03_Data_Cleaning/) · [Validation](07_Testing_and_Validation/) | Follow the checks from source to report. |
| [Presentation](09_Final_Presentation_and_Reports/Presentation/) · [Infographic](09_Final_Presentation_and_Reports/Infographic/WWI_Supply_Chain_Analytics_Infographic.png) · [Planning and requirements](01_Project_Planning_and_Documentation/README.md) | Review the business case, the project design and the final deliverables. |

To repeat the comparison with the exported SQL results, run this from the repository root:

```sh
python -B 07_Testing_and_Validation/verify_defense_exports.py
```

[Microsoft sample licence](00_Source_Data/Microsoft-Sample-License.txt) · [Power BI custom visual credits](08_Power_BI/Custom-Visual-Notices.txt)

---

Repository by [Omar Rezk](https://omarrez2.github.io) · [LinkedIn](https://www.linkedin.com/in/omar-rezk-70868b211/) · [More projects](https://omarrez2.github.io/projects/)
