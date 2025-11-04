
# Power Query (M) — HR Analytics

## Create Parameter: DataFolder (Text)
- Name: `DataFolder`
- Type: Text
- Current Value: folder path to your data (default: `data/samples`)

---

## Employees
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "/employees.csv"),[Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    Types = Table.TransformColumnTypes(Promoted,{
        {"EmployeeID", Int64.Type},
        {"FirstName", type text},
        {"LastName", type text},
        {"Gender", type text},
        {"DOB", type date},
        {"HireDate", type date},
        {"Department", type text},
        {"JobRole", type text},
        {"Education", type text},
        {"MaritalStatus", type text},
        {"MonthlyIncome", type number},
        {"OverTime", type text},
        {"BusinessTravel", type text},
        {"WorkLocation", type text},
        {"ManagerID", Int64.Type}
    }),
    WithAge = Table.AddColumn(Types, "Age", each Date.Year(DateTime.LocalNow()) - Date.Year([DOB]), Int64.Type),
    TenureDays = Table.AddColumn(WithAge, "TenureDays", each Duration.Days(DateTime.Date(DateTime.LocalNow()) - [HireDate]), Int64.Type),
    TenureYears = Table.AddColumn(TenureDays, "TenureYears", each Number.Round([TenureDays]/365, 1), type number)
in
    TenureYears
```

## Attrition
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "/attrition.csv"),[Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    Types = Table.TransformColumnTypes(Promoted,{
        {"EmployeeID", Int64.Type},
        {"AttritionFlag", type text},
        {"AttritionDate", type date},
        {"Reason", type text}
    })
in
    Types
```

## Attendance
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "/attendance.csv"),[Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    Types = Table.TransformColumnTypes(Promoted,{
        {"EmployeeID", Int64.Type},
        {"Date", type date},
        {"Status", type text},
        {"HoursWorked", type number},
        {"OverTimeHours", type number},
        {"SickLeave", Int64.Type}
    })
in
    Types
```
