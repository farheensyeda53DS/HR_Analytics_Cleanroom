
# HR Analytics — Clean‑Room Power BI Dashboard

Brand‑new build with synthetic sample data, rewritten M/DAX, and a new theme. No files were copied from any third‑party repo.

## Features
- Star schema with Employees, Attrition, Attendance, and Date
- KPIs: Headcount, Attrition Rate, Avg Tenure, Income, Overtime, Sick Days
- Department / Role / Location cuts, Gender diversity %, YoY Headcount
- Drill‑through to Employee detail (design spec in docs)
- Minimal Pro theme (HR variant)

## Quick Start
1. Open Power BI Desktop.
2. Create a **Text parameter** `DataFolder` pointing to `data/samples` (or your folder).
3. Paste Power Query from `src/m/Queries.md`.
4. Create Date table and paste measures from `src/dax/Measures.md`.
5. Apply theme: `theme/reportTheme.json`.
6. Refresh.

## Data
Synthetic CSVs in `data/samples/`. Replace with your HR export by pointing `DataFolder` to your folder.

## Repo Map
- `data/samples/` — CSV samples
- `src/m/Queries.md` — Power Query (M)
- `src/dax/Measures.md` — DAX
- `theme/reportTheme.json` — Theme
- `docs/screenshots/` — Add screenshots after opening the report
- `meta/schema.md` — Tables/columns
- `meta/lineage.png` — Simple lineage diagram

## Open
- Open the `.pbix` (if added later) in Power BI Desktop.
- If using CSV/XLSX, place them in `./data/` and update data source paths.
<img width="1536" height="1024" alt="ChatGPT Image Nov 4, 2025, 09_52_27 PM" src="https://github.com/user-attachments/assets/434b8ce1-46d4-4ea2-b791-bd946ed53506" />
