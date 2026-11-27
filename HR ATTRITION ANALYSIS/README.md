# HR Attrition Analysis Dashboard

An interactive Tableau dashboard that analyses employee attrition across departments, age groups, gender and education fields.

Data was cleaned in **Microsoft Excel** and then visualised in **Tableau Public**.

## Overview

The dashboard helps HR teams understand who is leaving the company and where attrition is highest. A filter panel on the left lets users slice every chart at once.

- **Total employees:** 1,470
- **Theme:** maroon / red with white text

## Dashboard Contents

| Section | Description |
|---|---|
| KPI cards | Total Employees, Active Employees, and other headline numbers |
| Attrition by Department | Count of employees per department, split by attrition (Yes/No) |
| Attrition by Age Group | Attrition distribution across age bands |
| Attrition by Gender | Attrition split by gender |
| Attrition by Education Field | Attrition split by field of education |

## Filters

All filters are dropdowns (default: `(All)`) and apply to the whole dashboard:

1. Department
2. Gender
3. Age Group
4. Education Field

## Project Structure

```
.
├── README.md
├── HR_Attrition_Raw.xlsx         # Original data (add your file here)
├── HR_Attrition_Cleaned.xlsx     # Cleaned data used in Tableau (add your file here)
├── HR_Attrition_Dashboard.twbx   # Tableau workbook (add your file here)
└── icons/
    ├── attrition.png
    ├── department.png
    ├── gender.png
    ├── age_group.png
    └── education.png
```

## Icons

The `icons/` folder has 5 white PNG icons (256x256, transparent background) designed for the dark red background.

| Icon | Use next to |
|---|---|
| `attrition.png` | Dashboard title / Attrition charts |
| `department.png` | Department filter |
| `gender.png` | Gender filter |
| `age_group.png` | Age Group filter |
| `education.png` | Education Field filter |

### How to add an icon in Tableau

1. In the **Dashboard** tab, drag an **Image** object onto the dashboard.
2. Click **Choose** and select the icon file.
3. Tick **Fit Image**.
4. In the **Layout** tab, set size to **32 x 32** and position it left of the filter title.
5. Set **Border** and **Background** to **None**.

## Formatting Tips

- **Remove the white outline on a filter:** it is only the edit-mode selection highlight. Click an empty area, or press `F7` (Presentation Mode) to preview.
- **Align filters:** give all filters the same width, height and X value in the **Layout** tab, or place them in one **Vertical container** and use *Distribute Contents Evenly*.
- **Consistent style:** use the same font, size and colour for all filter titles (Format > Dashboard).

## How to Use

1. Open the workbook in Tableau Public.
2. Use the filters on the left to explore the data.
3. Hover over bars for tooltips with exact counts.

## Data

Add your data source here (for example, the IBM HR Analytics Employee Attrition dataset, 1,470 rows).

### Workflow

1. **Excel (cleaning):** raw data was cleaned before loading into Tableau.
2. **Tableau (visualisation):** the cleaned Excel file was connected as the data source to build the charts, filters and dashboard.

### Excel cleaning steps

Edit this list to match what you actually did:

- Removed duplicate rows
- Handled blank / missing values
- Fixed data types (numbers, text, dates)
- Standardised column names and category values
- Created helper columns, for example **Age Group** from Age (e.g. 18-25, 26-35, 36-45, 46-55, 56+)

## Author

Add your name here.
