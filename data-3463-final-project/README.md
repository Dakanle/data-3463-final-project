# What Do Data Jobs Actually Ask For?

DATA 3463 Final Project: Multi-Source Data Acquisition · Ken Reyes & David

**Question:** Which technical skills are most frequently required in data analyst, data scientist and data engineer job postings in Canada (with a closer look at Calgary), and how do these requirements differ between roles?

## Sources

| Modality | Source | What it adds |
|---|---|---|
| API | [TheirStack Jobs API](https://theirstack.com/) | Postings with full descriptions (skills), salary, location |
| Web scraping | [Job Bank wage reports](https://www.jobbank.gc.ca/wagereport/occupation/227147) | Wages by occupation, province and economic region (the benchmark) |
| Database / SQL | [Job Bank postings open data](https://open.canada.ca/data/en/dataset/ea639e28-c0fc-48bf-b5dd-b8899bd43072) loaded into SQLite | Months of postings with NOC code, salary, region, education and experience |
| RSS (beyond class) | [Jobicy feed](https://jobicy.com/jobs/feed) | Remote postings open to Canada, with descriptions (skills) |

Adzuna was tested first and rejected (see `docs/notes.md`).

## The dataset

**One row = one job posting**, in `data/final/jobs_final.csv`. Columns are defined in `docs/data_dictionary.md`. Job Bank rows have no description, so their skill columns are blank.

## Charts

1. `figures/skill_heatmap.png`: % of postings mentioning each skill, by role (API + RSS)
2. `figures/salary_vs_jobbank.png`: posted salary vs the Job Bank median (API + web scraping)
3. `figures/jobbank_salary_by_market.png`: posted salary in Calgary vs other markets (database)

## How to run

Run the notebooks in order from inside `notebooks/`.

| Notebook | Does | Reads → Writes |
|---|---|---|
| `01_acquire` | Downloads raw data | internet → `data/raw/` (and the SQLite database) |
| `02_clean` | Turns raw text into columns | `data/raw/`, `data/clean/` → `data/clean/` |
| `03_integrate` | Stacks sources, removes duplicates, joins wages | `data/clean/` → `data/final/` |
| `04_visualize` | Makes the charts | `data/final/` → `figures/` |

```
pip install requests pandas matplotlib jupyter beautifulsoup4 python-dotenv
```

A TheirStack key (`THEIRSTACK_API_KEY`) goes in a `.env` file, which is not on GitHub. It is only needed to pull new API data. The Job Bank CSVs, the SQLite database and the Jobicy XML are also not on GitHub. `01_acquire` rebuilds the Job Bank files when `refresh_jobbank = True`. Jobicy snapshots only hold what was in the feed that day, so the saved `jobicy_clean.csv` is the record of them.

## Licensing and credit

- Contains information licensed under the [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada).
- Remote job listings from [Jobicy](https://jobicy.com); each row links to the original posting.
- TheirStack data is used under its terms (see `docs/notes.md`).
