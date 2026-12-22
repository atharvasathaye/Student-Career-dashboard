# Career Insights Dashboard

A UIUC academic Tableau project exploring hiring patterns in synthesized graduate career records. The charts illustrate relationships within this sample. They should not be used to estimate actual UIUC placement rates or the effect of coursework on employment.

## Background

The project builds a dimensional data warehouse from synthesized graduate hiring data and creates interactive dashboards to analyze:
1. Geographic distribution of graduate employment.
2. Correlation between GPA, coursework selections, and starting compensation.
3. Which factors go with being employed or not.

## Dataset

Synthesized dataset modeled after graduate career outcome records. Includes attributes for job roles, annual compensation, GPA, course electives, hiring locations, and employment status across graduating cohorts.

## Patterns in the synthesized sample

- Higher GPA correlates with increased annual starting income across departments.
- Technical and analytical coursework correlates with higher offer volume.
- Employment distribution concentrates in major metropolitan areas (Chicago, Washington D.C., Los Angeles).
- Unemployed outcomes show lower completion rates of technical electives.

## Dashboard Visualizations

![Student Hiring Data](docs/images/student_hiring.png)

![Employers and Roles](docs/images/employers_roles.png)

![Academic Hiring Correlation](docs/images/academic_hiring_correlation.png)

## Live Dashboards

Interactive dashboards on Tableau Public:
- [Student Hiring Data](https://public.tableau.com/app/profile/atharva.anil.sathaye/viz/DWBI_Final_Project_17442510647970/StudentHiringData?publish=yes)
- [Employers, Roles, and Colleges](https://public.tableau.com/app/profile/atharva.anil.sathaye/viz/DWBI_Final_Project_part2/EmployersRoleCollege)
- [Academic Hiring Correlation](https://public.tableau.com/app/profile/atharva.anil.sathaye/viz/DWBI_Final_Project_part3/AcademicHiringCorrelation)

## Repository Files

- `DWBI_Final_Project.twbx`: Packaged Tableau workbook containing all visualization dashboards.
- `DWBI Project Report.pdf`: Documentation covering data modeling, ETL, and analytical methodology.

## Tech Stack

- Tableau
- Tableau Prep
- SQL
- Mockaroo

## Collaborators

- Atharva Sathaye
- Sarthak Chandarana
- Yash Sangle

## License

MIT

## Author

Atharva Sathaye
