# California public works and prevailing wage open data

Open CSV data on California public works: DIR project registrations (PWC-100) aggregated by awarding body, county, trade and quarter, plus DIR-approved labor compliance programs, certified payroll portals by awarding body, Labor Commissioner public works enforcement figures and active apprentice counts.

Published by [WellStanding](https://wellstanding.com/), a certified payroll filing service for California public works subcontractors. Each file mirrors the CSV on its page at wellstanding.com, where the method notes and primary sources are listed. Aggregates only: no contractor names, contact details or payroll data.

## Files

| File | What it holds | Rows | Page with method and sources |
|---|---|---|---|
| [data/california-apprenticeship-numbers.csv](data/california-apprenticeship-numbers.csv) | Active apprentices and new registrations by quarter, from DAS Chief's reports to the California Apprenticeship Council. | 12 | [California active apprentices by quarter](https://wellstanding.com/data/california-apprenticeship-numbers/) |
| [data/california-awarding-body-certified-payroll-portals.csv](data/california-awarding-body-certified-payroll-portals.csv) | Which portal each large California awarding body uses for certified payroll, read from each agency's own page. | 12 | [Certified payroll portals by California awarding body](https://wellstanding.com/data/california-awarding-body-certified-payroll-portals/) |
| [data/california-labor-compliance-programs.csv](data/california-labor-compliance-programs.csv) | Every labor compliance program on DIR's approved list, with the number of projects in WellStanding's collection. | 195 | [DIR-approved labor compliance programs](https://wellstanding.com/data/california-labor-compliance-programs/) |
| [data/california-prevailing-wage-enforcement.csv](data/california-prevailing-wage-enforcement.csv) | Public Works Unit cases, assessments and collections by fiscal year, from DIR Bureau of Field Enforcement reports. | 7 | [California Labor Commissioner public works enforcement figures](https://wellstanding.com/data/california-prevailing-wage-enforcement/) |
| [data/california-public-works-activity.csv](data/california-public-works-activity.csv) | Aggregate counts from WellStanding's collection of DIR PWC-100 project registration data: projects by awarding body, county, license classification and calendar quarter. No contractor names or contact data. | 355 | [California public works project registrations (DIR PWC-100), aggregated](https://wellstanding.com/data/california-public-works-activity/) |

## Primary sources

- DIR public works project registration (PWC-100): https://www.dir.ca.gov/Public-Works/PublicWorks.html (search at https://services.dir.ca.gov/pw)
- DIR approved labor compliance programs: https://www.dir.ca.gov/lcp/lcplist.asp
- DIR Labor Commissioner reports: https://www.dir.ca.gov/dlse/dlsereports.htm
- DAS California Apprenticeship Council meetings: https://www.dir.ca.gov/das/DASMeetings2024.html
- CSLB data portal (license classifications and counties): https://www.cslb.ca.gov/onlineservices/dataportal/

## Coverage

The project registration data covers the collection window stated in each row (`window_start` to `window_end`). Quarters the window does not fully cover are floors, not totals; the data page labels each one.

## Updates

The CSVs are refreshed from wellstanding.com when the site's data is rebuilt. The live copies are always at the page links above.

## License and citation

CC BY 4.0. Cite as: WellStanding, California public works and prevailing wage open data, https://wellstanding.com/data/california-public-works-activity/. See `CITATION.cff`.
