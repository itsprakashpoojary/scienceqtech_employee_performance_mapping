# ScienceQtech Employee Performance Mapping | SQL & MySQL

A hands-on SQL project focused on employee data management and performance analysis for **ScienceQtech**, a data science startup. The project uses MySQL to organise employee and project records, evaluate performance ratings, review role alignment, analyse salary and calculate employee bonuses.

![MySQL](https://img.shields.io/badge/Database-MySQL%208.0-4479A1?logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Project](https://img.shields.io/badge/Project-Course--End%20Project-blue)

---

## Business Context

ScienceQtech works across data science domains such as fraud detection, market basket analysis, self-driving cars, supply chain, early detection of lung cancer, customer sentiment and drug discovery.

With the annual appraisal cycle approaching, the HR department needs structured reports on employee details, performance ratings and project assignments. Management also needs to review salary levels, verify whether Data Science team roles align with experience standards, estimate bonus expenses and identify employees who may require training.

**Project role:** The problem statement places the analyst in the role of a Junior Database Administrator supporting HR and management with employee database analysis.

## Project Objective

Design and query a relational employee database to support performance mapping and HR reporting. The analysis covers employee details, ratings, reporting structure, experience, job-role standards, salaries, bonuses and project information.

## Dataset

**Source:** Simplilearn Course-End Project resources  
**Dataset files:** Three CSV files provided with the project.

| Dataset / Table | Records | Fields | Purpose |
|---|---:|---:|---|
| `emp_record_table` | 19 | 13 | Main employee records, including salary, rating, manager and project IDs |
| `proj_table` | 6 | 7 | Project names, domains, dates, development quarter and status |
| `data_science_team` | 13 | 9 | Employee details for the Data Science team |

### Data dictionary

**`emp_record_table`**

| Field | Description |
|---|---|
| `EMP_ID` | Employee identifier |
| `FIRST_NAME`, `LAST_NAME` | Employee name |
| `GENDER` | Employee gender |
| `ROLE` | Job role |
| `DEPT` | Department |
| `EXP` | Years of experience |
| `COUNTRY`, `CONTINENT` | Employee location |
| `SALARY` | Employee salary |
| `EMP_RATING` | Performance rating |
| `MANAGER_ID` | Employee's assigned manager |
| `PROJ_ID` | Assigned project identifier |

**`proj_table`** contains project ID, project name, domain, start date, closure date, development quarter and current status.

**`data_science_team`** contains employee ID, name, gender, role, department, experience, country and continent for Data Science team members.

## Database Design

The database is named `employee` and contains the three imported tables above. An ER diagram was created in MySQL Workbench using its Reverse Engineer feature.

### Entity relationships

- **Employee to project:** the employee records contain `PROJ_ID`, which identifies the associated project in `proj_table`.
- **Manager hierarchy:** `MANAGER_ID` refers to another employee's `EMP_ID`, enabling manager and reporting-structure analysis.
- **Data Science team:** `data_science_team` contains the Data Science employee subset and shares employee identifiers with the main employee table.

### ER diagram

![ScienceQtech Employee Database ER Diagram](images/er_diagram.png)

## Analysis and SQL Tasks

The work follows the 17 tasks in the original project brief. The queries are available in **[`employee_queries.sql`](employee_queries.sql)**.

| Task | Analysis / Implementation | SQL concepts |
|---:|---|---|
| 01 | Create the `employee` database and import the three CSV files | Database setup, data import |
| 02 | Create the employee database ER diagram | Relational modelling |
| 03 | Retrieve employee ID, name, gender and department | `SELECT`, aliases |
| 04 | Filter employees by rating: below 2, above 4, and between 2 and 4 | `WHERE`, comparison operators, `BETWEEN` |
| 05 | Concatenate first and last names for Finance employees | `CONCAT` |
| 06 | Identify employees with direct reports and count their reporters | Self-join, `INNER JOIN`, `COUNT`, `GROUP BY` |
| 07 | Combine Healthcare and Finance employee lists | `UNION` |
| 08 | Show each employee's rating alongside the maximum rating in their department | Window function, `MAX() OVER (PARTITION BY)` |
| 09 | Calculate minimum and maximum salary by role | `MIN`, `MAX`, `GROUP BY` |
| 10 | Rank employees by years of experience | `RANK() OVER` |
| 11 | Create a view of employees earning more than 6,000 | Views |
| 12 | Retrieve employees with more than 10 years of experience | Nested query, subquery |
| 13 | Create a stored procedure for employees with more than 3 years of experience | Stored procedures |
| 14 | Compare Data Science team roles with experience-based role standards | Stored functions, conditional logic, `CASE` |
| 15 | Create an index for first-name lookup and inspect the query plan | Indexing, `EXPLAIN` |
| 16 | Calculate employee bonuses using the specified formula | Arithmetic expressions |
| 17 | Calculate average salary by continent and country | `AVG`, `GROUP BY`, `ORDER BY` |

## Role Standardisation Logic

The project brief defines expected Data Science job profiles according to years of experience. The stored function `GetStandardRole()` applies these bands and the query compares the expected role with the employee's assigned role.

| Experience | Expected job profile |
|---|---|
| Up to 2 years | JUNIOR DATA SCIENTIST |
| More than 2 and up to 5 years | ASSOCIATE DATA SCIENTIST |
| More than 5 and up to 10 years | SENIOR DATA SCIENTIST |
| More than 10 and up to 12 years | LEAD DATA SCIENTIST |
| More than 12 and up to 16 years | MANAGER |

The query labels each record as `MATCH` or `MISMATCH`. Employees above the stated 16-year range are labelled `OUT OF RANGE` by the implementation.

## Bonus Calculation

The assignment specifies the following bonus formula:

```text
Bonus = 5% of Salary × Employee Rating
```

The SQL implementation applies the formula to each employee record and returns the calculated bonus alongside salary and rating.

## Repository Structure

```text
scienceqtech_employee_performance_mapping/
├── README.md
├── employee_queries.sql
├── data/
│   ├── emp_record_table.csv
│   ├── proj_table.csv
│   └── data_science_team.csv
└── images/
    └── er_diagram.png
```

The repository keeps the SQL script and source datasets easy to locate. The ER diagram is the only project visual retained in the README; individual query screenshots are not required to understand the implementation.

## How to Run

### Requirements

- MySQL Server
- MySQL Workbench
- The three project CSV files in the `data/` directory

### 1. Create and select the database

```sql
CREATE DATABASE employee;
USE employee;
```

### 2. Import the CSV files

In MySQL Workbench, use **Table Data Import Wizard** to import each file into a matching table:

- `emp_record_table.csv` → `emp_record_table`
- `proj_table.csv` → `proj_table`
- `data_science_team.csv` → `data_science_team`

Check the column names and data types after import.

### 3. Run the SQL script

Open `employee_queries.sql` in MySQL Workbench and execute the statements task by task. The script includes database setup comments, retrieval and analysis queries, the view, stored procedure, stored function, index and bonus calculation.

> **Note:** The SQL script expects the three tables to have been imported first. Run the stored procedure and stored function definitions in a MySQL session that has permission to create them.

## Skills Demonstrated

- MySQL database creation and CSV data ingestion
- Relational database design and ER modelling
- SQL querying, filtering and data transformation
- Self-joins and set operations
- Aggregations and window functions
- Subqueries and views
- Stored procedures and stored functions
- Query performance inspection with `EXPLAIN` and indexing
- Employee performance, compensation and workforce reporting

## Project Takeaway

This project demonstrates how SQL can turn structured employee and project records into practical HR reporting. It brings together database design, query development and analysis of performance ratings, role alignment, reporting structures, compensation and geographic salary distribution.

---

## Author

**Prakash Poojary**  
[GitHub](https://github.com/itsprakashpoojary) · [LinkedIn](https://www.linkedin.com/in/itsprakashpoojary)
