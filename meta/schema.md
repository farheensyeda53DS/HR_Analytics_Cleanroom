
# Schema — HR Analytics

**Employees**
- EmployeeID (key), First/LastName, Gender, DOB, HireDate
- Department, JobRole, Education, MaritalStatus
- MonthlyIncome, OverTime, BusinessTravel, WorkLocation
- ManagerID
- Age (calc), TenureDays (calc), TenureYears (calc)

**Attrition**
- EmployeeID, AttritionFlag (Yes/No), AttritionDate, Reason

**Attendance**
- EmployeeID, Date, Status (Present/Sick/Leave), HoursWorked, OverTimeHours, SickLeave

**Date**
- Date (date), Year, Month, MonthNo, YearMonth
