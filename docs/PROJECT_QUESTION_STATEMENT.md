# ScienceQtech Employee Performance Mapping
## Original Course-End Project Problem Statement

**Source:** Simplilearn SQL Training — Course-End Project Problem Statement  
**Purpose:** This document preserves the assignment scenario, dataset descriptions and task wording supplied with the project. The solutions are maintained separately in [employee_queries.sql](../employee_queries.sql) and in the [repository README](../README.md).

---

## Problem scenario

ScienceQtech is a startup that works in the Data Science field. ScienceQtech has worked on fraud detection, market basket, self-driving cars, supply chain, algorithmic early detection of lung cancer, customer sentiment, and the drug discovery field. With the annual appraisal cycle around the corner, the HR department has asked you (Junior Database Administrator) to generate reports on employee details, their performance, and on the project that the employees have undertaken, to analyze the employee database and extract specific data based on different requirements.

## Objective

To facilitate a better understanding, managers have provided ratings for each employee which will help the HR department to finalize the employee performance mapping. As a DBA, you should find the maximum salary of the employees and ensure that all jobs are meeting the organization's profile standard. You also need to calculate bonuses to find extra cost for expenses. This will raise the overall performance of the organization by ensuring that all required employees receive training.

**Dataset instruction in the brief:** Download the dataset from the course resource section in LMS and create tables to perform the objective.

---

## Dataset description

### 1. `emp_record_table`

Contains information about all employees.

| Column | Description |
|---|---|
| `EMP_ID` | ID of the employee |
| `FIRST_NAME` | First name of the employee |
| `LAST_NAME` | Last name of the employee |
| `GENDER` | Gender of the employee |
| `ROLE` | Post of the employee |
| `DEPT` | Field / department of the employee |
| `EXP` | Years of experience |
| `COUNTRY` | Country where the employee currently lives |
| `CONTINENT` | Continent of the country |
| `SALARY` | Employee salary |
| `EMP_RATING` | Employee performance rating |
| `MANAGER_ID` | Manager to whom the employee is assigned |
| `PROJ_ID` | Project on which the employee is working or has worked |

### 2. `proj_table`

Contains information about projects.

| Column | Description |
|---|---|
| `PROJECT_ID` | Project ID |
| `PROJ_NAME` | Project name |
| `DOMAIN` | Project field / domain |
| `START_DATE` | Date the project began |
| `CLOSURE_DATE` | Date the project was or will be completed |
| `DEV_QTR` | Quarter in which the project was scheduled |
| `STATUS` | Current project status |

### 3. `data_science_team`

Contains information about employees in the Data Science team.

| Column | Description |
|---|---|
| `EMP_ID` | ID of the employee |
| `FIRST_NAME` | First name of the employee |
| `LAST_NAME` | Last name of the employee |
| `GENDER` | Gender of the employee |
| `ROLE` | Post of the employee |
| `DEPT` | Field / department of the employee |
| `EXP` | Years of experience |
| `COUNTRY` | Country where the employee currently lives |
| `CONTINENT` | Continent of the country |

---

## Tasks to be performed

The following questions are transcribed from the supplied assignment brief. Minor formatting and line breaks have been cleaned up for readability.

1. **Database creation and data import:** Create a database named `employee`, then import `data_science_team.csv`, `proj_table.csv` and `emp_record_table.csv` into the employee database from the given resources.

2. **ER diagram:** Create an ER diagram for the given employee database.

3. **Employee details:** Write a query to fetch `EMP_ID`, `FIRST_NAME`, `LAST_NAME`, `GENDER`, and `DEPARTMENT` from the employee record table, and make a list of employees and details of their department.

4. **Employee rating filters:** Write a query to fetch `EMP_ID`, `FIRST_NAME`, `LAST_NAME`, `GENDER`, `DEPARTMENT`, and `EMP_RATING` if the `EMP_RATING` is:
   - less than two
   - greater than four
   - between two and four

5. **Finance employee names:** Concatenate the `FIRST_NAME` and the `LAST_NAME` of employees in the Finance department from the employee table and give the resultant column alias as `NAME`.

6. **Reporting managers:** List only those employees who have someone reporting to them. Also, show the number of reporters (including the President).

7. **Healthcare and Finance employees:** List all employees from the Healthcare and Finance departments using `UNION`. Take data from the employee record table.

8. **Department maximum rating:** List employee details such as `EMP_ID`, `FIRST_NAME`, `LAST_NAME`, `ROLE`, `DEPARTMENT`, and `EMP_RATING` grouped by department. Also include the respective employee rating along with the maximum employee rating for the department.

9. **Salary range by role:** Calculate the minimum and the maximum salary of employees in each role. Take data from the employee record table.

10. **Experience ranking:** Assign ranks to each employee based on their experience. Take data from the employee record table.

11. **High-salary view:** Create a view that displays employees in various countries whose salary is more than six thousand. Take data from the employee record table.

12. **Nested query:** Find employees with experience of more than ten years using a nested query. Take data from the employee record table.

13. **Stored procedure:** Create a stored procedure to retrieve the details of employees whose experience is more than three years. Take data from the employee record table.

14. **Job-profile standard check:** Use stored functions to check whether the job profile assigned to each employee in the Data Science team matches the organization's set standard.

   The standard specified in the brief is:
   - Experience less than or equal to 2 years: `JUNIOR DATA SCIENTIST`
   - Experience from 2 to 5 years: `ASSOCIATE DATA SCIENTIST`
   - Experience from 5 to 10 years: `SENIOR DATA SCIENTIST`
   - Experience from 10 to 12 years: `LEAD DATA SCIENTIST`
   - Experience from 12 to 16 years: `MANAGER`

   **Note:** The source brief's ranges overlap at 2, 5, 10 and 12 years. The implementation must define how boundary values are assigned. The solution documents the chosen boundary handling.

15. **Index and execution plan:** Create an index to improve the cost and performance of the query to find the employee whose `FIRST_NAME` is 'Eric' in the employee table, after checking the execution plan.

16. **Employee bonus:** Calculate the bonus for all employees based on their ratings and salaries, using the formula: **5% of salary × employee rating**.

17. **Average salary by geography:** Calculate the average salary distribution based on continent and country. Take data from the employee record table.

---

## Related project files

- [SQL solutions and implementation](../employee_queries.sql)
- [Project overview and question-by-question explanations](../README.md)
- [ER diagram](../images/er_diagram.png)
- [Dataset folder and import instructions](../data/README.md)
