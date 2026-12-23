# Supply-and-Demand-Analytics-with-MySQL

## Project Title 

Supply-and-Demand-Analytics-with-MySQL

## Description

A Power BI dashboard that turns business data stored in MySQL into key performance indicators for demand, availability, supply shortage, profit, and loss. It helps business owners see where supply falls short of demand and where the business is losing money.

## Motivation

Supply, demand, and profit are often tracked in separate spreadsheets or tables, which makes it hard to spot problems early. This project combines the data in one place so decisions about stock, capacity, and costs can be made quickly.

## Data Collection

- **Source:** Add the source of the business data (e.g. internal sales, inventory, or test records)
- **Storage:** MySQL database, managed with MySQL Workbench
- **Environment:** Test environment used to check queries before using them in the dashboard
- **Time coverage:** Add the dates covered

DASHBOARD 1 
<img width="1590" height="711" alt="Mysql 1" src="https://github.com/user-attachments/assets/b4b26c68-a4bd-4fd1-9ccb-d0cd6baeea31" />

DASGBOARD 2
<img width="1583" height="715" alt="Mysql 2" src="https://github.com/user-attachments/assets/dcdf3f1e-4461-4482-88ca-76ed910cd1d9" />

## Tools Used

| Tool | Purpose |
|---|---|
| MySQL Server | Stores the business data |
| MySQL Workbench | Writes, runs, and tests SQL queries in the test environment |
| SQL (LEFT JOIN) | Combines related tables and keeps all records from the main table, even where no match exists |
| MySQL Connector | Connects Power BI to the MySQL database |
| DAX | Creates measures such as averages, totals, and shortages |
| Power BI Desktop | Builds the dashboard and visuals |

## Data Preparation

1. **Test:** Run and check queries in MySQL Workbench in the test environment.
2. **Join:** Use LEFT JOIN to combine tables so that records without a match, such as days with no sales, are still included.
3. **Connect:** Load the joined data into Power BI using the MySQL connector.
4. **Measure:** Create DAX measures for demand, availability, shortage, profit, and loss.

## Features

- Average demand and availability per day at a glance
- Supply shortage tracking
- Profit and loss totals with average daily loss
- Clean KPI cards for quick business review
