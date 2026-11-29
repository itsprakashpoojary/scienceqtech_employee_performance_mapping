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

- **Employee to project:** `emp_record_table.PROJ_ID` references `proj_table.PROJECT_ID`. One project can be associated with multiple employees.
- **Manager hierarchy:** `emp_record_table.MANAGER_ID` references another employee's `EMP_ID`, enabling manager and direct-report analysis.
- **Data Science team:** `data_science_team.EMP_ID` identifies employees included in the Data Science team subset.

### ER diagram

![ScienceQtech Employee Database ER Diagram](images/er_diagram.png)

---

# Assignment Questions & SQL Solutions

The following section includes all 17 questions from the project brief, with the corresponding implementation and a short explanation. The complete runnable script is also available in **[`employee_queries.sql`](employee_queries.sql)**.

<details>
<summary><strong>Question 1 — Create the employee database and import the CSV files</strong></summary>

**Question:** Create a database named `employee`, then import `data_science_team.csv`, `proj_table.csv` and `emp_record_table.csv` into the database.

**Solution:**

```sql
CREATE DATABASE employee;
USE employee;
```

Import the three CSV files using **MySQL Workbench → Table Data Import Wizard**, mapping each file to its corresponding table:

- `emp_record_table.csv` → `emp_record_table`
- `proj_table.csv` → `proj_table`
- `data_science_team.csv` → `data_science_team`

**Explanation:** The database is created and selected for the session. The CSV import is performed through MySQL Workbench's import wizard rather than an SQL `INSERT` statement.

</details>

<details>
<summary><strong>Question 2 — Create an ER diagram for the employee database</strong></summary>

**Question:** Create an Entity Relationship (ER) diagram for the given employee database.

**Solution:**

Created the ER diagram in MySQL Workbench using:

1. Open **Database → Reverse Engineer**.
2. Select the `employee` database connection and schema.
3. Complete the reverse-engineering wizard.
4. Review the generated EER diagram and the relationships between the tables.

**Relationships represented:**

- `proj_table.PROJECT_ID` → `emp_record_table.PROJ_ID` (project-to-employee relationship).
- `emp_record_table.EMP_ID` → `emp_record_table.MANAGER_ID` (manager self-reference).
- `emp_record_table.EMP_ID` → `data_science_team.EMP_ID` (Data Science team employee subset).

**Explanation:** This task is completed visually in MySQL Workbench rather than with a standalone SQL query. See the ER diagram above.

</details>

<details>
<summary><strong>Question 3 — Fetch employee ID, name, gender and department</strong></summary>

**Question:** Write a query to fetch `EMP_ID`, `FIRST_NAME`, `LAST_NAME`, `GENDER` and `DEPARTMENT` from the employee record table.

**Solution:**

```sql
SELECT
    EMP_ID,
    FIRST_NAME,
    LAST_NAME,
    GENDER,
    DEPT AS DEPARTMENT
FROM emp_record_table;
```

**Explanation:** Retrieves the requested employee details and renames `DEPT` as `DEPARTMENT` in the output.

**Concepts:** `SELECT`, column aliases.

</details>

<details>
<summary><strong>Question 4 — Retrieve employees based on performance rating</strong></summary>

**Question:** Fetch employee details where `EMP_RATING` is:
- Less than 2
- Greater than 4
- Between 2 and 4

**Solution:**

```sql
-- Rating less than 2
SELECT EMP_ID, FIRST_NAME, LAST_NAME, GENDER,
       DEPT AS DEPARTMENT, EMP_RATING
FROM emp_record_table
WHERE EMP_RATING < 2;

-- Rating greater than 4
SELECT EMP_ID, FIRST_NAME, LAST_NAME, GENDER,
       DEPT AS DEPARTMENT, EMP_RATING
FROM emp_record_table
WHERE EMP_RATING > 4;

-- Rating between 2 and 4 (inclusive)
SELECT EMP_ID, FIRST_NAME, LAST_NAME, GENDER,
       DEPT AS DEPARTMENT, EMP_RATING
FROM emp_record_table
WHERE EMP_RATING BETWEEN 2 AND 4;
```

**Explanation:** Uses comparison operators and `BETWEEN` to filter employees into the three rating groups. The `BETWEEN` condition includes both boundary values.

**Concepts:** `WHERE`, comparison operators, `BETWEEN`.

</details>

<details>
<summary><strong>Question 5 — Concatenate names of Finance employees</strong></summary>

**Question:** Concatenate `FIRST_NAME` and `LAST_NAME` of employees in the Finance department and give the resulting column the alias `NAME`.

**Solution:**

```sql
SELECT CONCAT(FIRST_NAME, ' ', LAST_NAME) AS NAME
FROM emp_record_table
WHERE DEPT = 'Finance';
```

**Explanation:** Combines the first and last names with a space and returns only employees from the Finance department.

**Concepts:** `CONCAT()`, filtering, aliases.

</details>

<details>
<summary><strong>Question 6 — Find managers and count their direct reporters</strong></summary>

**Question:** List employees who have someone reporting to them and show the number of reporters.

**Solution:**

```sql
SELECT
    manager.EMP_ID,
    manager.FIRST_NAME,
    manager.LAST_NAME,
    COUNT(employee.EMP_ID) AS NUMBER_OF_REPORTERS
FROM emp_record_table AS manager
INNER JOIN emp_record_table AS employee
    ON manager.EMP_ID = employee.MANAGER_ID
GROUP BY
    manager.EMP_ID,
    manager.FIRST_NAME,
    manager.LAST_NAME;
```

**Explanation:** Joins the employee table to itself. One alias represents managers and the other represents their direct reports. `COUNT()` calculates the number of employees reporting to each manager. The `INNER JOIN` returns managers with at least one direct report.

**Concepts:** Self-join, `INNER JOIN`, `COUNT()`, `GROUP BY`.

</details>

<details>
<summary><strong>Question 7 — Combine Healthcare and Finance employees using UNION</strong></summary>

**Question:** List all employees from the Healthcare and Finance departments using `UNION`.

**Solution:**

```sql
SELECT EMP_ID, FIRST_NAME, LAST_NAME, GENDER, DEPT
FROM emp_record_table
WHERE DEPT = 'Healthcare'

UNION

SELECT EMP_ID, FIRST_NAME, LAST_NAME, GENDER, DEPT
FROM emp_record_table
WHERE DEPT = 'Finance';
```

**Explanation:** Combines the results from both department queries. `UNION` removes duplicate rows from the combined result.

**Concepts:** `UNION`, filtering.

</details>

<details>
<summary><strong>Question 8 — Display each employee's rating and department maximum rating</strong></summary>

**Question:** Display employee details and the maximum employee rating for each department.

**Solution:**

```sql
SELECT
    EMP_ID,
    FIRST_NAME,
    LAST_NAME,
    ROLE,
    DEPT AS DEPARTMENT,
    EMP_RATING,
    MAX(EMP_RATING) OVER (
        PARTITION BY DEPT
    ) AS MAX_DEPT_RATING
FROM emp_record_table;
```

**Explanation:** The window function calculates the maximum rating within each department while retaining each employee's individual row.

**Concepts:** Window functions, `MAX()`, `OVER()`, `PARTITION BY`.

</details>

<details>
<summary><strong>Question 9 — Calculate minimum and maximum salary by role</strong></summary>

**Question:** Calculate the minimum and maximum salary of employees in each role.

**Solution:**

```sql
SELECT
    ROLE,
    MIN(SALARY) AS MIN_SALARY,
    MAX(SALARY) AS MAX_SALARY
FROM emp_record_table
GROUP BY ROLE;
```

**Explanation:** Groups employees by job role and calculates the lowest and highest salary in each group.

**Concepts:** `MIN()`, `MAX()`, `GROUP BY`.

</details>

<details>
<summary><strong>Question 10 — Rank employees by years of experience</strong></summary>

**Question:** Assign ranks to employees based on their experience.

**Solution:**

```sql
SELECT
    EMP_ID,
    FIRST_NAME,
    LAST_NAME,
    EXP,
    RANK() OVER (
        ORDER BY EXP DESC
    ) AS EXPERIENCE_RANK
FROM emp_record_table;
```

**Explanation:** Ranks employees from highest to lowest experience. Employees with the same experience receive the same rank.

**Concepts:** `RANK()`, window functions, `ORDER BY`.

</details>

<details>
<summary><strong>Question 11 — Create a view for employees earning more than 6,000</strong></summary>

**Question:** Create a view that displays employees in various countries whose salary is more than 6,000.

**Solution:**

```sql
CREATE OR REPLACE VIEW high_salary_employees AS
SELECT *
FROM emp_record_table
WHERE SALARY > 6000;

-- Retrieve records from the view
SELECT *
FROM high_salary_employees;
```

**Explanation:** Creates a reusable view containing employees whose salary exceeds 6,000. The view can be queried like a table.

**Concepts:** Views, `CREATE OR REPLACE VIEW`.

</details>

<details>
<summary><strong>Question 12 — Find employees with more than 10 years of experience using a nested query</strong></summary>

**Question:** Write a nested query to find employees with experience of more than 10 years.

**Solution:**

```sql
SELECT *
FROM emp_record_table
WHERE EMP_ID IN (
    SELECT EMP_ID
    FROM emp_record_table
    WHERE EXP > 10
);
```

**Explanation:** The inner query identifies employee IDs for employees with more than 10 years of experience. The outer query retrieves their complete employee records.

**Concepts:** Nested queries, subqueries, `IN`.

</details>

<details>
<summary><strong>Question 13 — Create a stored procedure for employees with more than 3 years of experience</strong></summary>

**Question:** Create a stored procedure to retrieve employees whose experience is more than 3 years.

**Solution:**

```sql
DELIMITER //

CREATE PROCEDURE GetExperiencedEmployees()
BEGIN
    SELECT *
    FROM emp_record_table
    WHERE EXP > 3;
END //

DELIMITER ;

-- Execute the stored procedure
CALL GetExperiencedEmployees();
```

**Explanation:** Creates a reusable stored procedure that returns employee records where experience is greater than 3 years.

**Concepts:** Stored procedures, conditional filtering, `CALL`.

</details>

<details>
<summary><strong>Question 14 — Compare Data Science team roles with experience-based standards</strong></summary>

**Question:** Use a stored function to check whether each Data Science team employee's assigned job profile matches the organisation's experience-based standard.

**Solution:**

```sql
DELIMITER //

CREATE FUNCTION GetStandardRole(exp INT)
RETURNS VARCHAR(50)
DETERMINISTIC
BEGIN
    DECLARE standard_role VARCHAR(50);

    IF exp <= 2 THEN
        SET standard_role = 'JUNIOR DATA SCIENTIST';
    ELSEIF exp <= 5 THEN
        SET standard_role = 'ASSOCIATE DATA SCIENTIST';
    ELSEIF exp <= 10 THEN
        SET standard_role = 'SENIOR DATA SCIENTIST';
    ELSEIF exp <= 12 THEN
        SET standard_role = 'LEAD DATA SCIENTIST';
    ELSEIF exp <= 16 THEN
        SET standard_role = 'MANAGER';
    ELSE
        SET standard_role = 'OUT OF RANGE';
    END IF;

    RETURN standard_role;
END //

DELIMITER ;

-- Compare assigned roles with experience-based standard roles
SELECT
    EMP_ID,
    FIRST_NAME,
    LAST_NAME,
    EXP,
    ROLE AS ASSIGNED_ROLE,
    GetStandardRole(EXP) AS STANDARD_ROLE,
    CASE
        WHEN UPPER(TRIM(ROLE)) = GetStandardRole(EXP)
        THEN 'MATCH'
        ELSE 'MISMATCH'
    END AS STATUS
FROM data_science_team;
```

**Explanation:** The stored function maps experience to a standard job profile. The final query compares that expected role with the assigned role and labels each employee as `MATCH` or `MISMATCH`.

| Experience | Standard role |
|---|---|
| Up to 2 years | JUNIOR DATA SCIENTIST |
| More than 2 and up to 5 years | ASSOCIATE DATA SCIENTIST |
| More than 5 and up to 10 years | SENIOR DATA SCIENTIST |
| More than 10 and up to 12 years | LEAD DATA SCIENTIST |
| More than 12 and up to 16 years | MANAGER |
| More than 16 years | OUT OF RANGE |

**Boundary handling:** The function checks the thresholds in ascending order. For example, exactly 5 years maps to Associate Data Scientist, and exactly 10 years maps to Senior Data Scientist.

**Concepts:** Stored functions, IF/ELSEIF, `CASE`, `UPPER()`, `TRIM()`.

</details>

<details>
<summary><strong>Question 15 — Create an index for first-name lookup and inspect the execution plan</strong></summary>

**Question:** Create an index to improve the performance of finding the employee whose `FIRST_NAME` is 'Eric', after checking the execution plan.

**Solution:**

```sql
-- Check the execution plan before creating the index
EXPLAIN
SELECT *
FROM emp_record_table
WHERE FIRST_NAME = 'Eric';

-- FIRST_NAME is a TEXT column, so create a prefix index
CREATE INDEX idx_first_name
ON emp_record_table (FIRST_NAME(50));

-- Check the execution plan after creating the index
EXPLAIN
SELECT *
FROM emp_record_table
WHERE FIRST_NAME = 'Eric';
```

**Explanation:** Uses `EXPLAIN` to inspect the query execution plan before and after index creation. A prefix index on the first 50 characters is used because `FIRST_NAME` is a TEXT column in the project schema.

**Concepts:** Indexing, prefix indexes, `EXPLAIN`, query optimisation.

</details>

<details>
<summary><strong>Question 16 — Calculate employee bonuses</strong></summary>

**Question:** Calculate the bonus for all employees using 5% of salary multiplied by employee rating.

**Solution:**

```sql
SELECT
    EMP_ID,
    FIRST_NAME,
    LAST_NAME,
    SALARY,
    EMP_RATING,
    (SALARY * 0.05 * EMP_RATING) AS BONUS
FROM emp_record_table;
```

**Explanation:** Calculates each employee's bonus using the assignment's formula:

```text
Bonus = Salary × 0.05 × Employee Rating
```

**Concepts:** Arithmetic expressions, calculated columns.

</details>

<details>
<summary><strong>Question 17 — Calculate average salary by continent and country</strong></summary>

**Question:** Calculate the average salary distribution based on continent and country.

**Solution:**

```sql
SELECT
    CONTINENT,
    COUNTRY,
    AVG(SALARY) AS AVERAGE_SALARY
FROM emp_record_table
GROUP BY CONTINENT, COUNTRY
ORDER BY CONTINENT, COUNTRY;
```

**Explanation:** Calculates average salary for each country within each continent. The results are grouped by both geographic fields and sorted for easier review.

**Concepts:** `AVG()`, `GROUP BY`, `ORDER BY`.

</details>

---

## Project Files

The repository includes the original assignment brief, SQL implementation and ER diagram.

| Path | Description |
|---|---|
| `docs/PROJECT_QUESTION_STATEMENT.md` | Original ScienceQtech scenario, objective, dataset schema and all 17 assignment questions |
| `employee_queries.sql` | SQL implementation for the assignment |
| `data/README.md` | Expected dataset files and MySQL import instructions |
| `images/er_diagram.png` | Employee database ER diagram |

**Dataset availability:** The three original course CSV files are not yet committed. Add `emp_record_table.csv`, `proj_table.csv` and `data_science_team.csv` to the `data/` folder to make the repository self-contained. The repository currently includes import instructions, not recreated or synthetic data.

**Original assignment:** [Read the complete project question statement](docs/PROJECT_QUESTION_STATEMENT.md).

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

## Project Takeaway

This project demonstrates how SQL can turn structured employee and project records into practical HR reporting. It brings together database design, query development and analysis of performance ratings, role alignment, reporting structures, compensation and geographic salary distribution.

---

## Author

**Prakash Poojary**  
[GitHub](https://github.com/itsprakashpoojary) · [LinkedIn](https://www.linkedin.com/in/itsprakashpoojary)
