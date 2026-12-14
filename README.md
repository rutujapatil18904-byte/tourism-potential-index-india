##### \# Tourism Potential Index for Indian States



###### \## Problem

Some Indian states receive far more tourists than others, even when they have similar heritage and natural attractions. It is not clear what actually drives this gap: cost, safety, connectivity, hospitality or visitor experience.



###### \## Main question

Which states are under-visited relative to their potential, and what should they fix first?



###### \## Goal

Build a Tourism Potential Index that ranks states by untapped tourism potential, and use high-tourism states as benchmarks to recommend improvements for low-tourism states.



###### \## Scope

\- Level: state / union territory level, India

\- Target period: 2015 to 2024 (the final range depends on which years are available in all sources)

\- Approach: associations, not causation. Findings will say "associated with", not "caused by".



###### \## Tools

\- Python: pandas, pdfplumber (data extraction), scikit-learn (planned)

\- SQL: data cleaning and aggregation (planned)

\- Dashboard: Power BI or similar (planned)

\- Google Colab, GitHub



###### \## Data sources

| Dataset | Source | Years | Unit |

| Domestic tourist visits by state (Table 13) | RBI Handbook of Statistics on Indian States, based on India Tourism Statistics, Ministry of Tourism | 2013 to 2025 | millions |

| Foreign tourist visits by state (Table 178) | RBI Handbook of Statistics on Indian States, based on India Tourism Statistics, Ministry of Tourism | 2011 to 2025 | lakhs |

| IPC/BNS crimes by state/UT (Table 1A.1) | NCRB, Crime in India | 2022 to 2024 | count, plus rate per lakh population (2024) |

| Crimes against foreigners by state | NCRB, Crime in India | 2015 to 2024 | count |



All raw files are saved in `data/raw`. See `data/raw/SOURCES.txt` for download dates.



\## Project structure



```

tourism-potential-index-india/

&#x20; data/

&#x20; raw/          original PDFs, unchanged

&#x20; clean/        cleaned CSV files

&#x20; notebooks/    Colab notebooks

&#x20; sql/          SQL scripts

&#x20; reports/      findings and write-up

```



\## Progress

\- \[\*] Project setup and scope

\- \[\*] Downloaded raw data (tourist visits, crime, crimes against foreigners)

\- \[\*] Extracted and cleaned foreign tourist visits table

\- \[\*] Extracted and cleaned domestic tourist visits table

\- \[ ] Extract and clean crime tables (2022 to 2024 in progress; earlier years to do)

\- \[ ] Extract crimes against foreigners tables

\- \[ ] Add hotel and accommodation data

\- \[ ] Add traveler review data and sentiment analysis

\- \[ ] Merge all tables into one master dataset

\- \[ ] Exploratory analysis

\- \[ ] Driver modeling and clustering

\- \[ ] Tourism Potential Index

\- \[ ] Dashboard

\- \[ ] Final findings and recommendations



\## Data cleaning decisions

1\. The source files are PDFs. Tables were extracted with pdfplumber by reading the page text and splitting each line into a state name and its numbers.

2\. Total rows (for example "ALL INDIA") were removed so they are not counted as states.

3\. State names that were split across two lines in the PDF were repaired. In one case a leftover fragment of the Dadra and Daman and Diu name had attached itself to Delhi, and this was corrected.

4\. Column names were standardized (for example, `state` in lowercase everywhere) so tables can be merged.

5\. Blank or "not applicable" cells were kept as missing values, not replaced with zero, because zero would wrongly mean "no tourists".

6\. Extracted totals were checked against the totals printed in the source PDF.



\## Data notes and limitations

\- Different units: domestic visits are in millions and foreign visits are in lakhs (1 million = 10 lakhs). They must be converted before comparing.

\- Different year ranges: domestic data starts in 2013 and foreign data starts in 2011.

\- Estimates in the source: the source notes say the 2024 figures for Delhi and Maharashtra are estimated using the all-India growth rate, and that some figures are repeated from earlier years. These values are estimates, not real counts.

\- Jammu \& Kashmir and Ladakh: Ladakh became a separate union territory in 2019. Earlier J\&K figures cover the old state, which included Ladakh, so Ladakh is blank before 2019. Comparisons over time need to either start Ladakh in 2019 or combine it with J\&K.

\- Dadra \& Nagar Haveli and Daman \& Diu: these were reported separately until their merger and as one union territory afterwards.

\- Sharp jumps to verify: some numbers change very sharply (for example Uttar Pradesh in 2025, Madhya Pradesh in 2016, Manipur crime in 2023). These may reflect real events or estimation methods and need checking before they are explained.

\- Crime data: reported crime depends partly on how much crime is reported and registered, so higher numbers can partly reflect better reporting. NCRB itself notes that states should not be compared purely on crime figures. Crime in 2024 combines IPC and BNS (the older and newer criminal codes), so the 2024 total is used, not IPC alone.

\- Small sample: there are only about 36 states and union territories, so models will have limited data and results should be treated carefully.



\## Findings

To be added after analysis.



\## Author

Rutuja Patil



Last updated: December 2026

