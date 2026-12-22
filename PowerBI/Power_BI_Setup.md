# Optional Power BI implementation

The primary editable dashboard is Excel. These DAX expressions are supplied as a starting point and have not been executed in Power BI Desktop. No PBIX or PBIP file has been created.

1. On Windows, open Power BI Desktop and import Dataset/Process_Data.csv. Name the table Process_Data.
2. In Power Query set Date to Date, Start_Time and End_Time to Date/Time, Cost to decimal number and SLA_Minutes to whole number. Keep missing timestamps null.
3. Create Duration_Minutes as a calculated column, and create the remaining DAX definitions as separate measures. Format Completion Rate and SLA Compliance as percentages.
4. Add KPI cards for Total Tasks, Average Lead Time (min), Total Cost, Cost per Process, Completion Rate and SLA Compliance.
5. Add bar charts of Average Lead Time by Step and Total Cost by Owner; use a line chart by week for SLA Compliance and a column chart by week for Completed Tasks, using the Date field at weekly grain (week beginning Monday).
6. Add slicers for Process, Department and Owner, then test the metrics against the README. Use the Improvements worksheet as guidance for ranking and actions.
7. Save as a Power BI Desktop report after testing.
