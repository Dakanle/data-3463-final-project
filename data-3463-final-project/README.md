# What Do Data Jobs Actually Ask For?

DATA 3463 Final Project: Multi-Source Data Acquisition · Ken Reyes & David Akanle

**Question:** Which technical skills are most frequently required in data analyst, data scientist and data engineer job postings in Canada (with a closer look at Calgary), and how do these requirements differ between roles?

Everyone "knows" analysts use SQL and engineers use the cloud. We want to test that against real postings and dig deeper: which skills **set each role apart**, how posted pay compares with the official wage benchmark, and whether Calgary looks different from other markets.

## Sources

| Modality | Source | What it adds |
|---|---|---|
| API | [TheirStack Jobs API](https://theirstack.com/) | Postings with full descriptions (skills), salary, location |
| Web scraping | [Job Bank wage reports](https://www.jobbank.gc.ca/wagereport/occupation/227147) | Wages by occupation, province and economic region (the benchmark) |
| Database / SQL | [Job Bank postings open data](https://open.canada.ca/data/en/dataset/ea639e28-c0fc-48bf-b5dd-b8899bd43072) loaded into SQLite | Months of postings with NOC code, salary, region, education and experience |
| RSS (beyond class) | [Jobicy feed](https://jobicy.com/jobs/feed) | Remote postings open to Canada, with descriptions (skills) |

Adzuna was tested first and rejected (see `docs/notes.md`). Its files are kept in `data/raw/adzuna/` for reference.

## The dataset

**One row = one job posting**, in `data/final/jobs_final.csv`. Every column is defined in `docs/data_dictionary.md`. The main column groups:

- **Who and where:** `role`, `seniority`, `noc`, `company`, `province`, `city`, `market` (Calgary / Rest of Alberta / Rest of Canada), `econ_region`, `remote`, `hybrid`
- **Skills:** 16 True/False flags (`skill_sql`, `skill_python`, `skill_power_bi`, `skill_spark`, ...). Blank, not False, when the source has no description (all Job Bank rows)
- **Pay:** `salary_annual_cad`, `jobbank_wage_low` / `jobbank_wage_median` / `jobbank_wage_high` (provincial benchmark), `jobbank_region_wage_median`, `wage_ratio` (posted salary ÷ provincial median)
- **Requirements (Job Bank only):** `education_min`, `experience_level`, `years_exp_min`
- **Provenance:** `posting_source` (TheirStack API, Job Bank open data or Jobicy RSS), `wage_source`, `text_source` (full text or no description)

## What we analyze

1. **Skills by role:** the share of postings in each role that mention each skill, using only postings with a description (API + RSS).
2. **Posted pay vs the benchmark:** each posting's salary divided by the Job Bank median for its role and province (API + web scraping).
3. **Calgary angle:** posted salaries in Calgary vs the rest of Alberta and the rest of Canada (database).

## Charts

1. `figures/skill_heatmap.png`: % of postings mentioning each skill, by role (API + RSS)
2. `figures/salary_vs_jobbank.png`: posted salary vs the Job Bank median (API + web scraping)
3. `figures/jobbank_salary_by_market.png`: posted salary in Calgary vs other markets (database)

## How to run

Run the notebooks in order from inside `notebooks/`. Each one reads the output of the notebook before it and writes the input for the next one.

| Notebook | Does | Reads → Writes |
|---|---|---|
| `01_acquire` | Downloads raw data | internet → `data/raw/` (and the SQLite database) |
| `02_clean` | Turns raw text into columns | `data/raw/`, `data/clean/` → `data/clean/` |
| `03_integrate` | Stacks sources, removes duplicates, joins wages | `data/clean/` → `data/final/` |
| `04_visualize` | Makes the charts | `data/final/` → `figures/` |

```
pip install requests pandas numpy matplotlib jupyter beautifulsoup4 python-dotenv
```

A TheirStack key (`THEIRSTACK_API_KEY`) goes in a `.env` file at the repo root, which is not on GitHub. It is only needed to pull new API data; saved responses are reused. The Job Bank CSVs, the SQLite database and the Jobicy XML are also not on GitHub. `01_acquire` rebuilds the Job Bank files when `refresh_jobbank = True` (several hundred MB, with 20 seconds between downloads). Jobicy snapshots only hold what was in the feed that day, so the saved `data/clean/jobicy_clean.csv` is the record of them.

## Folders

```
notebooks/   the four phase notebooks (plus 00_explore_data)
data/        raw/ → clean/ → final/
figures/     chart images for the report
docs/        report, notes and data dictionary
```

## Known limitations

- TheirStack's free plan gave 50 postings per role, all recent and mostly mid/senior level, so this is not a random sample.
- Job Bank open data has no descriptions or employer names, so it adds pay, location and requirements but no skills, and repeats across sources can't be fully checked.
- Jobicy covers remote jobs only and gives few postings for our three roles.
- Job Bank wages are by occupation code, and data engineer and data scientist share one code (21211), so they share a benchmark.
- Calgary has few postings, and a few large employers can dominate them.

## Licensing and credit

- Contains information licensed under the [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada).
- Remote job listings from [Jobicy](https://jobicy.com); each row links to the original posting.
- TheirStack data is used under its terms (see `docs/notes.md`).
