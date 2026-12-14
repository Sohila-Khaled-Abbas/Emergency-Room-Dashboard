<div align="center">

# Emergency Room Analytics Dashboard

**A Power BI case study exploring emergency department activity, patient experience, and visit patterns.**

![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Report-F2C811?style=for-the-badge&logo=powerbi&logoColor=111111)
![CSV](https://img.shields.io/badge/Data-CSV-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![License](https://img.shields.io/github/license/Sohila-Khaled-Abbas/Emergency-Room-Dashboard?style=for-the-badge)

[Power BI file](src/Emergency-Room-Dashboard.pbix) · [Source data](src/Hospital-ER.csv) · [Repository](https://github.com/Sohila-Khaled-Abbas/Emergency-Room-Dashboard)

</div>

---

## Project overview

This portfolio project uses an emergency-room visit dataset to explore operational and patient-experience questions in a Power BI report. It brings together headline indicators, visit trends, demographic breakdowns, and interactive report navigation.

The report is intended for analytical exploration and dashboard-design practice. It is **not** a clinical decision-support system, and its charts should not be used to make patient-care decisions.

## Questions explored

- How do emergency-room visits change across days and time periods?
- How are visits distributed across patient demographic groups?
- What patterns appear in the available patient-satisfaction measures?
- How can users navigate from summary indicators to more detailed views?

## Report features

| Area | Analytical focus |
| --- | --- |
| Patient experience | Satisfaction measures available in the source data |
| Visit patterns | Volume and distribution over time |
| Demographics | Patient segments and visit composition |
| Interactivity | Slicers, drill-through navigation, and tooltips |
| Measures | DAX calculations for report KPIs and comparisons |

## Repository contents

| Path | Description |
| --- | --- |
| src/Emergency-Room-Dashboard.pbix | Editable Power BI report |
| src/Hospital-ER.csv | Dataset used by the report |
| images/ | Dashboard preview assets |
| docs/ | Supporting project documentation |
| LICENSE | Project license |

## Open the report

1. Clone or download this repository.
2. Open the Power BI file in Power BI Desktop.
3. When prompted, point the data source to the included Hospital-ER.csv file.
4. Refresh the model, then explore the report pages and filters.

## Tools and techniques

- **Power BI** for report design and interactive exploration.
- **DAX** for measures and report calculations.
- **Data visualization** for operational trends and patient-experience indicators.

## Interpretation notes

This repository documents a dashboard built from the included dataset. It does not establish that a real hospital achieved an improvement in satisfaction or waiting times. Any KPI values shown in the report are descriptive results for the dataset and should not be interpreted as causal outcomes.

## License

See the LICENSE file for the terms that apply to this repository.
