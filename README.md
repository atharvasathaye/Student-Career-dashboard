# Career Insights Dashboard

An interactive Tableau dashboard analyzing hiring trends, coursework impact, and employment outcomes for UIUC graduate students. Built as a data warehousing and business intelligence project.

## Background

Students often lack visibility into which courses, GPA ranges, and regions lead to better employment outcomes. This project builds a dimensional data warehouse from synthesized graduate hiring data (original data was confidential) and creates interactive dashboards that answer three questions: where are graduates being hired, how do GPA and coursework correlate with income, and what patterns drive unemployment.

The project was recognized by faculty and recommended to the UIUC Career Center for integration into their advising tools.

## Dataset

Synthesized using Mockaroo to match the structure of real career outcome records. Covers job roles, annual income, GPA, coursework selections, hiring regions, and employment status across multiple graduating cohorts.

## Key Findings

- Higher GPA generally correlates with higher annual income across all colleges
- Data-focused courses (Data Stats, Programming Languages) align with more job offers
- Hiring is concentrated in tech and business hubs: DC, LA, and Chicago metro areas
- Unemployment clusters around graduates with fewer technical electives

## Dashboard Preview

![Student Hiring Data](Screenshot%20(78).png)

![Employers and Roles](Screenshot%20(79).png)

![Academic Hiring Correlation](Screenshot%20(80).png)

## Live Dashboard

View the interactive version on Tableau Public:
- [Student Hiring Data](https://public.tableau.com/app/profile/atharva.anil.sathaye/viz/DWBI_Final_Project_17442510647970/StudentHiringData?publish=yes)
- [Employers, Roles, and Colleges](https://public.tableau.com/app/profile/atharva.anil.sathaye/viz/DWBI_Final_Project_part2/EmployersRoleCollege)
- [Academic Hiring Correlation](https://public.tableau.com/app/profile/atharva.anil.sathaye/viz/DWBI_Final_Project_part3/AcademicHiringCorrelation)

## Project Artifacts

- `DWBI_Final_Project.twbx`: Packaged Tableau workbook with all dashboards
- `DWBI Project Report.pdf`: Methodology, data model, and analysis documentation

## Tech Stack

Tableau, Tableau Prep, SQL, Mockaroo (data synthesis)

## Collaborators

- Atharva Sathaye
- Sarthak Chandarana
- Yash Sangle

## License

MIT
