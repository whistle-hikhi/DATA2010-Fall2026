# Week 12 — Importing Data into R: Spreadsheets and Databases

## Overview
Real data rarely arrives as a tidy CSV file. This week you'll import a real spreadsheet from the World Bank, check that nothing is lost on the way into R, and then query it with a database. The lab follows the lecture and [R for Data Science, Chapters 20–21](https://r4ds.hadley.nz/spreadsheets).

## Dataset
The three files in [`data/`](data/) are World Bank **World Development Indicators** for three countries in Southeast Asia, 1960–2025:

| File | Country |
| --- | --- |
| [`wdi_vietnam.xls`](data/wdi_vietnam.xls) | Viet Nam |
| [`wdi_thailand.xls`](data/wdi_thailand.xls) | Thailand |
| [`wdi_indonesia.xls`](data/wdi_indonesia.xls) | Indonesia |

Each file has three tabs: `Data` (one row per indicator, one column per year), `Metadata - Countries`, and `Metadata - Indicators`.

The files were downloaded on 9 December 2026 from `https://api.worldbank.org/v2/en/country/VNM?downloadformat=excel` (use `THA` or `IDN` in place of `VNM` for the other countries). The data is published under the [CC BY 4.0](https://datacatalog.worldbank.org/public-licenses#cc-by) licence. The World Bank updates these files several times a year, so use the copies in `data/`: a new download may not match the checkpoints.

You'll need these indicator codes:

| Code | Indicator |
| --- | --- |
| `NY.GDP.MKTP.KD.ZG` | GDP growth (annual %) |
| `NY.GDP.PCAP.CD` | GDP per capita (current US$) |
| `SP.POP.TOTL` | Population, total |
| `SP.DYN.LE00.IN` | Life expectancy at birth, total (years) |
| `IT.NET.USER.ZS` | Individuals using the Internet (% of population) |

## Submission Instructions
- Write one `.R` script that solves **all 4 tasks**, and answer the questions marked ✍️ in comments in your script.
- You may use the tidyverse, `readxl`, `writexl`, `janitor`, `DBI`, `dbplyr`, and `duckdb`.
- Use this folder structure, run the script from the project root, and don't use `setwd()` or absolute paths:
```
week12_yourname/
├── data/          # the 3 provided files, unchanged
├── scripts/       # week12_yourname.R
└── outputs/       # everything your script generates
```
- Zip the folder as `week12_yourname.zip` and submit it on Canvas under the Week 12 assignment.

---

## Task 1 — Look Before You Import
1. Open `wdi_vietnam.xls` in Excel, LibreOffice Calc, or Google Sheets. Note which row holds the column headers, and what is above it.
2. List the tabs with `excel_sheets()`.
3. Run `read_excel("data/wdi_vietnam.xls")` with no other arguments, then print `dim()` and `glimpse()`. ✍️ Why are the column names wrong, why is every column character, and why does the "Last Updated Date" appear as the number `46337`?
4. Read **only** the cell that holds the last updated date, using `range` and `col_names = FALSE`. ✍️ What does R return now?

## Task 2 — Import One Country Correctly
1. Read the `Data` tab of the Viet Nam file with `skip`, so that the real header row supplies the column names. Use `col_types` to read the first 4 columns as text and the 66 year columns as numeric (hint: `rep()`).
2. Clean the names with `janitor::clean_names()`. ✍️ What happened to the year columns, such as `1960`, and why?
3. Use `pivot_longer()` to reshape the year columns into two columns, `year` (an integer) and `value`. Drop the missing values.
4. In which year did Viet Nam's population first pass 100 million?

## Task 3 — Combine the Three Countries and Write Excel Files
1. Turn your Task 2 code into a function, `read_wdi(path)`, then use it to read all three files and stack them with `bind_rows()` into one table called `wdi`. Check the number of rows per country with `count()`.
2. Make a table of the five indicators above for 2024, with one row per country and one column per indicator (`pivot_wider()`).
3. Save that table with `writexl::write_xlsx()` as `outputs/indicators_2024.xlsx`. Also save the rows of `wdi` for the five indicators, all years, as a second tab of the same file.
4. Read the second tab back into R. ✍️ Which column changed type, and why?

## Task 4 — Query the Data with DuckDB
1. Open a DuckDB database stored in `outputs/wdi.duckdb`, and copy `wdi` into it with `dbWriteTable(..., overwrite = TRUE)`.
2. Using SQL and `dbGetQuery()`, calculate each country's average GDP growth from 2015 to 2024, highest first.
3. Write the same query with `dplyr` verbs on `tbl(con, "wdi")`. Print the SQL with `show_query()`, then bring the result into R with `collect()`.
4. Count the rows of the table **in the database**, and collect only that number. ✍️ Why is this better than `dbReadTable()` followed by `nrow()`?
5. Close the connection with `dbDisconnect()`.

---

## Checkpoints
| Task | Check | Expected |
| --- | --- | --- |
| 1.2 | Tabs | `Data`, `Metadata - Countries`, `Metadata - Indicators` |
| 1.3 | Shape with no arguments | 1,501 rows, 70 columns |
| 1.4 | Last updated date | 11 November 2026 |
| 2.1 | Shape of the `Data` tab | 1,498 rows, 70 columns |
| 2.3 | Viet Nam, long format | 36,064 rows, 6 columns |
| 2.4 | Population first above 100 million | 2023 (100,352,192) |
| 3.1 | Rows in `wdi` | 130,415: Indonesia 47,455, Thailand 46,896, Viet Nam 36,064 |
| 3.2 | GDP growth in 2024 | Viet Nam 7.04, Indonesia 5.03, Thailand 2.95 |
| 3.2 | Population in 2024 | Viet Nam 100,987,686, Thailand 71,668,011, Indonesia 283,487,931 |
| 3.2 | Internet users in 2024 | Thailand 90.9%, Viet Nam 84.2%, Indonesia 72.8% |
| 4.2 | Average GDP growth, 2015–2024 | Viet Nam 6.14, Indonesia 4.22, Thailand 2.04 |
| 4.4 | Rows in the database table | 130,415 |

## Notes
- Excel stores a date as the number of days since 30 December 1899, so `46337` is a date stored as a number.
- Refer back to the [course Readme](../Readme.md) for R setup (Posit Cloud/RStudio).
