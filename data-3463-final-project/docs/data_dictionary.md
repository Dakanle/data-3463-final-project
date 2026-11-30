# Data dictionary (Ken's sources)

## postings_clean.csv (data/clean/)

One row = one job posting from the TheirStack API. 123 rows. Made in 02_clean, section 1.

- id (integer): TheirStack's id for the posting
- role (text): data analyst, data engineer or data scientist. The job title we searched for, after removing non-data titles
- noc (text): NOC code for the role. Analyst 21223, engineer 21211, scientist 21211. Used to join to the wages
- job_title (text): title as posted
- company (text): employer name
- seniority (text): junior, mid or senior. From TheirStack's label, staff counted as senior
- location (text): location as posted
- province (text): 2-letter province code. Blank if the posting only says "Canada" or nothing
- latitude, longitude (decimal): job location. Blank when TheirStack only gave its placeholder point for "Canada" (60.11, -113.64)
- remote (True/False): remote job. TheirStack flag, or {{REMOTE}} in the location
- hybrid (True/False): hybrid job, TheirStack flag
- date_posted (date): date the job was posted, YYYY-MM-DD
- salary_annual_cad (decimal): yearly salary in CAD. Middle of the posted range, USD converted at 1.40. Blank if no salary was posted
- salary_currency (text): currency the salary was posted in, CAD or USD. A blank currency was assumed to be CAD
- skill_sql, skill_python, skill_r, skill_excel, skill_power_bi, skill_tableau, skill_spark, skill_airflow, skill_dbt, skill_aws, skill_azure, skill_gcp, skill_snowflake, skill_databricks, skill_machine_learning, skill_statistics (True/False): True if the job description mentions that skill. Keyword search, not case sensitive
- url (text): link to the posting

## wages_clean.csv (data/clean/)

One row = wages for one role in one region or province, from the scraped Job Bank wage pages. 255 rows. Made in 02_clean, section 2.

- role (text): data analyst, data engineer or data scientist
- noc (text): NOC code of the wage page, 21223 or 21211
- level (text): region (economic region) or province
- province (text): 2-letter province code
- region (text): economic region name, or the province name for province rows
- wage_low, wage_median, wage_high (decimal): hourly wage in CAD from Job Bank (StatCan Labour Force Survey, 2024-2025). Blank where Job Bank shows N/A
- wage_low_annual, wage_median_annual, wage_high_annual (decimal): hourly wage x 1,950 hours (37.5 hours a week x 52 weeks)


# Data dictionary (David's sources)

## jobbank_postings.csv (data/clean/)

Data job rows pulled from the SQLite database, values as Job Bank published them (all text): posting_id, job_title (Job Bank's standard title), original_title (employer's title), noc21, noc21_name, external_indicator, first_posting_date, vacancies, education, experience, naics, province, city, econ_region, employment_type, employment_term, salary_per, salary_min, salary_max, source_month.

## jobbank_clean.csv (data/clean/)

One row = one Job Bank posting after cleaning. Columns not listed here are defined under jobs_final.csv.

## jobicy_clean.csv (data/clean/)

One row = one Jobicy RSS posting after cleaning. Descriptions are not saved.

## jobs_final.csv (data/final/)

One row = one job posting from any of the three posting sources. Columns shared with postings_clean.csv mean the same thing. A blank means the source does not provide the value.

- id (text): TheirStack id; "JB-" + Job Bank snapshot ID; "JC-" + short hash of the Jobicy link
- posting_source (text): where the posting came from: TheirStack API, Job Bank open data or Jobicy RSS
- text_source (text): "full text" or "no description"
- noc (text): for Job Bank, the code on the posting; for the other sources, assigned from the role
- seniority (text): TheirStack label; for other sources taken from the title, blank if the title doesn't say
- skill_* (True/False/blank): blank when there is no description (all Job Bank rows)
- salary_annual_cad (decimal): yearly salary in CAD
- city (text): city name. For TheirStack, the first part of the location text
- market (text): Calgary, Rest of Alberta or Rest of Canada. Blank if the province is unknown, or the posting is in Alberta with no city
- jobbank_wage_low, jobbank_wage_median, jobbank_wage_high (decimal): yearly provincial wage for the role, from the scraped Job Bank wage pages
- wage_source (text): "Job Bank (web scraping)" when the posting got a provincial wage, blank otherwise
- wage_ratio (decimal): salary_annual_cad / jobbank_wage_median
- econ_region (text): economic region (Job Bank only)
- jobbank_region_wage_median (decimal): yearly regional median wage for the role (Job Bank only, blank where the wage page shows N/A)
- education_min (text): Job Bank education level
- experience_level (text): Job Bank experience text
- years_exp_min (integer): minimum years read from experience_level; under 1 year = 0
- employment_type (text): Job Bank employment type
- vacancies (integer): positions in the posting (Job Bank)
- external_indicator (text): Job Bank's flag for postings shared from other job boards
- source_month (text): monthly file the row came from (Job Bank)
- text_length (integer): characters in the description (Jobicy)
