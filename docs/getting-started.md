# Getting started

Ten minutes from zero to your first SVG KPI in a Power BI table.

## 1. Load the sample data (optional)
`Home > Get data > Text/CSV` and open `sample-data/sample-sales.csv`. Set `Month` to *Date*.
All figures are fictitious.

## 2. Create a date table
`Modeling > New table`, then:

```dax
Date =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2024, 1, 1 ), DATE ( 2025, 12, 31 ) ),
    "MonthStart", DATE ( YEAR ( [Date] ), MONTH ( [Date] ), 1 )
)
```
Mark it as the date table and relate `Date[Date]` to `sample-sales[Month]`.
Your own model probably has a date table already: just add a `MonthStart` column.

## 3. Create the three base measures
Every SVG measure reads only these three names. Map them to your own data and you are done.

```dax
Value    = SUM ( 'sample-sales'[Revenue] )
Target   = SUM ( 'sample-sales'[Target] )
Previous = CALCULATE ( [Value], DATEADD ( 'Date'[Date], -12, MONTH ) )
```
(Rows-only visuals such as the dumbbell also need a field to compare across rows: replace `'Dim'[Name]` with your own, for example `'sample-sales'[Category]`.)

## 4. Add an SVG measure
1. Open `visuals/01-progress-bar/measure.dax` and copy the whole content.
2. `Modeling > New measure`, paste, press Enter.
3. With the new measure selected: `Measure tools > Data category > Image URL`.
   **This step is what turns the text into a picture.**

## 5. Use it in a table or matrix
1. Insert a *Table* (or *Matrix*), add a category field and the base measures.
2. Add the SVG measure to the values. You will see a small picture, not text.
3. `Format > Cell elements`: set *Image height* so the whole graphic is visible (the size is written at the top of each `.dax` file).
4. Keep the plain number in a column next to the graphic. The picture is for quick reading, the number is for accuracy and for screen readers.

## Extra fields some visuals need
| Visual | Extra needed |
|---|---|
| 3, 4, 11, 12 | date table with a `MonthStart` column |
| 8, 13, 15 | a dimension to compare across rows, replace `'Dim'[Name]` |
| 9 | a table `'Seg'` with the segments, `'Seg'[Name]` |
| 14 | two more measures: `[Low]` and `[High]` |
| 18 | a bin table `'Bin'` and the helper measure `[Items In Bin]` (both written in the header of the `.dax` file) |
| 19 | a dimension, replace `'Dim'[Name]` |

## Tips
- **Decimal point.** All numbers go through `FORMAT ( ..., "0.0", "en-US" )`. Do not remove the `"en-US"`: with a comma as decimal separator the SVG breaks.
- **Colours.** In a data URI `#` must be written `%23`. Change the hex values in the measure, keep the `%23`.
- **Dark themes.** Replace the dark text colour `%231B2430` with a light one, and the light tracks `%23E3E8EE` with a dark grey.
- **Special characters.** If you put your own text in an SVG, avoid `&` and `<` (or write `&amp;` and `&lt;`).
- **Size limit.** A DAX string holds about 32,000 characters. The measures here stay far below.
- **Where it works.** Tables and matrices. Support in other visuals depends on the Power BI version: test before relying on it.

## Troubleshooting
| Symptom | Cause |
|---|---|
| Long text instead of a picture | Data category not set to *Image URL* |
| Picture cut off | *Image height* too small |
| Empty cell | `[Target]` or `[Previous]` is blank or zero (intended: no fake graphics) |
| Rows not comparable | Per-row scale: use the shared-scale pattern of the dumbbell |
