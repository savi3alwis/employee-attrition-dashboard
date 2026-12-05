# Employee Attrition Dashboard

An interactive Tableau dashboard that shows where employee attrition is concentrated and which factors line up with it, so HR can focus retention efforts.

## Problem

Losing employees is costly, and HR teams need to know where to look first. This project asks which departments, job roles, and employee groups have the highest attrition, and how satisfaction, tenure, and pay relate to it.

## Approach

- **Data:** 1,470 employees across 3 departments (Research & Development, Sales, Human Resources) and 29 fields, from the IBM HR Analytics Employee Attrition dataset ([Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)), with each employee's `Attrition` flag (Yes/No) as the outcome
- **Metric:** Attrition rate = employees who left / total employees. Overall attrition is 16.1% (237 of 1,470)
- **Views:** KPI tiles (total employees, active employees, overall attrition), attrition by education field, job satisfaction, environment satisfaction, and total working years, plus income, job level, and education by job role
- **Interactivity:** Department filter and dashboard actions, so clicking a department, job role, or satisfaction level updates the other views and the titles
- **Calculated fields:** Attrition Rate, Active Employees, Age Group, a 20% attrition flag, and a `FIXED` level-of-detail expression for the lowest education level by role

## Results

![Dashboard preview](images/dashboard_preview.png)

| Area | Finding |
| --- | --- |
| Job role | Sales Representatives leave at 39.8%, far above the 16.1% company rate. Laboratory Technicians (23.9%) and Human Resources roles (23.1%) are also high. Managers and Research Directors stay below 5% |
| Tenure | Attrition is 43.9% for employees with 0 to 2 total working years and falls steadily to 7.7% at 21+ years |
| Satisfaction | Employees with the lowest job satisfaction leave at 22.8% vs. 11.3% for the highest. Environment satisfaction shows a similar gap (25.4% vs. 13.5%) |
| Education field | Human Resources (25.9%), Technical Degree (24.2%), and Marketing (22.0%) are highest. Medical (13.6%) is lowest |
| Pay | Median monthly income is $3,202 for employees who left vs. $5,204 for those who stayed |

Attrition is concentrated in a few places: sales roles, new-to-workforce employees, and people reporting low satisfaction. That is where retention efforts would likely pay off first.

## Limitations

- Single snapshot, so the dashboard shows association, not cause
- The dataset is a well-known synthetic dataset created by IBM data scientists, so patterns may not match any real company
- Some groups are small (for example, 63 employees in Human Resources), so their rates swing widely
- Pay and tenure are related to job level, so they should not be read as independent drivers

**Next steps:** overtime, business travel, and marital status views, and a key-findings panel on the dashboard itself.

## Run it

1. View the live dashboard on [Tableau Public](ADD-YOUR-TABLEAU-PUBLIC-LINK)
2. Or download `dashboard/Employee_Attrition_Analysis.twbx` and open it in Tableau Desktop or the free Tableau Public app. The workbook includes the data. The raw file is also in `data/Employee_Attrition.csv`

## Tech

Tableau (calculated fields, LOD expressions, dashboard actions, filters)

---

Coursework project from my M.S. in Data Science (MTSU). For educational purposes only.
