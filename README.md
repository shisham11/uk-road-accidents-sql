# UK Road Accident Analysis with SQL

Querying 461,352 UK road accidents (2017 to 2020) in a SQLite database with Python, joining accidents, vehicles, casualties and local areas, and checking every answer.

**Tools:** SQL (SQLite), Python, pandas
**Context:** MSc Artificial Intelligence and Data Science, University of Hull (Big Data and Data Mining module, 2026)

## The database

| Table | Rows |
|---|---|
| accident | 461,352 |
| vehicle | 849,091 |
| casualty | 600,332 |
| lsoa (local areas) | 34,378 |

`casualty` and `vehicle` both link to `accident` through `accident_index`. The notebook reads primary and foreign keys straight from the schema to build the ER diagram.

## Questions answered

1. **Oldest driver or rider among casualties:** 101 years old.
2. **Vans (goods vehicles 3.5 t and under) involved in accidents:** 47,458, checked against year-by-year totals.
3. **Every accident in a Kingston upon Hull local area**, with driver sex, casualty sex, speed limit and vehicle age: a four-table join returning 3,310 rows.

## How the answers were checked

- Confirmed every Hull match carries Hull City Council's and Humberside Police's codes.
- Used `LIKE 'Kingston upon Hull%'` rather than `'%Hull%'`, which would also match Solihull.
- Showed how many extra, wrong rows appear if the casualty is not matched to its own vehicle (`vehicle_reference`).
- Found accidents the area join can't see, because the area table uses 2001 boundaries and some accidents use 2011 codes.
- Opened the database read-only so the demonstration can't change data, and showed that SQLite only enforces foreign keys when asked.

## How to run

```bash
pip install pandas jupyter
jupyter notebook road_accidents_sql.ipynb
```

The database (`accident_data_v1.0.0_2023.db`, about 212 MB) is too large for GitHub. It is built from the Department for Transport's public [road safety statistics (STATS19)](https://www.gov.uk/government/collections/road-safety-statistics). Place it next to the notebook to re-run it.

## Author

Shisham Bhattarai, MSc AI and Data Science, University of Hull
