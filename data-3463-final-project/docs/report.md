<!-- David's parts of the report. Replace every [bracket] with a number or sentence from your own run
     (04_visualize, "Numbers for the report"), and rewrite anything that doesn't match what you saw. -->

## Data sources (database and RSS)

| Modality | Source | Contribution to the dataset |
|---|---|---|
| Database / SQL | Job Bank open data (monthly CSVs loaded into SQLite) | [N] postings over [N] months, with NOC code, salary, city, economic region, education and experience |
| RSS (beyond class) | Jobicy job feed | [N] remote postings open to Canada, with skill flags from full descriptions |

## Acquisition and extraction

**Database.** We used the Open Government portal's catalogue API to find the six newest monthly Job Bank files, downloaded them unchanged, and loaded [N] rows into a SQLite database. The files vary in text encoding and separator, so the loader detects both and matches columns by header name. SQL queries checked completeness by month and extracted [N] rows with data-related titles, using a window function to keep one copy of each posting ID. Python rules then assigned each title to data analyst, engineer or scientist, leaving [N] postings.

**RSS.** We requested Jobicy's feed filtered to Canada, both unfiltered and by role keyword, saved each XML response with its date, parsed the items (including namespaced tags), and removed HTML from descriptions. After removing repeats and non-matching titles, [N] of [N] unique items remained. They use the same 16 skill rules as the API postings.

## Integration

All posting sources share one schema with a `source` column. Job Bank rows were joined in SQL to the scraped wage table by role and province, and by role and economic region after simplifying region names ([N]% matched a regional wage). Fields a source does not provide are left blank. Job Bank skill flags are blank rather than False, so they never count as "skill not required", and the skill chart uses only postings with descriptions. Jobicy postings with the same title and company as an API posting were removed ([N]).

## Data quality, bias and limitations

- Job Bank open data has no description or employer name. It supports pay, location and requirement comparisons, not skills, and duplicates across sources can't be fully checked.
- [N]% of Job Bank data postings list a usable salary. We annualize the midpoint (hourly x 1,950) and blank values outside $25,000-$500,000.
- Coverage of education and experience for postings entered on Job Bank compared with those shared from other boards: [RESULT BY EXTERNAL INDICATOR].
- Job Bank is not a random sample of Canadian vacancies. Some employers must advertise there, for example when applying to hire temporary foreign workers, and others never use it.
- Occupation codes do not separate our roles cleanly: [NOC CROSS-TAB OBSERVATION].
- The sources cover different periods (Job Bank [MONTHS], API Nov 17-22, RSS [DATES]), so differences between sources are not necessarily trends.
- Jobicy covers remote jobs only and gave few matching postings, so it adds little statistical weight.

## Ethics, legal and licensing

Job Bank data is used under the Open Government Licence - Canada. Contains information licensed under the Open Government Licence - Canada (source: Employment and Social Development Canada, Job Bank). It names no employers or applicants, and we did not load postal codes. We waited 20 seconds between requests.

Jobicy listings are used through its official RSS feed under its feed rules: Jobicy (https://jobicy.com) is credited, each row keeps its original link, and we pulled at most once a day. Its general Terms of Service are stricter about copying and storing site content, so raw XML and descriptions are not published; the dataset holds only titles, companies, links and derived skill flags.

## Key observations (chart 3)

[2-3 sentences: which market has the higher median for each role, how large the gaps are, and the group sizes. Medians describe posted pay only and do not show why markets differ.]

## Independent acquisition learning: RSS

RSS was not covered in class. I learned that a feed is an XML document in which each `<item>` is one entry, and that extra fields sit in namespaces (the full description is in `content:encoded`). Feed filters are passed as URL parameters. Because a feed only shows current items, I saved dated snapshots and removed repeats by link. I also had to read the publisher's usage rules, which limit how often a script may pull the feed. [Add one problem you ran into and how you solved it.]
