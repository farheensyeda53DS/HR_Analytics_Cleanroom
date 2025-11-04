
# DAX Measures — HR Analytics

Create measures table:
```DAX
_ HR Measures = { "Container for HR metrics" }
```

Create Date table:
```DAX
Date = 
ADDCOLUMNS(
    CALENDAR(DATE(2018,1,1), DATE(2026,12,31)),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMM"),
    "MonthNo", MONTH([Date]),
    "YearMonth", FORMAT([Date], "YYYY-MM")
)
```

Measures:
```DAX
Headcount := DISTINCTCOUNT(Employees[EmployeeID])

Attrition Count := CALCULATE(DISTINCTCOUNT(Attrition[EmployeeID]), Attrition[AttritionFlag] = "Yes")

Attrition Rate % := DIVIDE([Attrition Count], [Headcount])

Avg Tenure (Years) := AVERAGE(Employees[TenureYears])

Avg Monthly Income := AVERAGE(Employees[MonthlyIncome])

Overtime Hours := SUM(Attendance[OverTimeHours])

Sick Days := SUM(Attendance[SickLeave])

Presence Days := CALCULATE(COUNTROWS(Attendance), Attendance[Status] = "Present")

Absence Days := CALCULATE(COUNTROWS(Attendance), Attendance[Status] <> "Present")

Gender Diversity % (F) := 
DIVIDE(
    CALCULATE(DISTINCTCOUNT(Employees[EmployeeID]), Employees[Gender] = "F"),
    [Headcount]
)

Promotion Rate % (Sample) := 
VAR promoted = 0  -- replace with your actual promotion events
RETURN DIVIDE(promoted, [Headcount])

Headcount LY := CALCULATE([Headcount], DATEADD('Date'[Date], -1, YEAR))

Headcount YoY % := DIVIDE([Headcount] - [Headcount LY], [Headcount LY])
```
