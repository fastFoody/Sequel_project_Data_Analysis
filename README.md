Sequel Project: Data Analysis

Analyze top-paying jobs, skills, and skill demand using SQL. Results are exported to CSV for reporting.

GitHub: Sequel_project_Data_Analysis

- Database Creation

1_create_database.sql

Creates the database if it does not exist.

Sets initial database parameters.

2_create_tables.sql

Creates all required tables for the project.

Defines columns, data types, primary keys, and relationships.

3_modify_tables.sql

Alters existing tables to fix schema issues or add new columns.

Ensures tables match the requirements for the main analysis scripts.

-   SQL Files & Targets

1_top_paying_job.sql – Identify top-paying jobs.

2_top_paying_skills.sql – Determine skills with highest salaries.

3_top_skills_demand.sql – Analyze most in-demand skills.

4_top_skill_salary.sql – Aggregate average salary per skill.

5_most_optimal_skill.sql – Use two CTEs to find the most optimal skill combining demand and salary, export to CSV.

-   CSV Files

1_top_paying_job.csv – Raw job and salary data.

2_top_paying_skills.csv – Top-paying skills data.

3_top_skills_demand_.csv – Top-demand skills summary.

4_top_skill_salary.csv – Average salary per skill.

5_most_optimal_skill.csv – Most optimal skill results from combined CTE queries.


