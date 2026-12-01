# Notes

## API - TheirStack Jobs API

Pulled on Nov 22, 2026 using a free TheirStack account (200 API credits, used about 155).

Endpoint: POST https://api.theirstack.com/v1/jobs/search
The key is stored in .env (not on GitHub) and sent as a Bearer token.

Search filters: jobs in Canada (country code CA), posted in the last 90 days, job title matching "data analyst", "data engineer" or "data scientist".

How it works: first a small test request (data analyst, 5 postings) to check the key and see what fields a posting has. Then a loop over the 3 roles, 2 pages each. The free plan only allows 25 results per request, so each role is page 0 + page 1 = 50 postings. Every response is saved unchanged as JSON in data/raw/theirstack/, one file per role and page, and each request prints a log line with the time and status.

Result: 7 files, 155 rows, 149 unique postings (6 duplicates, mostly the test postings showing up again in the data analyst pull). Posted between Nov 17 and Nov 22, 2026.

Problems / limitations:
- Only 50 postings per role because of the free plan, and they're the newest ones (TheirStack returns the most recent first), so all are from the last week even though we asked for 90 days. Not a random sample.
- Title search is loose, so some postings aren't really data jobs (for example "Business Analyst Co-op, Data Governance"). These get filtered in cleaning.
- Only 45 of 149 postings list a salary, and only 2 are tagged junior (93 mid level, 53 senior).
- 147 of 149 have coordinates, but 21 of those are a placeholder point TheirStack uses for postings that only say "Canada" (60.11, -113.64, middle of Canada). We blank those in cleaning, so 101 of the 123 cleaned postings have a real location.
- TheirStack terms (https://theirstack.com/en/docs/legal/terms-and-conditions, read Nov 22, 2026): nothing specific about academic or student use. They allow reposting and publicly showing job postings, and say aggregated stats or models made from the data belong to the user, as long as the original dataset can't be rebuilt from them. Not allowed: handing someone a whole dataset or using the data to compete with TheirStack. Our counts and charts are aggregated, and the 149 postings are a tiny sample, so our use fits. TheirStack keeps a database right over its datasets.
- Adzuna was tested first (Oct 2026) and rejected: descriptions cut at 500 characters, lots of non-data titles, and its terms restrict academic use. Those files are kept in data/raw/adzuna/ for reference.


## Web scraping - Job Bank wages

Scraped on Nov 21, 2026 from Job Bank's wage reports. The wages themselves come from Statistics Canada's Labour Force Survey (2024-2025).

Pages we used:
- data analyst -> data warehouse analyst, NOC 21223: https://www.jobbank.gc.ca/wagereport/occupation/17880
- data engineer -> data engineer, NOC 21211: https://www.jobbank.gc.ca/wagereport/occupation/24510
- data scientist -> data scientist, NOC 21211: https://www.jobbank.gc.ca/wagereport/occupation/227147

robots.txt doesn't block anything, it just says Crawl-delay: 5, so we waited 5 seconds between pages. Only 3 requests total. Screenshot is in docs/jobbank_robots_2026-11-22.png.

How it works: requests.get() each page and save the raw HTML to data/raw/wages_html/. Then BeautifulSoup grabs the region and province rows from the wage table (tr.wage-region and tr.wage-province) and pulls the low, median and high wage from each row. Saved to data/clean/jobbank_wages_by_region.csv, 255 rows (72 regions + 13 provinces/territories, for each of the 3 roles). Wages are per hour.

Problems / limitations:
- Job Bank gives wages by NOC, not by job title. Data engineer and data scientist are both 21211, so they have the same wages.
  
- 136 of the 255 rows have no wage. The site just shows N/A because there isn't enough data for that job in smaller regions. Regions with a median wage: analyst 39 of 72, engineer 26 of 72, scientist 26 of 72.

- No province wage for YT, NT, NU or PE. When a region is N/A we'll use the province wage instead.

- 
- The wages are from 2024-2025 but our API job postings are from Oct 2026.

## Cleaning (02_clean) - TheirStack postings and Job Bank wages

Postings: 149 -> 137 after removing 12 titles that matched "data" but aren't data jobs (data centre electrical/mechanical engineers, security engineers, QA testers, an EDI analyst) -> 124 after removing repeat postings (same title at the same company) -> 123 after removing one posting located only in New York. Final: 42 analyst, 35 engineer, 46 scientist.
- Province filled in from the location text when TheirStack gave "00". 19 postings have no province (they just say "Canada" or nothing).
- 21 placeholder coordinates blanked, 101 postings have a real location.
- 38 of 123 have a salary. Salary = middle of the posted range, per year. 12 were in USD, converted at 1.40. 11 had no currency, assumed CAD.
- Seniority: 76 mid, 45 senior, 2 junior. Our results describe mid/senior jobs, not entry level.
- 16 skill columns from a keyword search of the description. Keyword matching can miss skills written differently or count words used in another sense (e.g. "ML").
- Kept "Online Data Analyst - Canada (French Language)" in the data analyst group.

Wages: hourly wages converted to yearly using 1,950 hours (37.5 h x 52 weeks). Province rows kept so they can be used when a region is N/A.

Column definitions are in docs/data_dictionary.md.

## Charts (04_visualize)

### Chart 1 - Skills by role heatmap (figures/skill_heatmap.png)

Shows the % of postings for each role that mention each of the 16 skills. Uses the 123 cleaned postings (42 analyst, 35 engineer, 46 scientist).

What it shows:
- SQL is asked for in all three roles (70-83%), so it's the base skill for any data job.
- Analysts stand out for reporting tools: Power BI (52%), Tableau (29%) and Excel (26%). Engineers and scientists rarely mention these.
- Engineers stand out for cloud and big data tools: Python (91%), Spark (60%), Azure (60%), Databricks (57%) and AWS (43%).
- Scientists stand out for statistics (76%) and machine learning (57%), and Python is almost always there (89%).
- Python is in about 90% of engineer and scientist postings but only 60% of analyst postings.

So the roles share SQL, but each one has its own set of tools on top of it.

Limits:
- Skills come from a keyword search of the description, so a skill written another way can be missed.
- Only 35-46 postings per role, and almost all are mid or senior level.

### Chart 2 - Posted salary vs Job Bank median (figures/salary_vs_jobbank.png)

Each dot is one posting. Its height is the posted salary divided by the Job Bank median wage for that role in that province. 1.0 means the posting pays the same as the typical wage. This chart needs both sources: the salary comes from the API and the median comes from the scraped wage pages.

What it shows:
- Most postings pay more than the Job Bank median. Only 5 of 34 are at or below it.
- The typical posting pays about 1.3-1.4 times the median (analyst 1.42, engineer 1.33, scientist 1.40).
- A few postings pay 2-3 times the median, mostly engineer and scientist jobs.

Why the gap is probably this big:
- Our postings are mostly mid and senior jobs. The Job Bank median includes everyone in the job, juniors too.
- The Job Bank wages are from 2024-2025 and the postings are from Nov 2026.
- Engineer and scientist share one wage table (NOC 21211), so their medians are the same.

Limits:
- Only 34 postings have both a salary and a provincial wage (10-13 per role), so this is a small sample.
- 12 salaries were in USD and converted at an approximate rate of 1.40.


## Database / SQL - Job Bank open data

Source: "Job Postings Advertised on Canada's National Job Bank Website", Open Government portal, one CSV per month.
https://open.canada.ca/data/en/dataset/ea639e28-c0fc-48bf-b5dd-b8899bd43072

Pulled on Nov 30, 2026. Months used: May 2026 to Oct 2026 (6 monthly files, 44-52 MB each).

How it works (01_acquire, section 3):
1. The portal's catalogue API (CKAN package_show) lists the monthly files. We keep the 6 newest English CSVs. If the API fails, the notebook uses links copied from the dataset page on Nov 29, 2026.
2. Each CSV is downloaded unchanged to data/raw/jobbank/, with 20 seconds between requests.
3. The CSVs are loaded into SQLite (data/clean/jobbank.sqlite, table `postings`, 20 of the file's columns, indexed on NOC and province). The notebook detects each file's encoding and separator and matches columns by header name.
4. SQL queries check row counts per month, then pull rows whose title looks like a data job, keeping one copy of each posting ID (ROW_NUMBER). Saved to data/clean/jobbank_postings.csv.

Raw CSVs and the database are not on GitHub because of their size. To rebuild, run section 3 with refresh_jobbank = True.

Cleaning (02_clean, section 3): role from the job title (same three roles and non-data exclusions as the API postings), repeats removed (same title, city, province, date and pay), salary converted to yearly CAD (midpoint; hourly x 1,950; values outside $25,000-$500,000 blanked), one recruiter's bulk batch removed (26 postings in Brossard, QC, Sept 28 - Oct 31, all at exactly $60,000 whatever the title or level, mostly IT roles like SOC or identity and access analyst, not data jobs; spotted on Dec 1 because it made the Quebec analyst median look like $60k), seniority from the title, minimum years from the experience text.

Integration (03_integrate, section 3): SQL left joins to the scraped wages, by role + province and by role + economic region.

Fix made on Nov 30, 2026: the Job Bank files name the region column "Economic  Region" (two spaces), so the loader first found no region at all. The header matching now collapses repeated spaces.

Results:
- Rows loaded into SQLite: 322,348. Data job rows pulled: 504. After cleaning: 348 (145 analyst, 123 engineer, 80 scientist). 504 -> 380 after the role rules, -> 374 after removing repeats, -> 348 after removing the Brossard batch.
- With salary: 332 (95%). Got a provincial wage: all. (Regional-wage count: rerun 03_integrate to update; it was 340 of 374 before the batch was removed.)

Problems / limitations:
- No job descriptions, so no skill flags (the skill columns are blank, not False).
- No employer names or posting links, so we can't tell whether a Job Bank posting is also in the API data.
- NOC codes don't map one-to-one to our titles.
- The remote and hybrid columns are left blank (we did not use the file's telework column).
- Licence: Open Government Licence - Canada. Required credit: "Contains information licensed under the Open Government Licence - Canada."


## Technique beyond class - Jobicy RSS feed

Source: https://jobicy.com/jobs/feed. Rules: https://jobicy.com/jobs-rss-feed and https://github.com/Jobicy/remote-jobs-api (read Nov 29, 2026).

Snapshots taken on: Nov 30, 2026 (one day).

How it works (01_acquire, section 4): four filtered feed requests (geo=canada, alone and with tag = data analyst / data engineer / data scientist), 5 seconds apart, at most once a day. Each XML response is saved unchanged in data/raw/jobicy/ with the date in its name.

Cleaning (02_clean, section 4): parse each <item> with xml.etree, strip HTML from the description with BeautifulSoup, remove repeats by link, keep postings open to Canada with a data analyst / engineer / scientist title, then apply the same 16 skill keyword rules as the API postings.

Results: 472 items in 4 files -> 359 unique postings -> 16 kept (2 analyst, 7 engineer, 7 scientist). 0 removed in 03_integrate as already in the API data.

Terms: the feed rules allow using listings if Jobicy stays credited as the source and the link to each posting is kept, with automated pulls no more than once an hour. Jobicy's general Terms of Service (updated Sep 2026) are stricter about copying and storing site material, so we rely only on the official feed, do not put the raw XML on GitHub, and do not include descriptions in the dataset.

Problems / limitations:
- Remote jobs only, and only what is in the feed on the days we pulled it.
- Few postings match our three roles.
- No province, so no wage comparison. Salary is not extracted from the feed.


## Charts - Chart 3 (figures/jobbank_salary_by_market.png)

Posted yearly salary of Job Bank postings, by role, for Calgary, the rest of Alberta and the rest of Canada. Each dot is one posting; the line is the median (groups of 5 or more).

What it shows:
- Data analyst: Calgary median $88k (6 postings), rest of Alberta $93k (8), rest of Canada $80k (154).
- Data engineer: Calgary has only 2 postings (about $91k and $104k), too few for a median. Rest of Alberta and rest of Canada both $120k (9 and 107).
- Data scientist: no Calgary postings. Rest of Alberta and rest of Canada both $97k (6 and 75).
- Calgary has only 8 Job Bank data postings in 6 months, so we can't say Calgary pays more or less. Alberta analyst postings sit a little above the rest of Canada, but the groups are small.

Note: chart 1 now includes the Jobicy postings as well as the API postings. Chart 2 still uses API postings only.
