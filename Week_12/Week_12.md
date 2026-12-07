# Week 12 — Importing Data into R: Spreadsheets and Databases

## Overview
So far, most of your data has come as CSV files. Real data often doesn't. It may sit in a **spreadsheet** laid out for people to read, or in a **database** that is too large to load into R in one go. This week's lab follows the lecture ([R for Data Science, Chapters 20–21](https://r4ds.hadley.nz/spreadsheets)) and its two questions:

- **Spreadsheets: can you keep every value?** You'll import a workbook kept by three branch managers, each with their own habits, and check that nothing is lost or changed on the way into R.
- **Databases: can you bring in only what you need?** You'll let DuckDB filter and summarise the data, and collect only the result.

| Task | Topic | From the lecture |
| --- | --- | --- |
| 1 | Look before you import | What to check before analysis |
| 2 | Import one branch correctly | `skip`, `col_names`, `na`, `col_types` |
| 3 | Combine the branches and write Excel files | Several tabs, `range`, `bind_rows()`, `writexl`, `openxlsx` |
| 4 | Query the orders with DuckDB | DBI, SQL, `dbplyr` |
| 5 | Bring only what you need | Lazy queries, `show_query()`, `collect()`, joins |

## Dataset
[`data/bubble_tea_orders.xlsx`](data/bubble_tea_orders.xlsx) is **synthetic**: it describes a made-up bubble-tea chain with three branches in Vietnam, from January to March 2026.

| Tab | Contents |
| --- | --- |
| `About` | Notes from the finance team, and the number of orders each branch says it recorded |
| `Hanoi`, `Ho Chi Minh City`, `Da Nang` | One row per order. Each branch manager keeps their own tab, in their own way |
| `Menu` | Lookup table of the regular drinks: code, name, category, and price |

Open the workbook in Excel, LibreOffice Calc, or Google Sheets and look at every tab before you write any code. Never edit it by hand: every fix must happen in your code.

Task 5 uses the flight data from the `nycflights13` package, as in the lecture. There is nothing to download.

## Submission Instructions
- This lab is **R only**.
- Write one `.R` script (not `.Rmd`) that solves **all 5 tasks**, run from your project's root folder.
- You may use base R, the tidyverse (`dplyr`, `tidyr`, `readr`, `stringr`, `lubridate`, `purrr`), `readxl`, `writexl`, `openxlsx`, `janitor`, `DBI`, `dbplyr`, `duckdb`, and `nycflights13`. Install them once from the console, not in your script:
  ```r
  install.packages(c("tidyverse", "readxl", "writexl", "openxlsx", "janitor",
                     "DBI", "dbplyr", "duckdb", "nycflights13"))
  ```
- Set up this project folder before you start, and copy the workbook into `data/`:
```
week12_yourname/
├── data/          # bubble_tea_orders.xlsx, unchanged
├── scripts/       # week12_yourname.R
├── outputs/       # everything your script generates
└── README.md      # your answers to the ✍️ questions
```
- Answer every question marked ✍️ in `README.md`, in 1–3 sentences, under a heading for each task.
- Before you submit, delete everything in `outputs/` and run this command from the project root:
  ```
  Rscript --vanilla scripts/week12_yourname.R
  ```
  Every output must come back. Your script must not use `setwd()`, absolute file paths, or `install.packages()`.
- Zip the whole folder as `week12_yourname.zip` and submit it on Canvas under the Week 12 assignment.

---

## Task 1 — Look Before You Import
1. Open the workbook. For each branch tab, note which row holds the column headers, which row holds the last order, and how the manager marked an unknown payment method. ✍️ Write these down in your README **before** you import anything. You'll check your import against them.
2. Set `path <- "data/bubble_tea_orders.xlsx"` and list the tabs with `excel_sheets()`.
3. Run `read_excel(path)` with no other arguments. ✍️ Which tab did R read, and why isn't the result the order data?
4. Run `read_excel(path, sheet = "Hanoi")` with no other arguments, then print `dim()` and `glimpse()`. ✍️ Explain three problems: (a) the column names, (b) why all 7 columns are character, and (c) why the dates appear as numbers such as `46025`.
5. The `About` tab contains a small table of orders per branch. Read **only** that table into a data frame called `about`, using `range`. You'll use it to check your import in Task 3.

## Task 2 — Import One Branch Correctly (Hanoi)
Build up to one `read_excel()` call for the `Hanoi` tab, one argument at a time, as in the lecture. Print a check after each step.

1. **Find the header.** Use `skip` so that the real header row supplies the column names, then pipe the result into `janitor::clean_names()`. Print `dim()` and `names()`.
2. **Name the columns yourself.** The Da Nang manager used different headers, so you'll give every tab the same names. Supply these with `col_names`:
   ```r
   new_names <- c("order_id", "order_date", "item_code", "qty",
                  "unit_price", "discount", "payment_method")
   ```
   Keep the `skip` value from step 1 and print the first row. ✍️ What does the first row contain, and why? Then change `skip` so that you get one row per order.
3. **Missing values.** Use `na` so that every label the managers used for an unknown value becomes `NA`. Store the labels once as `na_labels`, so that you can reuse them for every tab. Print the number of missing values in each column.
4. **Column types.** Use `col_types` to read `qty` as text. Then replace `"two"` with `"2"` and convert the column with `parse_number()`. Convert `order_date` to a `Date` with `as.Date()`. ✍️ What happens to the order with `"two"` if you read `qty` as `"numeric"` instead? Try it, and describe the warning.
5. **Discounts.** Print `table(discount, useNA = "ifany")`. ✍️ Excel displays `10%`: what number did R import? The `About` tab says that a blank discount means no discount was given. Is `NA` the right value for those cells? What should it be, and what would go wrong in a revenue calculation if you left it as `NA`?
6. **Check.** Replace the missing discounts, then print one `summarise()` with the number of rows, the number of missing `qty` and `payment_method` values, the total cups sold (`sum(qty)`), and the total revenue, where `revenue = qty * unit_price * (1 - discount)`.

## Task 3 — Combine the Branches and Write Excel Files
1. **Ho Chi Minh City.** Read this tab with the same arguments as Hanoi. Find the `qty` value that isn't a plain number. ✍️ Why can `parse_number()` convert it, when it couldn't convert `"two"`?
2. **Da Nang.** This tab has two problems that the others don't:
   - There are notes **below** the orders. Use `range` to read only the cells that hold orders. ✍️ How many rows do you get if you use only `skip`, and what are the extra rows?
   - The dates were typed in as text, not stored as Excel dates. Read that column as `"text"`, then convert it with `as.Date(..., format = "%d/%m/%Y")` or `lubridate::dmy()`. ✍️ What happens if you read it as `"date"` instead?
3. **Stack the tabs.** The tabs have no branch column, so add one to each table with `mutate(branch = ...)`, using the tab name. Then combine the three tables with `bind_rows()` into one table called `orders`. If `bind_rows()` says it can't combine two columns, make their types match first; don't drop the column. Use `count(branch)` and a join with `about` to check that each branch has the number of orders its manager reported.
4. **Finish cleaning.** Replace every missing discount with 0, then add the columns `revenue` (as in Task 2) and `month` (text such as `"2026-01"`, using `format()`). Check that `n_distinct(orders$order_id)` equals `nrow(orders)`.
5. **Menu.** Read the `Menu` tab into a data frame called `menu`, and clean its names with `janitor::clean_names()`. You'll need it in Task 4.
6. **Write Excel files.**
   - Save `orders` and `menu` as two tabs of `outputs/orders_clean.xlsx` with `writexl::write_xlsx()`. A named list gives each tab its name.
   - Make a table of revenue with one row per branch and one column per month (`group_by()`, `summarise()`, then `pivot_wider()`). Save it with `openxlsx::write.xlsx()` as a tab called `Revenue` in `outputs/branch_report.xlsx`, formatted as an Excel table, with a frozen header row and automatic column widths.
   - Read the `orders` tab of `outputs/orders_clean.xlsx` back into R, and compare its column types with those of `orders`. ✍️ Which column changed type on the way out and back in, and why?

## Task 4 — Query the Orders with DuckDB
1. **Connect and copy.** Open a DuckDB database stored in the file `outputs/bubble_tea.duckdb`. Copy `orders` and `menu` into it with `dbWriteTable()`, using `overwrite = TRUE` so that your script can run more than once. Print `dbListTables()`.
2. **Write the SQL yourself.** Use `dbGetQuery()` to answer each question, and print each result.
   1. How many orders, and how much revenue, did each branch have? Put the highest revenue first.
   2. Which orders in March were for 3 or more drinks and paid by e-wallet?
   3. How much revenue did each menu **category** bring in? Join `orders` to `menu` on `item_code` with a `LEFT JOIN`. ✍️ One group has no category. Which item causes it, how many orders does it cover, and what would happen to those orders with an `INNER JOIN`?
3. **The same queries with dbplyr.** Create `orders_db <- tbl(con, "orders")` and `menu_db <- tbl(con, "menu")`. Rewrite queries 1 and 3 with `dplyr` verbs, print their SQL with `show_query()`, then bring the results into R with `collect()`. Show that they match your SQL results. ✍️ Name one way in which dbplyr's SQL differs from the SQL you wrote.
4. **Did the tables persist?** Close the connection with `dbDisconnect(con)`. Open a new connection to the same file, list its tables, and count the rows of `orders` with SQL. Then close it. ✍️ Why are the tables still there, when the lecture's first database lost its tables?

## Task 5 — Bring Only What You Need
Open a new **in-memory** DuckDB connection and copy the flight data into it with `dbplyr::copy_nycflights13(con)`. Then create `flights_db <- tbl(con, "flights")` and `planes_db <- tbl(con, "planes")`. Do every calculation in DuckDB, and `collect()` only the final result.

1. **How many flights?** Count the rows of `flights_db` in the database, and collect only that number. Then read the whole table with `dbReadTable()`, and compare the size of the two objects with `object.size()`. ✍️ Answer the lecture's last question: if you needed only the number of matching diamonds, what would you collect?
2. **Filter first.** Collect the flights that left JFK in December and arrived more than 2 hours late, keeping only `year`, `month`, `day`, `carrier`, `flight`, `dest`, and `arr_delay`. Print the smallest `arr_delay` in your result.
3. **A nested query.** Add the column `speed = distance / (air_time / 60)` (in miles per hour), then keep the flights faster than 500 mph. Print the SQL with `show_query()`. ✍️ Why did dbplyr put one `SELECT` inside another?
4. **Group in the database.** For each destination with at least 1,000 flights, calculate the number of flights and the mean arrival delay. Collect the 5 destinations with the largest mean delay. ✍️ Look at `show_query()`: how does the `filter()` that comes after `summarise()` appear in the SQL?
5. **Join in the database.** Left-join `flights_db` to `planes_db` by `tailnum`, keeping only `tailnum` and `model` from `planes_db`. Count the flights with no matching model, and find the 3 carriers with the most of them. ✍️ Did the left join keep every flight? Compare the row counts before and after the join, then explain what a missing `model` tells you.
6. Close the connection.

---

## Challenge (optional) ⭐ — Google Sheets
The `googlesheets4` package includes public example spreadsheets that you can read without a Google account.
1. Run `gs4_deauth()`, then find the example spreadsheet with `gs4_example("gapminder")`.
2. List its tabs with `sheet_names()`. Each tab holds one continent.
3. Read **every** tab and stack them into one table, without typing the tab names yourself. (Hint: `purrr::map()` with `bind_rows()`.) Check that the result has 1,704 rows and 6 columns.
4. How did life expectancy in Vietnam change between 1952 and 2007?
5. If you have a Google account, upload `outputs/orders_clean.xlsx` to Google Drive and open it, then choose **File → Save as Google Sheets**. Sign in with `gs4_auth()` and read the new sheet with `read_sheet()`, using a `col_types` string with one letter per column. ✍️ Compare the result with what `read_excel()` gave you.

---

## Checkpoints
Use these values to check your work. If one doesn't match, go back and find out why rather than adjusting your code to force the number.

CHECKPOINTS_PLACEHOLDER

---

## Notes
- Refer back to the [course Readme](../Readme.md) for R setup (Posit Cloud/RStudio).
- `read_excel()` guesses each column's type from its cells, so a single word in a column of numbers turns the whole column into text. Run `glimpse()` after every import.
- Excel stores a date as the number of days since 30 December 1899, so `46023` is 1 January 2026. A date typed in as text is not a date to Excel or to R.
- Close every database connection with `dbDisconnect()` when you have finished with it. Don't save the flight data to `outputs/`: keep your zip file small.
- Keep your code well-commented: briefly explain each step and why it's needed.
- Further reading: R for Data Science, [Chapter 20 (Spreadsheets)](https://r4ds.hadley.nz/spreadsheets) and [Chapter 21 (Databases)](https://r4ds.hadley.nz/databases); the [readxl](https://readxl.tidyverse.org/) and [dbplyr](https://dbplyr.tidyverse.org/) documentation.
