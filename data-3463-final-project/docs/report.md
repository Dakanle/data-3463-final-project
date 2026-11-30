<!-- David's parts of the report. Numbers are from the Nov 30, 2026 run (04_visualize, "Numbers for the report"). -->

## Data sources (database and RSS)

| Modality | Source | Contribution to the dataset |
|---|---|---|
| Database / SQL | Job Bank open data (monthly CSVs loaded into SQLite) | 374 postings over 6 months (May-Oct 2026), with NOC code, salary, city, economic region, education and experience |
| RSS (beyond class) | Jobicy job feed | 16 remote postings open to Canada, with skill flags from full descriptions |

## Acquisition and extraction

**Database.** We used the Open Government portal's catalogue API to find the six newest monthly Job Bank files, downloaded them unchanged, and loaded 322,348 rows into a SQLite database. The files vary in text encoding and separator, so the loader detects both and matches columns by header name. SQL queries checked completeness by month and extracted 504 rows with data-related titles, using a window function to keep one copy of each posting ID. Python rules then assigned each title to data analyst, engineer or scientist, leaving 374 postings after repeats were removed (169 analyst, 123 engineer, 82 scientist).

**RSS.** We requested Jobicy's feed filtered to Canada, both unfiltered and by role keyword, saved each XML response with its date, parsed the items (including namespaced tags), and removed HTML from descriptions. After removing repeats and non-matching titles, 16 of 359 unique items remained (472 items across 4 feed files). They use the same 16 skill rules as the API postings.

## Integration

All posting sources share one schema with a `posting_source` column, and `wage_source` records which rows got the scraped benchmark. Job Bank rows were joined in SQL to the scraped wage table by role and province, and by role and economic region after simplifying region names (91% matched a regional wage; all matched a provincial wage). Fields a source does not provide are left blank. Job Bank skill flags are blank rather than False, so they never count as "skill not required", and the skill chart uses only postings with descriptions. Jobicy postings with the same title and company as an API posting were removed (0 in this run).

## Data quality, bias and limitations

- Job Bank open data has no description or employer name. It supports pay, location and requirement comparisons, not skills, and duplicates across sources can't be fully checked.
- 98% of Job Bank data postings list a usable salary. We annualize the midpoint (hourly x 1,950) and blank values outside $25,000-$500,000.
- Coverage of education and experience for postings entered on Job Bank compared with those shared from other boards: 86% of the data postings were shared from other job boards, and none of those carry education or experience, while every posting entered directly on Job Bank has both. Overall only 14% have education and experience.
- Job Bank is not a random sample of Canadian vacancies. Some employers must advertise there, for example when applying to hire temporary foreign workers, and others never use it.
- Occupation codes do not separate our roles cleanly: most engineers (101 of 123) and scientists (64 of 82) are filed under 21211 (data scientists), and 32 analysts are too. Analysts are spread over 21223 (85), 21221 (22) and several unrelated codes.
- The sources cover different periods (Job Bank May-Oct 2026, API Nov 17-22, RSS postings from Nov 7-30 in a Nov 30 snapshot), so differences between sources are not necessarily trends.
- Jobicy covers remote jobs only and gave few matching postings, so it adds little statistical weight.

## Ethics, legal and licensing

Job Bank data is used under the Open Government Licence - Canada. Contains information licensed under the Open Government Licence - Canada (source: Employment and Social Development Canada, Job Bank). It names no employers or applicants, and we did not load postal codes. We waited 20 seconds between requests.

Jobicy listings are used through its official RSS feed under its feed rules: Jobicy (https://jobicy.com) is credited, each row keeps its original link, and we pulled at most once a day. Its general Terms of Service are stricter about copying and storing site content, so raw XML and descriptions are not published; the dataset holds only titles, companies, links and derived skill flags.

## Key observations (chart 3)

Calgary has very few Job Bank data postings: 6 analyst, 2 engineer and no scientist postings in six months. The Calgary analyst median ($88k) and the rest-of-Alberta median ($93k) sit above the rest of Canada ($80k, 154 postings), but with 6-8 postings per group this gap is not reliable. Engineer ($120k) and scientist ($97k) medians are the same in the rest of Alberta and the rest of Canada. These medians describe posted pay only and do not show why markets differ.

## Independent acquisition learning: RSS

RSS was not covered in class. I learned that a feed is an XML document in which each `<item>` is one entry, and that extra fields sit in namespaces (the full description is in `content:encoded`). Feed filters are passed as URL parameters. Because a feed only shows current items, I saved dated snapshots and removed repeats by link. I also had to read the publisher's usage rules, which limit how often a script may pull the feed. [Add one problem you ran into and how you solved it.]
