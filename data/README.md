# Dataset Files

This project uses three CSV files supplied with the Simplilearn ScienceQtech Employee Performance Mapping course-end project.

Place the original course-provided files in this folder with these exact names:

- `emp_record_table.csv`
- `proj_table.csv`
- `data_science_team.csv`

## Import into MySQL

1. Create and select the database:

   ```sql
   CREATE DATABASE employee;
   USE employee;
   ```

2. In MySQL Workbench, use **Table Data Import Wizard** for each CSV.
3. Import each file into a table with the matching base name.
4. Verify column names and data types before running [employee_queries.sql](../employee_queries.sql).

## Dataset availability

The CSV files are not currently included in this GitHub repository. Add the original course-provided CSV files here before describing the repository as a fully self-contained dataset package. Do not replace them with recreated or synthetic data.

See [the original project question statement](../docs/PROJECT_QUESTION_STATEMENT.md) for the assignment's complete dataset schema and field descriptions.
