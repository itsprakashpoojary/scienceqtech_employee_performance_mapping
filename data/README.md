# Project Datasets

This folder contains the three CSV files used in the ScienceQtech Employee Performance Mapping project.

| File | Description | Records |
|---|---|---:|
| `emp_record_table.csv` | Employee details, department, experience, salary, rating, manager and project assignment | 19 |
| `proj_table.csv` | Project names, domains, dates, development quarter and status | 6 |
| `data_science_team.csv` | Data Science team employee details and experience-based roles | 13 |

## Import into MySQL

1. Create and select the database:

   ```sql
   CREATE DATABASE employee;
   USE employee;
   ```

2. In MySQL Workbench, open **Table Data Import Wizard**.
3. Import each CSV into a table with the matching base name.
4. Verify the imported column names and data types before running [employee_queries.sql](../employee_queries.sql).

See the [project question statement](../docs/PROJECT_QUESTION_STATEMENT.md) for the business context, objectives and task descriptions.
